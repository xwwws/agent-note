# 08 Alembic 数据库迁移

> **当前状态：只执行了 `alembic init alembic`，还没接上项目。** `alembic/env.py` 还是模板（`target_metadata = None`），`alembic.ini` 里的连接串是写死的 `postgresql+psycopg2://...`（项目装的是 `psycopg` v3，没有 `psycopg2`），`alembic/versions/` 是空的。下面先讲清楚 Alembic 是什么、为什么需要它，再讲本项目要改哪几处。

这篇放在「02 Python 后端 / python 项目」下，因为 Alembic 是跟着 SQLAlchemy 模型和数据库走的，和 FastAPI 路由无关。

## 1. Alembic 是什么

一句话：**数据库结构的版本控制工具**，SQLAlchemy 官方出品。

类比 git：

| git | Alembic |
| --- | --- |
| 管代码的每次提交 | 管数据库结构的每次变更 |
| 提交记录在 `.git` | 迁移记录在 `alembic/versions/*.py` |
| `git checkout` 切换版本 | `alembic upgrade / downgrade` 切换表结构版本 |
| 当前在哪个 commit | 当前库在哪个版本，记在数据库的 `alembic_version` 表里 |

数据库结构变更指：建表、加字段、改字段类型、加索引、加外键、删列等。

## 2. 为什么不能只用 `create_all`

现在 `main.py` 里写的是：

```python
BaseDB.metadata.create_all(bind=engine)
```

它只做一件事：**表不存在就建，已存在就跳过**。带来的问题：

- 改模型（比如给 `users` 加一个 `nickname` 字段）后，`create_all` **不会**给已有表加列，库和模型就对不上了，查询会报列不存在。
- 删字段、改类型、加约束，它全都不管。
- 没有历史记录：不知道这张表是什么时候、被谁、因为什么改的，也没法回滚。
- 多个环境（本机 / VM / 生产）靠手动同步结构，迟早不一致。

所以正式项目会：**模型定义用 SQLAlchemy，建表和改表交给 Alembic**，不再用 `create_all`。

## 3. 核心概念（先认这几个词）

- **revision（迁移版本）**：`alembic/versions/` 里的一个 `.py` 文件，里面写 `upgrade()` 和 `downgrade()` 两个函数。文件名形如 `3f2a9c1b_create_users.py`（前缀是随机 revision id）。
- **head**：当前最新版本的指针。`alembic upgrade head` 就是把库升到最新。
- **autogenerate**：对比「SQLAlchemy 模型的 metadata」和「数据库现状」，自动生成迁移文件草稿。**只是草稿，必须人工检查**，见第 6 节。
- **alembic_version 表**：Alembic 自动建在业务库里的表，只有一行，记录当前数据库处在哪个 revision。
- **upgrade / downgrade**：前进 / 回退。每次只走一步或走到指定版本。

## 4. 当前目录长什么样

`alembic init alembic` 生成的东西：

```text
agent-server/
├── alembic.ini              # 配置文件：迁移脚本位置、数据库连接串等
└── alembic/
    ├── env.py               # 核心：告诉 Alembic 怎么连库、模型 metadata 在哪
    ├── script.py.mako       # 新迁移文件的模板
    ├── README
    └── versions/            # 存放所有迁移脚本，现在是空的
```

仓库里还有一个旧的 `migrations/` 目录（git 显示已删），是之前试 `alembic init migrations` 留下的，现在用的是默认的 `alembic/`，旧目录不用管。

## 5. 把 Alembic 接进本项目，要改 3 处

### 5.1 `alembic/env.py`：连库用项目自己的配置

模板里现在是：

```python
target_metadata = None
```

以及 `run_migrations_online()` 从 `alembic.ini` 读 `sqlalchemy.url`。要改成在代码里读项目配置，避免把密码写进 `.ini`：

```python
from app.core.config import config
from app.core.database import DATABASE_URL
from app.db import entities  # noqa: F401  导入所有模型，让 metadata 发现它们
from app.core.database import BaseDB

config.set_main_option("sqlalchemy.url", DATABASE_URL.replace("%", "%%"))
target_metadata = BaseDB.metadata
```

三个要点：

1. **`target_metadata = BaseDB.metadata`**：autogenerate 就是拿它和数据库对比，不设就生成空草稿。
2. **必须 import 所有模型模块**：`entities.py` 里没被 import 的模型不会进 `metadata`，autogenerate 会误以为「要删表」。现在 `Conversation`、`Message` 在 `entities.py` 里还是注释状态，等启用后不用额外处理——只要写在同一文件并 `from app.db import entities` 就行；如果拆成多个文件，要逐个 import。不要去 import `app.main`，它会顺带执行 `create_all`。
3. **连接串里的 `%`**：Alembic 用 `configparser`，`%` 是插值符号，密码里若含 `%` 必须写成 `%%`，否则直接报错。推荐用 `.replace("%", "%%")` 兜住。

### 5.2 `alembic.ini`：连接串与驱动

当前是写死的：

```ini
sqlalchemy.url = postgresql+psycopg2://admin:123qwe!Q@192.168.3.67:5432/agent_db
```

有两个问题：

- **驱动不存在**：项目依赖里只有 `psycopg`（v3），实测 `import psycopg2` 失败。SQLAlchemy 的 `postgresql://` 默认找 `psycopg2`，所以要么装 `psycopg2-binary`，要么把 scheme 改成 `postgresql+psycopg://`。按项目现有依赖，用后者。
- **密码进了 git**：`alembic.ini` 在版本控制里，不应该写真实账号密码。按 5.1 在 `env.py` 里用 `config.set_main_option(...)` 覆盖后，`.ini` 里这一行留占位即可（`sqlalchemy.url =` 留空或写占位）。

另外 `app/core/database.py` 里的 `DATABASE_URL` 也是 `postgresql://`，直接传给 Alembic 同样会去找 psycopg2，所以 `env.py` 里要换成 `postgresql+psycopg://` 前缀：

```python
DATABASE_URL = DATABASE_URL.replace("postgresql://", "postgresql+psycopg://", 1)
```

### 5.3 `app/main.py`：拿掉 `create_all`

```python
# 删除或注释掉
# BaseDB.metadata.create_all(bind=engine)
```

如果不删，会出现这种坑：应用先启动，`create_all` 把 `users` 表建好了，但 `alembic_version` 里没有记录；接着跑第一次 `alembic upgrade head`，迁移里也是 `CREATE TABLE users`，直接 `DuplicateTable` 报错。

表的结构从此只由 Alembic 管。留 `create_all` 仅限临时测试或内存 SQLite。

## 6. 日常用法：改模型 → 生成 → 检查 → 升级

假设要给 `users` 加字段或新建了 `Conversation` 模型：

```bash
# 1) 生成迁移草稿（对比模型和当前库）
.venv/bin/alembic revision --autogenerate -m "create conversations table"

# 2) 打开 alembic/versions/ 里新生成的文件，人工检查（必做）

# 3) 升级到最新
.venv/bin/alembic upgrade head
```

常用命令：

| 命令                                        | 作用                        |
| ----------------------------------------- | ------------------------- |
| `alembic revision --autogenerate -m "说明"` | 自动对比模型与库，生成迁移草稿           |
| `alembic revision -m "说明"`                | 生成空迁移，手写升级逻辑（改类型、加数据迁移时用） |
| `alembic upgrade head`                    | 升到最新                      |
| `alembic upgrade +1`                      | 只升一步                      |
| `alembic downgrade -1`                    | 回退一步                      |
| `alembic downgrade base`                  | 全部回退（清空）                  |
| `alembic current`                         | 当前库处在哪个 revision          |
| `alembic history`                         | 迁移历史                      |
| `alembic heads`                           | 查看是否有多个 head（分支冲突）        |
| `alembic check`                           | 检查模型和迁移是否一致（不生成文件）        |

生成后的文件大概长这样：

```python
def upgrade() -> None:
    op.create_table(
        "conversations",
        sa.Column("id", sa.UUID(), primary_key=True),
        sa.Column("user_id", sa.UUID(), sa.ForeignKey("users.id", ondelete="CASCADE"), nullable=False),
        ...
    )

def downgrade() -> None:
    op.drop_table("conversations")
```

## 7. 常见坑

1. **autogenerate 不是万能的，草稿必须 review**：
   - 列/表**改名**检测不到，会生成「删旧列 + 加新列」，数据直接丢；
   - 字段类型修改、`server_default` 改动、部分索引/约束变更可能漏检或误删；
   - 复杂的 `ALTER`（如 `VARCHAR` 改 `TEXT`、添加非空列到已有数据的表）需要手动补 `using`、默认值、回填步骤。
2. **先有表、后接 Alembic**：如果库里已有 `create_all` 建好的表，不要直接跑首次迁移。两种做法：库里是测试数据 → 清空重建；数据要保留 → 先 `alembic revision --autogenerate` 生成基线迁移（或手写空迁移），再 `alembic stamp head` 把当前库标记为最新。
3. **多个环境**：本地升完，测试/生产同样执行 `alembic upgrade head`，不要手改线上表。
4. **迁移文件要进 git**：`alembic/versions/*.py` 和代码同生命周期，不能只留在本机。
5. **`%` 和特殊字符**：密码含 `%`、`@`、`:` 时，写进 URL 前要转义（`urllib.parse.quote_plus`），`.ini` 里 `%` 要变 `%%`。
6. **不要两套工具并存**：`create_all` 和 Alembic 都用来建表，结构迟早对不上。选定 Alembic 后，建表只走迁移。
7. **多个 `head`**：分支合并后两个迁移可能都指向同一个父 revision，`alembic heads` 会出现多个头；需要 `alembic merge` 或调整 `down_revision`。

## 8. 本项目的待办清单

1. 改 `alembic/env.py`：`target_metadata = BaseDB.metadata`，import `app.db.entities`，用 `.env` 的配置拼 URL（`postgresql+psycopg://`，`%` 转义）
2. 改 `alembic.ini`：去掉真实账号密码（改成占位或留空），驱动改成 `psycopg`
3. `app/main.py` 去掉 `BaseDB.metadata.create_all(bind=engine)`
4. 确认库里现状：`users` 表已存在的话，决定是清库重建还是 `stamp`
5. `.venv/bin/alembic revision --autogenerate -m "init users"` → 检查生成的文件 → `.venv/bin/alembic upgrade head`
6. 验证：`alembic current` 显示最新 revision；`\dt` 能看到业务表和 `alembic_version`

## 9. 不启服务的验证方式

```bash
cd agent-server
.venv/bin/alembic current     # 当前版本；刚初始化时应为空
.venv/bin/alembic heads       # 迁移头
.venv/bin/alembic check       # 模型与迁移是否一致
```

这些命令只连数据库读结构，不会启动 FastAPI 服务。真正执行 `upgrade` 会改表结构，动手前先确认连的是测试库。
