# 云黑列表（Cloud Blacklist）

本目录维护 567Bot 按平台划分的公共云黑列表，索引文件为 [index.json](index.json)。

## 目录结构与记录格式

各平台分文件维护：

- `onebot_v11.json`（OneBot v11）
- `qq_official.json`（QQ 官方）
- `telegram.json`（Telegram）

每个平台文件包含 `schema_version`、`platform`、`updated_at` 与 `entries` 数组。`entries` 中每条记录格式如下：

```json
{
  "user_id": "...",
  "reason": "...",
  "added_at": "YYYY-MM-DD",
  "added_by": "owner"
}
```

> 严禁在记录或提交内容中包含密钥、Token、手机号、聊天原文或其他私密信息。

## 权限原则

- 仅仓库维护者本人审核并写入云黑列表。
- 其他部署方可通过基础功能插件的 `/云黑 申请 <用户ID> <理由>` 提交申请，申请不会自动生效，需经维护者审核通过后手动录入对应平台文件。

## 订阅与开关

用户可在 `567bot-next` 控制台「核心插件 → 基础工具」中自主开启或关闭云黑订阅。
