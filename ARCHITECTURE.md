# BTC/ETH 均值回归量化回测系统架构

> 目标：用免费/现成工具，跑通 BTC/ETH 均值回归策略的回测流程，最终产出**机会提醒**（不做自动下单）。
> 原则：能免费就免费，能现成就现成，自己只做无法替代的拼接层。
> 铁律：策略逻辑只写一遍（引擎无关的纯函数），回测和实时提醒共用同一份信号代码。

---

## 一、总体定位

本系统不是全市场多因子研究平台，而是聚焦 **BTC/ETH 均值回归策略** 的最小可用回测链路。

架构分为五层。与常见设计的区别在于：**信号层是引擎无关的纯函数库**，vectorbt（回测研究）和实时提醒脚本（生产）只是两层薄封装，谁都不许在封装里写策略逻辑。这样避免"回测和实时两套实现逐渐漂移、回测赚钱实时对不上"的经典坑。系统不接交易所下单接口，最终产出是 Telegram 提醒卡片，出不出手由人决定。

```mermaid
graph TD
    A[数据层] --> K[数据契约层 contract.py]
    K --> B[因子层]
    B --> C[信号层 纯函数]
    C --> D1[vectorbt 适配器 回测研究]
    C --> D2[live_alert.py 实时提醒]
    D1 --> E[决策/报告层]
    D2 --> E

    subgraph 数据层
        A1[Binance API 价格/OHLCV]
        A2[Binance API 资金费率/OI/爆仓]
        A3[Glassnode 免费 tier 链上指标]
        A4[CryptoPanic/Reddit 新闻情绪]
    end
```

数据流向文字版：

```
原始快照 (data/raw/, 按拉取日期版本化, 只增不改)
    ↓ scripts/build_dataset.py
处理后数据 (data/processed/*.parquet, 含 available_at 延迟对齐)
    ↓ signals/contract.py  validate()   ← 两个调用方共用同一入口
因子计算 compute_features()  →  信号计算 compute_signal()
    ↓                                   ↓
vectorbt 回测 (研究)              live_alert.py (实时提醒)
    ↓                                   ↓
实验记录 (experiments.sqlite)     Telegram 推送 + 失效检测
```

---

## 二、数据层

### 2.1 免费数据源清单

| 数据类型 | 来源 | 免费程度 | 限制 | 优先级 |
|---|---|---|---|---|
| 价格/OHLCV | Binance API | 完全免费 | IP 频率限制，个人研究足够 | 最高 |
| 资金费率 | Binance API | 完全免费 | 历史数据需逐 symbol 拉取 | 最高 |
| 持仓量 (OI) | Binance API | 完全免费 | 同 funding | 最高 |
| 爆仓数据 | Binance API | 完全免费 | 聚合数据，粒度较粗 | 高 |
| 链上基础指标 | Glassnode 免费 tier | 部分免费 | 高级指标/高频数据需付费 | 中 |
| 新闻/社交情绪 | CryptoPanic, Reddit | 免费 | 质量参差，需 NLP 清洗 | 低 |
| 宏观数据 | OpenBB / FRED | 免费 | 对币市解释力不稳定 | 低 |

### 2.2 数据获取方式

**Binance API（无 API key 即可访问公开端点）**
- K 线：`GET /api/v3/klines`
- 资金费率：`GET /fapi/v1/fundingRate`
- 持仓量：`GET /fapi/v1/openInterest`
- 爆仓：`GET /fapi/v1/forceOrders`（或聚合数据）

统一走 ccxt 封装，以后扩展其他交易所不用改代码。

**Glassnode 免费 tier**
- 需要注册账号，获取免费 API key
- 可用指标：交易所余额变化、SOPR、MVRV、NUPL 等
- 日频数据为主，不适合短线策略

### 2.3 数据存储：快照 + 处理层两级

**原始快照（data/raw/）—— 按拉取日期版本化，只增不改。**
交易所偶尔会修正历史 K 线；如果覆盖式重新拉取，三个月后跑同一段回测可能得到不同结果，自己的结论无法复现。所以原始数据按拉取日期落盘，永不覆盖：

```
data/raw/binance/BTCUSDT_1h/snapshot_2026-07-02.parquet
data/raw/glassnode/mvrv/snapshot_2026-07-02.parquet
```

**处理层（data/processed/）—— 由快照生成，可随时重建。**

- 格式：parquet（列存，时间序列友好）
- 命名：`BTCUSDT_1h.parquet`, `ETHUSDT_4h.parquet`
- 每个文件包含：时间戳、OHLCV、资金费率、OI、爆仓、链上指标

**关键 schema 约定：每个低频/延迟字段都带 `available_at` 时间戳。**
链上指标的时间戳是"所属区块时间"，不是"你能拿到它的时间"（Glassnode 通常 T+1 发布）。只按所属时间对齐再前向填充，等于悄悄使用未来数据——回测漂亮只是因为用了当时不存在的信息。对齐一律用 `available_at`（数据可得时间），从 schema 源头杜绝这类未来函数，比事后排查省事得多。

**查询层：DuckDB。**
直接对多个 parquet 文件跑 SQL，做多币种/多周期联合分析比纯 pandas 拼接方便，零额外成本，不改变存储方案。

### 2.4 数据清洗

- 时间对齐：统一为 1h 或 4h 粒度，UTC 时区
- 缺失值处理：低频链上数据前向填充（在 `available_at` 对齐之后才允许填充）
- 异常值检测：单根 K 线插针、数据跳变
- 未来信息隔离：不靠人工自觉，由 `tests/test_no_lookahead.py` 自动化执行（见 5.4 节）

### 2.5 管道监控

数据管道静默失败（Binance 限流、Glassnode tier 变化）比失败本身更危险——等到跑策略才发现数据是空的。约定：

- 每次拉取后校验行数、时间连续性，异常即退出非零状态码
- 定时任务失败通过 Telegram 告警（复用决策层的推送通道）

---

## 三、因子层

### 3.1 技术面因子

| 因子 | 计算方式 | 用途 |
|---|---|---|
| RSI | 14 周期相对强弱 | 超买超卖 |
| 布林带偏离 | (价格 - 中轨) / 标准差 | 均值回归强度 |
| ATR | 真实波动范围移动平均 | 波动率过滤 |
| 成交量异常 | 当前成交量 / 过去 N 周期平均 | 确认信号强度 |

工具：**优先 pandas-ta**（纯 Python，安装无坑）；性能不够再切 ta-lib（C 库，Mac 编译常踩坑）。

### 3.2 衍生品因子

| 因子 | 计算方式 | 用途 |
|---|---|---|
| 资金费率分位数 | 当前 funding rate 在过去 N 天的百分位 | 情绪极端程度 |
| 持仓量变化 | OI 的 N 周期变化率 | 趋势/反转确认 |
| 爆仓量 | 多头/空头爆仓总额 | 短期恐慌/贪婪 |
| 期现价差 | 永续价格 - 现货价格 | 杠杆情绪 |

工具：自建函数，数据源来自 Binance API。

### 3.3 链上因子

| 因子 | 计算方式 | 用途 |
|---|---|---|
| MVRV | 市值 / 已实现市值 | 长期估值 |
| NUPL | 未实现净利/亏占比 | 牛熊位置 |
| 交易所净流入 | 流入交易所的币 - 流出 | 抛压/囤币 |
| SOPR | 卖出价 / 买入价平均 | 盈利/亏损状态 |
| ETH Gas | 平均 gas 费用 | 网络投机热度 |

工具：Glassnode API。所有链上因子必须经过 `available_at` 延迟对齐（见 2.3）。

### 3.4 因子验证

每个新因子加入前，先做：
- 单因子 IC 分析（信息系数）
- 分组收益测试（按因子值分组，看顶层/底层收益差异）
- 与现有因子的相关性检查

因子计算函数写在 `signals/indicators.py`，每个因子配一个已知输入输出的单元测试——量化系统最容易让人过度自信的 bug 就藏在指标计算里。

---

## 四、信号层（策略逻辑）

### 4.1 规则型信号（先做这个）

示例：BTC/ETH 均值回归入场条件

```
如果：
  RSI < 30
  AND 资金费率 < 0
  AND ATR 处于近期中等水平
  AND 没有重大监管利空（新闻过滤）
  THEN：轻仓做多
```

### 4.2 打分型信号（进阶）

每个因子按方向和强度打分，汇总为综合信号：
- 技术面：-1 ~ +1
- 衍生品：-1 ~ +1
- 链上：-0.5 ~ +0.5（低频，权重低）
- 综合得分 > 阈值 → 做多；< 负阈值 → 做空/空仓

### 4.3 仓位管理：单笔 + 组合两级

以下仓位/止损数字是信号层算出的**建议值**，写进 Telegram 决策卡片供人工参考，不由程序自动下单执行。

**单笔层：**
- 信号强度决定目标仓位（0/25/50/75/100% 阶梯）
- 最大单笔风险不超过本金 2%
- 止损：ATR 倍数止损或固定百分比止损

**组合层（必须有，原设计的缺口）：**
BTC 和 ETH 相关性通常在 0.8 以上，两个仓位同时开多时实际风险敞口远大于单笔限制之和。约定：

- 总敞口上限：BTC + ETH 合计不超过本金的 X%（初始建议 100%，无杠杆）
- 相关仓位合并计算风险：BTC/ETH 同向仓位按一个仓位计算 2% 风险预算
- 如果未来上杠杆，杠杆倍数单独设上限并在 `Params` 中显式声明

---

## 五、信号层接口设计（引擎无关，本系统核心约定）

### 5.1 整体结构

```
                    ┌─────────────────────────────┐
                    │   signals/ (引擎无关, 纯函数)  │
                    │                             │
  标准化 DataFrame → │  compute_features(df, p)    │
  (数据契约见 5.2)   │        ↓                    │
                    │  compute_signal(df, p)      │
                    │        ↓                    │
                    │  score / target_weight /    │
                    │  stop_price 三列             │
                    └──────┬───────────┬──────────┘
                           │           │
              ┌────────────┘           └────────────┐
              ▼                                     ▼
   backtest/vectorbt_engine.py         scripts/live_alert.py
   (薄壳: 喂数据、收结果)                 (薄壳: 拉最新数据、算信号、推送提醒)
```

### 5.2 数据契约

```python
# signals/contract.py
REQUIRED_COLS = ["open", "high", "low", "close", "volume"]
EXTRA_COLS = ["funding_rate", "oi", "liquidation", "mvrv", ...]  # 允许缺失, 缺了对应因子输出 NaN

def validate(df: pd.DataFrame) -> pd.DataFrame:
    """校验: UTC DatetimeIndex、无重复、REQUIRED_COLS 齐全。
    扩展列若带 available_at 时间戳, 在这里做延迟对齐(解决链上数据未来函数)。"""
```

live_alert.py 实时拉取的 dataframe 和自己从 parquet 读的 dataframe 都先过同一个 `validate()`，下游代码不关心数据来源。延迟对齐只在契约层做一次，回测和实时提醒自动一致。

### 5.3 信号层接口

```python
# signals/mean_reversion.py
@dataclass(frozen=True)
class Params:            # 从 config/strategy.yaml 加载, 两个调用方共用同一份
    rsi_period: int = 14
    rsi_entry: float = 30
    funding_pct_window: int = 30
    atr_stop_mult: float = 2.0
    weight_ladder: tuple = (0, 0.25, 0.5, 0.75, 1.0)

def compute_features(df: pd.DataFrame, p: Params) -> pd.DataFrame:
    """加因子列: rsi, bb_dev, atr, funding_pctile, oi_chg ...
    铁律: 每一行只能用该行及以前的数据(禁止 shift(-1)、center=True)。"""

def compute_signal(df: pd.DataFrame, p: Params) -> pd.DataFrame:
    """输出恰好三列:
    - score:         综合打分 [-1, 1]
    - target_weight: 目标仓位 {0, 0.25, 0.5, 0.75, 1.0}
    - stop_price:    ATR 止损价 (无仓位时 NaN)
    """
```

输出**目标仓位**而不是"买/卖布尔信号"是刻意的：仓位阶梯（0/25/50/75/100%）用 entries/exits 表达不了分档加减仓，而 target_weight 两个调用方（回测引擎和实时提醒脚本）都能翻译。

### 5.4 薄封装：回测与实时提醒

**vectorbt 侧**（`from_orders` + `targetpercent` 天然支持仓位阶梯）：

```python
# backtest/vectorbt_engine.py — 全文件不超过 50 行
df = validate(load_parquet("BTCUSDT_1h"))
sig = compute_signal(compute_features(df, params), params)
pf = vbt.Portfolio.from_orders(
    close=df.close,
    size=sig.target_weight, size_type="targetpercent",
    fees=0.001, slippage=0.0005,
)
```

**实时提醒侧**（不下单，只在信号跨越阈值时推送决策卡片）：

```python
# scripts/live_alert.py — 由 Hermes cron 按主周期 (1h/4h) 触发
df = validate(fetch_latest(symbol, timeframe))       # ccxt 拉最新已收盘K线 + merge 非OHLCV因子
sig = compute_signal(compute_features(df, params), params)   # ← 与回测同一个纯函数
last = sig.iloc[-1]
if crosses_threshold(last, prev_state):               # 仓位方向从0变>0，或翻转
    push_telegram_card(symbol, last)                  # score / 建议仓位 / 止损价
    save_state(symbol, last)                           # 记录上次提醒状态，避免重复推送
```

### 5.5 关键测试（架构成立的前提）

```python
# tests/test_no_lookahead.py — 截断不变性测试
# compute_signal(df[:t]) 的最后一行, 必须等于 compute_signal(df_full) 在 t 处的值。
# 只要有人写了未来函数, 这个测试立刻挂。对多个随机 t 断言。

# tests/test_live_replay_parity.py — 实时数据路径一致性测试
# 取历史某个时间点 t, 分别用 fetch_latest 风格的实时数据拼接路径和 load_parquet 回测路径构造 df,
# 断言两边喂进 compute_signal 后在 t 处结果一致——防止实时数据拼接（merge/字段命名）悄悄漂移出回测验证过的行为。
```

截断不变性测试同时是 2.4 节"未来信息隔离"的自动化执行机制，比人工 review 可靠得多。这两个测试挂了就不许合入新因子/新信号逻辑。

---

## 六、回测层

### 6.1 回测引擎选择

| 引擎 | 优点 | 缺点 | 适用场景 |
|---|---|---|---|
| **vectorbt** | 极速向量化、参数扫描强 | 开源版更新放缓（作者转向收费 PRO 版） | 唯一回测引擎 |
| backtrader | 通用、成熟 | 币市支持一般、速度慢 | 不推荐 |
| qlib | 多因子研究强 | 数据格式固定 | 不需要 |

**路径：** 只用 vectorbt 做历史验证，不接入实盘执行引擎（不做自动下单）。上线后用同一份信号层写一个轻量实时提醒脚本（见 7.1），是直接调用而不是"适配器"，不存在两套代码迁移的问题。vectorbt 若遇维护/兼容问题，备选 `backtesting.py` 或社区 fork。

### 6.2 回测必须考虑的成本

- 手续费：现货 0.1%（maker/taker）
- 滑点：按流动性设置，BTC 0.02-0.05%，ETH 0.03-0.08%
- 资金费率：如果回测的是合约，必须扣除
- 冲击成本：大仓位时的市场影响

### 6.3 核心绩效指标

| 指标 | 说明 | 目标 |
|---|---|---|
| 累计收益 | 总收益率 | 跑赢 buy-and-hold 或至少不落后太多 |
| 年化收益 | 按时间年化 | 与最大回撤匹配 |
| 最大回撤 | 峰值到谷底跌幅 | < 20% |
| 夏普比率 | 单位风险超额收益 | > 1.0 |
| 胜率 | 盈利交易占比 | > 45% |
| 盈亏比 | 平均盈利/平均亏损 | > 1.5 |
| Calmar 比率 | 年化收益 / 最大回撤 | > 1.0 |

指标计算集中在 `backtest/metrics.py`，每个指标配已知输入输出的单元测试（Sharpe/最大回撤算错会让烂策略"看起来"很好）。

### 6.4 分区间回测 + 样本外验证

**分区间测试（机制变化检验）：**
- 牛市：2020Q4-2021Q4
- 熊市：2022Q2-2022Q4
- 震荡：2023Q1-2024Q3
- 当前：2024Q4 至今

**样本外验证（过拟合防御，强制执行）：**

```
2020-01 ────────────── 2023-12 │ 2024-01 ──────── 至今
        训练/调参区               │   holdout 区
   (参数扫描、因子筛选都在这里)     │ (调参期间不许看;
                                │  最终只跑一次验证)
```

- 所有参数扫描、因子加减、阈值调整只在训练区做
- holdout 区在整个研究阶段**只跑一次**，作为上线前的最终检验；跑完不许回头改参数再跑第二次（那等于把 holdout 变成训练集）
- 参数自由度约束：`Params` 中可调参数不超过 6 个；每加一个参数要说明它防的是什么，而不是它让曲线多好看
- 进阶（Phase 2 之后）：滚动 walk-forward——按年滚动"前 N 年调参、下一年验证"，看参数稳定性

---

## 七、决策层

### 7.1 实时机会提醒（两级判断：规则初筛 + AI 终裁）

`scripts/live_alert.py` 由 Hermes cron 按主周期（1h/4h）触发，分两级：

**第一级 — 量化规则初筛（确定性，被回测验证过）：**
拉最新已收盘 K 线 → merge 非 OHLCV 因子 → `validate()` → `compute_features` / `compute_signal`（与回测同一份纯函数）→ `target_weight` 跨越阈值（0 变 >0，或方向翻转）产生**候选事件**。这一级逐 K 线跑，成本低，且是唯一被 `run_backtest.py` 历史回测检验过的部分。

**第二级 — AI 定性终裁（只在候选事件触发时调用，不逐 K 线跑）：**
把候选事件的量化依据（score、触发因子、近期走势）连同同期新闻/链上异动/宏观叙事喂给 LLM，由 AI 输出确认 / 降级 / 否决及理由。只有 AI 确认（或降级但仍达标）才推送 Telegram 决策卡片（score、建议仓位阶梯、止损价、AI 终裁理由），人工决定是否真的去交易所下单。系统本身不接下单接口，见 5.4。

**已知架构妥协（必须显式承认）：** AI 终裁这一层无法用传统 holdout 回测验证——LLM 行为随模型版本变化、无法保证半年后重放出同一个判断，几万次历史调用的成本也不现实。因此第六章的回测结果衡量的是"规则初筛"的历史有效性（相当于假设 AI 永远确认），不包含 AI 终裁的实际增量效果。每次 AI 终裁的输入输出必须落一行日志（`decisions.sqlite`，仿 7.3 实验记录），靠积累的复核记录做事后人工审计，而不是假装它也被回测覆盖了。

### 7.2 Jupyter Notebook 报告

每个策略回测输出：
- 收益曲线 vs buy-and-hold
- 月度收益分布
- 最大回撤区间标注
- 因子 IC 和分组收益图
- 交易记录明细

### 7.3 实验记录（强制，防止"上周最优参数是啥来着"）

每次回测自动落一行记录到 `experiments.sqlite`（或 CSV）：

```
run_id | 时间 | git commit | 数据快照日期 | Params 全量 JSON | 区间 | 夏普 | 最大回撤 | 胜率 | 盈亏比 | 备注
```

写进 `run_backtest.py` 的出口处，不靠手动记。配合数据快照（2.3）和 git commit，任何一次历史实验都可精确复现。

### 7.4 失效检测（自动化，不靠自觉）

规则写死并由 cron 执行，不是一句口号：

- 每周日 cron 跑一次：计算最近 90 天策略收益 vs buy-and-hold 基准
- 连续 **3 个月**（12 周滚动窗口）跑输基准，或滚动最大回撤 > 25% → 自动 Telegram 告警"策略疑似失效，暂停加仓"
- 告警后人工复盘决定是否停止实盘；恢复也需人工确认

### 7.5 Telegram 推送（统一通道）

通过 Hermes cron 定时触发，同一通道推送三类消息：
- 机会提醒（7.1，主周期触发）
- 数据管道失败告警（2.5）
- 失效检测告警（7.4，每周）

---

## 八、工程目录结构

```
coin-reversion/
├── data/
│   ├── raw/                      # 原始快照, 按拉取日期版本化, 只增不改
│   ├── processed/                # 清洗后数据, 可由 raw 重建
│   └── symbols.yaml              # 交易对配置
├── signals/                      # 引擎无关纯函数 (策略逻辑唯一所在地)
│   ├── contract.py               # 数据契约: schema 校验 + available_at 延迟对齐
│   ├── indicators.py             # 因子计算 (技术面/衍生品/链上)
│   └── mean_reversion.py         # Params + compute_features + compute_signal
├── backtest/
│   ├── vectorbt_engine.py        # vectorbt 薄适配器 (≤50 行)
│   └── metrics.py                # 绩效指标 (全部带单元测试)
├── tests/
│   ├── test_no_lookahead.py      # 截断不变性 (未来函数防御, 必过)
│   ├── test_live_replay_parity.py # 实时数据路径与回测路径一致性 (必过)
│   ├── test_indicators.py        # 因子已知输入输出
│   └── test_metrics.py           # 绩效指标已知输入输出
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_factor_analysis.ipynb
│   └── 03_backtest_report.ipynb
├── scripts/
│   ├── fetch_binance_data.py     # 拉 Binance 数据 → raw 快照
│   ├── fetch_glassnode.py        # 拉 Glassnode 数据 → raw 快照
│   ├── build_dataset.py          # raw 快照 → processed parquet
│   ├── run_backtest.py           # 一键回测 (出口处写实验记录)
│   ├── live_alert.py             # 实时机会提醒 (cron 按主周期跑, 不下单)
│   └── check_decay.py            # 失效检测 (cron 每周跑)
├── config/
│   └── strategy.yaml             # Params 唯一来源, 两个调用方共用
├── experiments.sqlite            # 实验记录 (回测)
├── decisions.sqlite              # AI 终裁记录 (候选事件输入/输出, 供事后审计, 见 7.1)
├── requirements.txt
└── README.md
```

与原设计的差异：`factors/` 并入 `signals/indicators.py`（因子和信号共享数据契约与未来函数约束，拆开反而要跨包 import）；新增 `tests/`、`contract.py`、`build_dataset.py`、`check_decay.py`、`experiments.sqlite`；2026-07-03 砍掉 `freqtrade_strategy.py` 和 `test_engine_parity.py`，新增 `live_alert.py`、`test_live_replay_parity.py`、`decisions.sqlite`（见文档末尾状态说明）。

---

## 九、开发路线图

### Phase 0：数据基建（1-2 天）

- 搭建 Python venv
- Binance 数据拉取脚本（K 线 + 资金费率 + OI）→ raw 快照
- `build_dataset.py`：快照 → processed parquet（含 available_at 约定）
- `contract.py` + `validate()` + 最小测试

### Phase 1：技术面均值回归（3-5 天）

- `indicators.py`：RSI + 布林带 + ATR（pandas-ta），配单元测试
- `mean_reversion.py`：compute_features / compute_signal
- **`test_no_lookahead.py` 先于第一次回测写好**——之后所有因子迭代都在防未来函数的保护下进行
- vectorbt 适配器跑回测，对比 buy-and-hold
- 分区间测试（牛/熊/震荡），holdout 区（2024 至今）此阶段不碰
- 实验记录落库

### Phase 2：加入衍生品因子（5-7 天）

- 资金费率分位数、持仓量变化进 `indicators.py`
- 调整信号逻辑，重新回测，看风险调整后收益是否提升
- 组合层风控规则落地（BTC/ETH 合并风险预算）

### Phase 3：加入链上/新闻（可选，1-2 周）

- Glassnode 免费指标接入（available_at 延迟对齐）
- CryptoPanic/Reddit 情绪，作为仓位过滤条件

### Phase 4：实时机会提醒上线（未来）

- holdout 区最终验证，**只跑一次**
- `scripts/live_alert.py` + `test_live_replay_parity.py`（信号层不动，只写实时数据路径）——先实现第一级规则初筛，跑通端到端推送
- 接入 AI 终裁层（第一级候选事件 → LLM 读同期新闻/链上/宏观 → 确认/降级/否决，见 7.1）+ `decisions.sqlite` 复核日志
- Hermes cron：主周期（1h/4h）跑 `live_alert.py`；每周额外跑 `check_decay.py`，都走 Telegram 推送
- 明确不做：自动下单、交易所执行接口

---

## 十、关键约束与风险

### 免费资源的限制

- Binance API：有 IP 频率限制，大量数据需分片下载
- Glassnode：免费指标有限，高频/高级指标需付费；tier 政策可能变化（管道监控兜底）
- 新闻数据：免费来源噪声大，情绪打分质量不稳定

### 币市特殊风险

- 市场制度变化快（2020 前后散户主导 vs 2023 后机构化）
- 黑天鹅多（交易所破产、政策监管、巨鲸抛售）
- 回测中的滑点和冲击成本容易被低估
- 高杠杆衍生品会放大策略回撤

### 执行纪律（均有自动化机制对应，不靠自觉）

| 纪律 | 执行机制 |
|---|---|
| 先回测验证，再上线实时提醒（不做自动下单） | Phase 顺序 |
| 不用未来数据 | `test_no_lookahead.py` + available_at 对齐 |
| 不过度优化 | holdout 只跑一次 + 参数数量 ≤ 6 |
| 回测/实时提醒逻辑一致 | 共享信号层 + `test_live_replay_parity.py` |
| 失效就停 | `check_decay.py` 每周 cron + Telegram 告警 |
| 实验可复现 | raw 快照 + git commit + 实验记录 |

---

## 十一、工具栈总结

| 用途 | 工具 | 成本 | 备注 |
|---|---|---|---|
| 数据获取 | Binance API + ccxt | 免费 | |
| 链上数据 | Glassnode 免费 tier | 部分免费 | |
| 新闻情绪 | CryptoPanic + LLM | 免费（LLM token 费） | 因子层, 输出情绪分数 |
| AI 终裁 | LLM (Claude/GPT) | token 费 | 决策层, 只审候选事件, 不参与回测 (见 7.1) |
| 技术面因子 | pandas-ta | 免费开源 | 优先；性能不够再切 ta-lib |
| 本地查询 | DuckDB | 免费开源 | 直接 SQL 查 parquet |
| 回测研究 | vectorbt | 免费开源 | 开源版更新放缓，备选 backtesting.py；不接实盘执行 |
| 绩效归因 | quantstats | 免费开源 | |
| 实验记录 | SQLite | 免费 | |
| 报告 | Jupyter Notebook | 免费 | |
| 定时调度 | Hermes cron | 已集成 | |
| 消息推送 | Telegram | 免费 | |

---

## 十二、来源与引用

- Binance API 文档: https://binance-docs.github.io/apidocs/
- vectorbt: https://github.com/polakowo/vectorbt
- pandas-ta: https://github.com/twopirllc/pandas-ta
- quantstats: https://github.com/ranaroussi/quantstats
- DuckDB: https://duckdb.org/
- Glassnode: https://glassnode.com/
- CryptoPanic: https://cryptopanic.com/
- OpenBB: https://github.com/OpenBB-finance/OpenBB

---

*创建时间：2026-07-02*
*状态：架构设计 v2.1（整合评审结论 + 信号层接口设计；2026-07-03 砍掉 freqtrade/自动下单，最终产出改为实时机会提醒），待 Phase 0 实施*
*前身：知识库笔记《BTC_ETH_量化回测系统架构》*
