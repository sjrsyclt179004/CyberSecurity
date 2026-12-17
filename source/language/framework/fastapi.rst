FastAPI 安全
========================================

本节导学
----------------------------------------
FastAPI 把鉴权做成依赖注入，安全性因此强依赖"每条路由是否声明了依赖"。它的典型失分点不是框架漏洞，而是遗漏、默认放开与并发假设。
学完这一节，你能导出接口清单逐条核对鉴权覆盖，能复现批量赋值与令牌校验缺陷，并说明修复落在哪一层。
前置知识：JWT 的结构与校验见 ``auth/jwt``；API 安全清单见 ``vuln/api`` 章节。

框架请求链
----------------------------------------
- 入口：uvicorn 或 gunicorn 以 ASGI 方式接收请求，交由 Starlette 处理
- 中间件：CORS、TrustedHost、异常处理依次执行，顺序决定来源限制是否真的生效
- 路由匹配：``APIRouter`` 的 ``prefix`` 与路径参数先匹配，再进入端点
- 依赖解析：``Depends`` 与 ``Security`` 声明在这里执行，鉴权失败应在这一步抛 401 或 403
- 参数校验：Pydantic 模型把请求体解析成对象，``extra`` 的取值决定多余字段是丢弃还是报错
- 端点函数：``async def`` 里的 ``await`` 处是协程让出点，也是竞态的发生点
- 响应序列化：``response_model`` 决定哪些字段会被返回，缺省时可能把内部字段一起吐出去

判据：一条路由是否安全，先看它有没有 ``Depends`` 鉴权，再看输入模型是否允许额外字段，最后看响应模型是否收敛了输出字段。

常见配置错误
----------------------------------------
- 某条路由忘记加 ``Depends(get_current_user)``：这条路由就是匿名可访问，且不会报错
- ``/docs``、``/redoc``、``/openapi.json`` 在生产默认开启：等于把全部接口、参数与鉴权方式交出去
- 输入模型用 ``extra='allow'`` 或把模型字典整包展开进 ORM：批量赋值，可以改角色与状态字段
- ``OAuth2PasswordBearer`` 只取 token 不校验：把它当成鉴权就完全没校验
- JWT 未固定算法白名单：接受 ``alg=none`` 或算法混用，可伪造任意身份
- CORS 同时开 ``allow_origins=['*']`` 与 ``allow_credentials=True``：来源限制形同虚设
- 异步端点里"先查后写"：余额、库存、优惠券这类操作会出现检查与使用不一致

前置准备
----------------------------------------
- 起环境：``python -m venv venv``，``pip install fastapi uvicorn pyjwt``
- 最小应用：``app = FastAPI()``，加两个端点，一个带鉴权一个不带
- 起服务：``uvicorn app:app --host 0.0.0.0 --port PORT``
- 导出接口清单：``curl -s http://TARGET/openapi.json``，用它核对鉴权覆盖

第一步：找出没有鉴权的接口
----------------------------------------
::

    app = FastAPI()

    async def get_current_user(token: str = Depends(oauth2_scheme)):
        ...  # 校验 token，失败抛 401

    @app.get("/api/me")
    async def me(user=Depends(get_current_user)):
        return user

    @app.get("/api/users/{uid}")      # 漏了 Depends
    async def get_user(uid: int):
        return {"uid": uid, "role": "admin"}

请求：``curl -s http://TARGET/api/users/1``

应看到：不带任何 token 也返回 200。判读要点：``/openapi.json`` 里该路径的 ``security`` 字段为空，说明没有声明鉴权；批量核对这份 JSON 比逐条读代码快。

第二步：用自动文档摸清接口面
----------------------------------------
::

    curl -s http://TARGET/openapi.json | python -m json.tool | head -50
    curl -s -o /dev/null -w "%{http_code}\n" http://TARGET/docs

应看到：``/docs`` 返回 200，``openapi.json`` 列出全部路径、参数类型与示例。判读要点：关闭文档只是提高成本，前端代码与错误信息仍能还原大部分路由，不要把它当主要防线。

第三步：复现批量赋值
----------------------------------------
::

    from pydantic import BaseModel

    class UserUpdate(BaseModel):
        nickname: str
        class Config:
            extra = "allow"          # 多余字段被接收

    @app.patch("/api/users/{uid}")
    async def update(uid: int, body: UserUpdate, user=Depends(get_current_user)):
        data = body.model_dump()
        await db.users.update(uid, data)   # 整包写入
        return {"ok": True}

请求：``curl -X PATCH -d '{"nickname":"x","role":"admin"}' http://TARGET/api/users/1``

应看到：``role`` 被写进数据库。判读要点：``extra='allow'`` 加整包写入是两个条件，缺一个就不成立；正确做法是显式列出可写字段，并用 ``extra='forbid'``。

第四步：复现 JWT 校验缺陷
----------------------------------------
::

    import jwt

    def decode(token):
        # 缺算法白名单：接受 none 与任意算法
        return jwt.decode(token, SECRET_KEY, options={"verify_signature": False})

    # 伪造：把载荷改成管理员，签名留空
    # header  {"alg":"none","typ":"JWT"}
    # payload {"sub":"1","role":"admin"}

应看到：伪造的 token 被接受。判读要点：校验时必须固定 ``algorithms=['HS256']``，并校验 ``exp``、``iss``、``aud``；``verify_signature=False`` 只能出现在调试代码里。

第五步：确认异步竞态
----------------------------------------
::

    @app.post("/api/redeem")
    async def redeem(code: str, user=Depends(get_current_user)):
        row = await db.coupons.fetch(code)        # 先查
        if row["used"]:
            raise HTTPException(400, "used")
        await asyncio.sleep(0)                    # 让出点
        await db.coupons.mark_used(code)          # 后写

应看到：并发发两个请求，两次都通过"未使用"判断，券被用两次。判读要点：``await`` 之间状态可能变化，修复要么把判断与写入压进同一条 SQL，要么用行锁或唯一约束兜底。

修复
----------------------------------------
- 鉴权：默认全站要求认证，``FastAPI(dependencies=[Depends(auth)])`` 或路由级统一挂，公开端点显式豁免
- 文档：生产设 ``docs_url=None``、``redoc_url=None``、``openapi_url=None``，或放到需认证的内部路径
- 输入：创建与更新分别定义模型，显式列出可写字段，``extra='forbid'`` 让多余字段直接报错
- 输出：单独定义 ``response_model``，不把口令哈希、内部标记返回给客户端
- 令牌：固定算法白名单，拒绝 ``none``，校验 ``exp``、``iss``、``aud``，密钥长度足够并支持轮换
- 并发：校验与写入放在同一事务，用行锁或唯一约束保证幂等，不依赖"先查后写"
- CORS：显式来源列表，不要同时开通配来源与凭证
- 代理：反向代理之后正确配置受信代理与真实 IP，否则限速与审计会被转发头污染
- 依赖：鉴权与序列化相关组件单独跟进安全公告

参考链接
----------------------------------------
- `FastAPI: 安全性 <https://fastapi.tiangolo.com/tutorial/security/>`_
- `FastAPI: 依赖注入 <https://fastapi.tiangolo.com/tutorial/dependencies/>`_
- `Pydantic: 模型配置 <https://docs.pydantic.dev/latest/concepts/config/>`_
- `OWASP: API 安全 Top 10 <https://owasp.org/www-project-api-security/>`_