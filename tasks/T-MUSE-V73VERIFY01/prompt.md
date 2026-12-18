# 任务 T-MUSE-V73VERIFY01：new-api rc.53 + v73 产物独立验收

你是 Muse 沙箱里的独立验收方。请**亲自下载、亲自复算、亲自跑台架**，不要只读说明就下结论。
全程只走 HTTPS 出站，不要试图入站。禁止编造任何数值：每个字段都必须来自你实际执行的命令输出。

## 交付物

- GitHub Release（公开库，匿名可下）：
  `https://github.com/1432151545/newapi-artifacts/releases/download/v73-rc53-20261218/new-api-rc53-v73.gz`
- 回执里请记录：你实际下载到的 **gz 大小 / gz sha256 / 解压后 bin 大小 / bin sha256 / `--version` 输出**。

## 期望值（HK 侧已实测，你要独立复现出来）

| 项 | 期望 |
|---|---|
| gz size | `51099313` |
| gz sha256 | `5720241eaf648c9e859de786209d31bd88e0e722e39507e1092020ba7406d094` |
| bin size | `143941794` |
| bin sha256 | `7851dd78d34a01bec0e4f818ce8a30ce84a1dccb931ecf4b8849f15ae07d80ec` |
| `--version` 输出 | `v1.0.0-rc.53` |

## 步骤

1. 下载 gz，`gzip -t` 校验，`sha256sum` 比对期望值。
2. `gzip -dc` 解压出二进制，`chmod +x`，比对 bin sha256 与大小。
3. 跑 `./new-api --version`，记录输出首行。
4. 统计补丁标记（二进制里是纯文本，用 `grep -a -o -F '<marker>' <bin> | wc -l` 数**出现次数**，不要用 `grep -c`）：
   - `reapplyEmptyResponseRefund` = 1
   - `MarkUserSubscriptionsExhausted` = 1
   - `upstreamHungWithoutFirstByte` = 1
   - `v71-key-level-recovery` = 2
   - `免单` = 3
   - `next_reset_time = 0 AND amount_total > 0` = 2
5. 读内嵌 Go 版本：`grep -a -o -m1 'go1\.[0-9]*\.[0-9]*' <bin>`，记录实际值（预期 go1.26.12）。
6. 启动独立 SQLite 实例（端口别用 3000，如 3123）：确认无 FATAL/panic；`/api/status` 的 `data.version` = `v1.0.0-rc.53`；首页 200；无 token `/v1/models` = 401。
7. **默认中文验证**：`/` 返回的 HTML 应含 `lang="zh-CN"`；注册一个新用户后查 SQLite `users.setting` JSON，应含 `"language":"zhCN"`。
8. **relay 全链路 + 空回复免单**（同 v70 的做法）：起本地 mock 上游，注册管理员、建渠道/令牌，通过 `POST /v1/chat/completions`：
   - 正常非流式请求：quota 非零、无 refund 标记；
   - 空回复非流式请求（HTTP 200 + `content:""` + completion=0）：logs 中 `other` 含 `empty_response_refund` 且 `quota=0`；
   - 记录原始证据（SQL 查询输出片段）。
9. **v71 行为台架（回归）**：多 key 渠道 4 种 key 状态（启用/自动禁用+200 恢复/自动禁用+429 不恢复/人工禁用不动），等定时任务（1 分钟间隔，15–90s）后报 P1–P6 判定。
10. **可选（有点难，做不到如实写未完成）**：验证 task 型接口余额不足不再打挂渠道（quota=0 用户打 `/v1/videos` → 403 且 channel.status 仍 1）。

## 回执要求

按总线约定把 REC 写回（`receipts/T-MUSE-V73VERIFY01.rec` + `.json`），`nonce=NONCE-MUSE-V73VERIFY01-20261218`。
回执正文请**逐条列出**实测值，不要只说 PASS/FAIL。

**如果某一项你没能真跑出来（缺依赖、超时、端口冲突等），请如实写"未完成 + 原因"，不要填一个看起来合理的数值。**

## 环境提示

- 沙箱无 docker、无 go，只有单文件二进制这条路。
- 端口别用 3000（可能被占）。
- 若 `--version` 需要 `--port` 等参数报错，用 `./new-api --version` 单独跑。
- 注意：rc.53 默认新增了官方「无输出失败不扣费」渠道选项（默认关闭），本测试不要开启它。
