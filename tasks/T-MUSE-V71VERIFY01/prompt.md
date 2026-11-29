# 任务 T-MUSE-V71VERIFY01：new-api rc.52 + v71（多 key 逐 key 自愈）产物独立验收

你是 Muse 沙箱里的独立验收方。请**亲自下载、亲自复算、亲自跑台架**，不要只读说明就下结论。
全程只走 HTTPS 出站，不要试图入站。禁止编造任何数值：每个字段都必须来自你实际执行的命令输出。

## 交付物

- GitHub Release（公开库，匿名可下）：
  `https://github.com/1432151545/newapi-artifacts/releases/download/v71-rc52-20261130/new-api-rc52-v71.gz`
- 回执里请记录：你实际下载到的 **gz 大小 / gz sha256 / 解压后 bin 大小 / bin sha256 / `--version` 输出**。

## 期望值（HK 侧已实测，你要独立复现出来）

| 项 | 期望 |
|---|---|
| gz size | `50974890` |
| gz sha256 | `28815085ca7b478494e5d90495d208318669430055384310d4883677f53e3a26` |
| bin size | `143642786` |
| bin sha256 | `366da1e20e3d3363a96b6c7a1f2edeea4a2d5db3dd5ac3c275425cc3e5d3bca7` |
| `--version` 输出 | `v1.0.0-rc.52` |

## 步骤

1. 下载 gz，`gzip -t` 校验，`sha256sum` 比对期望值。
2. `gzip -dc` 解压出二进制，`chmod +x`，比对 bin sha256 与大小。
3. 跑 `./new-api --version`，记录输出首行。
4. 统计补丁标记（二进制里是纯文本，可直接 grep）：
   `grep -a -o -F 'v71-key-level-recovery' <bin> | wc -l`
   期望 **4**（4 处插入）。注意用 `grep -a -o -F ... | wc -l` 数**出现次数**，不要用 `grep -c`（它数的是匹配行数）。
   同时统计这三个既有标记，各期望 **≥1**：
   `reapplyEmptyResponseRefund`、`MarkUserSubscriptionsExhausted`、`upstreamHungWithoutFirstByte`
5. 读内嵌 Go 版本：`grep -a -o -m1 'go1\.[0-9]*\.[0-9]*' <bin>`，记录实际值（不预设）。
6. **行为台架（核心）**：这是本补丁的意义所在，必须真跑。
   在沙箱里用该二进制起一个实例（SQLite，**端口不要用 3000**，用 3123 之类空闲端口），并起一个 mock OpenAI 上游，构造一条多 key 渠道，覆盖 4 种 key 状态：

   | key 位 | 状态 | mock 对它的响应 | 预期结果 |
   |---|---|---|---|
   | index0 | 正常启用 | 200 | 保持启用 |
   | index1 | 自动禁用(3) | **429** | 探测失败 → **仍保持 3**（不能误恢复） |
   | index2 | 人工禁用(2) | 200 | **仍保持 2**（绝不触碰人工禁用） |
   | index3 | 自动禁用(3) | 200 | **恢复为启用**（从禁用表消失） |

   渠道本身 `status=1`（启用），`auto_ban=1`。配置项需置为：
   - `AutomaticDisableChannelEnabled=true`、`AutomaticEnableChannelEnabled=true`
   - `AutomaticDisableStatusCodes=401,403,429,503`
   - `monitor_setting.auto_test_channel_enabled=true`
   - `monitor_setting.channel_test_mode=passive_recovery`
   - `monitor_setting.auto_test_channel_minutes=1`
   - `ChannelDisableThreshold=999999`（防止整条渠道被自动禁掉，干扰判断）
   - `ModelRatio` / `CompletionRatio` 要包含你用的测试模型名（否则报 `model_price_error`）

   然后等定时任务跑（1 分钟间隔，通常 15–90 秒内触发），观测 `channels.channel_info` 里的 `multi_key_status_list` 变化。

   **必须报出 6 条判定**（每条形如 `P1 PASS/FAIL + 实测值`）：
   - P1 `channel_test` 任务执行完成，且 result 里 `enabled >= 1`
   - P2 index3 已从 `multi_key_status_list` 消失（恢复）
   - P3 index1 仍为 `3`（探测失败不恢复）
   - P4 index2 仍为 `2`（人工禁用不动）
   - P5 渠道 `status` 始终 `= 1`
   - P6 服务日志出现 `v71-key-level-recovery` 且含 `restored auto-disabled multi-key index=3`

7. **回归台架（不能把老功能改坏）**：另起一个干净数据目录，播种一条渠道 `status=3`、4 个 key **全部**自动禁用(3)、mock 全 200。
   预期：渠道 `status` 从 `3` 恢复为 `1`，且至少一个 key 从禁用表消失；日志无 `panic`/`FATAL`。
   报 R1/R2/R3 三条判定。

## 回执要求

按总线约定把 REC 写回（`receipts/T-MUSE-V71VERIFY01.rec` + `.json`），`nonce=NONCE-MUSE-V71VERIFY01-20261130`。

回执正文请**逐条列出**上述实测值，不要只说 PASS/FAIL：
- 下载与哈希四项（gz size/sha、bin size/sha）、`--version` 内容
- 4 个补丁标记的实际计数
- 内嵌 Go 版本
- P1–P6 每条的实际观测值
- R1–R3 每条的实际观测值

**如果某一项你没能真跑出来（缺依赖、超时、端口冲突等），请如实写"未完成 + 原因"，不要填一个看起来合理的数值。**
如实报告失败比报假通过有价值得多。

## 环境提示

- 沙箱无 docker、无 go，只有单文件二进制这条路，正合本任务。
- 端口别用 3000（可能被占）。
- 若 `--version` 因为需要 `--port` 等参数而报错，用 `./new-api --version` 单独跑，别带其他参数。
