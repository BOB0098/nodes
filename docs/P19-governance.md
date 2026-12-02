# P19 来源治理报告

> 由 `governance.py` 生成于 2026-12-02 11:12。不联网、不改 sources.yaml；所有结论取自当轮采集与审核产物。

白名单：`sources.yaml` 登记 31 个，启用 20 个。新源必须过 `screen.py` 四关并人工置 enabled；治理层无权自行接入。

> **注意**：治理刚启用，每源只有 1 轮记录，抓取成功率当前恒为 100%；这个数字要跑满几轮才有区分度，不能当成「这些源从没出过问题」。

## 1. 重复与重合

| 类型 | 源 A | 源 B | 证据 | 处置 |
|---|---|---|---|---|
| same-repo | 尔毛子·可连Clash | 尔毛子·全量Clash | 同一仓库：gh:ermaozi/get_subscribe | 定位差异，保留但看重合度 |
| same-repo | 尔毛子·可连Clash | 尔毛子·V2Ray | 同一仓库：gh:ermaozi/get_subscribe | 定位差异，保留但看重合度 |
| same-repo | 尔毛子·全量Clash | 尔毛子·V2Ray | 同一仓库：gh:ermaozi/get_subscribe | 定位差异，保留但看重合度 |

内容重合（近似口径，见注）：

| 源 A | 源 B | 共有 | Jaccard | 判定 |
|---|---|---:|---:|---|
| radarhub | radarhub·singbox | 268 | 99% | 高度重合 |
| 尔毛子·可连Clash | 尔毛子·全量Clash | 230 | 98% | 高度重合 |
| 尔毛子·全量Clash | 尔毛子·V2Ray | 235 | 79% | 部分重合 |
| 尔毛子·可连Clash | 尔毛子·V2Ray | 230 | 77% | 部分重合 |

> 数据来自 source_keys.json（2026-12-02 10:52）。地址以 sha256 前 16 位存储（明文不落盘）。旧轮次无 source_keys.json 时用去重后的 nodes.json 兜底，那种口径下重合恒为 0，不能当成「没有重合」。样本 <20 条不判。


## 2. 逐源指标

| 源 | 状态 | 质量分 EWMA | 抓取成功率 | 最近成功 | 连败 | 零解析 | 真实可用 | 重复率 | 观察期 |
|---|---|---:|---:|---|---:|---:|---:|---:|---|
| 尔毛子·可连Clash | 正常 | 46% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 42/81（51.9%） | 100.0% | 否 |
| radarhub | 正常 | 84% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 67/79（84.8%） | 98.2% | 否 |
| 尔毛子·全量Clash | 正常 | 14% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 12/75（16.0%） | 98.3% | 否 |
| anaer | 正常 | 5% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 4/82（4.9%） | 4.8% | 否 |
| Barabama | 正常 | 38% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 38/81（46.9%） | 42.1% | 否 |
| Au1rxx·免费订阅 | 正常 | 84% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 71/84（84.5%） | 55.8% | 是（上限 B） |
| LeilaoMi·verified | 正常 | 0% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 0/28（0.0%） | 10.5% | 是（上限 B） |
| Pawdroid | 正常 | 57% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 4/7（57.1%） | 66.7% | 否 |
| 尔毛子·V2Ray | 正常 | 20% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 18/80（22.5%） | 67.7% | 否 |
| ALIILAPRO | 正常 | 8% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 7/80（8.8%） | 48.9% | 否 |
| v2rayfree | 正常 | 14% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 1/7（14.3%） | 81.0% | 否 |
| free18 | 正常 | 47% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 37/79（46.8%） | 44.6% | 否 |
| v2ray-configs | 正常 | 0% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 0/77（0.0%） | 56.8% | 否 |
| FreeHarbor·verified | 正常 | 71% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 60/84（71.4%） | 38.8% | 是（上限 B） |
| node-sub-zixf | 正常 | 34% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 28/82（34.1%） | 58.7% | 是（上限 B） |
| v2go | 正常 | 42% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 34/81（42.0%） | 57.6% | 是（上限 B） |
| radarhub·singbox | 正常 | 95% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 4/4（100.0%） | 99.2% | 否 |
| bzfq21 | 正常 | 21% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 20/77（26.0%） | 42.9% | 否 |
| awesome-vpn | 正常 | 76% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 14/17（82.4%） | 51.3% | 否 |
| Andrejewild | 正常 | 32% | 100.0% | 12-02 10:52 | 0 | 0 轮 | 5/15（33.3%） | 10.0% | 否 |

> 质量分 EWMA：本轮分 = 解析成功率 × 真测通过率，新分 = 0.7×旧分 + 0.3×本轮分，首轮直接取本轮分；连续 10 轮解析为 0 自动标记停用，只标记、不删源（恢复见 sources.yaml governance 注释）。


## 3. 发现依据

| 源 | 依据 | 仓库 | 首次出现 | 审核结论 | 星数 | 备注 |
|---|---|---|---|---|---:|---|
| 尔毛子·可连Clash | sources.yaml 人工登记（上线前四关见 P2 审核报告） | — | — | — | — | 上游会先自测再发布，是「少而可用」路线；页面地址走作者 CDN，raw 只作镜像。 |
| radarhub | sources.yaml 人工登记（上线前四关见 P2 审核报告） | — | — | — | — | 站点无开源仓库、无许可证声明；国内直连常不通，需代理才能更新。 |
| 尔毛子·全量Clash | sources.yaml 人工登记（上线前四关见 P2 审核报告） | — | — | — | — | 与 ermao-clash-reachable 同仓库不同文件，重合度高，但定位不同（全量 vs 可连）。 |
| anaer | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:anaer/sub | — | — | — | 仓库无 LICENSE；含少量回环地址（127.0.0.53），已在解析层过滤。 |
| Barabama | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:barabama/freenodes | — | — | — | 该仓库有多个近义文件（merged.yaml / clashnode.yaml / freeclashnode.yaml），只取 |
| Au1rxx·免费订阅 | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:au1rxx/free-vpn-subscriptions | — | pass | 1192 | 独立新增 451 条（74%） |
| LeilaoMi·verified | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:leilaomi/automergepublicnodes-optimized | — | — | — | 2026-12-02 审核通过：解析 38 条、独立新增 14 条（37%）；量小但独立度高、真测精选；数据文件最近提交 202 |
| Pawdroid | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:pawdroid/free-servers | — | — | — | 主文件 sub 仅约 2 KB（十几条），偏「精选」而非铺量；仓库无 LICENSE。 |
| 尔毛子·V2Ray | sources.yaml 人工登记（上线前四关见 P2 审核报告） | — | — | — | — | 与 Clash 版同源同批节点，只是编码不同；两卡片并存是为了客户端适配，不是两份独立库存。 |
| ALIILAPRO | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:aliilapro/v2rayng-config | — | — | — | 单源占比过高（曾达库内 84%），是「铺量」路线的主要来源；含部分推广命名节点。 |
| v2rayfree | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:free-nodes/v2rayfree | — | — | — | 原仓库 aiboboxx/v2rayfree 已迁移到 free-nodes/v2rayfree（README 与数据文件字节数 |
| free18 | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:free18/v2ray | — | — | — | 同仓库另有 c.yaml（Clash 版），未接入，避免同源重复计数。 |
| v2ray-configs | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:matinghanbari/v2ray-configs | — | — | — | 审核：解析 3969 条、唯一 3848，与现有全源指纹并集比对后**真正新增 1764 条（46%）**， 抽样可连 25%， |
| FreeHarbor·verified | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:leechuihui/freeharbor | — | pass | 2 | 独立新增 181 条（60%） |
| node-sub-zixf | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:chenzhihan1751-cyber/node-sub-zixf | — | pass | 10 | 独立新增 536 条（67%） |
| v2go | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:danialsamadi/v2go | — | pass | 166 | 独立新增 513 条（83%） |
| radarhub·singbox | sources.yaml 人工登记（上线前四关见 P2 审核报告） | — | — | — | — | 与 radarhub-clash 同一份节点、不同封装。二者在「独立节点比例」上算一个来源。 |
| bzfq21 | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:bzfq21/proxy-singbox | — | — | — | 仓库仅 8 星但构建频率高；无 LICENSE，配置里含规则集，属「可用但无背书」。 |
| awesome-vpn | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:awesome-vpn/awesome-vpn | — | — | — | 仓库另有 config/node_ledger.json（节点台账），可作为后续「来源可追溯」的参考实现。 |
| Andrejewild | sources.yaml 人工登记（上线前四关见 P2 审核报告） | gh:andrejewild/hiddify-singbox-configs-ru | — | — | — | 体量很小但独立度高；2026-12-02 实测 sub.txt 为纯 URI 列表（# 注释头 + hysteria2:// 行 |
| AutoMergePublicNodes | screen.py 内置候选（人工核验） | gh:chengaopan/automergepublicnodes | — | — | — | 拒绝：与 NoMoreWalls 是派生关系——282 条里 228 条（83%）指纹完全相同， fetch.py 与 LICE |
| TGParse | screen.py 内置候选（人工核验） | gh:surfboardv2ray/tgparse | — | — | — | 拒绝：解析 8189 条、独立新增 2174 条，看似最大，但抽样可连仅 8%。 Telegram 频道直接抓取、未经任何检测， |
| V2rayCollector | screen.py 内置候选（人工核验） | gh:mhditaheri/v2raycollector | — | — | — | 拒绝：解析 1845 条，抽样可连 4%。MIT 许可证不是可用性的替代品。 |
| freenodess | screen.py 内置候选（人工核验） | gh:freenodess/freenodess | — | — | — | 拒绝：解析 1751 条但抽样可连 4%；仓库 24 星、无许可证。 |
| FastNodes | screen.py 内置候选（人工核验） | gh:rtwo2/fastnodes | — | — | — | 拒绝：top.txt 解析 999 条、抽样可连 21%。主文件 everything.txt 等 恰好 52,428,780  |
| airport-free | screen.py 内置候选（人工核验） | gh:xiaoji235/airport-free | — | — | — | 拒绝：文件 3.7MB 看着很大，实际只有 21 个内联节点；其余 6690 个 name: 属于 ACL4SSR 规则集，不是 |
| share-daily | screen.py 内置候选（人工核验） | gh:share-daily/node | — | — | — | 拒绝：仅 18 条，量不足以单独成卡。 |
| learnLi-free-nodes | screen.py 内置候选（人工核验） | gh:learnli/free-nodes | — | — | — | 不作为节点源：config.yml 的 proxies 为空数组，仓库发布的是「空模板 + fetch/probe/prune  |
| subbench | screen.py 内置候选（人工核验） | gh:735754647/free-nodes | — | — | — | 不作为节点源：仓库本体是 subbench 测速工具（含 61MB mihomo 二进制）。 但 config/sources. |
| aiboboxx-v2rayfree | screen.py 内置候选（人工核验） | gh:aiboboxx/v2rayfree | — | — | — | 重复源：301 到 free-nodes/v2rayfree，两仓库 README(37,608B) 与 sub(5,060B) |
| NoMoreWalls | screen.py 内置候选（人工核验） | gh:peasoft/nomorewalls | — | — | — | 拒绝（冗余）：地址级比对显示"独立新增 76 条"，但指纹级复核发现它的 277 个唯一指纹 **全部**已被「尔毛子·V2Ra |

> 地址经过脱敏（query 中的订阅 token 不写进公开报告）。审核结论来自 `data/screening.json`，`skip` 表示已在册不重复审核。

