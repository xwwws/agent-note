# 04 Docker 与部署

## 学习目标

- 把 API 和 Web 各自做成镜像，推送带版本号的标签
- 在 VM 用独立的 `infra` / `app` Compose 项目部署，验证只更新 `app` 不会丢 DB 数据

## Docker 常用命令

### 查看

| 命令 | 作用 |
| --- | --- |
| `docker ps` | 查看正在运行的容器 |
| `docker ps -a` | 查看所有容器，包括已停止的 |
| `docker images` | 查看本地镜像 |

### 停止与删除

| 命令 | 作用 |
| --- | --- |
| `docker stop <容器>` | 停止运行中的容器 |
| `docker rm <容器>` | 删除容器，运行中的要先停止 |
| `docker rmi <镜像>` | 删除镜像，被容器引用时需先删除容器 |

要点：`docker rm` / `docker rmi` 可以一次传多个 ID 或名称，用空格分隔；删镜像前要先删掉引用它的容器，否则会报 `image is being used by running container`。

## 构建镜像

```bash
# 用当前目录的 Dockerfile 构建，打上 agent-server:latest 标签
docker build -t agent-server .
```

> 末尾的 `.` 是构建上下文（当前目录），不是镜像名的一部分。

## 导出镜像

两种写法，按是否需要压缩来选择。

### 方式一：导出为 tar（不压缩）

```bash
docker save -o agent-server.tar agent-server:latest
```

在目标机器导入：

```bash
docker load -i agent-server.tar
```

### 方式二：导出时压缩（体积更小）

```bash
docker save agent-server:latest | gzip > agent-server.tar.gz
```

在目标机器导入（两种写法二选一）：

```bash
gunzip -c agent-server.tar.gz | docker load
docker load -i agent-server.tar.gz
```

### 两种方式对比

| 方式 | 命令 | 产物 | 特点 |
| --- | --- | --- | --- |
| 不压缩 | `docker save -o` | `agent-server.tar` | 一步到位，最简单；体积大 |
| 压缩 | `docker save ... \| gzip >` | `agent-server.tar.gz` | 多一步压缩，体积小，适合跨网络或离线拷贝 |

> `docker save` 不加 `-o` 时会把镜像写到标准输出，所以能接 `| gzip >` 在导出时就压缩。

## 启动镜像

### 方式一：docker run 单独启动

镜像已经在本地（build 出来或 `docker load` 导入）后，直接起一个容器：

```bash
docker run -d \
  --name agent-server \
  -p 8000:8000 \
  agent-server:latest
```

| 参数 | 作用 |
| --- | --- |
| `-d` | 后台运行 |
| `--name agent-server` | 指定容器名，方便后续操作 |
| `-p 8000:8000` | 宿主机端口:容器端口 |

查看与停止：

```bash
docker logs -f agent-server   # 跟踪日志
docker stop agent-server      # 停止容器
docker rm agent-server        # 删除容器
```

> 单容器 `docker run` 默认在独立的 bridge 网络里，连不到 compose 起的 PostgreSQL / Redis。需要互连时加 `--network <compose项目名>_backend`。

### 方式二：docker compose 启动

在 `docker-compose.yml` 所在目录执行。compose 里用 `image:` 直接引用本地镜像，不会重复构建：

```yaml
services:
  agent-server:
    image: agent-server:latest
    container_name: agent-server
    ports:
      - "8000:8000"
    restart: unless-stopped
```

```bash
docker compose up -d                   # 启动文件里的全部服务
docker compose ps                      # 查看状态
docker compose logs -f agent-server    # 跟踪日志
docker compose down                    # 停止并删除全部容器（保留数据卷）
docker compose down -v                 # 连数据卷一起删（危险）
```

#### 只启动某一个服务

compose 文件里有多个服务（本例是 postgres、redis、agent-server）时，可以按服务名单独操作，不用整组起：

```bash
# 只启动 agent-server，postgres / redis 不动
docker compose up -d agent-server

# 服务配置了 depends_on 时，加 --no-deps 跳过依赖，只起它自己
docker compose up -d --no-deps agent-server

# 单独停止 / 重启 / 删除
docker compose stop agent-server
docker compose restart agent-server
docker compose rm agent-server
```

> 服务名是 `docker-compose.yml` 里 `services:` 下面的键名（本例为 `agent-server`），不是 `container_name`。两者同名时容易混，改过 `container_name` 后仍要用服务名操作。

### 两种启动方式对比

| 方式 | 适用场景 |
| --- | --- |
| `docker run` | 单个镜像快速验证，临时起一个容器 |
| `docker compose` | 多容器统一管理（如同时带 PostgreSQL、Redis），配置写进文件可复用 |

## 启动前检查

- `.env` 已配置 compose 引用的变量（`POSTGRES_*`、`REDIS_*`），否则数据库起不来。
- 镜像里的启动命令正确，FastAPI 用 `uvicorn app.main:app --host 0.0.0.0 --port 8000`。

## 待办

- [ ] 多阶段构建
- [ ] 镜像标签与推送
- [ ] 无缝更新流程
