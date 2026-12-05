> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Introduction

`msd-backtest` is an Agent-first, high-performance, vectorized quantitative research and backtesting framework built in Python. It tightly integrates the [MSD (Market Strategy Data)](.agents/skills/msd-strategy-guide/references/msd.md) data service with the [py-alpha-lib](.agents/skills/msd-strategy-guide/references/algo.md) parallel algorithm library, and fully supports **factor research and evaluation (Factor)**, **cross-sectional stock selection (Selector)**, **single-instrument independent trading strategies (Trading Strategy)**, and **multi-instrument multi-asset portfolio allocation and dynamic rebalancing strategies (Portfolio Strategy)**.

## Measured Performance

| Strategy | Initial pool size | Time (seconds) | Example |
|-----|---------|-------|----|
|  1. Profits have grown steadily and stayed positive over the past three years (using f137: net profit)<br/>2. Large-cap stocks (top 20% by market cap)<br/>3. Broke below the 15-day moving average within the last 3 days | 5031 | 0.07 | [Strategy code](./strategy/growth_large_cap_ma15_selector.py)
| 1. Basic filter: exclude ST stocks, suspended stocks, and stocks with no trades; require a bullish candle for the day (close >= open).<br/> 2. Three consecutive positive monthly candles: each of the last 3 calendar months (including the current month) has a bullish monthly candle (close > open).<br/> 3. Volume breakout: today's close breaks above the highest price of the past N days (default 20), and today's volume reaches the specified multiple of the prior 5-day average volume (default >= 1.5x) and is greater than yesterday's volume.| 5031 | 0.04| [Strategy code](./strategy/volume_breakout_monthly_yang_selector.py)
|Dreman-style "earnings above all + low P/E" stock selection with semi-annual rebalancing|5000 stocks<br/>Rebalance every half year<br/>Daily backtest over 5 years| 5 | [Strategy code](./feedback/015/strategy.py) | 

# About Vibe Coding


Through the Skill provided by the project, an AI Agent can autonomously complete (extensively tested)

- Build the data environment on its own
- Write strategies correctly
- Optimize strategies as requested and generate optimization reports

To do this, you only need to install the Skill in your Agent tool (Claude Code, Codex, Antigravity, DeepSeek Hermes, CodeBuddy, etc.)

```
npx skills add msd-rs/msd-backtest
```

Then simply tell it the strategy logic you have in mind. If your LLM supports image recognition, you can even paste images to it, *which is the most convenient way to replicate strategies you usually see*

---

> **The following content is for human reference only. AI Agents can complete all the work through the Skill above, including data environment setup and strategy writing**

---

# About Hand-Writing


## 📖 Excellent code self-documentation and Pydoc support

> [!TIP]
> **The `mbt` core library ships with extremely detailed, standardized Python Docstrings (pydoc).**
> The framework provides in-depth documentation and code examples for every class, method, data contract, field semantic (such as adjusted vs. unadjusted prices, financial report alignment rules), and lifecycle hook. You don't need to consult external manuals frequently—just use the built-in tools or your IDE to access the most authoritative API documentation at any time:

- **View module and class docs from the command line:**
  ```bash
  # View the overview of the entire mbt top-level package and core classes
  uv run python -m pydoc mbt

  # View the strategy context and trading operation API
  uv run python -m pydoc mbt.Context
  uv run python -m pydoc mbt.PortfolioContext

  # View the selector and data providers (including matrix layout contracts and field semantics)
  uv run python -m pydoc mbt.select.SelectorDataProvider
  uv run python -m pydoc mbt.select.Panel

  # View the factor evaluation subsystem and expression operator contracts
  uv run python -m pydoc mbt.factor
  uv run python -m mbt.factor --list-ops
  ```
- **Start a local web documentation server:**
  ```bash
  uv run python -m pydoc -p 8080
  # Then open http://localhost:8080/mbt.html in your browser to browse the full API through a visual interface
  ```
- **Interactive environments and IDE support:**
  In the Python REPL you can call `help(mbt.Strategy)` directly; in mainstream modern IDEs such as VS Code, Cursor, Antigravity, and PyCharm, hovering over a class, method, or attribute automatically shows the full parameter signature, type annotations, and Chinese/English semantic notes.

---

## 🌟 Core Features

- **Four-in-one quantitative research architecture**:
  - **Factor evaluation (`mbt.factor` / `mbt.Factor` / `mbt.ExpressionFactor`)**: supports Python vectorized factor classes and `alpha.lang` formula expressions (WorldQuant BRAIN specification + WQ101/GTJA191 dialect compatibility), with built-in dynamic causality probes (to prevent lookahead bias), MAD/industry-market-cap neutralization, IC/RankIC (Newey-West t-test), Tranche layered net value, out-of-sample validation, and Chinese high-DPI panoramic report charts.
  - **Stock selection strategy (`mbt.Selector`)**: multi-stage funnel-style selection (`stepXX`), efficient cross-sectional factor filtering over `Panel` 2D matrices and Polars, seamlessly aligning financial indicators with snapshot data.
  - **Trading strategy (`mbt.Strategy`)**: single-instrument independent account mechanism, used for fine-grained validation of timing signals and buy/sell point logic on an individual stock's time series.
  - **Portfolio strategy (`mbt.PortfolioStrategy`)**: multiple instruments sharing a single cash pool (`PortfolioAccount`), with built-in weight rebalancing (`ctx.rebalance`), two-stage matching (sell first, then buy), trading limits, suspension, and price limit constraints.
- **Single-file dual-layer joint architecture**:
  - A single Python file can define both `Selector` and `PortfolioStrategy` (or `Strategy`).
  - The backtest command line auto-detects this: the selector first screens the instrument pool, then it is automatically mounted onto the trading strategy to run the backtest; supports unified parameter injection and automatic dispatch.
- **Strictly eliminates lookahead bias (No-Lookahead Bias)**:
  - Core execution is based on a unidirectional time step; at any time step, a strategy can only access current and historical cross-sectional data.
  - Supports strategies dynamically calling the selector at runtime (`ctx.run_selector`); historical data is safely sliced along the time axis, preventing future information leakage.
- **High-performance vectorization with a three-stage lifecycle**:
  - `prepare()`: precomputes technical indicators and static factors over the full time series, reducing complexity from $O(N \times T^2)$ to $O(N \times T)$.
  - `execute()`: unidirectional time-step advancement, responding to dynamic account state (such as holding return `ror_hold`), executing orders and rebalancing.
  - `finalize()`: the backtest wrap-up stage aggregates diagnostic metrics, closing/exit reason attribution, and automatically merges them into the report.
- **Rigorous separation of price and fundamental semantics**:
  - Split-adjusted back-adjusted prices (`close`, `open`, `high`, `low`, `vwap` via `BW_SPLIT_FACTOR`): dedicated to smooth time-series technical indicators and momentum calculations (always positive, zero lookahead, preservation of returns and intraday ratios).
  - 原始不复权价格（`raw_close` / `price`, `raw_open` 等）：强制用于基本面估值（如市净率 PB = `raw_close / f003`）与总市值计算，杜绝因高送转复权导致估值失真的严重陷阱。
- **开箱即用的专业回测生态**：
  - 内置 MSD 数据库无缝驱动与 `stock_financial` 财报数据 Asof 关联。
  - 完善的评估体系：样本外验证（Holdout / OOS）、多起点回测（Multi-start）、预热机制（Warmup Bars）、基准对照与紧凑 Markdown 诊断报告。

---

## 🚀 快速开始

### 1. 环境与依赖

推荐使用现代 Python 包管理器 `uv`（要求 Python 3.12+）：

```bash
# use uv
uv add "msd-backtest[cli]"
# or use pip
pip install "msd-backtest[cli]"
```

### 2. 环境配置

在项目根目录下创建或编辑 `.env` 文件，配置 MSD 数据库地址：

```env
# MSD 服务端地址（必须）
MSD_HOST=http://localhost:50510

# 基准指数代码（可选，默认为上证指数 SH000001）
MSD_BT_BENCHMARK=SH000001

# 手续费配置文件（可选，未指定时默认使用如 etc/fee.json 标准印花税与佣金）
MSD_BT_FEE=etc/fee.json
```

---

## 🧩 策略开发指南

框架支持三种核心策略形态，均支持在单文件中单独或组合使用。

### 1. 选股策略 (`mbt.Selector`)

用于横截面数据处理与多条件逐步过滤。通过继承 `mbt.Selector` 并编写有序的 `stepXX` 步骤方法逐步缩小候选标的：

```python
import mbt
import alpha as al
import polars as pl
from mbt.select import A_STOCKS_EXCLUDE_ST

class MySelector(mbt.Selector):
  def __init__(self, pb_limit: float = 3.0, ma_window: int = 20):
    super().__init__()
    self.pb_limit = pb_limit
    self.ma_window = ma_window

  def step00(self, stocks: list[str]) -> list[str]:
    """步骤0：初始化股票池，剔除 ST 与停牌股票"""
    if not stocks:
      stocks = A_STOCKS_EXCLUDE_ST
    return stocks

  def step01(self, stocks: list[str]) -> list[str]:
    """步骤1：基于快照过滤低估值（注意使用 raw_close 进行估值）"""
    snap = self.dp.load_snapshot(stocks, fin_fields=["f003"]) # f003 为每股净资产
    snap = snap.with_columns((pl.col("raw_close") / pl.col("f003")).alias("pb"))
    filtered = snap.filter(pl.col("pb") < self.pb_limit)
    return filtered["obj"].to_list()

  def step02(self, stocks: list[str]) -> list[str]:
    """步骤2：基于历史 K 线 Panel 计算均线多头动量"""
    panel = self.dp.load_kline(stocks, lastN=self.ma_window + 10, baseline="SH000001")
    # 利用 panel.compute 向量化计算
    ma = panel.compute(al.MA, "close", self.ma_window)
    last_close = panel.last("close")
    last_ma = ma[:, -1]
    keep_indices = [i for i, (c, m) in enumerate(zip(last_close, last_ma)) if c > m]
    return [panel.objs[i] for i in keep_indices]
```

选股器可以通过命令行直接运行：
```bash
uv run python -m mbt.select.cli strategy/my_selector.py -d 2025-01-01 -f
```

---

### 2. 单标的独立交易策略 (`mbt.Strategy`)

适用于开发各标的独立核算的交易策略，或用于批量评估技术信号的通用有效性：

```python
import mbt
import alpha as al

class MyTradingStrategy(mbt.Strategy):
  fin_fields = ["f001"] # 声明所需财报字段，避免全量加载节省内存
  warmup_bars = 20      # 设置指标预热周期

  def __init__(self, period: int = 20):
    super().__init__()
    self.period = period

  def prepare(self, ctx: mbt.Context):
    # 静态指标在 prepare 阶段 O(N*T) 一次性全量预计算
    self.ma = al.MA(ctx.close, self.period)

  def execute(self, ctx: mbt.Context):
    # 逐日单向推进，获取当前截面信号
    current_close = ctx.close[:, ctx.bar]
    current_ma = self.ma[:, ctx.bar]
    
    buy_signals = current_close > current_ma
    sell_signals = current_close < current_ma
    
    ctx.buy(buy_signals, percent=1.0)
    ctx.sell(sell_signals, percent=1.0)

  def finalize(self, ctx: mbt.Context) -> dict | None:
    # 回测结束收尾诊断
    return {"total_bars_processed": ctx.bars}
```

---

### 3. 多标的组合配置策略 (`mbt.PortfolioStrategy`)

适用于实盘资产配置与投资组合管理。所有标的共享同一个大账户资金池，按目标权重自动执行调仓（先卖后买，释放现金）：

```python
import mbt
import numpy as np
import alpha as al

class MyPortfolioStrategy(mbt.PortfolioStrategy):
  def __init__(self, top_k: int = 5, rebalance_interval: int = 10):
    super().__init__()
    self.top_k = top_k
    self.rebalance_interval = rebalance_interval

  def prepare(self, ctx: mbt.PortfolioContext):
    # 预计算动量指标
    self.roc = al.ROC(ctx.close, 20)

  def execute(self, ctx: mbt.PortfolioContext):
    # 仅在调仓日进行重平衡
    if ctx.bar % self.rebalance_interval != 0:
      return

    # 获取当前横截面动量因子并选取 Top K
    current_roc = self.roc[:, ctx.bar]
    top_indices = np.argsort(current_roc)[-self.top_k:]

    # 构建目标权重（等权重配置）
    weights = np.zeros(ctx.n_objs)
    weights[top_indices] = 1.0 / self.top_k

    # 自动执行组合再平衡（卖出多余/不再持有的标的，腾出可用资金买入目标标的）
    ctx.rebalance(weights)
```

---

### 4. 选股与交易双层联合策略（单文件联动）

可以在同一个策略文件中同时编写 `Selector` 和 `PortfolioStrategy`（或 `Strategy`）。

#### 方式 A：静态两阶段串联
在同一个文件中定义两者，CLI 运行时无需传入 `-s`，系统将自动先运行 `Selector` 产生股票池，再作为输入运行 `Strategy`：
```bash
uv run python -m mbt.run.cli strategy/dual_momentum.py -b 2024-01-01 -e 2024-12-31 -S
```
传入的 `-a key=value` 参数会根据形参名自动精准派发给 `Selector` 与 `Strategy` 的 `__init__`。

#### 方式 B：动态轮动与在途淘汰（Dual-Layer Runoff）
策略在 `PortfolioStrategy.execute` 内部通过 `ctx.run_selector` 周期性安全刷新白名单，实现标的动态轮换与自然平仓退出：
```python
class AdvancedPortfolio(mbt.PortfolioStrategy):
  def __init__(self, selector: mbt.Selector, reselect_days: int = 20):
    super().__init__()
    self.selector = selector
    self.reselect_days = reselect_days

  def execute(self, ctx: mbt.PortfolioContext):
    # 1. 周期性使用无未来函数的历史切片刷新活跃标的池
    if ctx.bar % self.reselect_days == 0 or not ctx.universe:
      new_pool = ctx.run_selector(self.selector, lastN=120)
      ctx.set_universe(new_pool)

    # 2. 淘汰池（Runoff）保护：未在活跃池但仍有持仓的标的不会被买入，但可通过平仓安全退出
    for obj in ctx.account.runoff_objs(ctx.universe):
      ctx.sell(obj)

    # 3. 对活跃池内标的按信号买入
    for obj in ctx.universe:
      if not ctx.account.has_position(obj):
        ctx.buy(obj, percent=0.2)
```

---

## 💻 命令行运行与核心选项

### 运行交易/组合策略 (`mbt.run.cli`)

```bash
# 1. 对指定股票运行策略，并输出终端 Markdown 精简统计摘要 (-S)
uv run python -m mbt.run.cli strategy/my_strategy.py -s SH600000 SZ000001 -b 2023-01-01 -e 2023-12-31 -S

# 2. 结合独立选股脚本，先选股再回测
uv run python -m mbt.run.cli strategy/my_strategy.py -s strategy/my_selector.py -b 2023-01-01 -e 2023-12-31 -S

# 3. 运行共享现金组合回测模式 (-p)，指定初始资金为 100 万 (-c)
uv run python -m mbt.run.cli strategy/portfolio_strategy.py -s SH600000 SZ000001 -p -c 1000000 -b 2023-01-01 -e 2023-12-31 -S

# 4. 样本内/样本外验证 (Holdout)，指定后半段为测试集
uv run python -m mbt.run.cli strategy/my_strategy.py -s SH600000 -b 2022-01-01 -e 2024-12-31 --holdout 2024-01-01 -S

# 5. 多起点稳定性评估 (-b 支持多次传入或逗号分隔)
uv run python -m mbt.run.cli strategy/my_strategy.py -s SH600000 -b 2022-01-01,2023-01-01,2024-01-01 -e 2024-12-31 -S

# 6. 导出完整回测报告（支持 .xlsx, .json, .csv）
uv run python -m mbt.run.cli strategy/my_strategy.py -s SH600000 -b 2023-01-01 -e 2023-12-31 -o report.xlsx
```

**常用选项速查：**
| 参数 | 说明 |
| :--- | :--- |
| `strategy` | 策略文件路径（`.py` 或 `.json`） |
| `-s, --objs` | 标的代码列表（如 `SH600000`）或选股器路径（`.py`） |
| `-b, --begin` | 开始日期 (YYYY-MM-DD)，支持多次指定进行多起点回测 |
| `-e, --end` | 结束日期 (YYYY-MM-DD) |
| `-p, --portfolio` | 强制开启共享现金组合回测模式（`PortfolioStrategy` 默认自动开启） |
| `-c, --cash` | 初始资金（单标的模式默认 10,000，组合模式默认 1,000,000） |
| `-S, --summary` | 在终端打印包含收益率、夏普比率、最大回撤等指标的 Markdown 摘要 |
| `-a, --args` | 策略/选股器入参，以 `key=value` 格式传递 |
| `--holdout` | 样本外切分点（如 `2024-01-01` 或 `180d`），对比样本内外表现 |
| `--warmup-bars` | 指标预热 Bar 数量（预热期间不撮合订单） |
| `-o, --output` | 结果输出路径（支持 `.xlsx`, `.csv`, `.json`） |

---



### 运行因子评估 (`mbt.factor` / `mbt.factor.cli`)

```bash
# 1. 查看规范表达式算子、WQ101/GTJA191 方言别名与数据字段
uv run python -m mbt.factor --list-ops

# 2. 评估 Python 因子文件（支持多因子族、行业市值中性化、样本外 Holdout 与中文全景图）
uv run python -m mbt.factor strategy/demo_factor.py \
  -s A_STOCKS_EXCLUDE_ST -b 2022-01-01 -e 2025-12-31 \
  --winsorize mad --neutralize industry,mktcap --holdout 2025-01-01 \
  -S --overview factor_overview.png -o factor_report.json

# 3. 直接评估内联因子表达式（支持重复传入 -E 自动输出排行榜与相关性矩阵）
uv run python -m mbt.factor \
  -E 'bp=f003 / raw_close' \
  -E 'wq7=((adv20 < volume) ? ((-1 * ts_rank(abs(delta(close, 7)), 60)) * sign(delta(close, 7))) : -1)' \
  -s A_STOCKS_EXCLUDE_ST -b 2023-01-01 -e 2025-12-31 -S
```

---

## 📂 项目结构

```text
.
├── mbt/                     # 核心量化回测与策略包
│   ├── account.py           # 单标的账户、持仓、手续费（Fee）模型
│   ├── portfolio.py         # 共享资金组合账户、调仓撮合与多资产上下文
│   ├── strategy.py          # 策略基类（Strategy, PortfolioStrategy）与 Context
│   ├── data_provider.py     # 数据源抽象接口
│   ├── factor/              # 因子评估子系统
│   │   ├── factor.py        # Factor 基类、AST 检查与动态因果性探针
│   │   ├── expr.py          # alpha.lang 表达式编译、ExpressionFactor 与 PanelExecContext
│   │   ├── returns.py       # 前瞻总收益与停牌/涨跌停可交易性掩码
│   │   ├── preprocess.py    # 截面去极值、标准化与行业/市值中性化
│   │   ├── metrics.py       # IC/RankIC、Tranche 分层收益、换手衰减、Holdout 与相关性矩阵
│   │   ├── evaluator.py     # 因子评估编排引擎（evaluate_panel / evaluate_factor）
│   │   ├── report.py        # Markdown / JSON / CSV / XLSX 报告导出
│   │   ├── overview.py      # 中文高 DPI 因子评估全景图渲染器
│   │   └── cli.py           # 因子评估命令行工具
│   ├── select/              # 选股器模块
│   │   ├── selector.py      # Selector 基类与静态选股器
│   │   ├── panel.py         # 2D Panel 矩阵视图与向量化算子计算
│   │   ├── msd.py           # 选股端 MSD 行情与快照接入
│   │   └── cli.py           # 选股命令行工具
│   ├── run/                 # 交易执行与回测运行器
│   │   ├── runner.py        # 核心回测推进引擎
│   │   ├── cli.py           # 回测命令行界面
│   │   ├── report.py        # 报告生成与统计指标（Markdown / Excel / JSON）
│   │   ├── msd.py           # 交易端 MSD 数据加载与复权处理
│   ├── server/              # 策略管理与回测/因子评估服务及 Web UI
│   └── shared/              # 共享金融工具与常数（财务字段、股票列表定义）
├── strategy/                # 策略与选股器示例
├── tests/                   # 单元测试与性能测试集
├── etc/                     # 默认配置（如 fee.json 费率定义）
└── pyproject.toml           # 项目配置与依赖定义
```

---

## 🛠️ 测试与开发

```bash
# 运行全部单元测试
uv run pytest

# 运行性能基准测试
uv run pytest --benchmark-only
```


---

### 📡 Follow

free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
