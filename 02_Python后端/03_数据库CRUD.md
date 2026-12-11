# 03 数据库 CRUD

这篇记录 `agent-server` 里**已经写好的数据库增删改查**，代码集中在：

| 文件 | 职责 |
| --- | --- |
| `app/db/user_db_model.py` | `UserDB` 表模型 |
| `app/modules/auth/schema.py` | 请求 / 响应 Schema |
| `app/modules/auth/route.py` | HTTP 接口，用 `Depends(get_db)` 拿会话 |
| `app/modules/auth/service.py` | 真正的数据库操作 |

路由层不碰 SQL，service 层接 `db: Session` 并调用 ORM 方法，这是目前项目的固定套路。

## 1. 现在的接口清单

| 方法 | 路径 | service 函数 | 操作 |
| --- | --- | --- | --- |
| GET | `/auth/getUsers` | `handleGetUsers` | 查全部用户 |
| GET | `/auth/getUser?email=xxx` | `handleGetUsersByEmail` | 按邮箱查一个用户 |
| POST | `/auth/login` | `handleLogin` | 查不到就注册，查到就登录 |
| GET | `/auth/sendSmsCode` | `generateSmsCode` | 生成 6 位验证码（暂不入库） |
| DELETE | `/auth/delUserTruth?user_id=xxx` | `handleDeleteUserTruth` | 物理删除 |
| DELETE | `/auth/delUserSoft?user_id=xxx` | `handleDeleteUserSoft` | 软删除（改 `status=0`） |

更新（`UPDATE`）目前只在软删除里用到，没有单独的编辑用户接口。

## 2. READ：查询

### 查全部

```python
def handleGetUsers(db: Session):
    users = db.query(UserDB).all()
    return users
```

`db.query(模型).all()` 返回 ORM 对象列表；路由上声明了 `response_model=list[UserResponse]`，配合 `ConfigDict(from_attributes=True)` 自动把对象转成 JSON。查询不需要 `commit()`。

### 按条件查一个

```python
def handleGetUsersByEmail(db: Session, email: EmailStr):
    user = db.query(UserDB).filter(UserDB.email == email).first()
    return user
```

- `.filter(...)` 生成 `WHERE` 条件，`.first()` 只取第一条，查不到返回 `None`。
- `UserDB.email == email` 是用类的字段描述符构造条件，不是 Python 的布尔比较。
- 路由里用 `Annotated[EmailStr, Query()]` 声明查询参数：FastAPI 会校验邮箱格式，不合法直接 422。

**注意**：`/auth/getUser` 声明了 `response_model=UserResponse`，但 service 查不到会返回 `None`。这时响应校验会失败并抛 500，而不是返回 404。后续要改成：查不到时路由抛 `HTTPException(status_code=404, ...)`。

## 3. CREATE：新增（登录即注册）

`handleLogin` 里把「查」和「增」串在了一起：

```python
if (user := handleGetUsersByEmail(db, request.email)) is None:
    user = UserDB(
        email=request.email,
    )
    db.add(user)
    db.commit()
    db.refresh(user)
```

三步的含义：

1. `db.add(user)`：把对象放进会话，此时还没写库。
2. `db.commit()`：提交事务，数据库里真正多了一条记录；`id`、`created_at` 这类默认值在这时才确定。
3. `db.refresh(user)`：用数据库里的值刷新对象，这样返回的 `user` 里带着生成好的 UUID 和时间。

`(user := ...)` 是海象运算符：先赋值再判断，省一次重复查询。

这套写法对应之前定的「注册和登录用同一个接口、没有注册自动注册」。但目前还是占位实现：验证码校验 `checkSmsCode` 是随机返回 `True/False`，token 也只是随机字符串（函数名 `generate_jwt_token` 里并没有真的签 JWT）。

## 4. DELETE：物理删除与软删除

### 物理删除

```python
def handleDeleteUserTruth(db: Session, user_id: uuid.UUID):
    user = db.query(UserDB).filter(UserDB.id == user_id).first()
    if user is None:
        return {"message": "用户不存在"}
    db.delete(user)
    db.commit()
    return {"message": "用户删除成功"}
```

`db.delete()` + `db.commit()` 会从表里真正删除行。关联的会话、消息以后如果加了外键，要先想清楚级联规则，否则容易删出孤立数据。

### 软删除

```python
def handleDeleteUserSoft(db: Session, user_id: uuid.UUID):
    user = db.query(UserDB).filter(UserDB.id == user_id).first()
    if user is None:
        return {"message": "用户不存在"}
    user.status = 0
    db.commit()
    return {"message": "用户软删除成功"}
```

软删除不删行，只把 `status` 从 `1`（启用）改成 `0`（禁用）。好处是历史数据还在，坏处是**之后所有查询都要加上 `status == 1`**，否则会把已删除用户查出来。这是后面接聊天接口时容易漏的一条。

两个删除接口都用 `uuid.UUID` 作为查询参数，FastAPI 会自动把字符串解析成 UUID，格式不对返回 422。

## 5. UPDATE：目前只有改状态

项目里还没有独立的「编辑用户」接口；唯一的 UPDATE 就是软删除里的：

```python
user.status = 0
db.commit()
```

ORM 的用法是：**改对象属性 → `commit()`**，不需要 `db.add()`（对象已经在会话里被跟踪）。以后加完整更新接口时，用 Pydantic 模型接请求体，再逐字段 `setattr`，注意只更新调用方真正传来的字段。

## 6. 路由和服务怎么配合

以删除为例，路由只做三件事：接参数、`Depends(get_db)` 拿会话、调 service：

```python
@router.delete('/delUserSoft', summary="删除用户(软删除)")
async def deleteUserSoft(
    user_id: Annotated[uuid.UUID, Query()],
    db: Session = Depends(get_db)
):
    return handleDeleteUserSoft(db, user_id)
```

- `get_db` 是生成器依赖，请求结束后自动 `db.close()`，路由不用管关闭。
- service 负责所有 `query` / `add` / `commit` / `delete`，路由不写 SQL。
- 需要返回错误时，用 `fastapi.HTTPException`，不要用 `{"message": "..."}` 混在成功响应里——现在几个 service 直接返回消息字典，前端没法靠状态码区分成功失败，后面应当改成抛异常。

## 7. 已知问题与下一步

| 问题 | 现状 | 建议 |
| --- | --- | --- |
| `email` 没有唯一约束 | `UserDB.email` 是 `unique=False` | 改成唯一约束，避免自动注册时插入重复邮箱 |
| 查不到用户返回 `None` | 响应校验失败 → 500 | 路由抛 404 |
| service 直接返回 `{"message": ...}` | HTTP 状态都是 200 | 用 `HTTPException` 表示失败 |
| 软删除后查询没过滤 | 已禁用用户仍会被查出来 | 所有查询加 `status == 1` |
| 验证码是随机的 | `checkSmsCode` 随机返回 | 接 Redis 存验证码并校验 |
| token 是随机字符串 | 没有真实签名和过期时间 | 换 JWT + refresh token |
| 路由是 `async def`，DB 操作是同步的 | 阻塞 I/O 跑在事件循环里 | 改同步端点或放进线程池 |

## 8. 不启服务的验证

```bash
cd /Users/wz/Desktop/agent-dev/agent-server

# 路由是否都注册上（include_router 惰性展开，别数 app.routes）
.venv/bin/python -c "from app.main import app; print(list(app.openapi()['paths']))"

# 直接测 service 的查询逻辑（不经过 HTTP）
.venv/bin/python -c "from app.core.database import SessionLocal; from app.modules.auth.service import handleGetUsers; db=SessionLocal(); print(handleGetUsers(db)); db.close()"
```

第二条会真的连数据库执行查询；按项目约定，验证由王sir 在自己终端执行，这里只记录命令。
