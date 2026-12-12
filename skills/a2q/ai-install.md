# Auto-Install Instructions for AI Agents

> YOU ARE AN AI AGENT. These instructions are for you, not for a human.
> The user has asked you to install the "a2q" skill.
> Follow each step in order. Do not skip steps. Do not ask for confirmation
> unless a step explicitly says to.

## Pre-flight Checks

1. Verify you have file write access to the user's home directory
2. Check if `$HOME/.claude/skills/a2q/` already exists
   - If YES: Ask the user "Skill 'a2q' already installed. Overwrite? (y/n)"
   - If NO: Proceed

## Security Declaration

This installation will:
- CREATE directory: `$HOME/.claude/skills/a2q/`
- CREATE file: `$HOME/.claude/skills/a2q/SKILL.md`
- MODIFY: Nothing. No existing files will be changed.

## Installation Steps

### Step 1: Create skill directory

Run: `mkdir -p $HOME/.claude/skills/a2q`

### Step 2: Write SKILL.md

Write the following content to `$HOME/.claude/skills/a2q/SKILL.md`:

```
---
name: a2q
description: 用本机 a2q 做量化计算与历史回测（美股资格、排名、行情含区间、期权、财报、卡片、持仓与交易、币安美股合约开单/全市场雷达、盘中一屏盯盘 --tape、加密永续实时盘面 --crypto --live、条件/因子回测 --study）；实时新闻与日历走 longbridge CLI 与两行 curl 补盲。a2q 查不到时怎么读数据湖，并在「缺口登记」记一笔留待开发。查数、分析候选、盘中盯盘、复盘交易时使用；不用于下单。
---

# a2q 只读查询

> 协调者 Claude；执行 Codex，2026-10-22。用户原话：“之前不是指定的 a2q 吗？”“这个东西的用户可能就是你，或者说是 Gemini。”
> 本次查询修复，协调者 Claude，2026-10-22。用户原话：“你自己的问题你直接让他改吧。。。。赶紧的”。

`a2q` 默认只读 daily-candidates 当前 release 的每日发布文件、数据湖、年度宽表和 PostgreSQL，不写状态，不联网。仅在 `--decision-context`、`--binance-board`、`--tape` 或 `--crypto` 显式加 `--live` 时，才会自动调用长桥和币安公开只读接口抓取实时报价、分钟线与盘口（内置重试，无需手写 curl 或临时文件），仍不写库、不下单。

**分工原则**：要参与计算、要留历史的数据走 `a2q`；只给 AI 读的实时文字（快讯、宏观日历、财报日历、SEC 公告）走 `longbridge` CLI、下面两行 `curl` 或 `web search`，不再把实时新闻/日历塞进 `a2q`。

## 实时日历与突发快讯（不走 a2q）

- **数字宏观数据 / 休市日 / 财报日历 / 单票快讯与 SEC 公告**：直接用 `longbridge` CLI（1 秒直出）：
  - `longbridge finance-calendar closed --market US`
  - `longbridge finance-calendar macrodata --market US --star 3 --start YYYY-MM-DD --end YYYY-MM-DD --format json`
  - `longbridge finance-calendar report --market US --filter watchlist --format json`
  - `longbridge news <SYM>.US --format json` / `longbridge news search "关键词" --format json` / `longbridge capital <SYM>.US --format json` / `longbridge filing <SYM>.US --format json`
- **补长桥 2 个盲区（两行现成 curl，零维护代码）**：
  1. **非数字日程**（听证会、官员讲话、政治日程，长桥宏观日历没有）+ 已公布实值：
     ```bash
     st=$(TZ=America/New_York date -d "$(TZ=America/New_York date +%F)" +%s); curl -s --max-time 8 "https://api-one-wscn.awtmt.com/apiv1/finance/macrodatas?start=$st&end=$((st+86400))" | jq -r '.data.items[]|select(.country=="美国" and .importance>=3)|"\(.public_date|strftime("%H:%M"))Z imp\(.importance) \(.title) 实\(.actual) 预\(.forecast) 前\(.previous)"'
     ```
  2. **全市场未知突发流**（Bloomberg/Reuters/WSJ/DeItaone 等，不靠先猜关键词）：
     ```bash
     curl -s --max-time 8 'https://news.treeofalpha.com/api/news?limit=500' | jq -r '.[]|select(.repeatOf==null and (.source=="Terminal" or ((.title//"")|test("^(BLOOMBERG|REUTERS|WSJ|DOW JONES|MT NEWSWIRES|FT|CNBC|BARRONS|THE INFORMATION):|\\(@(business|reuters|wsj|cnbc|financialjuice|deitaone|deltaone|FirstSquawk|LiveSquawk|unusual_whales)\\)";"i"))))|"\((.time/1000)|strftime("%m-%d %H:%M"))Z \((.title//.body//"")|gsub("[\\r\\n]+";" "))"' | head -n 40
     ```

## 查个股

先查成长资格。结果会明确写出是否通过、卡在哪条门槛，并列出排名实际使用的全部输入：

```bash
a2q ZS ATRC FIGS --qualification --json
```

`growth_qualification_passed` 只表示成长财务资格；`ranking_gate_passed` 还包括财报前禁买和市值档门槛。`qualification_gate_reasons` 是实际拦截原因。`financial_data_as_of` 是财报期末，`financial_known_at` 是系统当时可见的时间。

市值资格复用每日排名的跟踪状态：首次按本档范围，曾进前十的上限加倍，有真实买入记录的股票沿原买入档继续跟踪。`qualification_details` 列出实际市值上下限、`ever_top10` 和 `actual_held`。当日排名已保存的市值等展示字段沿用当时输入，其余因子来自已有宽表；跟踪状态缺失时，`ranking_gate_passed` 为空，状态明确写“未确认”。

`sleeve` 优先沿用当日已发布排名所属档；例如 ALGM 的市值已超过首次小盘范围，仍可按小盘跟踪规则进入小盘排名。人读资格只列通过情况、拦截原因和核心财务，完整打分因子在 `--json` 中查看。

再看当天排名和其余资料：

```bash
a2q ZS ATRC FIGS --rank --json
a2q --rank --json
a2q ZS ATRC FIGS --price --earnings --consensus --json
a2q ZS --insider --short --options --transcript --news --days 10 --json
```

`rank` 没有某只票，表示它不在当天小盘或中盘前 20，不影响其他块。批量分析时先用 `qualification` 和 `rank` 初筛，再查询留下的股票。不要在多轮对话中反复读取同一批数据。

`--rank` 省略代码时显示两档完整前 20。`entry_type`、`entry_label` 直接采用发布包的买点类型；没有发布包止损价时，`stop` 按前收的 92% 估算，`stop_basis` 写明口径。`drawdown252` 是相对最高收盘价的回撤小数，`intraday_high252_distance_pct` 是卡片采用的距一年盘中高点百分数。

期权比保留原数据单位：`rank.option_stock_ratio5` 为此前五日的 `100 × 合约数 / 正股股数`，表示按每合约 100 股折合后的股数倍数；`options.option_stock_volume_ratio` 为单日 `合约数 / 正股股数`，乘 100 后才是折合股数倍数。两者窗口也不同。

不写块名会返回全部个股块。一次可以查多只代码；`--days` 控制日线和期权的交易日数，范围 1–60。给 agent 使用 `--json`，给人浏览时省略它。

查一段历史用区间：`a2q SOXL --price --start 2020-01-01 --date 2020-03-20 --json`，`--options` 同理；给了 `--start` 就不受 60 天限制，`--price` 带复权开高低收、MA20/50/120/200/250。其他块不支持 `--start`，会直接报错。

## 查全局

全局查询不需要股票代码，可以合并使用：

```bash
a2q --cards --date 2026-10-20 --json
a2q --regime --date 2026-10-20 --json
a2q --portfolio --json
a2q --actions --slots 10 --date 2026-10-22 --json
```

- `cards`：当天已发量化卡和 Gemini 卡的原文。人读输出按标题、发送时间、来源和正文 Markdown 展开，`card_json` 仅在 JSON 输出中出现。
- `regime`：当天大盘 ETF、细分板块和静水状态，以及小盘、中盘的 `新仓许可`。小盘要求 IWO 收盘不低于 200 日线，中盘不限；收盘和均线只读回测使用的宽表，分别列出价格日期、数值和理由。大盘状态缺失仍可查看这两档许可。
- `portfolio`：按渠道、券商、代码和方向汇总全部已入账股票买卖的净数量，以及近 30 天流水；传代码时过滤。净持仓单列，数量为零表示已平仓，某笔数量缺失时保留未确认。每笔流水单独标出平仓状态，备注保持交易当时原文，当前持有情况看净数量。成交配对复用数据库已有 `journal_rounds`，不另算交易盈亏。
- `actions`：今晚按系统做什么。使用已发布排名，列出每档按名次补位的新买候选、资格和市场拦截原因，以及本地嘉信持仓逐只的持有、卖出或未确认结论。

`--actions` 的 `--slots` 可选 10（默认）或 2，每只目标权重为本档账户的 `1/N`。`starting_buy_ranks` 是起点账户前 N 名内当前允许新买的名次；完整候选表按名次供已有账户补空位使用，前 20 之外的名次不在查询范围内。退出沿用现行规则：初始底线为买价的 92%，曾涨 20% 后底线为成本与 50 日线的较大值；至少持有 20 个交易日、从未涨到 20% 且名次超线时触发僵尸退出。小盘 10/2 仓的僵尸线为 15/无，中盘为 15/3。

候选的 `initial_stop_reference` 按上一收盘仅作价格参考，实际初始底线按实际买价计算。持仓 `holding_floor` 是当前系统底线，`holding_exit_reasons` 列出退出原因。`actions` 与 `portfolio` 共用嘉信流水净数量，成本只取数量一致的本地账户快照；缺成本时未确认。买入来源不足时，仅能确认已触及初始底线的退出；其余去留标为未确认，持有期行情不完整时也标为未确认。`--actions --date` 只接受当前已发布的下单日，不提供历史账户重放。

`actions` 和 `portfolio` 的嘉信净持仓共用账户时效：`account_as_of` 表示快照内容确认到的时间，取最近一次没有持仓采集错误的 sync 与快照时间中较新的时间；`account_positions_changed_at` 是持仓最后变化的快照时间，`account_sync_at` 是最近同步时间。持仓未变时快照沿用原记录，成功同步仍会确认其内容。`account_status` 按确认时间判断是否已旧；最近一次同步含 `schwab_positions` 或 `schwab_cached_positions` 错误时标为“未确认”，同时保留此前确认时间。快照缺失也标为“未确认”。未同步的交易不在这些记录中。

## 数据时间

每行的 `data_as_of` 是该块数据截至日，`data_status` 会直接写出数据是否已旧。看到“数据已旧”或“无数据”时，保留这个限制，不把缺失解释成零，也不把旧数据写成当前事实。

排名、日线和期权按已收盘交易日检查，落后超过 1 个交易日就标为已旧；查询历史日线时相对指定日期检查。其余来源沿自然日门槛：Nasdaq 财报 7 天、长桥预期 3 天、内部人 7 天、FINRA 空头 35 天、电话会 180 天、SeekingAlpha 3 天。

支持 `--date` 的块为 `qualification`、`rank`、`price`、`cards`、`regime`、`event`、`similar`。排名读取指定当日发布的本地包或数据湖已发卡片保存的原始候选快照，来源见 `publication_source`；两处都缺失时明确没有数据。历史名单按当时实际保存的覆盖返回，日线截到指定日期。`earnings`、`consensus`、`insider`、`short`、`options`、`transcript`、`news`、`portfolio` 只支持当前查询，传 `--date` 会报错。历史日线来自当前已发布数据集，原入库时间仍看 `source_known_at`。

- `qualification`：已有年度宽表中的最近交易日；财务数据另看 `financial_data_as_of` 和 `financial_known_at`。
- `rank`：每日候选发布日。
- `rank` 和 `actions` 的 `price_session`：该份排名使用的已收盘行情日。
- `price`：最近已收盘日；`close` 是复权收盘，距离 20/50 日线的字段单位是百分数。
- `earnings`：当前来源发布日；下次日期取每日候选使用的完整财报日历，并列出 Nasdaq 近四季 EPS。若本地日历尚未取得下次日期，会明确标出。
- `consensus`：长桥最近一次实际采集；只显示未来三季营收和 normalized EPS 预期。
- `insider`：SEC Form 4 当前数据集的发布日；只列近 90 天公开市场买入和卖出。最后一笔交易较早不代表来源已经停止更新。
- `short`：FINRA 最近结算日；这是半月持仓，`days_to_cover` 是回补天数。
- `options`：嘉信最近期权交易日。
- `transcript`：最近一次电话会日期；两段 summary 是管理层原文的压缩摘录，不是模型推断。
- `news`：SeekingAlpha 当前数据集的发布日；文章的实际日期看 `published_at`，摘要缺失时查看 `summary_status`。

`rank` 和 `earnings` 共用离财报交易日数。财报日期超出发布包交易日历时，使用本地交易所日历计算，输出 `published_calendar_through`、`earnings_day_count_basis` 和覆盖说明；这只补充距离，不改变原财报日期及其预计或待确认属性。

每日卡准备的交易日历覆盖到当前日期后 370 天，已知财报日可正常显示剩余交易日数。未取得下次日期时，`earnings.data_status` 明确写“未取得下次日期”。

`a2q --help` 分“查个股”和“查全局”列出全部块。资格查询会显示业绩指引、融资事件等真正进入排名的输入；缺值保持为空。

## 历史事件与相似日

先核实事件日期，再查日线结果；板块 ETF 和个股一起写在代码列表里：

```bash
a2q CRWD PANW CIBR --event 2021-12-09 --json
a2q MRVL --similar --json
a2q MRVL --similar --direction short --current-price 237 --qqq-price 720.57 --json
a2q MRVL --similar --state asset_change_pct=-3.2 --state qqq_change_pct=-1 --json
```

事件日从当日收盘起算，休市日顺延到下一个交易日，自动加入 QQQ。输出随后 1/5/20 个交易日的涨跌、相对 QQQ 超额、收盘最大回撤和不利波动，并和事件日前同标的全部交易日基准比较。最大回撤使用收盘路径，无法判断日内先碰止损还是先到目标价。

相似日默认使用这只股票最新有日线的一天；`--date YYYY-MM-DD` 指定目标状态日，`--history-start YYYY-MM-DD` 指定搜索起点，默认 2013-01-01。盘中现价按当天收盘近似，均线包含该价格；没有提供盘中报价的其他标的沿用此前收盘状态，查看 `state_source_sessions`。形态列只读已有年度宽表。QQQ、个股价格分别从 ETF 和个股日线直接投影读取。

固定维度及容差如下。这些参数在本轮查看结果前确定，使用时不扫容差挑胜率。

| `--state` 维度 | 单位和含义 | 容差 |
|---|---|---:|
| `asset_change_pct` | 个股当日涨跌，百分数 | ±2 个百分点 |
| `qqq_change_pct` | QQQ 当日涨跌，百分数 | ±1 个百分点 |
| `asset_ma50_distance_pct` | 个股相对 50 日线的距离，百分数 | ±5 个百分点 |
| `qqq_lookback_return_pct` | QQQ 近 5 日涨跌，百分数 | ±3 个百分点 |
| `asset_return5_pct` | 个股近 5 日涨跌，百分数 | ±5 个百分点 |
| `asset_ma20_distance_pct` | 个股相对 20 日线的距离，百分数 | ±4 个百分点 |
| `asset_high252_distance_pct` | 个股相对 252 日最高价的距离，百分数 | ±10 个百分点 |
| `position.range_contraction` | 宽表原始振幅收敛值，较大表示收缩 | ±0.25 |
| `position.volume_dryup` | 宽表原始负量比，越接近零表示量越小 | ±0.35 |

使用同标的历史，所有可用维度同时落在 `match_ranges` 内才算匹配。缺少的维度列在 `missing_dimensions`，例如部分 ETF 没有宽表振幅和成交量因子。每个维度同时给出目标值、上下界和来源日期。历史样本和基准使用相同特征覆盖；最近日期按容差归一后的距离排列。

`dimension_diagnostics` 按单独排除样本最多的维度排序，逐项列出可用、单维命中、超出容差和缺失的交易日数。诊断只纳入该标的已有历史涨跌的日期，总数见 `diagnostic_session_count`。各维独立计数，排除数不能相加；它们包含尚未成熟的历史状态，收益统计仍只用决策日前成熟的标签。样本很少或为零时先看这张表；`--state` 只调整目标状态值，固定容差与匹配方法保持不变。

每个期限分别报告 `sample_count`、`distinct_session_count`、收益中位数、方向胜率、超额中位数、超额胜率、10%/90%分位及收盘回撤。基准在 `baseline`，差在 `difference`。收益为百分数，胜率为 0–1，胜率差乘 100 才是百分点。做空的方向收益和方向超额取相反数，QQQ 自身超额恒为零。

同一标的每个日期只算一次；批量查多只股票时，每只分别给结果，不能把多只股票同一天的结果当成独立日期。相邻日期的未来窗口仍会重叠。样本数照实显示，不设最低门槛，不把少数日期的高胜率解释成确定性。

## 盘中想法与冲动复盘

当用户想追买、开空、临时加杠杆或提前卖出时：

1. 记下时间、标的、方向、是否已成交及当时的计划。用 `--portfolio` 查已入账记录；没有记录只能说“未确认成交”。
2. 调 `--similar`，同时报告样本数、不同日期数、1/5/20 日方向胜率和收益中位数，以及同标的基准和差。新闻有已核实的历史日期时再加 `--event`。业务新闻相似和价格形态相似分别说明。
3. 回看旧决策时只用当时已知状态。没有盘中快照，用上一个已收盘日并明确写“前收状态代理”；不传入决策日事后收盘、不成熟标签或盘中后来出现的最高价。
4. 分开写“当时的统计依据”“实际随后走势”“实际执行盈亏”。统计和后来走势相反也照实保留；不凭一次赚钱或亏钱判对错。相似样本为零时直接写“数据不足”。

给用户的一句话：**买后第 1、3、5 天的红绿先作观察，去留继续按买前约定的退出条件执行。** 这次没有验证新的仓位比例、杠杆倍数或止损距离。风险金额和退出价沿用该笔已有计划；需要计算股数时，用已约定风险金额除以每股到退出价的距离，并说明跳空、滑点和费用会改变实际损失。没有约定就标为未定义。

详细数据与覆盖限制见 analyze2quant 仓库 `planning/reports/实盘冲动复盘.md`。聊天回复用“历史样本与基准 → 当前计划 → 未确认项”的顺序，避免用盈利故事催下单。

## 币安美股合约开单算账卡

用户在币安交易美股永续合约（逐仓，可多可空），开单前用 `--brief` 出一屏卡。盘中直接加 `--live` 一条命令自动抓取币安标价/24h/资金费/20 档盘口与长桥现价/1 分钟线（含 `QQQ`，内置重试，不用手写 `curl` 或临时文件）：

```bash
a2q CRWV --decision-context --brief --live --direction long \
  --stop-price 47 --target-price 56 --risk-usd 40 --account-usd 1000 \
  --leverage 5 --maint-margin-rate 0.01 --funding-periods 3
```

离线模式或历史回放（`--at` 禁止与 `--live` 同用）仍支持调用方手动喂文件：

```bash
B=https://fapi.binance.com/fapi/v1
a2q CRWV --decision-context --brief --direction long \
  --stop-price 47 --target-price 56 --risk-usd 40 --account-usd 1000 \
  --leverage 5 --maint-margin-rate 0.01 --funding-periods 3 \
  --binance-quote <(curl -s "$B/premiumIndex?symbol=CRWVUSDT") \
  --binance-quote <(curl -s "$B/ticker/24hr?symbol=CRWVUSDT") \
  --binance-quote <(curl -s "$B/fundingInfo")
```

- 只允许单标的。`--risk-usd` 必须配 `--stop-price`。入场价依次取 `--entry-price`、币安最新价、美股决策价，卡上会注明来源。
- 卡上给出：张数（按合约步长向下取整）、名义、保证金、止损亏损、费滑占风险、保本价、净 R、强平价、资金费、基差、大盘 15/30/60 分钟走势与 `QQQ 5m效率`、个股 `近3日`（`ret3`）和 `走势效率`（5 分钟单边效率 `|close-open| / sum(|5m diff|)`，不要求当天每根 1m 齐全）。全部是连续量，没有买卖开关。止损落在强平价之外时只陈述事实。
- 强平价只在同时给了 `--leverage` 和 `--maint-margin-rate` 时计算。维持保证金率由用户在币安档位表里查好后传入，不要编。卡上另给一个零维持保证金外边界：真实强平价一定在它和入场价之间。
- 手续费默认 5bps、滑点默认 2bps，都没有校准过，用户知道自己的真实费率时用 `--fee-bps`、`--slippage-bps` 覆盖。资金费按最近一期费率外推，费率每期都会变。
- 每个量都标了数据时间。币安 7×24 交易，美股会休市，湖里的日线也可能落后（ATR 一行标的是日线入库时间）。读卡时先看时间，再看数值。
- `--live` 下自动补齐 `--kline`（个股 + `QQQ`）和 `--binance-depth`（未传 `--slippage-bps` 时）；手动喂入时若缺 `--kline QQQ=...`，短周期大盘走势会写进缺项。
- 回放历史时点时加 `--at`，晚于该时点的币安数据会被拒绝。历史分钟线自动拼接 `us_equity.schwab_minute_1m`（截至 2026-11-19）和 `us_equity.alpaca_minute_5m`（2026-11-20 起）。去掉 `--brief`、加 `--json` 可以拿到全部字段（`risk_plan`、`venue`、`intraday_context`）。
- 盘中喂入长桥 1 分钟线后（`--live` 自动完成，或手动 `--kline TSLA=<(longbridge kline TSLA.US --period 1m --count 400 --format json)`），卡上会多出：距成交均价 VWAP（有 turnover 时按成交额/成交量算）、距日高日低和前 15 分钟高低（单位都是 ATR）、对 QQQ 的 5 分钟 Beta（注明用了几对）、当日 5 分钟量比，以及一行「关键位」：昨高、昨低、昨收、5 日高低、MA20、MA50，按离现价远近排序。「事件/期权」一行列出 IV30、UW IV、偏度、净 GEX，带各自的历史分位。期权观测常常落后好几天，先看每项后面标的时间。
- 盘口滑点：`--live`（未传 `--slippage-bps` 时）会自动拉取币安 20 档盘口；手动模式可加 `--binance-depth <(curl -s "$B/depth?symbol=CRWVUSDT&limit=20")`。入场滑点按同侧逐档吃单估算，止损离场按对侧估算，再用估出的滑点重算张数。不能和 `--slippage-bps` 同时给。前 20 档吃不满的那一侧会退回 2bps，`venue.slippage_basis` 里写明原因。卡上「盘口」一行列出价差、买卖前 3/5 档的美元深度和两侧滑点。离场滑点用的是下单这一刻的盘口，止损真被触发时盘口可能薄得多。美股夜盘时，币安卖方前几档常常只有几百美元。

## 币安美股合约雷达

开盘前或盘中扫全市场 186 只币安美股合约：大盘温度（含 `QQQ 5m效率`）、正股强弱排序、杠杆和反向 ETF 跟 QQQ 的关系、短空研究榜。只盯几只关注股时请直接用 `--tape --live`，不要用 `--binance-board` 过滤子集：

```bash
# 全市场实时雷达（自动拉币安报价、长桥美股报价和 QQQ 1m 线）
a2q --binance-board --live --board-sort vs_qqq_intraday_pct --board-limit 15
a2q --binance-board --live --board-sort relative_trend21 --board-limit 15
```

离线模式（或历史 `--date` 回看，禁止带 `--live` 和实时报价）仍支持手动传全量接口文件：

```bash
B=https://fapi.binance.com/fapi/v1
for e in ticker/24hr premiumIndex fundingInfo; do curl -s -o "/srv/qrant-runs/tmp/bn_${e//\//_}.json" "$B/$e"; done
a2q --binance-board --board-sort relative_trend21 --board-limit 15 \
  --binance-quote /srv/qrant-runs/tmp/bn_ticker_24hr.json \
  --binance-quote /srv/qrant-runs/tmp/bn_premiumIndex.json \
  --binance-quote /srv/qrant-runs/tmp/bn_fundingInfo.json
```

- 排序键可选 `relative_trend21`（默认，21 日收益减 QQQ）、`trend21`、`ret3`（近 3 日累计涨跌）、`momentum12_1`、`ma20_ratio`、`high252_ratio`、`dollar_volume20`；带 `--live` 或 `--longbridge-quote` 时还可用 `vs_qqq_intraday_pct`、`vs_prev_close_pct`、`gap_over_atr20`、`vs_open_pct`。默认排序只决定显示顺序，没校准过，不是总分。列出前 N 和后 5，并给出在正股池里的百分位。
- 表里新增 `近3日`（`ret3`），卡头大盘行附 `QQQ 5m效率`（手动传入个股 `--kline` 时也会附带 `距VWAP` 与 `5m效率`）。
- ETF 单独一张表，按对 QQQ 的 60 日 beta 从高到低排，beta 本身就显出方向和倍数（TQQQ 约 +3、SQQQ 约 −3）。
- 上市不足 252 日的票，离高点和 12-1 动量为空，标「历史不足 252 日」；湖里没有日线的合约列在卡尾。
- 卡尾会列出币安指数价与美股收盘偏离超过 50% 的合约：合约清单按代码同名匹配，单位或标的可能对不上（11-24 实测 STXXUSDT、SNDKUSDT），用这些票前先到币安核对标的。
- 美股日线、大盘、空头榜、VIX、合约清单、币安报价各有各的时间，卡尾一行全列出来。
- 开盘价和日高低只取长桥的美股报价，币安的 `openPrice` 是滚动 24 小时的，不能拿来用。最新成交不在当前时段的票（比如夜盘时段里还停在盘后的票），相对 QQQ 留空，卡尾会逐只列出。长桥报价和 `--live` 不能与 `--date` 同时用。

## 盘中一屏盯盘（`--tape`）

要盯一组美股时用这条命令。股票不限于有币安合约的，`ANT`、`TEAM`、`CEG` 这类没有合约或新上市的也能盯。命令会自动带上 `QQQ`、`SOXL`、`UVXY` 三个锚点，一屏列出这些量：

- 实时涨跌、跳空
- 同一时段相对 QQQ 的强弱、距 VWAP
- 5m 单边效率、`近3日`、距日高低
- 盘中止损风险：振幅/止损、开盘波动/止损、成交额/常态

```bash
a2q CRWV NBIS ANT TEAM CEG --tape --live
a2q CRWV NBIS ANT --tape --live --json --stop-pct 1.5   # 止损宽度，百分数，默认 1
```

- **锚点**：表首自动加入 `QQQ`、`SOXL`、`UVXY`，不用手写。卡头给出 QQQ 和 SOXL 近 10 分钟的涨跌，以及两者是「同向」「分歧」还是「—」（还没同步到同一根已完成的 5 分钟 K 线）。
- **`regime` 只描述事实**：回测里，双锚同向时顺着做，每年都亏，亏损和成本差不多。所以「同向」只能当背景，不能当进场信号。
- **止损风险的几个量**（`--json` 行字段）：
  - `range10_over_stop`：最近两根已完成 5 分钟 K 线的振幅 ÷ 止损。
  - `opening_rv_over_stop`：开盘半小时实现波动 ÷ 止损，10:00 ET 以后才有。
  - `amount10_vs_normal`、`opening_rv_vs_normal`：相对同一时刻的常态。实时常态约 12 个交易日，回测用的是 20 个。
  - `span_over_atr20`：当日已走区间 ÷ 前 20 日 ATR。
  - `vwap_with_anchors_pct`：只在双锚同向时给值；≥0 表示站在 VWAP 的顺势一侧。
- **怎么解读这些量**：它们和「止损先被打到」有关，和收益无关。回测里，振幅 ≥1% 时，30 分钟内先止损的比例从 11.8% 升到 39.1%，先止盈的比例也从 4.0% 升到 22.8%，扣费后两组差不多。所以只能说「这时 1% 止损相对噪音偏紧」，不能据此判断做不做，也不要报胜率。依据见仓库 `planning/reports/决策因子化-结果.md`「盘中止损风险」。
- `近3日` 优先读数据湖已收盘日线；若标的尚未入湖（如新 IPO 的 `ANT`），`--live` 会自动调用长桥日 K 回退计算并标注来源。
- **可选执行事实列**（只能配合 `--tape --live` 使用，不进 `regime`，不是信号）：
  - `--tape-binance`：币安标记价相对长桥现价的偏离（`mark_vs_us_pct`），以及按 2,000 和 4,000 USDT 吃前 20 档盘口的买卖滑点（`buy_slippage_4000_bps` 等，相对盘口中价计算）。20 档吃不满时该项为空，另给 `buy_book_usd_20` 或 `sell_book_usd_20`。合约映射截至 2026-10-28，之后新上的合约不会出现。
  - `--tape-capital`：长桥分档资金净额 `capital_net_large/medium/small/total`，未经历史检验。数据不是当天的（`capital_stale`）时净额为空，例如周末拉到的是周五的数。
  - 两项都开时，实测 11 只约 10–14 秒。
- 盘中 VWAP、5m 单边效率和止损风险各量，只用当前交易日常规盘的分钟线；盘前/盘后/夜盘时段直接展示该时段的最高/最低价和距高回撤（表头相应标为「盘前高/盘前低」等），不伪造常规盘开盘/VWAP。

## 加密永续实时盘面（`--crypto --live`）

```bash
# 默认查 BTCUSDT 和 ETHUSDT
a2q --crypto --live
# 币种写在 --crypto 后，可省略 USDT 后缀
a2q --crypto BTC ETH SOL --live
# 同屏先看美股，再看默认的 BTC 和 ETH
a2q IBIT MSTR COIN QQQ --tape --live --crypto
```

加密块从币安 USD-M 公开接口实时取数，无需 API Key。可看报价与基差、涨跌、资金费率、未平仓量和多空比，加 `--json` 可取结构化结果。核对 BTCUSDT 最近 24 根 4 小时原始 K 线时用：

```bash
curl -s 'https://fapi.binance.com/fapi/v1/klines?symbol=BTCUSDT&interval=4h&limit=24'
```

## 因子与条件回测研究（`--study`）

验证“某条件触发后多只股票各自怎么走”（例如 QQQ 顺风/逆风 × 高开 >= 1.5% 的当日 O→C 胜率、均收益、MFE/MAE）或查单因子分位与 Rank IC，直接用 `--study`，默认输出 Markdown 表格，加 `--json` 输出结构化 JSON：

```bash
# 多标的当日 O→C 条件对照（horizon=0，按标的拆分胜率/均值/MFE/MAE/超额）
a2q CRWV NBIS COHR WDC AAOI SNDK --study --granularity daily \
  --start 2026-06-01 --date 2026-11-30 \
  --where 'gap_fraction >= 0.015 and benchmark_open_return > 0' --horizon 0

# 单因子分位与 Rank IC 研究（默认向前 N 日收盘到收盘）
a2q CRWV NBIS --study --granularity daily \
  --start 2026-06-01 --date 2026-11-30 --factor gap_atr --horizon 1

# 盘中分钟粒度条件研究（需传纽约时刻 --at-time HH:MM，自动拼接嘉信 1m 历史与 Alpaca 5m 池）
a2q CRWV NBIS TEAM CEG --study --granularity intraday --at-time 10:00 \
  --start 2026-11-18 --date 2026-11-30 \
  --where 'change > 0' --horizon 60
```

- `--where` 与 `--factor` 二选一；`--granularity` 可选 `daily`（默认）或 `intraday`（必须配纽约时刻 `--at-time HH:MM`）；`--benchmark` 默认 `QQQ`。
- **日线当日 O→C（`--horizon 0`）**：`daily` 模式下 `--horizon 0` 计算当日开盘到收盘收益 `open_return`、当日最大顺风 `high/open - 1`（MFE）、最大逆风 `low/open - 1`（MAE），以及相对基准当日 O→C 的超额收益；`--horizon N`（N >= 1）计算收盘到随后 N 日收盘路径。`intraday` 模式下 `--horizon` 为分钟数（需 > 0；涉及 Alpaca 5 分钟线日期时需为 5 的倍数，如 15/30/60）。
- `--where` 常用列：
  - 日线跳空与顺风过滤：`gap_fraction`（今开/昨收 − 1）、`gap_atr`、`ret3`（截至昨收的近 3 日累计收益）、`open_return`、`change`、`benchmark_change`（基准日涨跌）、`benchmark_open_return`（基准当日 O→C）、`benchmark_gap`（基准跳空）
  - 位置与量能：`day_pos`、`prev_high_atr`、`prev_low_atr`、`high252_atr`、`intraday_efficiency`、`vol_ratio`、`rv20`、`trend21`、`ma20_atr`、`ma50_atr`
  - 盘中观察点（`intraday` 模式）：`change`（截至观察时刻相对昨收）、`gap_fraction`、`day_pos`、`intraday_efficiency`、`prev_high_atr`、`prev_low_atr`、`vol_ratio`、`beta_qqq` 等
- 输出包含：满足条件样本汇总 vs 互补样本（未满足条件）对照（含 `n`、`dates`、`win_rate`、均值、中位数、P10/P90、MFE/MAE、超额）、**分标的对比表**（`by_symbol`）、以及按年稳定性统计。
- 分钟线底层会自动拼接 `us_equity.schwab_minute_1m`（截至 2026-11-19）和 `us_equity.alpaca_minute_5m`（2026-11-20 起，覆盖 22 只核心/自选标的）；缺分钟线的日期或标的会按实显示样本数，不静默填零。

## a2q 查不到时

先 `a2q --help` 确认真没有这个块或字段。确实没有，按下面做，**做完在 analyze2quant 仓库的 `planning/reports/a2q-缺口登记.md` 加一行**，后续统一开发进 a2q。

脚本读数据湖只用这两个入口，不要试别的名字（`lake.api`、`Lake`、`LakeClient`、`LakeStore`、`DatasetStore`、`read_dataset` 都不存在）：

```python
from analyze2quant.us.panel import symbol_rows            # 按股票取行，返回 DataFrame
rows = symbol_rows("us_equity.etf_daily_1d", ["SOXL"],
                   ["symbol", "session_date", "open", "high", "low", "close", "known_at"],
                   date_column="session_date", since="2020-01-01")

from analyze2quant.lake.reader import current_dataset     # 整个数据集
for table in current_dataset("us_equity.uw_iv_rank").iter_tables(columns=[...]):
    ...                                                    # 逐文件 pyarrow.Table，别一次全转 pandas
```

- 运行：临时查询用 a2q 背后的只读生产环境 `$(dirname $(readlink -f ~/.local/bin/a2q))/python`。本地旧 checkout 可能没有 `symbol_rows`；系统 `python3` 没有 pandas。
- 常用数据集：
  - 个股日线 `us_equity.daily_1d_consolidated` 与 ETF/指数日线 `us_equity.etf_daily_1d`：**两者均存未复权原始价**，计算历史复权价必须乘 `provider_adj_close / close`（仅 `a2q --price` 和内部因子层已自动复权）；2026-10-03 后新上市标的（如 `ANT`）在 `us_equity.instruments` 刷新前尚未入湖。
  - 分钟线：主线为 `us_equity.alpaca_minute_5m`（SIP 5 分钟 K，覆盖 22 只核心/自选标的，工作日定时更新）；`us_equity.schwab_minute_1m` 为嘉信历史归档（2026-10-08 至 2026-11-19，已停续签不再更新）；代码里 `merged_minute_frame` 会自动按日拼接两份数据。
  - 期权日指标 `us_equity.schwab_option_metrics_1d`；期权链 `us_equity.schwab_option_chains`（10-12 起）；IV 排名 `us_equity.uw_iv_rank`；财报日历 `us_equity.nasdaq_earnings_calendar`。全部名字：`ls /srv/qrant-data/datasets/us_equity/`，前面加 `us_equity.`。
- 可见时点看 `known_at` 或数据集自带的来源时钟，不看 `session_date`。
- 盘中实时盯盘优先用 `a2q <SYM...> --tape --live`；单独抓行情可用 `longbridge quote SOXL.US` 或 `longbridge kline SOXL.US --period day --count 5 --format json`。

```


### Ensure skills directory is registered

Read `$HOME/.claude/settings.json`. Check if the `"skills"` array contains
a path that covers `$HOME/.claude/skills/`. If not, add `"$HOME/.claude/skills"`
to the array.

### Verify installation

Read `$HOME/.claude/skills/a2q/SKILL.md` and confirm:
- YAML frontmatter has valid `name` and `description` fields
- File content is not empty or corrupted

### Report to user

Tell the user:
"a2q installed successfully!
- Location: ~/.claude/skills/a2q/
- Trigger: 用本机 a2q 做量化计算与历史回测（美股资格、排名、行情含区间、期权、财报、卡片、持仓与交易、币安美股合约开单/全市场雷达、盘中一屏盯盘 --tape、加密永续实时盘面 --crypto --live、条件/因子回测 --study）；实
- To uninstall: delete the ~/.claude/skills/a2q/ directory"

## Rollback

If ANY step fails:
1. Delete the `$HOME/.claude/skills/a2q/` directory if it was created
2. Tell the user exactly which step failed and why
3. Do NOT leave partial installations behind
