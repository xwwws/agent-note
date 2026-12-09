# 02 Docker 与部署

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

## 进入容器：docker exec

容器跑起来之后，想看它内部的文件、环境变量、装了什么包，或者临时跑条命令，用 `exec`。

### 和 docker run 的区别

| 命令              | 做什么                    | 容器状态      |
| --------------- | ---------------------- | --------- |
| `docker run`    | **新建**一个容器，在里面执行命令     | 原本没有 → 创建 |
| `docker exec`   | 在**已经运行**的容器里再开一个进程    | 必须已在运行    |
| `docker attach` | 把终端接到容器主进程（PID 1）的输入输出 | 已在运行      |

`run` 是从零造，`exec` 是进屋。日常排查 90% 用 `exec`；`attach` 容易按 `Ctrl+C` 把主进程弄死，一般不用。

### 基本语法

```bash
docker exec [选项] <容器名或ID> <命令>
```

最常用的一条——开个交互 shell 进去：

```bash
docker exec -it agent-server bash
```

进去后就是容器内部的 Linux 环境，`ls`、`cat`、`env` 随便敲，`exit` 退出（不影响容器运行）。

### 两个 compose 写法要分清

```bash
# 用容器名（docker exec 认的是容器名 / 容器 ID）
docker exec -it agent-server bash

# 用服务名（compose 会自动映射成对应容器）
docker compose exec agent-server bash
docker compose exec postgres psql -U agent -d agent
```

`docker compose exec` 还有个好处：不用写 `container_name`，服务名改了会自动对上，也不会因为容器重建（ID 变化）而失效。**推荐优先用 compose 版本。**

### -it 是什么

| 参数 | 含义 | 什么时候加 |
| --- | --- | --- |
| `-i` | 保持 STDIN 打开，能往容器里输东西 | 需要交互就加 |
| `-t` | 分配一个伪终端（TTY），才有提示符和颜色 | 交互 shell 加 |

两个合起来 `-it` 就是「像 SSH 一样进去」。

**脚本、CI、`crontab` 里不要加 `-t`**，否则报 `the input device is not a TTY`。只做一次性命令时连 `-i` 也可以省：

```bash
docker exec agent-server ls -l /app
```

### 常见用法

```bash
# 不进去，直接看结果
docker exec agent-server ls -l /app
docker exec agent-server env                      # 看环境变量
docker exec agent-server pip list                 # 看装了哪些包
docker exec agent-server cat /etc/os-release      # 看基础系统

# 临时跑一段 Python
docker exec agent-server python -c "import sys; print(sys.version)"

# 测容器间网络是否通（服务名就是主机名）
docker exec agent-server getent hosts postgres
docker exec agent-server ping -c 2 redis

# 以 root 身份操作（镜像默认非 root 用户时有用）
docker exec -u root -it agent-server bash

# 指定工作目录
docker exec -w /app agent-server ls

# 后台执行，不等结果
docker exec -d agent-server touch /tmp/flag

# 查数据库
docker compose exec postgres psql -U agent -d agent -c "\dt"
docker compose exec redis redis-cli -a "$REDIS_PASSWORD" ping
```

### alpine 镜像没有 bash

| 镜像 | 用哪个 shell |
| --- | --- |
| `python:3.11-slim`（你的后端，Debian） | `bash` 或 `sh` |
| `nginx:1.27-alpine` | **只有 `sh`**，没有 bash |
| `postgres:17` / `redis:7`（Debian） | `bash` 或 `sh` |

```bash
docker exec -it agent-nginx sh
```

报 `executable file not found in $PATH` 十有八九就是这个原因，换 `sh` 即可。

### 常见报错对照

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `container xxx is not running` | 容器没起或已退出 | `docker ps -a` 看状态，`docker start xxx` |
| `No such container` | 名字写错，或用了服务名调 `docker exec` | `docker ps` 确认名字 |
| `executable file not found in $PATH` | 镜像里没这个 shell / 命令 | alpine 换 `sh`，或用完整路径 `/usr/bin/xxx` |
| `the input device is not a TTY` | 非交互环境里用了 `-t` | 去掉 `-t` |

### 注意：exec 里改的东西不持久

在容器里 `pip install`、改文件、删东西，**容器一旦被重建（`docker compose up` 重拉镜像、`docker rm`）就全部丢失**。

- 临时调试：随便改，验证完就行
- 要长期生效：改 `Dockerfile` / `requirements.txt` 重新构建，或把目录用 `volumes` 挂出来

### 怎么退出

- `exit` 或 `Ctrl+D`：退出 shell，容器继续跑
- `Ctrl+P` `Ctrl+Q`：从 `attach` 里脱离（`exec` 用不上）
- **别在 `attach` 的会话里按 `Ctrl+C`**，那会把容器主进程中断

## 镜像拉取机制

### compose 会自动下载吗

会。`docker compose up` 默认拉取策略是 `missing`：本地没有的镜像自动去 Docker Hub 拉，有则直接用。

所以停掉服务、改完 compose 后，直接：

```bash
docker compose up -d
```

就会创建 nginx 容器并自动下载 `nginx:1.27-alpine`，日志里能看到 `Pulling nginx ...`。

### 三种下载方式

| 方式     | 命令                              | 特点             |
| ------ | ------------------------------- | -------------- |
| 启动时自动拉 | `docker compose up -d`          | 最省事，只拉缺失的镜像    |
| 只拉不启动  | `docker compose pull`           | 先把镜像备好，再 `up`  |
| 拉指定服务  | `docker compose pull nginx`     | 按 compose 服务名拉 |
| 单独拉镜像  | `docker pull nginx:1.27-alpine` | 明确指定镜像和版本      |
|        |                                 |                |

### 拉取策略 pull_policy

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    pull_policy: missing   # 默认：本地没有才拉
    # pull_policy: always  # 每次都拉，确保最新
    # pull_policy: never   # 从不拉，本地没有就报错（离线环境用）
```

### 前提与排错

- 需要能访问 Docker Hub；国内网络慢可以配镜像加速器。
- 拉取失败常见原因：网络不通、镜像名或 tag 写错、Docker Hub 限流。
- 离线机器无法自动下载，仍用前面的 `docker save` / `docker load` 搬运。

## Nginx 反向代理

### 1. 下载 Nginx 镜像

```bash
# 拉取官方镜像，alpine 版本体积小
docker pull nginx:1.27-alpine

# 确认已下载
docker images | grep nginx
```

也可以在 compose 里先写好 `image:`，执行 `docker compose up -d` 时自动拉取；离线机器仍用前面的 `docker save` / `docker load` 搬运。

### 2. compose 里加 nginx 服务

```yaml
  nginx:
    image: nginx:1.27-alpine
    container_name: agent-nginx
    restart: unless-stopped
    ports:
      - "${NGINX_HTTP_PORT:-80}:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
    depends_on:
      - agent-server
    networks:
      - backend
```

- `image`：本地没有会自动拉取
- `ports`：宿主机 80 → 容器 80，`.env` 里配 `NGINX_HTTP_PORT=8080` 可以换端口
- `volumes`：配置目录以只读方式挂载，改完配置 `restart` 生效
- `networks`：和后端同在 `backend` 网络，才能用服务名访问

### 3. 写反向代理配置

文件必须放在 **`nginx/conf.d/` 目录下**，文件名随意（本例 `agent-server.conf`）。官方镜像的 `nginx.conf` 里只有一句 `include /etc/nginx/conf.d/*.conf;`，放在 `nginx/` 根目录的 `.conf` 不会被加载。

```nginx
# 普通 HTTP 请求带 "upgrade" 头会被某些后端直接断开，按需透传
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name _;

    # 默认 1m，上传大 JSON / 图片会 413
    client_max_body_size 20m;

    # 前端统一走 /api/agent 前缀
    # proxy_pass 末尾带 /，会把 /api/agent 剥离后再转发
    location = /api/agent {
        return 301 /api/agent/;
    }

    location /api/agent/ {
        proxy_pass http://agent-server:8000/;   # 注意末尾的斜杠

        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        # SSE / 流式响应必须关缓冲，否则前端收不到增量
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 300s;
    }

    # 不带前缀的直连，方便调试
    location / {
        proxy_pass http://agent-server:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**两个必踩的坑**

| 写法 | 请求 `/api/agent/hello` 实际转发到 | 结果 |
|---|---|---|
| `proxy_pass http://agent-server:8000;` | `/api/agent/hello` | 后端只有 `/hello`，**404** |
| `proxy_pass http://agent-server:8000/;` | `/hello` | 正确 |

- 末尾**带斜杠** = 替换掉 location 匹配的前缀；**不带** = 原样拼接
- `location /api/agent` 用前缀匹配，会连 `/api/agents` 一起吃掉；写 `location /api/agent/` 更精确，再补一条 `location = /api/agent` 处理不带斜杠的情况

> `proxy_pass` 里的 `agent-server` 是 compose 服务名；容器里的 `localhost` 指容器自己，不要写成 `127.0.0.1:8000`。

### 4. 启动与验证

```bash
docker compose up -d nginx            # 只启动 nginx
docker compose logs -f nginx          # 看日志

curl http://localhost/hello                  # 不带前缀，直连后端
curl http://localhost/api/agent/hello        # 带前缀，走代理剥离
```

两个都返回 `{"message":"hello agent"}`，说明代理通了。带前缀那条返回 404 时，先检查 `proxy_pass` 末尾的斜杠。

### 5. 改配置之后

```bash
docker compose exec nginx nginx -t   # 先测配置语法
docker compose restart nginx         # 重启生效
```

> 宿主机 80 被占用时，在 `.env` 加 `NGINX_HTTP_PORT=8080`，改用 `http://localhost:8080` 访问。

## 启动前检查

- `.env` 已配置 compose 引用的变量（`POSTGRES_*`、`REDIS_*`），否则数据库起不来。
- 镜像里的启动命令正确，FastAPI 用 `uvicorn app.main:app --host 0.0.0.0 --port 8000`。

## 待办

- [ ] 多阶段构建
- [ ] 镜像标签与推送
- [ ] 无缝更新流程
