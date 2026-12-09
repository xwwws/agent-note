# 02 Router 与参数校验

## 学习目标

- 把接口从 `main.py` 拆到 `APIRouter`，再由 `main.py` 统一装配
- 写接口时搞清楚三件事：路径怎么定、参数从哪来、响应长什么样
- 用 Pydantic 的 Schema 声明请求体和响应体
- 对入参做限制与校验：长度、范围、格式、必填/选填、自定义规则

这篇记录以 `agent-server` 里已经落地的 `/auth/login` 为实例，代码都是当前项目里真实存在的。

## 1. 现在的代码结构

```
app/
├── main.py                    # 只装配：建 app + include_router
└── modules/
    └── auth/
        ├── router.py          # APIRouter：定路径、接参数、调 service
        ├── schema.py          # Pydantic 模型：请求体 / 响应体
        └── service.py         # 业务逻辑（现在是假数据，返回固定 token）
```

分层思路：`router` 管 HTTP 外壳（路径、方法、参数、状态码），`schema` 管数据长什么样，`service` 管业务。接口多了以后，业务逻辑不会堆在路由函数里。

目录里没有 `__init__.py` 也能 import —— Python 3 的命名空间包支持这种写法；加上 `__init__.py` 也不会有问题。

## 2. 创建 Router 并挂到 app

### 2.1 定义 Router

`app/modules/auth/router.py` 现在的样子：

```python
from fastapi import APIRouter

from app.modules.auth.schema import LoginRequest, LoginResponse
from app.modules.auth.service import login as login_service


router = APIRouter(prefix="/auth", tags=["认证"])


@router.post("/login", summary="登录", response_model=LoginResponse)
def login(request: LoginRequest):
    return login_service(request)
```

- `APIRouter(prefix="/auth")` 给这个路由器里所有接口统一加前缀，加上装饰器的 `/login`，最终路径就是 `/auth/login`。
- `tags=["认证"]` 只影响 Swagger 分组，不影响路由。
- `summary="登录"` 是 Swagger 里接口那一行的说明文字。
- 路由函数本身是个普通 Python 函数，`return` 什么就响应什么（会先过 `response_model`）。

### 2.2 挂载到主应用

`app/main.py` 只有三行有效代码：

```python
from fastapi import FastAPI
from app.modules.auth.router import router as auth_router

app = FastAPI()
app.include_router(auth_router)
```

`include_router` 就是把子路由注册进主 app。以后再加用户、消息模块，就是再 `include_router` 一个，`main.py` 不用堆接口逻辑。

**验证路由注册时要走 `app.openapi()`**：

```bash
.venv/bin/python -c "from app.main import app; print(list(app.openapi()['paths']))"
# ['/auth/login']
```

不要用 `len(app.routes)` 数路由。FastAPI 0.166 的 `include_router` 是惰性展开，`app.routes` 里只有一个 `_IncludedRouter` 占位符，数出来永远偏少，容易误判成「路由没注册」。

## 3. 写接口：装饰器决定 HTTP 行为

```python
@router.post("/login", summary="登录", response_model=LoginResponse)
def login(request: LoginRequest): ...
```

| 部件 | 作用 |
| --- | --- |
| `@router.post` / `get` / `put` / `delete` | HTTP 方法，路径写在括号里 |
| `summary` / `description` | Swagger 文档文字 |
| `response_model=LoginResponse` | 限制响应结构：多出来的字段会被过滤掉，少了的必填字段会报错；同时生成 Swagger 的 Response schema |
| 函数参数的类型注解 | FastAPI 据此决定「从哪取参数、怎么校验」，不是给人看的注释 |

`def` 和 `async def` 都能用：同步函数会被放进线程池执行，适合当前这种普通逻辑；以后要 `await` 数据库驱动或模型请求时，再改成 `async def`。同一个 Router 里可以混用。

## 4. 接受参数：参数从哪来

FastAPI 靠**参数的位置和类型**推断来源，不需要写 `request.json()` 这种手工解析。

| 来源 | 写法 | 说明 |
| --- | --- | --- |
| 路径参数 | `def get_user(user_id: int)` | 路径里要有 `/users/{user_id}`，类型不匹配自动 422 |
| 查询参数 | `def list_users(keyword: str = None, limit: int = 20)` | URL 上 `?keyword=xx&limit=20`；有默认值就是选填 |
| 请求体 | `def login(request: LoginRequest)` | 参数类型是 `BaseModel` 子类 → 整块 JSON 请求体 |
| Header / Cookie | `token: str = Header(...)` / `session: str = Cookie(None)` | 从请求头 / Cookie 取 |
| 原始请求对象 | `raw: Request` | 需要自己读 header、body、cookie 时才用，FastAPI 不做任何解析 |

一个接口可以同时用多种来源：

```python
@router.put("/conversations/{conv_id}")
def update_conversation(conv_id: int, payload: UpdateRequest, token: str = Header(...)):
    ...
```

### 当前的登录接口

参数 `request: LoginRequest` 是 Pydantic 模型，所以 Swagger 里会出现 `username`、`password` 两个请求体字段，POST 的 JSON 会被自动解析成模型对象再传进函数：

```json
{ "username": "wang", "password": "123456" }
```

如果写成 `request: Request`，Swagger 会显示 **No parameters**，请求体根本不会被解析，需要自己 `await request.json()` ——这正是排查 500 时发现的问题之一。

## 5. 写 Schema（Pydantic 模型）

`app/modules/auth/schema.py` 现在的内容：

```python
from pydantic import BaseModel


class LoginRequest(BaseModel):
    username: str
    password: str


class LoginResponse(BaseModel):
    token: str
    status_code: int = 200
```

规则很简单：

- 继承 `BaseModel`，字段写成「`名字: 类型`」。
- **没写默认值 = 必填**；写了默认值 = 选填。所以 `status_code: int = 200` 可以不传，请求体里的 `username` 不传就会报 422。
- 请求和响应各写一个模型，不要共用一个：请求允许传的字段和响应允许露出的字段通常不一样（比如密码绝不能出现在响应里）。
- 响应里 `status_code` 是响应**体**的一个业务字段，不是 HTTP 状态码。要改 HTTP 状态码用 `@router.post(..., status_code=201)` 或 `JSONResponse`。

`service.py` 里直接返回模型实例即可，FastAPI 会按 `response_model` 序列化：

```python
def login(request: LoginRequest) -> LoginResponse:
    return LoginResponse(token="123456", status_code=200)
```

## 6. 对入参做限制与校验

当前 schema 只声明了类型，没有任何限制。要加限制，写在 schema 上，不要写到路由函数里手写 `if` —— Schema 是所有接口的统一入口，写一处就处处生效。

### 6.1 用 Field 加基础限制

```python
from pydantic import BaseModel, Field


class LoginRequest(BaseModel):
    username: str = Field(min_length=3, max_length=32)
    password: str = Field(min_length=6, max_length=128)
```

常用的限制参数：

| 参数 | 作用 |
| --- | --- |
| `min_length` / `max_length` | 字符串或列表长度 |
| `ge` / `le` / `gt` / `lt` | 数字范围（大于等于 / 小于等于 / 大于 / 小于） |
| `pattern` | 字符串正则匹配。Pydantic 2 里叫 `pattern`，老教程里的 `regex` 已废弃 |
| `default` / `default_factory` | 默认值 |
| `description` | 写进 Swagger 的字段说明 |

要复用同一套限制，用 `Annotated` 把规则提成类型别名：

```python
from typing import Annotated
from pydantic import BaseModel, Field

Username = Annotated[str, Field(min_length=3, max_length=32, pattern=r"^[a-zA-Z0-9_]+$")]
Password = Annotated[str, Field(min_length=6, max_length=128)]


class LoginRequest(BaseModel):
    username: Username
    password: Password
```

### 6.2 自定义校验规则

需要「去掉首尾空格」「两次密码一致」这类规则时用校验器：

```python
from pydantic import BaseModel, field_validator


class LoginRequest(BaseModel):
    username: str

    @field_validator("username")
    @classmethod
    def trim_username(cls, value: str) -> str:
        value = value.strip()
        if not value:
            raise ValueError("用户名不能为空")
        return value
```

校验器要加 `@classmethod`（Pydantic 2 的要求）；抛 `ValueError` 就会被转成 422 响应。跨字段校验用 `@model_validator(mode="after")`。

### 6.3 校验失败长什么样

参数不合法时，FastAPI 直接返回 **422 Unprocessable Content**，不会进路由函数，body 里带字段级错误：

```json
{
  "detail": [
    {
      "type": "string_too_short",
      "loc": ["body", "password"],
      "msg": "String should have at least 6 characters",
      "input": "123"
    }
  ]
}
```

`loc` 指明错在哪个字段，`type` 是错误类型，前端可以直接按字段提示。

## 7. 真实踩过的坑：`/auth/login` 报 500

现象：Swagger 调 `/auth/login` 返回 `500 Internal Server Error`，Parameters 区还显示「No parameters」。两个原因叠在一起：

1. **函数名把导入的函数覆盖了**（500 的真正原因）。最早 router.py 写的是：

   ```python
   from app.modules.auth.service import login

   @router.post("/login")
   def login(request: Request):
       return login(request)   # 这里调用的其实是自己 → 无限递归 → RecursionError
   ```

   `def login` 在模块作用域里重新绑定了名字 `login`，把 import 进来的那个覆盖掉了。函数体里的 `login(request)` 是在调用自己。

   修法：给导入的函数起别名，明确区分「路由函数」和「业务函数」：

   ```python
   from app.modules.auth.service import login as login_service

   def login(request: LoginRequest):
       return login_service(request)
   ```

2. **参数声明成了 `Request`**：FastAPI 把它当成原始请求对象，不做请求体解析，Swagger 自然不显示字段。换成 `LoginRequest` 后才有参数和校验。

**改完代码要重启服务**，Swagger 页面才会刷新出新的请求体字段；开着旧进程继续点 Execute，看到的还是旧行为。

## 8. 不启动服务也能验证

按项目约定不自动起服务，改完用导入的方式验：

```bash
cd /Users/wz/Desktop/agent-dev/agent-server

# 应用能否装配、路由是否注册
.venv/bin/python -c "from app.main import app; print(list(app.openapi()['paths']))"

# 直接调路由函数，绕开 HTTP
.venv/bin/python -c "from app.modules.auth.schema import LoginRequest; from app.modules.auth.router import login; print(login(LoginRequest(username='a', password='123456')).model_dump())"
```

当前结果分别是 `['/auth/login']` 和 `{'token': '123456', 'status_code': 200}`。

## 9. 下一步

- 给 `LoginRequest` 补上第 6 节的长度和格式限制，让 Swagger 文档直接体现规则
- 把 `service.py` 里的固定 token 换成真实账号校验（配合数据库）
- 加上注册、登出、当前用户接口，每个都走「router → schema → service」这条链路
