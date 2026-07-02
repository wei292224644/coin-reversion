# Probe Report: phase0-data-infra

> Generated: 2026-07-02
> Summary: 8 questions, 8 decisions, 5 open assumptions

## Confirmed decisions

### Scope & intent

- **Question**: Q1 — 现货还是永续作为 canonical 价格序列？
- **AI recommendation**: 现货 K 线为主价格序列，永续数据（funding/OI）只作为因子列 merge（evidence: ARCHITECTURE.md 2.2 用现货端点 `/api/v3/klines`、6.2 手续费按现货 0.1% 假设）
- **User confirmation**: 确认。现货为 canonical。

- **Question**: Q5 — 历史深度拉多久？
- **AI recommendation**: 每个数据源拉全部可用历史（现货 ~2017-08 起、funding ~2019-09 起、OI metrics ~2021-12 起），回测区间划分维持 ARCHITECTURE.md 6.4 不变（evidence: 归档批量下载使全量与部分成本几乎相同）
- **User confirmation**: 确认。

- **Question**: Q8 — Phase 0 的"完成"定义？
- **AI recommendation**: 四条机器可验证标准（见 Success criteria），不含因子/回测/notebook
- **User confirmation**: 确认。

### Impact

- **Question**: Q2/Q3 — OI 历史数据来源（REST `openInterestHist` 只有 30 天）
- **AI recommendation**: 批量历史一律走 data.binance.vision 官方归档（K线 + funding + `futures/um/daily/metrics/` 含 `sum_open_interest`，5min 粒度，约 2021-12 起），REST 只补最近 1-2 天尾部；OI 因子回测起点 2022-01，2020-2021 的 OI 列为 NaN（契约层允许扩展列缺失）；不接 Coinalyze，不做小时级 cron 采集（evidence: [binance-public-data](https://github.com/binance/binance-public-data)、[data.binance.vision](https://data.binance.vision/?prefix=data%2Ffutures%2F)、[issue #211](https://github.com/binance/binance-public-data/issues/211)）
- **User confirmation**: 确认接受。

- **ARCHITECTURE.md 需同步的改动**（propose 时落实）：
  - 2.2 节数据获取方式：REST 改为"归档为主、REST 补尾"
  - Phase 0 描述与工具栈：venv/requirements.txt → uv
  - OI 数据"完全免费"的表述改为"归档免费（2021-12 起），REST 历史仅 30 天"

### Design

- **Question**: Q4 — 存储粒度
- **AI recommendation**: 只存 1h 基础粒度（OI 从 5min 聚合到 1h），4h 用时从 1h 重采样；单一源头防止两套文件不一致（evidence: ARCHITECTURE.md 2.4 原文"1h 或 4h"未定死）
- **User confirmation**: 确认。策略主周期 1h/4h 留待 Phase 1 定。

- **Question**: Q6 — Python 环境工具
- **AI recommendation**: uv（`pyproject.toml` + `uv.lock`），锁传递依赖保证环境可复现，与"实验可复现"纪律闭环（evidence: ARCHITECTURE.md 第十章执行纪律表）
- **User confirmation**: 确认改用 uv。

### Failure

- **Question**: Q7 — 数据缺口处理
- **AI recommendation**: (1) reindex 到完整 1h 网格，缺失行 ffill close、volume=0、加 `is_gap=True`，不伪造 OHLC；(2) 已知宕机时段入库 `config/known_gaps.yaml` 白名单；(3) 白名单外新缺口 `validate()` 大声失败（general assumption: Binance 归档存在缺根，具体位置实施时确认）
- **User confirmation**: 确认。

### Success criteria

Phase 0 完成 = 空目录 clone 下来，两条命令得到通过校验的 parquet：

1. `uv run scripts/fetch_binance_data.py`：BTCUSDT/ETHUSDT 全历史（1h K线 + funding + OI metrics）→ `data/raw/` 快照；重复运行增量补新日期。
2. `uv run scripts/build_dataset.py`：快照 → `data/processed/{BTCUSDT,ETHUSDT}_1h.parquet`，含 gap 填充与 `is_gap` 标记。
3. `validate()` 全绿：schema、UTC 索引、1h 连续、白名单外无缺口；`available_at` 对齐机制实现并测试（Phase 0 中 funding/OI 的 available_at = 时间戳本身，机制先就位，真实延迟值 Phase 3 才用）。
4. `uv run pytest` 通过：contract 校验、gap 处理、重采样正确性单元测试。

明确不包含：因子计算、回测、notebook（Phase 1+）。

## Open assumptions [NEEDS CLARIFICATION]

These are assumptions AI made without confirmation; they will be carried explicitly into artifacts:

- [ ] `[ASSUMED]` data.binance.vision 的 metrics（OI）最早日期约为 2021-12 —— 实施时核实实际起点，影响 OI 因子回测起点（当前定为 2022-01）— affects: design/tasks 数据起点常量
- [ ] `[ASSUMED]` 现货 BTCUSDT K 线 2017-08 起、funding 2019-09 起（训练知识，未核实）— affects: fetch 脚本的起始日期
- [ ] `[ASSUMED]` OI 5min → 1h 的聚合方法取"每小时最后一个快照"（而非均值）——OI 是存量指标，取期末值语义正确，但未与用户确认 — affects: build_dataset 聚合逻辑
- [ ] `[ASSUMED]` 归档发布有约 1 天延迟，故需 REST 补最近 1-2 天尾部；具体延迟实施时核实 — affects: fetch 脚本尾部补齐逻辑
- [ ] `[ASSUMED]` Binance 归档在历史宕机时段存在缺根；具体缺口位置和数量未知，首次全量拉取后才能确定 `known_gaps.yaml` 内容 — affects: known_gaps.yaml 初始内容、validate() 白名单

## Suggested next step

- [ ] Run `/opsx:propose phase0-data-infra` to generate artifacts (it will read this report)
