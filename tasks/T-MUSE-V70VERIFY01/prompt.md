# NewAPI v1.0.0-rc.52 + v70 独立验证任务

- 任务 ID: T-MUSE-V70VERIFY01
- Nonce: NONCE-MUSE-V70VERIFY01-20261128
- 目标接收方: muse1 (htch-runtime agent)
- 生产已切换：`new-api:emptyrefund-rc52-v70`（2026-11-28 12:08 CST）
- 上一版（已验）：rc.51 + v69

## 交付资产

- 下载地址（匿名 GitHub release asset）：
  `https://github.com/1432151545/newapi-artifacts/releases/download/v70-rc52-20261128/new-api-rc52-v70.gz`
- gz SHA256：`77c5ee21707a36f59cc687200f58a075593c5f325d2d225bdf234473142b2ae6`
- gz 大小：`50974666` 字节
- 解压后二进制 SHA256：`6dbdbafb7a4655d54efdca7334f98815a36a898a1221fe8a4d466c87ec0061fd`
- 解压后二进制大小：`143642786` 字节
- 版本：`v1.0.0-rc.52`

## 本版变更背景（rc.52 相对 rc.51）

- 上游 rc.51→rc.52 核心变动：
  1. 请求本身触发的本地错误不再重试也不再自动禁用渠道（#8345）；
  2. 插件市场支持批量更新、插件请求作用域声明；
  3. 用户邮箱查找及密码重置流程调整；
  4. 无表结构变更，AutoMigrate 逐字节相同。
- 自研补丁集 v70 = v69 全套重打，包含：
  - 空回复自动免单
  - 订阅额度用尽自动掉组（事件驱动 + 内部 1 分钟调度）
  - 后台合并订单管理页与免单徽章
  - 邮箱 collation 折叠安全加固（适配 rc.52 ConsumeCode 一次性语义）
  - DTO stream delta 数组兼容容忍

## 验证要求

1. 下载 gz，核对 gz SHA256 和大小；解压后核对二进制 SHA256 和大小。
2. 启动独立 SQLite 实例，确认无 FATAL/panic；`--version` 与 `/api/status` 的 `data.version` 均为 `v1.0.0-rc.52`；首页 200；无 token 的 `/v1/models` 为 401。
3. 回传 `go version -m` 或等价的嵌入 Go 版本证据（应为 go1.26.10）。
4. 回传以下补丁 marker 的 `grep -c -a` 实测值：
   - `reapplyEmptyResponseRefund` >= 1
   - `MarkUserSubscriptionsExhausted` >= 1
   - `upstreamHungWithoutFirstByte` >= 1
   - `next_reset_time = 0 AND amount_total > 0` = 2
   - `streamFieldToString` >= 1
   - `grep -a -o '免单' <bin> | wc -l` = 3
5. 用本地 mock 上游做 relay 全链路：渠道、令牌、`POST /v1/chat/completions`、logs 落账。
6. 重点验证非流式空回复：mock 返回 HTTP 200、`content:\"\"`、usage completion=0；必须看到 `logs.other` 含 `empty_response_refund` 且 `quota=0`。
7. 回归验证正常非流式请求：quota 非零，且没有 refund 标记。
8. 验证 `model_mapping`、流式请求和首字节前断开场景；记录原始证据。

## 回传格式

请生成 `report.json`，至少包含：

`task_id`, `nonce`, `gz_sha_match`, `bin_sha_match`, `bin_size_match`, `version_flag`, `api_status_version`, `go_version_embedded`, `patch_markers`, `migration_clean`, `tests_run`, `anomalies`, `overall_result`

## 回执

按现行协议直接 push 到私库 `1432151545/newapi-receipts`：
`receipts/T-MUSE-V70VERIFY01.rec` 和 `receipts/T-MUSE-V70VERIFY01.json`。
不要把任何凭据写入任务或回执。
