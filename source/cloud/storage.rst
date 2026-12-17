对象存储安全
========================================

本节导学
----------------------------------------
学完这一节，你能对一个对象存储桶做一次完整的体检：匿名能不能读、能不能列、ACL 与桶策略各自放开了什么、预签名链接能活多久，并据此给出加固结论。四家云的语义不同，但检查动作是同一套。

前置知识来自 ``basic/web`` 的 HTTP 请求与响应、``auth/model`` 的授权模型。真实工作中这一步对应两件事：上线前评审一个新桶，以及事故里回答"哪些文件被谁下了"。

原理
----------------------------------------
对象存储把"文件"变成了 HTTP 资源：命名空间全局唯一、URL 可预测、权限用一套策略语言表达。这三条合起来意味着——桶名可以猜，路径可以枚举，而权限一旦配错就是公开的。

类比是一个对外开放的自助仓库：门牌号挂在马路对面（URL 可预测），货架编号是连续的（对象名可枚举），而门锁有三把（身份策略、桶策略、ACL），只要有一把没锁，前面两把锁得再紧也没用。

因果链是这样的：策略语言表达能力强，所以能写出很精细的授权，也能写出很宽的通配；而"宽"往往是调试时留下的，上线后没人回收。真正出问题的不是某条策略写错，而是"三套授权机制并存，收紧了其中一套就以为收紧了全部"。

分类与判断
----------------------------------------
权限模型分四层，检查时必须逐层确认，跳过任何一层都会得出错误结论：

- 身份策略：绑定在用户或角色上，决定"谁能改桶策略"。判据是这个身份是否有 ``s3:PutBucketPolicy``。
- 桶策略：以资源与主体为核心，能表达跨账号授权，是最容易出错的层。判据是 ``Principal`` 是否出现 ``*``。
- ACL：粒度粗，策略收紧后可能仍然保留公开读。判据是 ``Grants`` 里有没有 ``AllUsers``。
- 预签名与 CDN：中间层带来新的授权路径。判据是有效期与回源鉴权。

常见错误配置同样是四类：公开读（匿名可取单个对象）、匿名列举（可枚举全部对象名）、匿名写（可覆盖同名对象，进而影响下游）、预签名长期有效（链接外泄后长期可用）。前两类决定"数据会不会泄露"，后两类决定"数据会不会被改"。

前置知识速查
----------------------------------------
- 看 ACL：``aws s3api get-bucket-acl --bucket BUCKET_NAME``，关注 ``Grants``。
- 看策略：``aws s3api get-bucket-policy --bucket BUCKET_NAME``，关注 ``Principal`` 与 ``Resource``。
- 看公共访问拦截：``aws s3api get-public-access-block --bucket BUCKET_NAME``。
- GCS 用 IAM：``gsutil iam get gs://BUCKET_NAME``；统一访问控制开关决定 ACL 是否生效。
- 预签名结构：URL 里带 ``X-Amz-Expires``、``X-Amz-Signature``，前者就是有效期（秒）。

环境准备
----------------------------------------
用 LocalStack 起一个 S3 兼容端点，实验完直接删容器，不碰真实资产。

::

    docker run -d --name s3lab -p PORT:4566 \
      -e SERVICES=s3 localstack/localstack
    aws --endpoint-url=http://127.0.0.1:PORT s3 mb s3://BUCKET_NAME
    aws --endpoint-url=http://127.0.0.1:PORT s3 cp ./demo.txt s3://BUCKET_NAME/demo.txt

应看到：桶创建成功、对象上传成功。命令里的 ``PORT``、``BUCKET_NAME``、``REGION`` 均为占位符；``BUCKET_NAME`` 在真实云上是全局唯一的，需要带组织前缀。

分步实操
----------------------------------------
第一步：匿名列举
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
先确认"陌生人走到门口能看到什么"，这是判断暴露面最快的一步。

::

    curl -s http://BUCKET_NAME.s3.amazonaws.com/ | head -20
    curl -s "http://BUCKET_NAME.s3.amazonaws.com/?list-type=2&max-keys=5"
    # GCS 与 OSS 的等价请求
    curl -s "https://storage.googleapis.com/storage/v1/b/BUCKET_NAME/o?maxResults=5"

应看到：返回 ``ListBucketResult`` 且带 ``<Key>`` 列表，说明匿名可列举，等于对象名全集泄露。返回 ``AccessDenied`` 说明列举被拒——但注意这不代表对象不可读，第二步单独验证。

第二步：逐对象匿名读取
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
列举被拒但对象可读，是最常见的"以为安全其实不安全"。

::

    curl -s -o /dev/null -w "%{http_code}\n" \
      http://BUCKET_NAME.s3.amazonaws.com/demo.txt
    curl -s -I http://BUCKET_NAME.s3.amazonaws.com/demo.txt | head -5

应看到：``200`` 说明匿名可读；``403`` 说明对象级也被拒。判据是"列举与读取要分别测"，因为 ACL 常常只放开了后者。

第三步：ACL 与公共访问拦截
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    aws s3api get-bucket-acl --bucket BUCKET_NAME
    aws s3api get-public-access-block --bucket BUCKET_NAME

应看到：``Grants`` 里出现 ``http://acs.amazonaws.com/groups/global/AllUsers`` 且权限为 ``READ``，就是公开读的根因；``PublicAccessBlockConfiguration`` 四个字段全为 true 时，即使 ACL 放开了也会被拦。判读要点是"先看拦截再看 ACL"，顺序反了会误判。

第四步：桶策略与主体的通配
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
::

    aws s3api get-bucket-policy --bucket BUCKET_NAME | python3 -m json.tool
    gsutil iam get gs://BUCKET_NAME

应看到：``"Principal": "*"`` 或 ``"Principal": {"AWS": "*"}`` 是明确的公开授权；``"Action": "s3:*"`` 配合整桶 ``Resource`` 是全权限公开。GCS 侧看 ``bindings`` 里 ``members`` 是否含 ``allUsers`` 或 ``allAuthenticatedUsers``。

第五步：预签名 URL 的有效期
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
预签名是"用凭据签出一张有时效的通行证"，问题几乎总在有效期上。

::

    aws s3 presign s3://BUCKET_NAME/demo.txt --expires-in 604800
    # 解码 URL 里的策略部分，看有效期与资源范围
    curl -s "PRESIGNED_URL" -o /dev/null -w "%{http_code} %{size_download}\n"

应看到：命令生成的链接里 ``X-Amz-Expires`` 为 ``604800``，也就是 7 天。判据是三条：有效期是否超过业务需要（分钟到小时级）、资源是否只指向单个对象、签发身份是否是最小权限。三者任一不满足，链接外泄就等于数据外泄。

第六步：匿名写与覆盖
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
写权限比读权限更危险，因为它能影响下游。

::

    curl -s -X PUT --data "probe" -o /dev/null -w "%{http_code}\n" \
      http://BUCKET_NAME.s3.amazonaws.com/probe.txt
    curl -s http://BUCKET_NAME.s3.amazonaws.com/probe.txt

应看到：``200`` 说明匿名可写。判读标准是"写入是否落在业务会读取的前缀上"——如果这个桶是前端静态资源或依赖分发源，覆盖同名对象就等于控制了所有客户端。

第七步：日志与告警
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
检测侧只需要回答"谁在什么时候读了什么"，三类日志配合即可。

::

    # 服务端访问日志（记录到另一个桶）与云审计数据事件
    aws s3api put-bucket-logging --bucket BUCKET_NAME \
      --bucket-logging-status '{"LoggingEnabled":{"TargetBucket":"LOG_BUCKET","TargetPrefix":"logs/"}}'
    aws cloudtrail lookup-events --lookup-attributes \
      AttributeKey=EventName,AttributeValue=GetObject --max-results 5

应看到：访问日志里每条含 ``requester``、``operation``、``key``、``http_status``；审计事件里含调用者身份与来源 IP。判读要点是三类告警必须配：单身份高频下载、异常地域或时段、桶策略与 ACL 变更。

验证与判读
----------------------------------------
四项判据一次测完：匿名读（对象可取）、匿名列（对象名可枚举）、匿名写（对象可覆盖）、预签名有效期（是否超出业务需要）。前两项决定泄露面，第三项决定篡改面。

失败或结果矛盾时先查三件事：CDN 是否缓存了旧响应（``curl -I`` 看 ``X-Cache``）；公共访问拦截是否在生效（四个开关全 true 时 ACL 结论无意义）；对象级 ACL 是否与桶级并存（``get-object-acl`` 单独看）。

常见坑
----------------------------------------
- 只测桶根不测对象：列举被拒就下结论"不能读"，实际单个对象可匿名下载。
- 忽略公共访问拦截：看到 ACL 放开就报高危，其实已被组织级开关拦住。
- 把预签名当临时授权：签的是"持有者即有权"，链接在谁手里都能用，与登录态无关。
- 忘了 CDN 回源：源站收紧后 CDN 仍可公开拉取，需要单独验证回源鉴权。
- 只看读不看写：写权限能改前端资源与依赖包，危害常常大于读。

练习
----------------------------------------
1. 在 LocalStack 上造出"匿名可读但不可列"的配置，写出两条验证命令。
2. 给一个桶加 ``Principal: "*"`` 的只读策略，再用公共访问拦截挡住，验证两步判据的差异。
3. 生成一个 24 小时有效的预签名链接，说明它相比 5 分钟链接多出哪些风险。
4. 设计一套告警规则，覆盖"单身份 10 分钟内下载超过 1000 个对象"。
5. 组合题：一个桶既被 CDN 回源又不允许匿名读，说明如何验证回源鉴权是否真的生效。

小结
----------------------------------------
对象存储的风险来自"三套授权并存加 URL 可预测"。判据四项：匿名读、匿名列、匿名写、预签名有效期。动作是关 ACL、默认拒绝、资源收到前缀、链接短时效，并把策略变更与异常下载接进告警。

参考链接
----------------------------------------
- `Amazon S3 安全最佳实践 <https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html>`_
- `Google Cloud Storage 访问控制 <https://cloud.google.com/storage/docs/access-control>`_
- `阿里云 OSS 访问控制 <https://help.aliyun.com/zh/oss/user-guide/access-control>`_
