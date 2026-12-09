# 02 Docker 与部署

## 学习目标

- 会用 compose 把 PostgreSQL、Redis、后端、Nginx 写成一套服务，一条命令起来
- 能给数据库和缓存配持久化：容器删了、重建了、镜像换了，数据还在
- 说清 volume 是什么、存在哪、什么情况下会丢
- 走通「构建镜像 → 搬到服务器 → 起容器 → 反向代理」这条链路

## 0. 先把五个概念分开

| 概念 | 是什么 | 会不会丢 |
| --- | --- | --- |
| 镜像 image | 只读模板，如 `python:3.11-slim`、`agent-server:latest` | 不会，除非 `docker rmi` |
| 容器 container | 镜像跑起来的实例，在上面多了一层可写层 | **删容器 = 可写层没了** |
| 卷 volume | 由 Docker 管理的存储，挂在容器外面 | 只有显式删才丢 |
| 绑定挂载 bind mount | 把宿主机目录直接挂进容器 | 就是宿主机文件，和容器无关 |
| 网络 network | 容器之间靠服务名互相访问 | `compose down` 会删掉网络 |

一句话：**写进容器里的东西都不算存下来**，只有卷或宿主机目录里的才算。数据库和缓存必须配卷——这不是优化项，是底线。

## 1. 常用命令速查

### 查看

| 命令 | 作用 |
| --- | --- |
| `docker ps` | 正在运行的容器 |
| `docker ps -a` | 所有容器，含已停止 |
| `docker images` | 本地镜像 |
| `docker volume ls` | 本地卷 |
| `docker network ls` | 本地网络 |
| `docker compose ps` | 当前 compose 项目的服务状态 |

### 停止与删除

| 命令 | 作用 |
| --- | --- |
| `docker stop <容器>` | 停止运行中的容器 |
| `docker rm <容器>` | 删除容器，运行中的要先停 |
| `docker rmi <镜像>` | 删除镜像，被容器引用时需先删容器 |
| `docker volume rm <卷>` | 删除卷（**数据一起没**） |
| `docker system prune` | 清掉停止的容器、悬空镜像、无用网络；加 `-a` 连镜像一起清，加 `--volumes` 连卷一起清 |

要点：`docker rm` / `docker rmi` 可以一次传多个 ID 或名称，空格分隔；删镜像前要先删掉引用它的容器，否则报 `image is being used by running container`。

## 2. 镜像：构建、导出、搬运

### 构建

```bash
# 用当前目录的 Dockerfile 构建，打上 agent-server:latest 标签
docker build -t agent-server .
```

> 末尾的 `.` 是构建上下文（当前目录），不是镜像名的一部分。

### 导出与导入

| 方式 | 导出 | 导入 | 特点 |
| --- | --- | --- | --- |
| 不压缩 | `docker save -o agent-server.tar agent-server:latest` | `docker load -i agent-server.tar` | 一步到位，最简单；体积大 |
| 压缩 | `docker save agent-server:latest \| gzip > agent-server.tar.gz` | `gunzip -c agent-server.tar.gz \| docker load` 或 `docker load -i agent-server.tar.gz` | 多一步压缩，体积小，适合跨网络或离线拷贝 |

> `docker save` 不加 `-o` 时把镜像写到标准输出，所以能接 `| gzip >` 在导出时就压缩。

`docker save` / `load` 搬的是**镜像**；`docker export` / `import` 搬的是**容器文件系统快照**，会丢历史层和元数据，部署时不用它。

## 3. 容器：启动与进入

### 用 docker run 单独起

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
| `-v pgdata:/var/lib/postgresql/data` | 挂卷 |
| `--network agent-dev_backend` | 接入已有网络 |
| `--env-file .env` | 从文件读环境变量 |

查看与停止：

```bash
docker logs -f agent-server   # 跟踪日志
docker stop agent-server      # 停止
docker rm agent-server        # 删除
```

> 单独 `docker run` 的容器默认在独立 bridge 网络里，连不到 compose 起的 PostgreSQL / Redis。需要互连时加 `--network <compose项目名>_backend`。

### 用 docker compose 起

见下一节。日常部署统一走 compose，`docker run` 只用来临时验证镜像。

### 进入容器：docker exec

| 命令 | 做什么 | 容器状态 |
| --- | --- | --- |
| `docker run` | **新建**一个容器，在里面执行命令 | 原本没有 → 新建 |
| `docker exec` | 在**已经运行**的容器里再开一个进程 | 必须已在运行 |
| `docker attach` | 把终端接到容器主进程（PID 1）的输入输出 | 已在运行 |

`run` 是从零造，`exec` 是进屋。日常排查 90% 用 `exec`；`attach` 容易按 `Ctrl+C` 把主进程弄死，一般不用。

```bash
docker exec -it agent-server bash          # 开交互 shell
docker exec agent-server ls -l /app        # 不进去，直接看结果
docker exec agent-server env               # 看环境变量
docker exec -u root -it agent-server bash  # 以 root 身份
docker exec -w /app agent-server ls        # 指定工作目录

# 测容器间网络（服务名就是主机名）
docker exec agent-server getent hosts postgres
docker exec agent-server ping -c 2 redis

# 查库
docker compose exec postgres psql -U agent -d agent -c "\dt"
```

**两种写法要分清**：

```bash
docker exec -it agent-server bash          # 认容器名 / 容器 ID
docker compose exec agent-server bash      # 认服务名，compose 自动映射
```

`docker compose exec` 不用关心 `container_name`，容器重建后 ID 变了也不用改命令，**优先用这个**。

`-it` 拆开看：

| 参数 | 含义 | 什么时候加 |
| --- | --- | --- |
| `-i` | 保持 STDIN 打开，能往容器里输东西 | 需要交互就加 |
| `-t` | 分配伪终端（TTY），才有提示符和颜色 | 交互 shell 加 |

脚本、CI、`crontab` 里**不要加 `-t`**，否则报 `the input device is not a TTY`。

**alpine 镜像没有 bash**：

| 镜像 | 用哪个 shell |
| --- | --- |
| `python:3.11-slim`（后端，Debian） | `bash` 或 `sh` |
| `nginx:1.27-alpine` | **只有 `sh`** |
| `postgres:17` / `redis:7`（Debian） | `bash` 或 `sh` |

报 `executable file not found in $PATH` 十有八九就是这个，换 `sh`。

**常见报错**：

| 报错 | 原因 | 处理 |
| --- | --- | --- |
| `container xxx is not running` | 容器没起或已退出 | `docker ps -a` 看状态，`docker start xxx` |
| `No such container` | 名字写错，或用服务名调了 `docker exec` | `docker ps` 确认名字 |
| `executable file not found in $PATH` | 镜像里没这个 shell / 命令 | alpine 换 `sh`，或用完整路径 |
| `the input device is not a TTY` | 非交互环境用了 `-t` | 去掉 `-t` |

**exec 里改的东西不持久**：在容器里 `pip install`、改文件，容器一重建（`compose up` 重拉镜像、`docker rm`）全部丢失。临时调试随便改；要长期生效就改 `Dockerfile` / `requirements.txt` 重新构建，或把目录用卷挂出来。

退出：`exit` 或 `Ctrl+D` 退出 shell，容器继续跑；`Ctrl+P` `Ctrl+Q` 从 `attach` 脱离。**别在 `attach` 会话里按 `Ctrl+C`**，那会中断主进程。

## 4. Compose：把一组服务写成文件

### 4.1 一份能跑的骨架

`docker-compose.yml`（放在项目根目录，和 `.env` 同级）：

```yaml
services:
  postgres:
    image: postgres:17
    container_name: agent-postgres
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data      # 卷名:容器内路径
    ports:
      - "${POSTGRES_PORT:-5432}:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend

  redis:
    image: redis:7
    container_name: agent-redis
    restart: unless-stopped
    command: ["redis-server", "--appendonly", "yes", "--requirepass", "${REDIS_PASSWORD}"]
    volumes:
      - redisdata:/data
    ports:
      - "${REDIS_PORT:-6379}:6379"
    networks:
      - backend

  agent-server:
    build: .                # 有 Dockerfile 时用 build；只有镜像时用 image: agent-server:latest
    container_name: agent-server
    restart: unless-stopped
    env_file: .env
    ports:
      - "8000:8000"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    networks:
      - backend

  nginx:
    image: nginx:1.27-alpine
    container_name: agent-nginx
    restart: unless-stopped
    ports:
      - "${NGINX_HTTP_PORT:-80}:80"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro   # bind mount，只读
    depends_on:
      - agent-server
    networks:
      - backend

volumes:
  pgdata:          # 顶层声明，服务里才能用名字引用
  redisdata:

networks:
  backend:
    driver: bridge
```

| 字段 | 作用 |
| --- | --- |
| `image` / `build` | 二选一：用现成镜像，或按目录里的 Dockerfile 构建 |
| `restart: unless-stopped` | 开机 / 崩溃后自动拉起，手动 stop 的不拉 |
| `environment` / `env_file` | 环境变量，推荐写 `.env` 再用 `env_file`，别把密码写进 yml |
| `ports` | 宿主机:容器，`"8080:80"` 表示宿主机 8080 → 容器 80 |
| `depends_on` | 启动顺序；要等健康检查通过得用 `condition: service_healthy` |
| `volumes` | 挂卷或挂目录，冒号左边是卷名或宿主机路径 |
| `networks` | 加入自定义网络，同网络内用服务名互访 |
| `healthcheck` | 健康检查，`depends_on` 的 `condition` 依赖它 |

### 4.2 常用子命令

```bash
docker compose up -d                   # 启动或更新（改了 yml 后重跑这条）
docker compose ps                      # 查看状态
docker compose logs -f agent-server    # 跟踪日志
docker compose restart agent-server    # 重启单个服务
docker compose down                    # 停止并删除容器和网络，**保留卷**
docker compose down -v                 # 连卷一起删（数据没了，慎用）
docker compose config                  # 校验 yml 并打印变量替换后的最终配置
```

### 4.3 只操作某一个服务

```bash
docker compose up -d agent-server              # 只起它，postgres / redis 不动
docker compose up -d --no-deps agent-server    # 跳过 depends_on 的依赖，只起它自己
docker compose stop agent-server
docker compose restart agent-server
docker compose rm agent-server
```

> 服务名是 `services:` 下面的键名（本例 `agent-server`），不是 `container_name`。改了 `container_name` 后仍要用服务名操作。

### 4.4 服务名 vs container_name

| 名字 | 从哪来 | 用在哪 |
| --- | --- | --- |
| 服务名 `agent-server` | `services:` 下的键 | `compose up/stop/exec/logs`，**容器之间互相访问的主机名** |
| 容器名 `agent-nginx` | `container_name:` | `docker ps` 显示名、`docker exec`（非 compose 版） |

不给 `container_name` 时，容器名是 `<项目名>-<服务名>-<序号>`。项目名默认取目录名，可用 `-p` 或顶层 `name:` 指定。

### 4.5 变量替换与 .env

compose 会自动读同目录的 `.env`，用 `${VAR}` 引用：

```bash
POSTGRES_USER=agent
POSTGRES_PASSWORD=改成你的密码
POSTGRES_DB=agent
REDIS_PASSWORD=改成你的密码
POSTGRES_PORT=5432
REDIS_PORT=6379
NGINX_HTTP_PORT=80
```

`${VAR:-默认值}` 表示没配就用默认值。**注意**：`.env` 里的变量只给 compose 文件替换用，不会自动进容器；要让容器内部也有，得写 `environment:` 或 `env_file:`。

### 4.6 镜像拉取策略

`docker compose up` 默认 `pull_policy: missing`：本地没有的镜像自动去 Docker Hub 拉，有则直接用。

| 方式 | 命令 | 特点 |
| --- | --- | --- |
| 启动时自动拉 | `docker compose up -d` | 最省事，只拉缺失的 |
| 只拉不启动 | `docker compose pull` | 先把镜像备好 |
| 拉指定服务 | `docker compose pull nginx` | 按服务名拉 |
| 单独拉 | `docker pull nginx:1.27-alpine` | 明确镜像和版本 |

```yaml
services:
  nginx:
    image: nginx:1.27-alpine
    pull_policy: missing   # 默认：本地没有才拉
    # pull_policy: always  # 每次都拉
    # pull_policy: never   # 从不拉，离线环境用
```

前提是能访问 Docker Hub；国内网络慢可配镜像加速器。离线机器用 `docker save` / `docker load` 搬运。

## 5. 数据持久化：volume

### 5.1 为什么必须配

镜像的层是只读的，容器启动时在上面加一层可写层，**删容器就把可写层一起删了**。数据库的数据文件如果只写在容器里，`docker compose down`、换镜像、加一行环境变量导致重建，数据就没了。

持久化的做法就一句：**把容器里存数据的那个目录，挂到容器外面的卷或宿主机目录上**。

### 5.2 三种挂载方式

| 类型 | compose 写法 | 数据在哪 | 适合 |
| --- | --- | --- | --- |
| 命名卷 named volume | `pgdata:/var/lib/postgresql/data` | Docker 管理区（Linux 下 `/var/lib/docker/volumes/`） | **数据库、缓存等需要持久化的数据** |
| 绑定挂载 bind mount | `./nginx/conf.d:/etc/nginx/conf.d:ro` | 就是个宿主机目录，自己看得见 | 配置文件、源码热更新、要让宿主机直接编辑的东西 |
| 匿名卷 anonymous | `- /var/lib/postgresql/data` | Docker 随机命名 | 很少用，名字不可控，清理时容易误删 |

选择顺序：**数据用命名卷，配置文件用 bind mount**。数据库不要用 bind mount——宿主机目录的 UID / 权限和容器里的 `postgres` 用户对不上，`initdb` 会直接报权限错误；命名卷由 Docker 初始化权限，省掉这个坑。

### 5.3 卷在哪、叫什么名字

```bash
docker volume ls                      # 列出所有卷
docker volume inspect agent-dev_pgdata # 看挂载点和实际路径
docker volume rm agent-dev_pgdata      # 删除（数据一起没）
docker volume prune                    # 清理没有被任何容器使用的卷
```

三个容易踩的点：

1. **卷名带项目前缀**。compose 里声明 `pgdata`，实际建出来的卷叫 `<项目名>_pgdata`（项目名默认是目录名，如 `agent-dev_pgdata`）。改目录名或 `-p` 参数 = 换了个新卷 = 看起来「数据丢了」。
2. **卷是独立于容器和镜像的**。`down` 删容器、`rmi` 删镜像，卷都还在；只有 `down -v`、`volume rm`、`volume prune` 才会删。
3. **Docker Desktop（Mac / Windows）里没有 `/var/lib/docker`**，卷在虚拟机内部，宿主机找不到路径，只能通过 `docker volume inspect` 看挂载点、或者起临时容器进去看。

要复用已有卷（比如多个 compose 项目共享一份数据），顶层加：

```yaml
volumes:
  pgdata:
    external: true
    name: agent-dev_pgdata
```

### 5.4 PostgreSQL 持久化

关键是挂对数据目录。官方 `postgres` 镜像的数据目录是 `/var/lib/postgresql/data`（`PGDATA` 环境变量可改；换大版本时先确认镜像文档里的路径）。

```yaml
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

第一次启动时镜像会检查这个目录：**空目录 → 自动执行 `initdb` 建库建用户**；**非空且不是合法的数据目录 → 报错退出**。所以用 bind mount 时目录必须真是空的，这也是推荐命名卷的原因。

### 5.5 Redis 持久化

Redis 有两种落盘机制，官方镜像默认开 RDB、关 AOF：

| 机制 | 产物 | 特点 |
| --- | --- | --- |
| RDB | `/data/dump.rdb` | 定时快照（默认 3600 秒内 1 次写、300 秒内 100 次写等条件触发），重启加载快；崩溃可能丢最后一段 |
| AOF | `/data/appendonlydir/*.aof` | 每条写命令追加，`appendfsync everysec` 默认每秒刷盘，丢得少；文件更大、恢复稍慢 |

**两者都要挂 `/data`**，否则文件跟着容器一起删：

```yaml
services:
  redis:
    image: redis:7
    command: ["redis-server", "--appendonly", "yes", "--requirepass", "${REDIS_PASSWORD}"]
    volumes:
      - redisdata:/data

volumes:
  redisdata:
```

- `--appendonly yes` 开 AOF，通常 RDB 和 AOF 同时存在，重启时优先用 AOF 恢复
- `--requirepass` 设密码；生产别用无密码的 Redis
- 想把配置写全，把 `redis.conf` 用 bind mount 挂到 `/usr/local/etc/redis/redis.conf`，再把 `command` 改成 `redis-server /usr/local/etc/redis/redis.conf`

### 5.6 验证：down 之后数据还在

这一步才是「持久化做成了」的证据，光看 `docker compose ps` 是 up 不算。

PostgreSQL：

```bash
# 1. 写一条数据
docker compose exec postgres psql -U agent -d agent \
  -c "create table if not exists t(id int); insert into t values (1);"

# 2. 删掉容器（网络也删，卷保留）
docker compose down

# 3. 重新起来
docker compose up -d

# 4. 数据还在 = 持久化生效
docker compose exec postgres psql -U agent -d agent -c "select count(*) from t;"
```

Redis（先把 `.env` 读进当前 shell，命令里才能用 `$REDIS_PASSWORD`）：

```bash
set -a; source .env; set +a

docker compose exec redis redis-cli --no-auth-warning -a "$REDIS_PASSWORD" set k v
docker compose down && docker compose up -d
docker compose exec redis redis-cli --no-auth-warning -a "$REDIS_PASSWORD" get k
```

反向验证也有用：`docker compose down -v` 再 `up`，数据应该**没了**——说明数据确实只存在那个卷里，没别的地方在兜底。

### 5.7 备份与恢复

持久化只保证「容器重建不丢」，防不了误删表和磁盘故障，所以还要能导出。

```bash
# 备份：pg_dump 导出到宿主机
docker compose exec -T postgres pg_dump -U agent agent > backup-$(date +%F).sql

# 恢复
docker compose exec -T postgres psql -U agent -d agent < backup-2026-12-09.sql
```

`-T` 是不要分配 TTY，配合重定向必须加，否则报 `the input device is not a TTY`。

Redis 的备份：先 `docker compose exec redis redis-cli -a "$REDIS_PASSWORD" bgsave`，再把 `/data/dump.rdb` 拷出来；或者直接对整个卷打 tar 包。

### 5.8 常见坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `down` 之后数据没了 | 没挂卷，或挂到了别的路径（如 Postgres 挂 `/var/lib/postgresql` 少了 `/data`） | `docker volume inspect` 确认卷和挂载点 |
| 改过一次目录名 / 项目名后数据「消失」 | 卷名带项目前缀，等于换了个新卷 | 用 `external: true` + `name:` 指回旧卷，或 `docker volume ls` 找原名 |
| `initdb: could not change permissions of directory` | bind mount 的宿主机目录权限 / 属主不对 | 改用命名卷；非要用就用 `user: "1000:1000"` 或先 `chown 999:999` |
| `data directory ... exists but is not empty` | bind mount 的目录里有别的东西 | 换空目录，或清空后重启 |
| 挂了卷但 Redis 重启后 key 没了 | 只挂了 RDB 没开 AOF，且没到快照触发条件就重启 | 加 `--appendonly yes`；重要数据必须开 AOF |
| `down -v` 之后彻底找不回 | 卷被删了 | 只能从备份恢复，所以先做 5.7 |

## 6. 网络与服务发现

| 场景 | 用什么地址 |
| --- | --- |
| 容器 A 访问容器 B（同一 compose 项目） | 服务名，如 `http://agent-server:8000` |
| 容器访问自己 | `127.0.0.1` 或 `localhost` |
| 宿主机访问容器 | `localhost:<映射的宿主机端口>` |
| 宿主机上的程序访问 compose 里的库 | `localhost:5432`（前提是 `ports` 映射出来了） |

要点：

- compose 默认建一个 `<项目名>_default` 网络，同一项目内所有服务自动加入，**服务名即主机名**，所以 `postgres`、`redis` 能直接当域名用。
- 自己声明 `networks: backend` 只是让网络名可控、方便把 `docker run` 的临时容器接进来；同项目内不声明也能互访。
- **容器里的 `localhost` 是容器自己**，不是宿主机。后端连库写 `localhost:5432` 会连到自己身上，必须写 `postgres:5432`。
- `depends_on` 只管启动顺序，不代表「库已经能接受连接」，要等就配 `healthcheck` + `condition: service_healthy`。

## 7. Nginx 反向代理

### 7.1 compose 里加 nginx 服务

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

- `ports`：宿主机 80 → 容器 80，`.env` 里配 `NGINX_HTTP_PORT=8080` 可换端口
- `volumes`：配置目录以只读方式挂载，改完 `restart` 生效
- `networks`：和后端同网络，才能用服务名 `agent-server` 转发

### 7.2 写反向代理配置

文件必须放在 **`nginx/conf.d/` 目录下**，文件名随意（本例 `agent-server.conf`）。官方镜像的 `nginx.conf` 里只有一句 `include /etc/nginx/conf.d/*.conf;`，放在 `nginx/` 根目录的 `.conf` 不会被加载。

```nginx
# 带 "upgrade" 头的请求按需透传，某些后端会因此断连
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

**proxy_pass 末尾斜杠是最大的坑**

| 写法 | 请求 `/api/agent/hello` 实际转发到 | 结果 |
| --- | --- | --- |
| `proxy_pass http://agent-server:8000;` | `/api/agent/hello` | 后端只有 `/hello`，**404** |
| `proxy_pass http://agent-server:8000/;` | `/hello` | 正确 |

- 末尾**带斜杠** = 替换掉 location 匹配的前缀；**不带** = 原样拼接
- `location /api/agent` 是前缀匹配，会连 `/api/agents` 一起吃；写 `location /api/agent/` 更精确，再补一条 `location = /api/agent` 处理不带斜杠的情况
- `proxy_pass` 里的 `agent-server` 是 compose 服务名，不要写成 `127.0.0.1:8000`（那是容器自己）

### 7.3 启动与验证

```bash
docker compose up -d nginx
docker compose logs -f nginx

curl http://localhost/hello                  # 不带前缀，直连后端
curl http://localhost/api/agent/hello        # 带前缀，走代理剥离
```

两条都返回 `{"message":"hello agent"}` 说明代理通了。带前缀那条 404 时，先检查 `proxy_pass` 末尾的斜杠。

### 7.4 改配置之后

```bash
docker compose exec nginx nginx -t   # 先测语法
docker compose restart nginx         # 重启生效
```

> 宿主机 80 被占用时，在 `.env` 加 `NGINX_HTTP_PORT=8080`，改用 `http://localhost:8080`。

## 8. 启动前检查

- `.env` 已配好 compose 引用的变量（`POSTGRES_*`、`REDIS_*`、`REDIS_PASSWORD`），缺了库起不来，或者起来但连不上。
- 数据库、缓存都挂了卷（`pgdata` / `redisdata`），并且跑过 5.6 的验证。
- 镜像里的启动命令正确，FastAPI 用 `uvicorn app.main:app --host 0.0.0.0 --port 8000`（`0.0.0.0` 不能写成 `127.0.0.1`，否则宿主机和 nginx 都进不来）。
- `ports` 没和别人冲突；80 被占就换 `NGINX_HTTP_PORT`。
- `docker compose config` 能通过，看看变量替换结果对不对。

## 9. 待办

- [ ] 多阶段构建（减小镜像体积、构建产物不带进运行镜像）
- [ ] 镜像标签与推送（`v0.1.0` 这类版本号，替换 `latest`）
- [ ] 无缝更新流程（先起新容器再切流量，避免 `up -d` 期间短暂 502）
- [ ] `infra` / `app` 拆成两个 compose 项目，验证只更新 `app` 不动 `infra` 时数据不丢
