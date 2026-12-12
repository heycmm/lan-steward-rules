# LAN Steward Rules

面向独立 DNS 网关的应用域名规则。客户端只需下载一个签名 JSON，按设备选择要限制的应用。无需爱快设备、路由器令牌或云端分析服务。

[订阅 rules.json](https://raw.githubusercontent.com/heycmm/lan-steward-rules/main/rules.json) · [验签公钥](public-key.pem) · [应用清单](applications.json) · [数据来源](source.json)

## 接入

1. 从可信渠道预置公钥。首次发布的 Ed25519 公钥指纹按 DER 编码的 SubjectPublicKeyInfo 计算 SHA-256，值为 `5d921ec5eb4f304ba2b306223622c437ceb9a054cbc4603011073b763d7327ea`。不要在更新规则时同时信任新公钥。
2. 下载规则，在本地校验签名、格式、版本和重复项。只接受更高的 revision 或完全相同的已验证版本。验证成功后原子替换，在网络不可用或校验失败时继续使用上一份有效规则。
3. 将查询名转成小写 ASCII，移除末尾的点。先查 `exact` 中完整主机名，再按照 DNS 标签从长到短查 `suffix`。后缀匹配包括根域和子域。例如 `video.example.org` 可匹配 `a.video.example.org`，不会匹配 `notvideo.example.org`。
4. 按设备和应用执行本地策略。未启用限制的应用照常解析。规则只提供归类信息，不下发路由器地址、封禁指令或可执行代码。

## 格式与签名

`schema` 为 1，`revision` 是北京时间日期加两位批次号。每条规则按顺序包含 `name`、`category`、`subcategory`、`suffix`、`exact`。两个域名数组均为小写 ASCII，无前导通配符。

签名输入为仅含 `schema`、`revision`、`rules` 三个字段的 UTF-8 JSON，字段与数组顺序同文件，使用 Go 标准库 json.Marshal 的紧凑编码，无末尾换行。顶层 `signature` 是 64 字节 Ed25519 签名的标准 Base64 编码。应拒绝重复字段及未知字段。

## 来源和更新

每天由维护端重新检查公开来源、生成签名快照并发布。临时故障、应用归属改变或规则规模异常时暂停替换。每个发布版本在 source.json 记录上游版本和统计信息。

数据包含项目维护的域名对应关系，以及 [V2Fly domain-list-community](https://github.com/v2fly/domain-list-community) 的选定应用列表。仅提取明确选中的文件，支持裸域名、domain 和 full，跳过 include、正则、关键词和不适合通配的共享根域。手工项优先，归属冲突的自动候选剔除。上游文件与手工项可在 applications.json 核对。

应用名和分组用于互操作，维护端可通过自有路由器核对匹配效果。公开数据不包含任何家庭访问日志、私有配置、设备标识、厂商二进制特征或流量样本。共享域名可能引起误判，DNS 缓存、已有连接、加密 DNS 和直接 IP 访问会影响拦截效果。反馈问题请只附公开域名、预期分类和规则版本。

项目自有部分采用 [MIT](LICENSE) 许可。V2Fly 数据的版权与许可见 [LICENSE-V2FLY](LICENSE-V2FLY)。
