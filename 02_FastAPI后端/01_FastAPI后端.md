# 01 FastAPI 后端

## 学习目标

- 用命令行从零建项目：虚拟环境、装依赖、生成 `requirements.txt`
- 按 `agent-server` 的实际进度往下推：先单文件跑通，再拆分层、接数据库
- 最终做出健康检查、数据库连接、一个增删查接口

## 1. 项目现状（2026-12-09）

`agent-server` 目前长这样——环境搭建和部署链路已经通了，代码还停在单文件：

| 文件 / 目录                        | 现状                                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| `app/main.py`                  | 单文件，只有一个 `GET /`，返回 `{"Hello": "World"}`。没有 `core/`、`api/` 分层，没有 `config.py`，没有数据库  |
| `requirements.txt`             | `pip freeze` 全量导出，20 个包，`fastapi==0.166.0`                                          |
| `.venv/`                       | Python **3.13.18**，已建，不入库                                                           |
| `.gitignore` / `.dockerignore` | 已配好：环境、缓存、`.env`、`*.tar.gz` 都不进库也不进镜像                                               |
| `Dockerfile`                   | `python:3.11-slim` → 装依赖 → 拷代码 → `uvicorn app.main:app --host 0.0.0.0 --port 8000`  |
| `docker-compose.yml`           | `postgres:17` + `redis:7` + `agent-server` + `nginx`，同一个 `backend` 网络，库和缓存用宿主机目录持久化 |
| `agent-server-nginx.conf`      | 反向代理配置，文件在仓库根目录                                                                     |
| `agent-server.tar.gz`          | `docker save` 导出的镜像包，用于搬到服务器                                                        |
| Git                            | 已提交，工作区干净                                                                           |

由此得出的判断：**「建项目 → 打镜像 → 搬服务器」这条链已经跑通，缺的是业务代码**。所以接下来不是再搭一遍环境，而是拆结构、加接口。

## 2. 创建项目（当时执行的命令）

### 2.1 虚拟环境

```bash
python3 -m venv .venv            # 目录名 .venv 是社区惯例
source .venv/bin/activate        # macOS / Linux
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -V                        # 本项目实际是 Python 3.13.18
which python                     # 应指向 .../agent-server/.venv/bin/python
```

激活成功的标志：提示符前面多出 `(.venv)`。**没激活就 `pip install`，依赖会装进系统 Python**，后面 `freeze` 出来的文件会混几十个不相干的包。

不想激活也行，直接调这个环境的解释器，脚本和 CI 里更稳：

```bash
.venv/bin/python -m pip install fastapi
```

### 2.2 装依赖

```bash
python -m pip install -U pip
python -m pip install fastapi "uvicorn[standard]"
```

就这两个直接依赖。`[standard]` 不能省——裸 `uvicorn` 只有最小实现，带 `[standard]` 才会装 `watchfiles`（`--reload` 靠它）、`httptools`、`uvloop`、`python-dotenv`、`PyYAML`、`websockets`。

统一用 `python -m pip` 而不是裸 `pip`：前者一定用的是当前这个解释器，不会因为 PATH 里先撞到别的 pip 而装错地方。

### 2.3 生成 requirements.txt

```bash
python -m pip freeze > requirements.txt
```

实际产出 20 行，版本全是 `==` 锁死的：

```
annotated-doc==0.0.7
annotated-types==0.8.0
anyio==4.16.0
click==8.5.1
fastapi==0.166.0
h11==0.16.0
httptools==0.9.0
idna==3.21
opentelemetry-api==1.46.1
pydantic==2.14.4
pydantic_core==2.50.5
python-dotenv==1.2.4
PyYAML==6.0.4
starlette==1.10.0
typing-inspection==0.4.5
typing_extensions==4.16.0
uvicorn==0.56.0
uvloop==0.24.0
watchfiles==1.3.0
websockets==17.4
```

`.gitignore` 里忽略环境，但**这个文件必须进 git**：

```gitignore
.venv/
__pycache__/
*.pyc
.env
```

换台机器还原：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
```

### 2.4 验证（不启动服务也能验）

```bash
# 依赖装对了吗
python -c "import fastapi, uvicorn; print(fastapi.__version__)"

# 应用能装配吗（import 失败说明代码有问题）
python -c "from app.main import app; print(app.title)"

# 路由注册上了吗
python -c "from app.main import app; print(list(app.openapi()['paths']))"
```

第三条**必须走 `app.openapi()`，不要用 `app.routes`**：FastAPI 0.166 的 `include_router` 是惰性展开，`app.routes` 里只有一个 `_IncludedRouter` 占位符，数出来永远少，老教程教的 `len(app.routes)` 在新版会让人误以为路由没注册。

## 3. main.py 现在的内容

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/")
def read_root():
    return {"Hello": "World"}
```

有效代码就这四行。真要跑起来（自己终端执行）：

```bash
uvicorn app.main:app --reload --port 8000
# 浏览器 http://127.0.0.1:8000/docs
```

`app.main:app` = 「模块路径 : 变量名」，即 `app/main.py` 里那个叫 `app` 的变量。`--reload` 只在开发用，容器里不带（`Dockerfile` 的 `CMD` 里就没有）。

**什么时候该拆分层**：只有两三个接口时单文件完全够用，不用为了「规范」提前拆。触发条件是——接口超过三四个，或者出现第一张表要写 SQL。那时再拆成：

| 文件 | 职责 |
| --- | --- |
| `app/main.py` | 只装配：建 app、`include_router`、挂中间件 |
| `app/core/config.py` | 唯一读环境变量的地方 |
| `app/api/*.py` | 一个个 `APIRouter` |

## 4. requirements.txt 里那 20 个包是什么

直接装的只有 `fastapi` 和 `uvicorn` 两个，其余都是依赖树被 `pip freeze` 摊平的结果：

| 分组 | 包 | 来源 |
| --- | --- | --- |
| 框架核心 | `fastapi`、`starlette`、`pydantic`、`pydantic_core`、`annotated-types`、`annotated-doc`、`typing_extensions`、`typing-inspection` | `fastapi` 的依赖 |
| ASGI 服务器 | `uvicorn`、`h11`、`click` | `uvicorn` 的依赖 |
| 服务器 extras | `httptools`、`uvloop`、`watchfiles`、`websockets`、`python-dotenv`、`PyYAML` | `uvicorn[standard]` 带进来的 |
| 异步与网络 | `anyio`、`idna` | `starlette` / `anyio` 的依赖 |
| 可观测 | `opentelemetry-api` | 新版 `fastapi` / `starlette` 引入，本项目暂未使用 |

这就是「只装两个包、`freeze` 出二十行」的原因。想知道自己真正装了哪些，看直接依赖：

```bash
python -m pip list --depth=0
```

嫌 `freeze` 太长的替代方案是按代码扫（需先装 `pipreqs`）：

```bash
pipreqs ./ --encoding=utf8 --force
```

但它会漏掉运行期才用的依赖（`uvicorn` 常常没写在 import 里），对本项目不划算——保持 `freeze` 更稳，代价只是文件长。

## 5. 下一步（按依赖顺序，别跳步）

1. **加 `app/core/config.py`**：当前没有任何配置读取。装 `pydantic-settings`（现在环境里没有），把 `DATABASE_URL` / `REDIS_URL` 收口到一个 `Settings` 类，别处一律 `from app.core.config import settings`。好处是缺必填项时进程直接起不来，而不是等接口被调用才炸 `None`。
2. **拆 `APIRouter`**：先拆一个 `app/api/health.py`，`main.py` 只留 `include_router`。这是后面加账号接口的地基。
3. **接数据库**：`sqlalchemy` + `psycopg[binary]` + `alembic`，连接串写 `postgres:5432`（compose 服务名），不要写 `localhost`——容器里的 `localhost` 是容器自己。
4. **账号接口**：注册 / 登录 / 登出 / 当前用户，从第一天就带 `user_id`，别等表多了再回填。
5. **顺手修两处不一致**：
   - `Dockerfile` 是 `python:3.11-slim`，但本地 `.venv` 是 3.13.18。本地跑得好、镜像里报语法错时先怀疑这里（`Dockerfile` 顶部注释还写着 3.13，和 `FROM` 那行对不上）。
   - `agent-server-nginx.conf` 在仓库根目录，而 compose 挂的是 `./nginx/conf.d`，这个目录不存在 → nginx 起来会用默认配置，代理不生效。要么把文件挪进 `nginx/conf.d/`，要么改 compose 的挂载路径。

## 6. 常见坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `requirements.txt` 里冒出几十个没听过的包 | 没激活 venv，`freeze` 的是系统 / 全局环境 | `source .venv/bin/activate` 后 `which python` 确认路径 |
| `pip freeze` 几乎为空 | 依赖装到了别的解释器 | 全程用 `python -m pip` |
| `ModuleNotFoundError: No module named 'app'` | 不在项目根目录执行 | `cd` 到 `agent-server` 根再跑 |
| 换机器 `pip install -r` 报某版本找不到 | 版本被 yank，或该版本不支持目标平台 | 改范围写法，或给平台相关包加环境标记 `uvloop; sys_platform != "win32"` |
| 装完版本和 `requirements.txt` 不一致 | 之前装过别的版本，pip 认为「已满足」 | `python -m pip install -r requirements.txt --force-reinstall` |
| `pip install` 卡很久 | 默认源慢 | 加 `-i https://pypi.tuna.tsinghua.edu.cn/simple` |
| 容器里连不上数据库 | 连接串写了 `localhost` | 改成 compose 服务名 `postgres` |
| 本地能跑，镜像里报错 | 基础镜像是 3.11，本地是 3.13 | 统一版本，或把 `Dockerfile` 改成 `python:3.13-slim` |
