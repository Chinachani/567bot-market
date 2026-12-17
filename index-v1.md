# 签名市场索引 v1

维护者签署文件后，可离线交付或提供 HTTPS 直达地址。管理员用 `567bot market` 查询本地文件。市场签名覆盖目录和有效期，发布者签名覆盖插件清单。运行授权由目标平台和机器人账号的管理员单独批准。

## 收录草稿

仓库中的 [index.json](index.json) 保留以下空草稿。空数组可以签名，签名后查询得到零条记录。准备收录时，在独立工作文件中填写经过审核的真实条目。

```json
{
  "schema_version": 1,
  "plugins": []
}
```

`schema_version` 固定为整数 `1`。`plugins` 必须是数组，最多 256 条，按版本和架构分别计数。每个条目按下表顺序填写全部字段。

| 字段 | 类型与约束 |
| --- | --- |
| `name` | 公开名称，1–64 个 Unicode 字符 |
| `summary` | 公开摘要，1–240 个字符 |
| `tags` | 1–8 个标签，每个 1–24 个字符。同一条目内忽略大小写后不得重复 |
| `public_key` | 发布者的 32 字节 Ed25519 原始公钥，编码为 64 位小写十六进制，须与市场公钥不同 |
| `manifest` | 按顺序包含 `release` 和 `signature` 的已签 JSON 对象，紧凑编码最多 32 KiB。字段、权限和签名见[插件签名清单 v1](release-v1.md) |

整份索引最多收录 **256 个不同标签**。汇总所有平台、版本和架构的条目，按 Go `strings.ToLower` 转为小写后去重，在兼容性筛选前计数。例如不同条目上的 `Tools` 和 `tools` 合计一个标签，同一条目同时列出两者则无效。出现第 257 个不同标签时，签署和打开索引都会拒绝整份文件。

名称、摘要和标签须为可打印文本，禁止首尾空白和替换字符 U+FFFD。只填可公开的信息，禁止写入账号、私钥、访问凭据、用户数据或临时下载链接。

清单要求 `schema = 1`、`api = 2`，`runtime` 匹配 `^docker/linux/[a-z0-9]{2,16}$`。按 `platforms` 展开后，`(id, version, runtime, platform)` 必须唯一。同一 ID、版本和运行环境的两条记录即使只有一个平台重叠，也会使整份草稿无效。

草稿和已签索引分别限制为 4 MiB，含空白。CLI 读取本机普通文件，拒绝以符号链接作为输入文件。使用 UTF-8 JSON，去除字符串外的空白后，内容须与 Go `encoding/json.Marshal` 对相应结构的输出逐字节一致。保留字段顺序和标准转义，避免重排键、额外转义、重复键、未知字段、缺项、`null` 数组和尾随内容。

## 签署与核验

1. 发布者使用 `567bot plugin sign` 生成 `manifest`。维护者核对插件来源和分发许可。签署和打开索引时都会逐条校验清单格式、`signer` 与原始发布者公钥的 SHA-256 指纹，以及发布者签名。任一条目无效，整份索引都会被拒绝。
2. 维护者执行 `567bot market sign "$DRAFT" "$EXPIRES_AT"`。`DRAFT` 指向草稿，`EXPIRES_AT` 为未来的 Unix 秒。由密钥管理工具通过标准输入管道提供独立市场密钥的 32 字节二进制 Ed25519 种子，禁止附加换行或从终端手输。将标准输出保存为仓库外单独的已签索引文件 `INDEX`，保留原草稿。
3. 管理员从独立可信渠道核对市场公钥 `MARKET_KEY`，以 64 位小写十六进制传给命令。`567bot market` 每次搜索、查看、预览或批准时都重新打开已签索引。验签失败时核对文件、公钥和本机时间。

已签文件顶层依次为 `index`、`signature`。`index` 依次包含 `issued_at`、`expires_at` 和 `catalog`，其中 `catalog` 是完整草稿对象。时间单位为 Unix 秒，须满足 `0 < issued_at ≤ 当前时间 < expires_at`，有效期最长 30 天。

市场签名的输入依次为 ASCII `567bot.market.index.v1`、一个零字节和紧凑 `index` 对象的 UTF-8 字节。Ed25519 签名编码为 128 位小写十六进制。`snapshot` 是原始市场公钥字节与同一紧凑 `index` 字节依次拼接后的 SHA-256，表示为 64 位小写十六进制。目录或签发时间变化都会改变快照。

## 同步签名索引

维护者将已签文件原样提供给客户端。服务器应以 HTTP 200 直接返回完整文件，禁用压缩和跳转，正文最多 4 MiB。每次发布不同快照时，`issued_at` 至少比上一版晚一秒。要恢复旧内容，重新签发一份索引。不要发布种子或将未签草稿当作索引。

管理员先独立核对公钥。`SOURCE` 为不含凭据、查询参数和片段的 HTTPS 地址。`CACHE` 为当前用户持有、权限 0700、无符号链接的已有绝对目录。每个市场公钥使用独立目录。

```sh
567bot market sync "$SOURCE" "$MARKET_KEY" "$CACHE"
567bot market status "$CACHE" "$MARKET_KEY"
567bot market search --cache "$CACHE" "$MARKET_KEY" "$PLATFORM"
```

只有 `sync` 联网。可显式使用 `BOT567_PROXY`，未设置时直连。客户端拒绝错误证书、无效签名、过期索引、较早签发的快照和同秒签发的不同快照。重复同步同一快照返回 `changed: false`。更新保留 `previous.json`。本地过期索引仍用于判定签发顺序。回执不明时先执行 `status`，核对 `snapshot`、`issued_at`、`expires_at`、`entries` 和 `expired`。请独立保存成功回执，更换整个缓存目录会失去本机比较依据。

## 搜索、翻页和指定版本

以下命令使用变量占位。`PLATFORM` 取 `qq_official`、`telegram`、`onebot_v11` 或 `milky`。外接平台的筛选结果只代表插件兼容性。[适配器](../567bot-adapters/README.md)由管理员按需单独安装。先查第一页，将返回的 `snapshot` 保存为 `SNAPSHOT`。如需浏览全部兼容插件，省略 `--query`、`--tag` 及其参数。

`INDEX` 指向独立的已签文件。使用同步目录时，在 `market search`、`show`、`install`、`upgrade` 和 `regrant` 中将 `"$INDEX"` 换成 `--cache "$CACHE"`。这样会复核当前文件、已有备份和签发顺序。预览与批准各自持有共享锁，等待确认时允许同步。目录忙时先等同步完成，快照改变后重新查询和预览。直接传递单文件路径不会校验备份或协调同步。

```sh
567bot market search "$INDEX" "$MARKET_KEY" "$PLATFORM" --query "$QUERY" --tag "$TAG" --limit 10
```

1. 先按平台、Linux 本机 `docker/linux/<GOARCH>` 和宿主兼容范围 `min_host ≤ 0.1.0 < max_host_exclusive` 筛选。每个插件 ID 只保留最新兼容版本。版本的三个十进制分量按数值依次比较。
2. 再对这些版本筛选。`--query` 在 ID、名称、摘要、命令和标签中做子串匹配，最多 240 个字符。`--tag` 完整匹配单个标签，最多 24 个字符。两者均忽略大小写，参数须为非空可打印文本且无首尾空白。两个条件同时给出时须同时满足。只匹配旧版的关键词或标签不会使旧版出现在结果中。
3. 按插件 ID 升序分页。`--page` 默认 1，范围 1–256。`--limit` 默认 10，范围 1–50。数字使用无前导零的正整数，每个选项最多出现一次。

`market search` 返回 `platform`、`snapshot`、`expires`（到期 Unix 秒）、`total`（筛选后的插件总数）、`page`、`limit`、`tags` 和 `plugins`。顶层 `tags` 汇总筛选和分页前所有最新兼容版本的标签，按小写形式去重并排序，保留按 ID 升序首次遇到的写法。`plugins` 是当前页的完整条目数组，超出结果范围的合法页返回空数组。

第二页起必须传入第一页的快照。快照标识整份索引，调用者需自行沿用原平台、筛选条件和每页条数。索引变化后从第一页重查。索引过期时先换用经核验的有效索引。

```sh
567bot market search "$INDEX" "$MARKET_KEY" "$PLATFORM" --query "$QUERY" --tag "$TAG" --page 2 --limit 10 --snapshot "$SNAPSHOT"
567bot market show "$INDEX" "$MARKET_KEY" "$PLATFORM" "$ID" "$VERSION" "$SNAPSHOT"
```

`show`、`install`、`upgrade` 和 `regrant` 都要求准确的插件 ID、三段版本号和快照，三者均为位置参数。可从 `plugins[].manifest.release` 读取 `id` 和 `version`，也可用 `show` 查询该快照中已知的旧兼容版本。`show` 直接返回单个完整条目，含 `name`、`summary`、`tags`、`public_key` 和 `manifest`。核对发布者、镜像 ID、命令、处理器和权限。查询结果只说明清单兼容，实际启动还需要本机镜像和账号授权。

## 本机管理接口的市场视图

服务用户可用 `567bot admin serve ops /srv/567bot/config/fleet.json --market "$INDEX" "$MARKET_KEY"` 开启只读浏览。此方式固定启动时的快照，替换文件后需重启查询服务。也可将末尾的市场选项换为 `--market-cache "$CACHE" "$MARKET_KEY"`，下一次查询会核验同步后的本地索引。可选的 `--access 授权文件绝对路径` 放在市场选项前。服务用户可浏览清单内各账号对应的平台，委托用户须获该账号的 `status` 和 `market` 权限。账号无需在线。

本机 `admin control` 和 `admin onboard` 也可选用 `--market-cache "$CACHE" "$MARKET_KEY"`。预览和确认各自获取共享锁，分别核验当前索引和目标清单，等待人工确认期间允许同步。即使只改变签发时间，旧快照的预览也会失效。若同步遇到目录忙，请先核对 `market status`，待当前操作结束后再同步。详见[管理台的市场更新和回退](../567Bot/docs/admin-api.md#跟随本地市场更新)。

```sh
567bot admin get ops '/v1/accounts/telegram/10002/market?query=%2Ffun&limit=10'
```

`GET /v1/accounts/{platform}/{bot}/market` 沿用上述兼容性和分页规则，参数名为 `query`、`tag`、`page`、`limit`、`snapshot`。路径及编码后的查询串合计最多 512 字节，含 `?`。此限制仅适用于管理请求。平台来自清单，索引和公钥由服务端配置。

分页顶层字段与 `market search` 一致，`plugins[]` 仅含 `id`、`version`、`name`、`summary`、`tags`、`permissions`。快照不符返回 409 `market_changed`，固定索引失效返回 503 `market_expired`，同步缓存失效返回 503 `market_unavailable`。授权、错误码和翻页示例见同级核心仓库的[市场只读查询](../567Bot/docs/admin-api.md#市场只读查询)。管理员核对完整清单与批准变更时使用 `567bot market`。

## 按账号预览和批准

在宿主预先导入审核过的完整镜像。`DIR` 是当前用户持有、权限为 `0700` 的私有目录绝对路径，`BOT` 是目标机器人账号。以下命令以停机为例。管理运行中的账号时，须在同机以相同用户使用原目录，并按命令类型指定 `--live`。

- `567bot plugin` 在 `plugin` 后、目录前加 `--live`，包括 `list` 和 `audit`。
- `567bot market install`、`upgrade` 和 `regrant` 在 `"$BOT"` 后加 `--live`。批准时将 `--approve` 放在 `--live` 之后。

每项写操作分两次执行。先省略 `--approve`，检查 `platform`、`bot`、`action`、`id`、`revision`、`before` 和 `after`。预览时 `applied` 为 `false`，首次打开目录可能初始化状态库，预览不会启动插件。核准后将本次返回的 `approval` 原样附在同一命令末尾。下列每组命令应逐行执行，中间人工核对。

### 固定发布者公钥

从独立可信渠道核对 `PUBLISHER_KEY` 和插件 ID，与条目公钥和清单指纹比对。`TRUST_UNTIL` 是未来的 Unix 秒，表示该账号信任公钥的截止时间，与市场索引的到期时间分开设置。每个 `(平台, 机器人账号, 插件 ID)` 单独批准，市场签名和条目公钥都不能自动建立信任。仅在该插件尚未固定公钥时执行 `trust`。

```sh
567bot plugin "$DIR" "$PLATFORM" "$BOT" trust "$ID" "$PUBLISHER_KEY" "$TRUST_UNTIL"
567bot plugin "$DIR" "$PLATFORM" "$BOT" trust "$ID" "$PUBLISHER_KEY" "$TRUST_UNTIL" --approve "$TRUST_APPROVAL"
```

### 安装、升级或重新授权

在目标账号的独立启动器上[预检本机镜像](../567Bot/docs/plugin-management.md#镜像预检)。预览中的 `image_check` 为 `ready` 时，账号允许该摘要，主机和镜像通过当前检查。`unsupported` 或字段缺失时须人工核对。`not_allowed` 表示该账号未允许，`image_unavailable` 表示本机无法读取。预检失败不会出具批准摘要，修复后重新预览。浏览市场和固定公钥均不会触发镜像检查。

```sh
567bot market install "$INDEX" "$MARKET_KEY" "$PLATFORM" "$ID" "$VERSION" "$SNAPSHOT" "$DIR" "$BOT"
567bot market install "$INDEX" "$MARKET_KEY" "$PLATFORM" "$ID" "$VERSION" "$SNAPSHOT" "$DIR" "$BOT" --approve "$INSTALL_APPROVAL"
```

| 操作 | 选择条件 |
| --- | --- |
| `install` | 首次安装。批准后验证候选镜像并握手，成功后配置为启用 |
| `upgrade` | 已安装且目标版本更高，签名者相同，命令、处理器和权限均为原集合的子集或与之相同 |
| `regrant` | 更高版本更换签名者或扩大命令、处理器、权限时重新审核。换公钥须先单独批准 `revoke` 撤销信任并停用插件，再批准新公钥的 `trust` |

升级或重新授权时将两行的 `install` 换成对应操作，使用该操作新预览的摘要。停用中的插件更新后仍需单独预览和批准 `enable` 才能启用。

批准摘要绑定本机状态库、平台和账号、审计序号、操作、插件 ID 及变更前后状态。市场变更还绑定 `snapshot`，提交时会复查索引有效期。该账号有其他管理变更提交或市场快照变化后，请重新预览。即使只有目录描述更新，也要重新查询并批准。

## 回滚与异常核对

升级前保留上一版的本机镜像，备份账号状态和插件数据。回滚通过账号的 `plugin rollback` 操作完成，直接使用本地保存的上一份签名清单，无需市场索引或版本参数。

```sh
567bot plugin "$DIR" "$PLATFORM" "$BOT" rollback "$ID"
567bot plugin "$DIR" "$PLATFORM" "$BOT" rollback "$ID" --approve "$ROLLBACK_APPROVAL"
```

必须同时具备当前和上一份清单。目标须通过当前账号的公钥信任、签名、平台与宿主兼容性、镜像和握手检查，权限不得超出当前版本。成功后交换 `current` 与 `previous`，保留启停状态，旧菜单失效。插件个人数据需要单独处理，程序回滚不会恢复旧数据。

回执不明、超时或提示旧实例清理失败时，先核对 `applied`、安装状态和审计记录，再决定下一步。`enabled` 表示配置启用，在线 `active` 表示当前活动实例。

```sh
567bot plugin "$DIR" "$PLATFORM" "$BOT" list
567bot plugin "$DIR" "$PLATFORM" "$BOT" audit
```

同步仅更新已签目录。插件仍使用预先导入的 Linux Docker 镜像，尚未提供公共源、自动拉取镜像或自动升级。空目录、搜索无结果、条目移除和索引过期都不会撤销本机授权或清理已安装插件。
