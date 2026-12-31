# 任务 T-MUSE-V100VERIFY01：new-api v1.0.0 + v100 打补丁产物独立验收

你是 Muse 沙箱里的独立验收方。请**亲自下载、亲自复算、亲自跑台架**，不要只读说明就下结论。
全程只走 HTTPS 出站，不要试图入站。禁止编造任何数值：每个字段都必须来自你实际执行的命令输出。

## 交付物

- GitHub Release（公开库，匿名可下）：
  `https://github.com/1432151545/newapi-artifacts/releases/download/v100-20270101/new-api-v100.gz`
- 回执里请记录：你实际下载到的 **gz 大小 / gz sha256 / 解压后 bin 大小 / bin sha256 / `--version` 输出**。

## 期望值（HK 侧已实测，你要独立复现出来）

| 项 | 期望 |
|---|---|
| gz size | `51328137` |
| gz sha256 | `4e71e21640da511c6e3e486f48ee6baab01635f0d31e5fe52b769f7b419dde46` |
| bin size | `144515234` |
| bin sha256 | `dec231543429a97910b0deea101d4c6701239c5791a1c6d38f1a2ccaf212413a` |
| `--version` 输出 | `v1.0.0` |

## 步骤

1. 下载 gz，`gzip -t` 校验，`sha256sum` 比对期望值。
2. `gzip -dc` 解压出二进制，`chmod +x`，比对 bin sha256 与大小。
3. 跑 `./new-api --version`，记录输出首行（应为 `v1.0.0`）。
4. 统计补丁标记（二进制里是纯文本，用 `grep -a -o -F '<marker>' <bin> | wc -l` 数**出现次数**，不要用 `grep -c`）：
   - `reapplyEmptyResponseRefund` = 1
   - `MarkUserSubscriptionsExhausted` = 1
   - `upstreamHungWithoutFirstByte` = 1
   - `v71-key-level-recovery` = 2
   - `免单` = 3
   - `next_reset_time = 0 AND amount_total > 0` = 2
   - `空回复拦截重试` = 1
   - `/music/generations` = 2
   - `LocalError` = 1
5. 读内嵌 Go 版本：`grep -a -o -m1 'go1\.[0-9]*\.[0-9]*' <bin>`，记录实际值（预期 go1.26.12）。
6. 启动独立 SQLite 实例（端口别用 3000，如 3123）：确认无 FATAL/panic；`/api/status` 的 `data.version` = `v1.0.0`；首页 200；无 token `/v1/models` = 401。
7. **默认中文验证**：`/` 返回的 HTML 应含 `lang="zh-CN"`；注册一个新用户后查 SQLite `users.setting` JSON，应含 `"language":"zhCN"`。
8. **relay 全链路 + 空回复免单**：起本地 mock 上游，注册管理员、建渠道/令牌，通过 `POST /v1/chat/completions`：
   - 正常非流式请求：quota 非零、无 refund 标记；
   - 空回复非流式请求（HTTP 200 + `content:""` + completion=0）：logs 中 `other` 含 `empty_response_refund` 且 `quota=0`；
   - 记录原始证据（SQL 查询输出片段）。
9. **v71 行为台架（回归）**：多 key 渠道 4 种 key 状态（启用/自动禁用+200 恢复/自动禁用+429 不恢复/人工禁用不动），等定时任务（1 分钟间隔，15–90s）后报 P1–P6 判定。
10. **task 本地拒绝不误杀渠道（上游 #8807，本版起为官方自带）**：造一个 `quota=0` 用户 + auto_ban=1 的 task 渠道，向 `/v1/videos`（模型 `sora-2` 之类）发请求 → 应得 403 `insufficient_user_quota`，且该渠道 `channels.status` 保持 1、`abilities.enabled` 保持 1；再用一个有钱用户的请求打一个会返回 403 的 mock（如 `badkey`）→ 渠道应被自动禁用（status=3）。

## 回执要求

按总线约定把 REC 写回（`receipts/T-MUSE-V100VERIFY01.rec` + `.json`），`nonce=NONCE-MUSE-V100VERIFY01-20270101`。
回执正文请**逐条列出**实测值，不要只说 PASS/FAIL。

**如果某一项你没能真跑出来（缺依赖、超时、端口冲突等），请如实写"未完成 + 原因"，不要填一个看起来合理的数值。**

## 环境提示

- 沙箱无 docker、无 go，只有单文件二进制这条路。
- 端口别用 3000（可能被占）。
- 注意：v1.0.0 仍带官方「无输出失败不扣费」渠道选项（默认关闭），本测试不要开启它。
- v1.0.0 相对 rc.53 有加列迁移（top_ups 3 列 + two_fas 1 列），空 SQLite 启动会自建全表，无需担心。
