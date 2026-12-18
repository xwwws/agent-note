# 09 SQLAlchemy 2.0 用法与事务

这篇补 [[02_数据库连接]] 里没展开的部分：SQLAlchemy 2.0 的常用查询写法、结果处理方法，以及**事务**到底是什么、怎么写。

`02_数据库连接.md` 讲的是「项目里现在有哪些文件、Engine/Session 怎么装配」；这篇讲的是「拿到 `db: Session` 之后能调用哪些函数、这些函数背后发生了什么」。项目里 `get_db()` 给的 `db` 就是这里的 `session`。

## 1. 心智模型：四层对象

```text
Engine（连接池 + 方言）
   ↓ 创建
Session（一次对话 / 工作单元 / 事务边界）
   ↓ 执行
Statement（select / insert / update / delete）
   ↓ 返回
Result / ScalarResult / 单个值
```

| 层 | 谁负责 | 生命周期 | 类比 |
| --- | --- | --- | --- |
| `Engine` | 管连接池、数据库方言 | 整个进程一个 | 数据库连接的总闸 |
| `Session` | 管对象、事务、flush | 一个请求 / 一段业务逻辑一个 | 一次购物车的结算过程 |
| `Statement` | 描述「要做什么」 | 用完即弃 | 一张写好的 SQL 订单 |
| `Result` | 取回查询结果 | 紧跟语句 | 订单的小票 |

关键认知：**Session 不是连接，它比连接高一层**。一个 Session 里可以执行多条语句，这些语句默认落在同一个事务里。

## 2. Engine 与 Session 的标准写法

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

engine = create_engine(DATABASE_URL, echo=True)

SessionLocal = sessionmaker(
    bind=engine,
    autocommit=False,
    autoflush=False,
    expire_on_commit=True,
)
```

| 参数 | 作用 |
| --- | --- |
| `echo=True` | 打印生成的 SQL，学习期开着，上线关掉 |
| `autocommit=False` | 不自动提交，必须显式 `commit()`，事务边界清楚 |
| `autoflush=False` | 查询前不自动 flush；但 `commit()` 仍会无条件 flush |
| `expire_on_commit=True` | `commit()` 后对象过期，下次访问属性会重新查库 |

两个常见上下文写法要分清：

```python
# 只负责自动 close，不负责 commit / rollback
with SessionLocal() as session:
    ...

# 自动 commit / rollback / close，写操作推荐
with SessionLocal.begin() as session:
    ...

# 等价写法
with SessionLocal() as session, session.begin():
    ...
```

项目里的 `get_db()` 用的是第一种（生成器版），所以**路由不 commit、service 里自己 commit**，或者把 service 整段包进 `session.begin()`。

## 3. 查询：select 常用链

2.0 统一用 `select()` 开头，不再用 `session.query()`（老写法还能跑，但新代码别写）。

```python
from sqlalchemy import select, func, desc, text

stmt = (
    select(UserDB)
    .where(UserDB.status == 1)
    .order_by(desc(UserDB.created_at))
    .limit(20)
    .offset(0)
)
users = session.scalars(stmt).all()
```

常用构件速查：

| 构件                         | 例子                                                 | 说明                                         |
| -------------------------- | -------------------------------------------------- | ------------------------------------------ |
| `select(...)`              | `select(UserDB)`                                   | 选实体；也可 `select(UserDB.id, UserDB.name)` 选列 |
| `.where(...)`              | `.where(UserDB.id == uid)`                         | 条件，等价于 SQL 的 WHERE                         |
| `.order_by(...)`           | `.order_by(UserDB.created_at.desc())`              | 排序                                         |
| `.limit(n)` / `.offset(n)` | `.limit(20).offset(40)`                            | 分页                                         |
| `.join(...)`               | `.join(MessageDB, MessageDB.user_id == UserDB.id)` | 关联                                         |
| `.group_by(...)`           | `.group_by(UserDB.status)`                         | 分组                                         |
| `.having(...)`             | `.having(func.count() > 1)`                        | 分组后的条件                                     |
| `.distinct()`              | `select(UserDB.city).distinct()`                   | 去重                                         |
| `func.count()`             | `select(func.count()).select_from(UserDB)`         | 聚合，返回单个数字                                  |
| `text("...")`              | `session.execute(text("SELECT 1"))`                | 写原生 SQL，少用                                 |

两个容易混的查询：

```python
# 按主键查，优先用 get：走 identity map，同一个 Session 内重复查不会发 SQL
user = session.get(UserDB, user_id)

# 按非主键字段查，用 select + where
user = session.scalars(
    select(UserDB).where(UserDB.email == email)
).first()
```

## 4. 取结果：execute / scalars / scalar 与结果方法

### 4.1 三个入口

```python
stmt = select(UserDB).where(UserDB.status == 1)

result = session.execute(stmt)      # Result[Row]，每行是 (UserDB 对象,)
users  = session.scalars(stmt).all() # ScalarResult[UserDB]，直接是对象列表
count  = session.scalar(select(func.count()).select_from(UserDB))  # int
```

记住一句：**execute 给整行，scalars 给第一列（可多条），scalar 给第一行第一列（只有一个值）**。

### 4.2 Result 上的常用方法

| 方法               | 返回                     | 空结果时                                       | 适合                  |
| ---------------- | ---------------------- | ------------------------------------------ | ------------------- |
| `.all()`         | list                   | `[]`                                       | 明确要全部               |
| `.first()`       | 第一个                    | `None`                                     | 取一条，不关心是否唯一         |
| `.one()`         | 唯一一个                   | 抛 `NoResultFound` / `MultipleResultsFound` | 强制必须恰好一条            |
| `.one_or_none()` | 唯一一个或 `None`           | `None`                                     | 0 或 1 条都合法          |
| `.scalar()`      | 第一行第一列                 | `None`                                     | 只取一个值               |
| `.fetchone()`    | 下一行                    | `None`                                     | 流式消费                |
| `.fetchmany(n)`  | 下 n 行                  | `[]`                                       | 分批取                 |
| `.mappings()`    | `RowMapping` 列表，像 dict | `[]`                                       | 想按列名取值              |
| `.unique()`      | 去重后的 Result            | 同上                                         | `joinedload` 查集合时必加 |
| `.yield_per(n)`  | 分批缓冲的 Result           | 同上                                         | 大结果集，别再 `.all()`    |

示例：

```python
# 多列 → 用 execute + mappings
rows = session.execute(
    select(UserDB.id, UserDB.email)
).mappings().all()
# [{'id': ..., 'email': '...'}, ...]

# 严格一条
user = session.scalars(
    select(UserDB).where(UserDB.email == email)
).one()

# 0 或 1 条
user = session.scalars(stmt).one_or_none()

# 大表分批，别 .all()
for user in session.scalars(select(UserDB)).yield_per(500):
    handle(user)
```

`scalar()` 遇到多行**不报错**，只拿第一行第一列，后面的静默丢弃。想保证唯一就用 `one()` / `one_or_none()`。

## 5. 增、改、删：add / delete / flush / commit

```python
# 新增
user = UserDB(email="a@b.com")
session.add(user)
session.commit()
session.refresh(user)   # 取回数据库生成的默认值（如 created_at）

# 批量新增
session.add_all([UserDB(email="a@b.com"), UserDB(email="c@d.com")])
session.commit()

# 修改：先查出对象，直接改属性，再 commit
user = session.get(UserDB, user_id)
user.status = 0
session.commit()

# 删除：物理删除
session.delete(user)
session.commit()
```

| 方法 | 作用 |
| --- | --- |
| `add(obj)` | 把对象放进 Session，状态变 pending；此时还没发 SQL |
| `add_all([...])` | 批量 add |
| `flush()` | 把 pending 变更发成 SQL，但**不提交事务**，还能 rollback |
| `commit()` | 无条件 flush + 数据库 COMMIT；默认让所有对象过期 |
| `refresh(obj)` | 重新查库，刷新对象属性 |
| `delete(obj)` | 标记为 deleted，commit 后才发 DELETE |
| `merge(obj)` | 把游离对象合并进当前 Session，会额外发 SELECT，别滥用 |
| `expunge(obj)` | 把对象移出 Session |
| `session.no_autoflush` | 临时关闭 autoflush 的上下文 |

`flush()` 的典型用途：需要先拿到数据库生成的主键，再去写另一张表，但还不想提交整个事务。

```python
user = UserDB(email="a@b.com")
session.add(user)
session.flush()          # 发 INSERT，拿到 user.id；事务还没提交
message = MessageDB(user_id=user.id, content="hi")
session.add(message)
session.commit()         # 两条一起提交
```

批量写法（跳过 ORM 对象，直接发语句，性能更好）：

```python
from sqlalchemy import insert, update, delete

session.execute(
    insert(UserDB),
    [{"email": "a@b.com"}, {"email": "c@d.com"}],
)
session.commit()

session.execute(
    update(UserDB).where(UserDB.status == 0).values(status=1)
)
session.commit()
```

## 6. 事务：今天新学到的那个词

### 6.1 事务是什么

**事务（transaction）就是一组 SQL 操作，要么全成功，要么全失败。**

最经典的例子是转账：

```text
A 账户 -100
B 账户 +100
```

如果第一步成功了、第二步失败，钱就凭空消失了。事务要求这两步绑定成一个整体：中间任何一步失败，整个事务 `rollback()`，A 和 B 都回到原样；全部成功才 `commit()`，数据库真正落盘。

事务的四个特性简称 ACID：

| 字母 | 含义 | 大白话 |
| --- | --- | --- |
| A | Atomicity 原子性 | 要么全做，要么全不做 |
| C | Consistency 一致性 | 数据从一个合法状态到另一个合法状态 |
| I | Isolation 隔离性 | 并发事务之间互相不干扰 |
| D | Durability 持久性 | 提交后就算断电也不会丢 |

在 SQLAlchemy 里，**Session 就是事务的边界**。你 `add()` / `execute()` / 改对象属性时，Session 会自动开启事务（叫 **autobegin**），直到你 `commit()` 或 `rollback()`。

### 6.2 autobegin：不用手写 begin 也有事务

```python
session = SessionLocal()

session.add(user)          # 这一刻 Session 自动进入事务状态
print(session.in_transaction())  # True

session.commit()           # 提交，事务结束
print(session.in_transaction())  # False
```

`add()`、`execute()`、修改 ORM 对象属性，都会触发 autobegin。所以「我没写 begin，是不是就没事务」——不是，事务一直在，只是没显式声明。

### 6.3 三种事务写法

**写法一：commit as you go（项目现在用的）**

```python
with SessionLocal() as session:
    user = UserDB(email="a@b.com")
    session.add(user)
    session.commit()
```

- 简单直接。
- 缺点：忘记 `commit()` 就没落库；异常时容易忘记 `rollback()`。

**写法二：显式 `session.begin()` 上下文（推荐写业务逻辑时用）**

```python
with SessionLocal() as session:
    try:
        with session.begin():
            user = session.get(UserDB, user_id)
            user.status = 0
            session.add(MessageDB(user_id=user_id, content="bye"))
    except Exception:
        # with 块内部已经自动 rollback 了
        raise
# 正常结束自动 commit，异常自动 rollback，外层自动 close
```

这个写法最省心：**块内不抛异常就 commit，抛异常就 rollback**。

**写法三：`SessionLocal.begin()` 一步到位（最推荐）**

```python
with SessionLocal.begin() as session:
    user = session.get(UserDB, user_id)
    user.status = 0
    session.add(MessageDB(user_id=user_id, content="bye"))
# 自动 commit / rollback / close
```

对比表：

| 写法 | 自动 close | 自动 commit | 自动 rollback |
| --- | --- | --- | --- |
| `with SessionLocal() as session:` | 是 | 否 | 否 |
| `with SessionLocal() as session, session.begin():` | 是 | 是 | 是 |
| `with SessionLocal.begin() as session:` | 是 | 是 | 是 |

**只读查询不需要 commit**：

```python
with SessionLocal() as session:
    users = session.scalars(select(UserDB)).all()
# close 时未提交的事务会被丢弃，查询本来就没什么可提交
```

### 6.4 flush 和 commit 的区别

| | `flush()` | `commit()` |
| --- | --- | --- |
| 发 SQL 吗 | 发 INSERT / UPDATE / DELETE | 先 flush，再发 COMMIT |
| 能回滚吗 | 能 | 不能，已经落盘 |
| 对象状态 | pending → persistent | 对象被标记为 expired |
| 典型用途 | 提前拿数据库生成的主键 | 一段业务逻辑真正完成 |

一句记法：**flush 是「先记账」，commit 是「正式结账」**。

### 6.5 保存点：begin_nested()

有时候一大段事务里，只希望跳过某一条坏数据，而不是整段回滚。用 SAVEPOINT：

```python
with SessionLocal.begin() as session:
    for record in records:
        try:
            with session.begin_nested():
                session.add(UserDB(email=record["email"]))
        except IntegrityError:
            print("跳过重复邮箱", record["email"])
# 外层正常 commit；坏记录只回滚到保存点
```

注意：2.0 里 `session.commit()` 永远提交**最外层**事务，要提交保存点必须调用 `savepoint.commit()`。

### 6.6 放到 FastAPI 里怎么理解

项目现在的 `get_db()`：

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

它只负责：请求来 → 建 Session；请求走 → close Session。**事务由 service 里的 `db.commit()` 收口**。

更稳妥的做法是把事务边界提到 service 职能里：

```python
def handleCreateConversation(db: Session, ...):
    with db.begin():
        conv = ConversationDB(...)
        db.add(conv)
        db.flush()
        db.add(MessageDB(conversation_id=conv.id, ...))
    return conv
```

这样「建会话 + 写第一条消息」就成一个原子操作：要么都有，要么都没有。

## 7. 常见坑

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 数据没写进库 | 忘了 `commit()` | 用 `with SessionLocal.begin() as session:` |
| 异常后 Session 继续报 `PendingRollbackError` | flush 失败后必须先 rollback | 用 `session.begin()` 上下文自动处理 |
| `commit()` 后访问对象属性又发 SQL | `expire_on_commit=True` 默认行为 | 接受它，或设 `False` + 必要时手动 `refresh()` |
| `joinedload` 查集合结果重复 | 需要 identity uniquify | `.unique().all()` |
| `scalar()` 明明有多条却只返回一条 | 它本来就只取第一行第一列 | 要全部用 `scalars()`，要唯一用 `one()` |
| 大结果集 `.all()` 内存炸 | 一次性全取 | 用 `yield_per(n)` 迭代消费 |
| `autoflush=False` 以为 commit 不 flush | `commit()` 的 flush 不受 autoflush 影响 | 记住 commit 一定先 flush |
| 控制台打印出密码 | `echo=True` 或手动 print 连接串 | 学习期可用 echo，上线关掉；别打印 URL |

## 8. 异步补充（现在不用，先知道）

FastAPI 端点如果是 `async def`，就要换成 `AsyncSession`：

```python
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

engine = create_async_engine("postgresql+asyncpg://...")
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async with AsyncSessionLocal() as session:
    users = (await session.scalars(select(UserDB))).all()

async with AsyncSessionLocal.begin() as session:
    session.add(UserDB(email="a@b.com"))
    await session.flush()
```

项目现在是同步 `get_db()` 配 `async def` 路由，学习期能跑，但严格说阻塞 I/O 应该放线程池，或者整体改成异步栈。这个以后再处理。

## 9. 不启服务的小练习

下面这段用内存 SQLite，直接跑，不连项目数据库、不启动任何服务：

```python
from sqlalchemy import create_engine, String, func, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column

engine = create_engine("sqlite:///:memory:")

class Base(DeclarativeBase):
    pass

class User(Base):
    __tablename__ = "users"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(20))

Base.metadata.create_all(engine)

with Session(engine) as session, session.begin():
    session.add_all([User(name="张三"), User(name="李四")])

with Session(engine) as session:
    print(session.scalars(select(User.name)).all())                  # ['张三', '李四']
    print(session.scalar(select(func.count()).select_from(User)))    # 2

with Session(engine) as session:
    try:
        with session.begin():
            session.add(User(name="王五"))
            raise RuntimeError("模拟失败")
    except RuntimeError:
        pass
    print(session.scalar(select(func.count()).select_from(User)))    # 还是 2
```

跑通这三段，就等于把 `scalars()`、`scalar()`、`begin()` / rollback 全摸过一遍了。

## 10. 一页速查

```python
# 查
session.get(Model, pk)
session.scalars(select(Model).where(...)).all()
session.scalar(select(func.count()).select_from(Model))
session.execute(select(Model.id, Model.name)).mappings().all()

# 写
session.add(obj)
session.flush()
session.commit()
session.refresh(obj)

# 事务
with SessionLocal.begin() as session: ...
with Session() as session, session.begin(): ...
session.begin_nested()

# 结果方法
.all() .first() .one() .one_or_none()
.scalar() .fetchone() .mappings() .unique() .yield_per(n)
```
