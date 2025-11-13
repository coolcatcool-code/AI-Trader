# AI-Trader系统量化投资改进方案

> **改进视角**: 从量化投资专家的角度，将纯AI驱动系统改造为"量化+AI混合"的专业交易系统

---

## 📊 当前系统分析

### 🔍 核心特征
- **决策方式**: 100% AI自主决策，无量化策略约束
- **信息来源**: 搜索引擎 + 实时价格数据
- **风险控制**: 基础资金验证和交易规则
- **策略框架**: 无预编程策略，完全依赖LLM推理
- **数据利用**: 仅使用价格数据，未深度挖掘

### ⚠️ 主要问题

1. **缺乏量化基础**
   - 没有因子库和量化指标体系
   - AI决策缺乏数据支撑
   - 难以解释和复现

2. **风险管理薄弱**
   - 无仓位管理策略
   - 缺少止损/止盈机制
   - 没有风险预算和限额控制

3. **策略验证不足**
   - 回测指标简单
   - 缺少归因分析
   - 无策略效果验证

4. **数据维度单一**
   - 仅有价格数据
   - 缺少财务数据、技术指标
   - 未利用另类数据

---

## 🎯 改进方案总体架构

```
┌─────────────────────────────────────────────────────────────┐
│                   AI-Trader 2.0 架构                         │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │   数据层     │───▶│   因子层     │───▶│   策略层     │  │
│  │ Data Layer   │    │ Factor Layer │    │Strategy Layer│  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│         │                    │                    │          │
│         ▼                    ▼                    ▼          │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           AI增强决策引擎 (AI + Quant Hybrid)          │  │
│  └──────────────────────────────────────────────────────┘  │
│         │                                                    │
│         ▼                                                    │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │  风控层      │    │  执行层      │    │  归因层      │  │
│  │ Risk Control │    │ Execution    │    │Attribution   │  │
│  └──────────────┘    └──────────────┘    └──────────────┘  │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 🔧 详细改进方案

### 1️⃣ 数据层增强 (Data Enhancement)

#### 📈 多维数据整合

**当前状态**: 仅有基础价格数据(OHLCV)

**改进目标**: 构建多源、多维度数据仓库

```python
# 新增数据模块结构
data/
├── market_data/           # 市场数据
│   ├── daily_prices/      # 日线数据 ✓ (已有)
│   ├── minute_prices/     # 分钟数据 (新增)
│   └── tick_data/         # 逐笔数据 (新增)
│
├── fundamental_data/      # 基本面数据 (新增)
│   ├── financial_statements/  # 财务报表
│   │   ├── income_statement.jsonl    # 利润表
│   │   ├── balance_sheet.jsonl       # 资产负债表
│   │   └── cash_flow.jsonl           # 现金流量表
│   ├── company_info/              # 公司信息
│   │   ├── industry.jsonl         # 行业分类
│   │   ├── market_cap.jsonl       # 市值数据
│   │   └── shares_outstanding.jsonl # 股本结构
│   └── valuation_metrics/         # 估值指标
│       ├── pe_pb_ratio.jsonl      # PE/PB比率
│       ├── roe_roa.jsonl          # ROE/ROA
│       └── dividend_yield.jsonl   # 股息率
│
├── technical_indicators/  # 技术指标 (新增)
│   ├── trend/            # 趋势指标
│   │   ├── ma_ema.jsonl         # 均线系统
│   │   ├── macd.jsonl           # MACD
│   │   └── adx.jsonl            # ADX趋势强度
│   ├── momentum/         # 动量指标
│   │   ├── rsi.jsonl            # RSI相对强弱
│   │   ├── kdj.jsonl            # KDJ随机指标
│   │   └── cci.jsonl            # CCI顺势指标
│   ├── volatility/       # 波动率指标
│   │   ├── bollinger_bands.jsonl # 布林带
│   │   ├── atr.jsonl            # ATR真实波幅
│   │   └── implied_vol.jsonl    # 隐含波动率
│   └── volume/           # 成交量指标
│       ├── obv.jsonl            # 能量潮
│       ├── volume_ratio.jsonl   # 量比
│       └── vwap.jsonl           # VWAP成交量加权均价
│
├── alternative_data/      # 另类数据 (新增)
│   ├── sentiment/        # 情绪数据
│   │   ├── news_sentiment.jsonl      # 新闻情绪
│   │   ├── social_media_sentiment.jsonl # 社交媒体情绪
│   │   └── analyst_sentiment.jsonl   # 分析师情绪
│   ├── event_data/       # 事件数据
│   │   ├── earnings_calendar.jsonl   # 财报日历
│   │   ├── dividend_events.jsonl     # 分红事件
│   │   └── ma_events.jsonl           # 并购事件
│   └── macro_data/       # 宏观数据
│       ├── interest_rates.jsonl      # 利率数据
│       ├── inflation.jsonl           # 通胀数据
│       └── gdp.jsonl                 # GDP数据
│
└── risk_data/            # 风险数据 (新增)
    ├── correlation_matrix.jsonl  # 相关性矩阵
    ├── covariance_matrix.jsonl   # 协方差矩阵
    └── factor_exposure.jsonl     # 因子暴露
```

#### 🔧 实现工具

```python
# tools/data_tools.py (新增)
class DataFetcher:
    """数据获取工具"""

    def get_fundamental_data(self, symbol: str, date: str) -> Dict:
        """获取基本面数据"""
        return {
            "pe_ratio": 25.3,
            "pb_ratio": 5.2,
            "roe": 0.28,
            "revenue_growth": 0.15,
            "profit_margin": 0.22,
            "debt_to_equity": 0.45
        }

    def get_technical_indicators(self, symbol: str, date: str) -> Dict:
        """获取技术指标"""
        return {
            "ma_5": 150.2,
            "ma_20": 148.5,
            "ma_60": 145.3,
            "rsi": 62.5,
            "macd": 1.2,
            "bollinger_upper": 155.0,
            "bollinger_lower": 145.0,
            "atr": 3.5,
            "volume_ratio": 1.2
        }

    def get_sentiment_data(self, symbol: str, date: str) -> Dict:
        """获取情绪数据"""
        return {
            "news_sentiment": 0.65,  # -1 to 1
            "social_sentiment": 0.42,
            "analyst_rating": 4.2,   # 1-5
            "upgrade_downgrade": 0   # recent changes
        }
```

---

### 2️⃣ 因子库构建 (Factor Library)

#### 📊 多因子体系

**核心理念**: 将价格变化分解为可解释的因子，建立"因子-收益"关系

```python
# quant/factors/ (新增目录)
factors/
├── __init__.py
├── base_factor.py           # 因子基类
├── value_factors.py         # 价值因子
├── momentum_factors.py      # 动量因子
├── quality_factors.py       # 质量因子
├── volatility_factors.py    # 波动率因子
├── size_factors.py          # 规模因子
└── custom_factors.py        # 自定义因子
```

#### 🔍 因子实现示例

```python
# quant/factors/base_factor.py
from abc import ABC, abstractmethod
from typing import Dict, List
import pandas as pd
import numpy as np

class BaseFactor(ABC):
    """因子基类"""

    def __init__(self, name: str, description: str):
        self.name = name
        self.description = description
        self.lookback_period = 20  # 回看周期

    @abstractmethod
    def calculate(self, data: pd.DataFrame) -> pd.Series:
        """计算因子值"""
        pass

    def normalize(self, factor_values: pd.Series) -> pd.Series:
        """因子标准化(Z-Score)"""
        return (factor_values - factor_values.mean()) / factor_values.std()

    def winsorize(self, factor_values: pd.Series, lower=0.025, upper=0.975) -> pd.Series:
        """去极值处理"""
        lower_bound = factor_values.quantile(lower)
        upper_bound = factor_values.quantile(upper)
        return factor_values.clip(lower_bound, upper_bound)


# quant/factors/value_factors.py
class ValueFactors:
    """价值因子集合"""

    @staticmethod
    def pe_ratio_factor(price: float, eps: float) -> float:
        """市盈率因子 (越低越好)"""
        if eps <= 0:
            return np.nan
        return -1 / (price / eps)  # 负倒数，使得低PE获得高分

    @staticmethod
    def pb_ratio_factor(price: float, book_value_per_share: float) -> float:
        """市净率因子 (越低越好)"""
        if book_value_per_share <= 0:
            return np.nan
        return -1 / (price / book_value_per_share)

    @staticmethod
    def dividend_yield_factor(dividend: float, price: float) -> float:
        """股息率因子 (越高越好)"""
        if price <= 0:
            return np.nan
        return dividend / price

    @staticmethod
    def ev_to_ebitda(market_cap: float, debt: float, cash: float, ebitda: float) -> float:
        """EV/EBITDA因子"""
        if ebitda <= 0:
            return np.nan
        enterprise_value = market_cap + debt - cash
        return -1 / (enterprise_value / ebitda)


# quant/factors/momentum_factors.py
class MomentumFactors:
    """动量因子集合"""

    @staticmethod
    def price_momentum(prices: pd.Series, period: int = 20) -> float:
        """价格动量 (N日收益率)"""
        if len(prices) < period + 1:
            return np.nan
        return (prices.iloc[-1] / prices.iloc[-period-1]) - 1

    @staticmethod
    def rsi_factor(prices: pd.Series, period: int = 14) -> float:
        """RSI动量因子"""
        delta = prices.diff()
        gain = (delta.where(delta > 0, 0)).rolling(window=period).mean()
        loss = (-delta.where(delta < 0, 0)).rolling(window=period).mean()
        rs = gain / loss
        rsi = 100 - (100 / (1 + rs))
        return rsi.iloc[-1]

    @staticmethod
    def macd_signal(prices: pd.Series) -> Dict[str, float]:
        """MACD信号"""
        ema_12 = prices.ewm(span=12, adjust=False).mean()
        ema_26 = prices.ewm(span=26, adjust=False).mean()
        macd = ema_12 - ema_26
        signal = macd.ewm(span=9, adjust=False).mean()
        histogram = macd - signal

        return {
            "macd": macd.iloc[-1],
            "signal": signal.iloc[-1],
            "histogram": histogram.iloc[-1],
            "cross_signal": 1 if histogram.iloc[-1] > 0 else -1
        }


# quant/factors/quality_factors.py
class QualityFactors:
    """质量因子集合"""

    @staticmethod
    def roe_factor(net_income: float, shareholders_equity: float) -> float:
        """ROE - 净资产收益率"""
        if shareholders_equity <= 0:
            return np.nan
        return net_income / shareholders_equity

    @staticmethod
    def profit_margin_factor(net_income: float, revenue: float) -> float:
        """净利润率"""
        if revenue <= 0:
            return np.nan
        return net_income / revenue

    @staticmethod
    def asset_turnover(revenue: float, total_assets: float) -> float:
        """资产周转率"""
        if total_assets <= 0:
            return np.nan
        return revenue / total_assets

    @staticmethod
    def debt_to_equity_factor(total_debt: float, shareholders_equity: float) -> float:
        """负债权益比 (越低越好)"""
        if shareholders_equity <= 0:
            return np.nan
        return -1 * (total_debt / shareholders_equity)  # 负号表示越低越好


# quant/factors/volatility_factors.py
class VolatilityFactors:
    """波动率因子集合"""

    @staticmethod
    def historical_volatility(returns: pd.Series, period: int = 20) -> float:
        """历史波动率 (年化)"""
        return returns.rolling(window=period).std().iloc[-1] * np.sqrt(252)

    @staticmethod
    def atr_factor(high: pd.Series, low: pd.Series, close: pd.Series, period: int = 14) -> float:
        """ATR - 平均真实波幅"""
        tr1 = high - low
        tr2 = abs(high - close.shift(1))
        tr3 = abs(low - close.shift(1))
        tr = pd.concat([tr1, tr2, tr3], axis=1).max(axis=1)
        return tr.rolling(window=period).mean().iloc[-1]

    @staticmethod
    def beta_factor(stock_returns: pd.Series, market_returns: pd.Series) -> float:
        """Beta系数"""
        covariance = stock_returns.cov(market_returns)
        market_variance = market_returns.var()
        return covariance / market_variance if market_variance != 0 else np.nan


# quant/factor_engine.py (新增)
class FactorEngine:
    """因子计算引擎"""

    def __init__(self):
        self.value_factors = ValueFactors()
        self.momentum_factors = MomentumFactors()
        self.quality_factors = QualityFactors()
        self.volatility_factors = VolatilityFactors()

    def calculate_all_factors(self, symbol: str, date: str, data: Dict) -> Dict[str, float]:
        """计算所有因子"""
        factors = {}

        # 价值因子
        factors['pe_ratio'] = self.value_factors.pe_ratio_factor(
            data['price'], data['eps']
        )
        factors['pb_ratio'] = self.value_factors.pb_ratio_factor(
            data['price'], data['book_value_per_share']
        )
        factors['dividend_yield'] = self.value_factors.dividend_yield_factor(
            data['dividend'], data['price']
        )

        # 动量因子
        factors['momentum_20d'] = self.momentum_factors.price_momentum(
            data['price_series'], period=20
        )
        factors['rsi'] = self.momentum_factors.rsi_factor(data['price_series'])
        macd = self.momentum_factors.macd_signal(data['price_series'])
        factors.update({f'macd_{k}': v for k, v in macd.items()})

        # 质量因子
        factors['roe'] = self.quality_factors.roe_factor(
            data['net_income'], data['shareholders_equity']
        )
        factors['profit_margin'] = self.quality_factors.profit_margin_factor(
            data['net_income'], data['revenue']
        )

        # 波动率因子
        factors['volatility'] = self.volatility_factors.historical_volatility(
            data['return_series']
        )
        factors['beta'] = self.volatility_factors.beta_factor(
            data['return_series'], data['market_returns']
        )

        return factors

    def get_factor_score(self, factors: Dict[str, float], weights: Dict[str, float]) -> float:
        """计算综合因子得分"""
        total_score = 0
        total_weight = 0

        for factor_name, factor_value in factors.items():
            if not np.isnan(factor_value) and factor_name in weights:
                total_score += factor_value * weights[factor_name]
                total_weight += weights[factor_name]

        return total_score / total_weight if total_weight > 0 else 0
```

#### 🎯 因子配置

```json
// configs/factor_config.json (新增)
{
  "factor_groups": {
    "value": {
      "enabled": true,
      "weight": 0.25,
      "factors": {
        "pe_ratio": {"weight": 0.3, "threshold": {"min": -0.1, "max": 0.05}},
        "pb_ratio": {"weight": 0.25, "threshold": {"min": -0.1, "max": 0.05}},
        "dividend_yield": {"weight": 0.25, "threshold": {"min": 0.02, "max": 0.1}},
        "ev_to_ebitda": {"weight": 0.2, "threshold": {"min": -0.08, "max": 0.05}}
      }
    },
    "momentum": {
      "enabled": true,
      "weight": 0.25,
      "factors": {
        "momentum_20d": {"weight": 0.4, "threshold": {"min": -0.05, "max": 0.2}},
        "rsi": {"weight": 0.3, "threshold": {"min": 30, "max": 70}},
        "macd_histogram": {"weight": 0.3, "threshold": {"min": -2, "max": 2}}
      }
    },
    "quality": {
      "enabled": true,
      "weight": 0.25,
      "factors": {
        "roe": {"weight": 0.35, "threshold": {"min": 0.1, "max": 0.5}},
        "profit_margin": {"weight": 0.35, "threshold": {"min": 0.05, "max": 0.4}},
        "debt_to_equity": {"weight": 0.3, "threshold": {"min": -1, "max": -0.2}}
      }
    },
    "risk": {
      "enabled": true,
      "weight": 0.25,
      "factors": {
        "volatility": {"weight": 0.4, "threshold": {"min": 0.1, "max": 0.4}},
        "beta": {"weight": 0.3, "threshold": {"min": 0.5, "max": 1.5}},
        "max_drawdown": {"weight": 0.3, "threshold": {"min": -0.2, "max": -0.05}}
      }
    }
  },
  "factor_combination_method": "weighted_sum",
  "rebalance_frequency": "daily"
}
```

---

### 3️⃣ AI增强决策引擎 (AI-Enhanced Decision Engine)

#### 🤖 量化+AI混合架构

**核心思想**: 量化因子提供数据支撑，AI进行综合决策

```python
# agent/hybrid_agent/ (新增)
hybrid_agent/
├── __init__.py
├── hybrid_agent.py          # 混合决策Agent
├── quant_analyzer.py        # 量化分析器
├── ai_decision_maker.py     # AI决策器
└── signal_combiner.py       # 信号合成器
```

#### 🔧 混合Agent实现

```python
# agent/hybrid_agent/hybrid_agent.py
from typing import Dict, List, Tuple
import numpy as np

class HybridAgent:
    """量化+AI混合交易Agent"""

    def __init__(self, model_name: str, factor_config: Dict, **kwargs):
        self.model_name = model_name
        self.factor_config = factor_config

        # 初始化子模块
        self.quant_analyzer = QuantAnalyzer(factor_config)
        self.ai_decision_maker = AIDecisionMaker(model_name)
        self.signal_combiner = SignalCombiner()

        # 决策权重配置
        self.quant_weight = 0.6  # 量化信号权重
        self.ai_weight = 0.4     # AI信号权重

    def make_decision(self, date: str, positions: Dict, market_data: Dict) -> List[Dict]:
        """
        混合决策流程:
        1. 量化分析器生成因子得分和排名
        2. AI决策器基于因子+市场信息做决策
        3. 信号合成器融合量化和AI信号
        4. 生成最终交易指令
        """
        # Step 1: 量化分析
        quant_signals = self.quant_analyzer.analyze(date, market_data)
        """
        quant_signals = {
            'AAPL': {
                'factor_score': 0.75,
                'rank': 5,
                'factors': {...},
                'signal': 'BUY',
                'confidence': 0.85
            },
            ...
        }
        """

        # Step 2: AI决策
        ai_signals = self.ai_decision_maker.decide(
            date=date,
            positions=positions,
            quant_signals=quant_signals,
            market_data=market_data
        )
        """
        ai_signals = {
            'AAPL': {
                'signal': 'BUY',
                'confidence': 0.75,
                'reasoning': 'Strong fundamentals + positive momentum...'
            },
            ...
        }
        """

        # Step 3: 信号合成
        combined_signals = self.signal_combiner.combine(
            quant_signals=quant_signals,
            ai_signals=ai_signals,
            quant_weight=self.quant_weight,
            ai_weight=self.ai_weight
        )

        # Step 4: 生成交易指令
        trades = self._generate_trades(
            signals=combined_signals,
            positions=positions,
            date=date
        )

        return trades

    def _generate_trades(self, signals: Dict, positions: Dict, date: str) -> List[Dict]:
        """根据信号生成交易指令"""
        trades = []

        # 按综合得分排序
        ranked_stocks = sorted(
            signals.items(),
            key=lambda x: x[1]['combined_score'],
            reverse=True
        )

        # 交易逻辑
        for symbol, signal in ranked_stocks:
            if signal['combined_signal'] == 'BUY' and signal['confidence'] > 0.7:
                # 计算目标仓位
                target_position = self._calculate_target_position(
                    symbol, signal, positions
                )
                current_position = positions.get(symbol, 0)

                if target_position > current_position:
                    amount = target_position - current_position
                    trades.append({
                        'action': 'buy',
                        'symbol': symbol,
                        'amount': amount,
                        'reason': signal['reasoning'],
                        'confidence': signal['confidence']
                    })

            elif signal['combined_signal'] == 'SELL' and symbol in positions:
                if positions[symbol] > 0:
                    trades.append({
                        'action': 'sell',
                        'symbol': symbol,
                        'amount': positions[symbol],
                        'reason': signal['reasoning'],
                        'confidence': signal['confidence']
                    })

        return trades


# agent/hybrid_agent/quant_analyzer.py
class QuantAnalyzer:
    """量化分析器 - 生成因子得分和信号"""

    def __init__(self, factor_config: Dict):
        self.factor_config = factor_config
        self.factor_engine = FactorEngine()

    def analyze(self, date: str, market_data: Dict) -> Dict:
        """量化分析主流程"""
        signals = {}

        for symbol, data in market_data.items():
            # 计算所有因子
            factors = self.factor_engine.calculate_all_factors(symbol, date, data)

            # 计算综合因子得分
            factor_score = self._calculate_composite_score(factors)

            # 生成交易信号
            signal, confidence = self._generate_signal(factor_score, factors)

            signals[symbol] = {
                'factor_score': factor_score,
                'factors': factors,
                'signal': signal,
                'confidence': confidence,
                'rank': 0  # Will be filled after all stocks are scored
            }

        # 排名
        signals = self._rank_stocks(signals)

        return signals

    def _calculate_composite_score(self, factors: Dict[str, float]) -> float:
        """计算综合因子得分"""
        factor_groups = self.factor_config['factor_groups']
        total_score = 0

        for group_name, group_config in factor_groups.items():
            if not group_config['enabled']:
                continue

            group_score = 0
            for factor_name, factor_config in group_config['factors'].items():
                if factor_name in factors:
                    factor_value = factors[factor_name]
                    # 标准化到[-1, 1]
                    normalized_value = self._normalize_factor(
                        factor_value,
                        factor_config['threshold']
                    )
                    group_score += normalized_value * factor_config['weight']

            total_score += group_score * group_config['weight']

        return total_score

    def _generate_signal(self, factor_score: float, factors: Dict) -> Tuple[str, float]:
        """根据因子得分生成交易信号"""
        # 简单阈值策略
        if factor_score > 0.3:
            return 'BUY', min(factor_score, 1.0)
        elif factor_score < -0.3:
            return 'SELL', min(abs(factor_score), 1.0)
        else:
            return 'HOLD', 0.5


# agent/hybrid_agent/ai_decision_maker.py
class AIDecisionMaker:
    """AI决策器 - 基于LLM的增强决策"""

    def __init__(self, model_name: str):
        self.model_name = model_name
        self.llm = ChatOpenAI(model=model_name)

    def decide(self, date: str, positions: Dict, quant_signals: Dict, market_data: Dict) -> Dict:
        """AI决策流程"""
        ai_signals = {}

        # 选择top stocks进行AI分析(节省成本)
        top_stocks = self._select_top_stocks(quant_signals, top_k=20)

        for symbol in top_stocks:
            # 构建AI提示词
            prompt = self._build_analysis_prompt(
                symbol=symbol,
                date=date,
                quant_signal=quant_signals[symbol],
                market_data=market_data[symbol],
                positions=positions
            )

            # AI分析
            ai_response = self.llm.invoke(prompt)

            # 解析AI响应
            signal, confidence, reasoning = self._parse_ai_response(ai_response)

            ai_signals[symbol] = {
                'signal': signal,
                'confidence': confidence,
                'reasoning': reasoning
            }

        return ai_signals

    def _build_analysis_prompt(self, symbol: str, date: str,
                               quant_signal: Dict, market_data: Dict,
                               positions: Dict) -> str:
        """构建AI分析提示词"""
        prompt = f"""
你是一个专业的股票分析师。请基于以下信息对 {symbol} 进行分析:

📅 日期: {date}

📊 量化分析结果:
- 综合因子得分: {quant_signal['factor_score']:.2f} (范围: -1 到 1)
- 量化信号: {quant_signal['signal']}
- 信号置信度: {quant_signal['confidence']:.2%}

📈 关键因子:
- 价值: PE={quant_signal['factors'].get('pe_ratio', 'N/A')},
        PB={quant_signal['factors'].get('pb_ratio', 'N/A')}
- 动量: 20日动量={quant_signal['factors'].get('momentum_20d', 'N/A'):.2%},
        RSI={quant_signal['factors'].get('rsi', 'N/A'):.1f}
- 质量: ROE={quant_signal['factors'].get('roe', 'N/A'):.2%},
        利润率={quant_signal['factors'].get('profit_margin', 'N/A'):.2%}
- 风险: 波动率={quant_signal['factors'].get('volatility', 'N/A'):.2%},
        Beta={quant_signal['factors'].get('beta', 'N/A'):.2f}

💰 当前持仓: {positions.get(symbol, 0)} 股

请进行以下分析:
1. 量化信号的可靠性评估
2. 是否存在量化模型未能捕捉的风险或机会
3. 结合市场环境的综合判断
4. 明确的交易建议(BUY/SELL/HOLD)和置信度(0-1)

输出格式:
{{
  "signal": "BUY/SELL/HOLD",
  "confidence": 0.0-1.0,
  "reasoning": "详细分析..."
}}
"""
        return prompt


# agent/hybrid_agent/signal_combiner.py
class SignalCombiner:
    """信号合成器 - 融合量化和AI信号"""

    def combine(self, quant_signals: Dict, ai_signals: Dict,
                quant_weight: float, ai_weight: float) -> Dict:
        """合成量化和AI信号"""
        combined = {}

        for symbol in quant_signals.keys():
            quant_signal = quant_signals[symbol]
            ai_signal = ai_signals.get(symbol)

            if ai_signal is None:
                # 如果没有AI信号,完全使用量化信号
                combined[symbol] = {
                    'combined_signal': quant_signal['signal'],
                    'combined_score': quant_signal['factor_score'],
                    'confidence': quant_signal['confidence'],
                    'reasoning': f"纯量化信号: {quant_signal['signal']}"
                }
            else:
                # 融合两种信号
                combined_score = (
                    quant_signal['factor_score'] * quant_weight +
                    self._signal_to_score(ai_signal['signal']) * ai_weight
                )

                combined_confidence = (
                    quant_signal['confidence'] * quant_weight +
                    ai_signal['confidence'] * ai_weight
                )

                # 决定最终信号
                if combined_score > 0.2:
                    final_signal = 'BUY'
                elif combined_score < -0.2:
                    final_signal = 'SELL'
                else:
                    final_signal = 'HOLD'

                combined[symbol] = {
                    'combined_signal': final_signal,
                    'combined_score': combined_score,
                    'confidence': combined_confidence,
                    'reasoning': f"量化: {quant_signal['signal']}({quant_signal['confidence']:.2%}), "
                                f"AI: {ai_signal['signal']}({ai_signal['confidence']:.2%}). "
                                f"{ai_signal['reasoning']}"
                }

        return combined

    def _signal_to_score(self, signal: str) -> float:
        """将信号转换为得分"""
        mapping = {'BUY': 1.0, 'HOLD': 0.0, 'SELL': -1.0}
        return mapping.get(signal, 0.0)
```

---

### 4️⃣ 风险管理系统 (Risk Management)

#### 🛡️ 多层次风控架构

```python
# risk_management/ (新增目录)
risk_management/
├── __init__.py
├── position_sizer.py        # 仓位管理
├── risk_limiter.py          # 风险限制
├── stop_loss_manager.py     # 止损管理
└── portfolio_monitor.py     # 组合监控
```

#### 🔧 风险管理实现

```python
# risk_management/position_sizer.py
class PositionSizer:
    """仓位管理器 - 基于风险预算的仓位分配"""

    def __init__(self, initial_cash: float, risk_config: Dict):
        self.initial_cash = initial_cash
        self.risk_config = risk_config

        # 风险参数
        self.max_position_pct = risk_config.get('max_position_pct', 0.10)  # 单只最大10%
        self.max_portfolio_risk = risk_config.get('max_portfolio_risk', 0.02)  # 组合最大日风险2%
        self.max_sector_exposure = risk_config.get('max_sector_exposure', 0.30)  # 单行业最大30%

    def calculate_position_size(self, symbol: str, signal: Dict,
                                current_positions: Dict, market_data: Dict) -> int:
        """
        计算目标仓位 - 使用风险平价方法

        基于:
        1. 信号强度
        2. 个股波动率
        3. 组合风险预算
        4. 现有持仓
        """
        # 获取可用资金
        available_cash = current_positions.get('CASH', 0)

        # 获取股票波动率
        volatility = market_data[symbol].get('volatility', 0.20)

        # 目标风险贡献 = 信号置信度 * 组合最大风险
        target_risk_contribution = signal['confidence'] * self.max_portfolio_risk

        # 计算仓位: 风险预算 / 波动率
        position_value = (self.initial_cash * target_risk_contribution) / volatility

        # 应用限制
        max_position_value = self.initial_cash * self.max_position_pct
        position_value = min(position_value, max_position_value, available_cash)

        # 转换为股数
        price = market_data[symbol]['current_price']
        shares = int(position_value / price)

        return shares

    def kelly_criterion(self, win_rate: float, avg_win: float, avg_loss: float) -> float:
        """凯利公式 - 计算最优仓位比例"""
        if avg_loss == 0:
            return 0
        kelly_pct = (win_rate * avg_win - (1 - win_rate) * avg_loss) / avg_win
        # 保守起见,使用半凯利
        return max(0, min(kelly_pct * 0.5, self.max_position_pct))


# risk_management/risk_limiter.py
class RiskLimiter:
    """风险限制器 - 各类风险限额检查"""

    def __init__(self, risk_config: Dict):
        self.risk_config = risk_config

        # 限额配置
        self.max_drawdown_limit = risk_config.get('max_drawdown_limit', 0.15)  # 最大回撤15%
        self.daily_loss_limit = risk_config.get('daily_loss_limit', 0.05)  # 单日最大亏损5%
        self.max_leverage = risk_config.get('max_leverage', 1.0)  # 最大杠杆1倍(不加杠杆)
        self.max_concentration = risk_config.get('max_concentration', 0.10)  # 单股最大持仓10%

    def check_trade_limits(self, trade: Dict, current_positions: Dict,
                          portfolio_value: float, market_data: Dict) -> Tuple[bool, str]:
        """检查交易是否违反风险限制"""

        # 1. 单股集中度检查
        if trade['action'] == 'buy':
            symbol = trade['symbol']
            new_position_value = (
                current_positions.get(symbol, 0) + trade['amount']
            ) * market_data[symbol]['current_price']

            concentration = new_position_value / portfolio_value
            if concentration > self.max_concentration:
                return False, f"违反集中度限制: {concentration:.2%} > {self.max_concentration:.2%}"

        # 2. 现金充足性检查
        if trade['action'] == 'buy':
            cost = trade['amount'] * market_data[trade['symbol']]['current_price']
            if cost > current_positions.get('CASH', 0):
                return False, "现金不足"

        # 3. 组合杠杆检查
        total_position_value = sum(
            positions * market_data[symbol]['current_price']
            for symbol, positions in current_positions.items()
            if symbol != 'CASH'
        )
        leverage = total_position_value / portfolio_value
        if leverage > self.max_leverage:
            return False, f"违反杠杆限制: {leverage:.2f}x > {self.max_leverage:.2f}x"

        return True, "通过风险检查"

    def check_portfolio_risk(self, current_positions: Dict, portfolio_value: float,
                           initial_value: float, peak_value: float,
                           today_pnl: float) -> Tuple[bool, str]:
        """检查组合级别风险"""

        # 1. 回撤检查
        current_drawdown = (peak_value - portfolio_value) / peak_value
        if current_drawdown > self.max_drawdown_limit:
            return False, f"触发最大回撤限制: {current_drawdown:.2%}"

        # 2. 单日亏损检查
        daily_loss_pct = today_pnl / portfolio_value if portfolio_value > 0 else 0
        if daily_loss_pct < -self.daily_loss_limit:
            return False, f"触发单日亏损限制: {daily_loss_pct:.2%}"

        return True, "组合风险正常"


# risk_management/stop_loss_manager.py
class StopLossManager:
    """止损管理器 - 动态止损/止盈"""

    def __init__(self, stop_loss_config: Dict):
        self.config = stop_loss_config

        # 止损参数
        self.fixed_stop_loss = stop_loss_config.get('fixed_stop_loss', 0.08)  # 固定止损8%
        self.trailing_stop_pct = stop_loss_config.get('trailing_stop', 0.10)  # 移动止损10%
        self.profit_target = stop_loss_config.get('profit_target', 0.20)  # 止盈目标20%

        # 跟踪每只股票的最高价
        self.high_water_marks: Dict[str, float] = {}

    def check_stop_loss(self, symbol: str, entry_price: float,
                       current_price: float, holding_days: int) -> Tuple[bool, str]:
        """检查是否触发止损"""

        # 1. 固定止损检查
        loss_pct = (current_price - entry_price) / entry_price
        if loss_pct < -self.fixed_stop_loss:
            return True, f"触发固定止损: {loss_pct:.2%}"

        # 2. 移动止损检查(仅在盈利时启动)
        if symbol in self.high_water_marks:
            high_price = self.high_water_marks[symbol]
            trailing_loss = (current_price - high_price) / high_price
            if trailing_loss < -self.trailing_stop_pct:
                return True, f"触发移动止损: 从高点回撤{trailing_loss:.2%}"

        # 3. 更新最高价
        if symbol not in self.high_water_marks or current_price > self.high_water_marks[symbol]:
            self.high_water_marks[symbol] = current_price

        return False, "未触发止损"

    def check_take_profit(self, symbol: str, entry_price: float,
                         current_price: float) -> Tuple[bool, str]:
        """检查是否触发止盈"""
        profit_pct = (current_price - entry_price) / entry_price

        if profit_pct > self.profit_target:
            return True, f"触发止盈: {profit_pct:.2%}"

        return False, "未触发止盈"

    def should_exit_position(self, symbol: str, position_info: Dict,
                            current_price: float) -> Tuple[bool, str]:
        """综合判断是否应该退出持仓"""
        entry_price = position_info['entry_price']
        holding_days = position_info['holding_days']

        # 检查止损
        stop_loss_triggered, stop_loss_reason = self.check_stop_loss(
            symbol, entry_price, current_price, holding_days
        )
        if stop_loss_triggered:
            return True, stop_loss_reason

        # 检查止盈
        take_profit_triggered, take_profit_reason = self.check_take_profit(
            symbol, entry_price, current_price
        )
        if take_profit_triggered:
            return True, take_profit_reason

        return False, "继续持有"


# risk_management/portfolio_monitor.py
class PortfolioMonitor:
    """组合监控器 - 实时风险监控和报警"""

    def __init__(self, risk_config: Dict):
        self.risk_config = risk_config
        self.alerts: List[Dict] = []

    def monitor(self, date: str, positions: Dict, market_data: Dict,
               portfolio_metrics: Dict) -> List[Dict]:
        """组合风险监控"""
        self.alerts = []

        # 1. 持仓集中度监控
        self._check_concentration(positions, portfolio_metrics['total_value'])

        # 2. 行业暴露监控
        self._check_sector_exposure(positions, market_data)

        # 3. 波动率监控
        self._check_portfolio_volatility(portfolio_metrics)

        # 4. 相关性监控
        self._check_correlation(positions, market_data)

        # 5. 流动性监控
        self._check_liquidity(positions, market_data)

        return self.alerts

    def _check_concentration(self, positions: Dict, total_value: float):
        """检查持仓集中度"""
        for symbol, amount in positions.items():
            if symbol == 'CASH':
                continue

            position_value = amount * market_data[symbol]['current_price']
            concentration = position_value / total_value

            if concentration > 0.15:  # 单股超过15%预警
                self.alerts.append({
                    'level': 'WARNING',
                    'type': 'CONCENTRATION',
                    'message': f'{symbol}持仓集中度过高: {concentration:.2%}'
                })

    def _check_sector_exposure(self, positions: Dict, market_data: Dict):
        """检查行业暴露"""
        sector_exposure = {}
        total_value = sum(
            amount * market_data[symbol]['current_price']
            for symbol, amount in positions.items() if symbol != 'CASH'
        )

        for symbol, amount in positions.items():
            if symbol == 'CASH':
                continue

            sector = market_data[symbol].get('sector', 'Unknown')
            position_value = amount * market_data[symbol]['current_price']

            sector_exposure[sector] = sector_exposure.get(sector, 0) + position_value

        for sector, value in sector_exposure.items():
            exposure_pct = value / total_value if total_value > 0 else 0
            if exposure_pct > 0.35:  # 单行业超过35%预警
                self.alerts.append({
                    'level': 'WARNING',
                    'type': 'SECTOR_EXPOSURE',
                    'message': f'{sector}行业暴露过高: {exposure_pct:.2%}'
                })
```

#### ⚙️ 风险配置

```json
// configs/risk_config.json (新增)
{
  "position_sizing": {
    "method": "risk_parity",
    "max_position_pct": 0.10,
    "max_portfolio_risk": 0.02,
    "max_sector_exposure": 0.30,
    "kelly_fraction": 0.5
  },
  "risk_limits": {
    "max_drawdown_limit": 0.15,
    "daily_loss_limit": 0.05,
    "max_leverage": 1.0,
    "max_concentration": 0.10,
    "min_cash_reserve": 0.05
  },
  "stop_loss": {
    "enabled": true,
    "fixed_stop_loss": 0.08,
    "trailing_stop": 0.10,
    "profit_target": 0.20,
    "time_based_exit": {
      "enabled": true,
      "max_holding_days": 60
    }
  },
  "portfolio_monitoring": {
    "alerts_enabled": true,
    "concentration_threshold": 0.15,
    "sector_exposure_threshold": 0.35,
    "volatility_threshold": 0.30
  }
}
```

---

### 5️⃣ 回测与归因系统 (Backtest & Attribution)

#### 📊 完善的回测框架

```python
# backtest/ (新增目录)
backtest/
├── __init__.py
├── backtest_engine.py       # 回测引擎
├── performance_analyzer.py  # 绩效分析
├── attribution_analyzer.py  # 归因分析
└── report_generator.py      # 报告生成
```

#### 🔧 回测实现

```python
# backtest/performance_analyzer.py
class PerformanceAnalyzer:
    """绩效分析器 - 全面的策略评估"""

    def calculate_metrics(self, returns: pd.Series, positions: pd.DataFrame,
                         benchmark_returns: pd.Series = None) -> Dict:
        """计算全面的绩效指标"""

        metrics = {}

        # 1. 收益指标
        metrics['total_return'] = (1 + returns).prod() - 1
        metrics['annualized_return'] = (1 + metrics['total_return']) ** (252 / len(returns)) - 1
        metrics['cumulative_returns'] = (1 + returns).cumprod()

        # 2. 风险指标
        metrics['volatility'] = returns.std() * np.sqrt(252)
        metrics['downside_deviation'] = self._downside_deviation(returns)
        metrics['max_drawdown'] = self._max_drawdown((1 + returns).cumprod())
        metrics['var_95'] = returns.quantile(0.05)  # 95% VaR
        metrics['cvar_95'] = returns[returns <= metrics['var_95']].mean()  # CVaR

        # 3. 风险调整收益
        risk_free_rate = 0.02 / 252  # 假设年化无风险利率2%
        excess_returns = returns - risk_free_rate

        metrics['sharpe_ratio'] = (
            excess_returns.mean() / returns.std() * np.sqrt(252)
            if returns.std() != 0 else 0
        )

        metrics['sortino_ratio'] = (
            excess_returns.mean() / self._downside_deviation(returns) * np.sqrt(252)
            if self._downside_deviation(returns) != 0 else 0
        )

        metrics['calmar_ratio'] = (
            metrics['annualized_return'] / abs(metrics['max_drawdown'])
            if metrics['max_drawdown'] != 0 else 0
        )

        # 4. 交易指标
        trades = self._extract_trades(positions)
        metrics['total_trades'] = len(trades)
        metrics['win_rate'] = len([t for t in trades if t['pnl'] > 0]) / len(trades) if trades else 0
        metrics['avg_win'] = np.mean([t['pnl'] for t in trades if t['pnl'] > 0]) if trades else 0
        metrics['avg_loss'] = np.mean([t['pnl'] for t in trades if t['pnl'] < 0]) if trades else 0
        metrics['profit_factor'] = (
            abs(sum(t['pnl'] for t in trades if t['pnl'] > 0)) /
            abs(sum(t['pnl'] for t in trades if t['pnl'] < 0))
            if any(t['pnl'] < 0 for t in trades) else float('inf')
        )

        # 5. 相对指标(如果有基准)
        if benchmark_returns is not None:
            metrics['alpha'], metrics['beta'] = self._calculate_alpha_beta(
                returns, benchmark_returns, risk_free_rate
            )
            metrics['information_ratio'] = self._information_ratio(returns, benchmark_returns)
            metrics['tracking_error'] = (returns - benchmark_returns).std() * np.sqrt(252)

        return metrics

    def _max_drawdown(self, cumulative_returns: pd.Series) -> float:
        """计算最大回撤"""
        running_max = cumulative_returns.expanding().max()
        drawdown = (cumulative_returns - running_max) / running_max
        return drawdown.min()

    def _downside_deviation(self, returns: pd.Series, target_return: float = 0) -> float:
        """计算下行偏差"""
        downside_returns = returns[returns < target_return]
        return np.sqrt((downside_returns ** 2).mean())


# backtest/attribution_analyzer.py
class AttributionAnalyzer:
    """归因分析器 - 解析收益来源"""

    def factor_attribution(self, returns: pd.Series, factor_exposures: pd.DataFrame,
                          factor_returns: pd.DataFrame) -> Dict:
        """因子归因分析"""

        attribution = {}

        # 计算各因子对收益的贡献
        for factor in factor_returns.columns:
            factor_contribution = (
                factor_exposures[factor] * factor_returns[factor]
            ).sum()

            attribution[f'{factor}_contribution'] = factor_contribution
            attribution[f'{factor}_pct'] = factor_contribution / returns.sum()

        # 残差(选股能力)
        total_factor_return = sum(attribution[f'{f}_contribution']
                                 for f in factor_returns.columns)
        attribution['alpha_contribution'] = returns.sum() - total_factor_return
        attribution['alpha_pct'] = attribution['alpha_contribution'] / returns.sum()

        return attribution

    def sector_attribution(self, positions: pd.DataFrame, returns: pd.DataFrame,
                          benchmark_weights: pd.DataFrame) -> Dict:
        """行业归因分析"""

        # 1. 配置效应(超配/低配)
        # 2. 选股效应(行业内选股)
        # 3. 交互效应

        pass


# backtest/report_generator.py
class ReportGenerator:
    """报告生成器 - 生成专业回测报告"""

    def generate_html_report(self, metrics: Dict, trades: List,
                            equity_curve: pd.Series) -> str:
        """生成HTML回测报告"""

        html = f"""
<!DOCTYPE html>
<html>
<head>
    <title>AI-Trader 回测报告</title>
    <style>
        body {{ font-family: Arial, sans-serif; margin: 20px; }}
        .metric {{ margin: 10px 0; }}
        .metric-label {{ font-weight: bold; }}
        table {{ border-collapse: collapse; width: 100%; }}
        th, td {{ border: 1px solid #ddd; padding: 8px; text-align: left; }}
        th {{ background-color: #4CAF50; color: white; }}
    </style>
</head>
<body>
    <h1>回测报告</h1>

    <h2>绩效概览</h2>
    <div class="metric">
        <span class="metric-label">总收益率:</span> {metrics['total_return']:.2%}
    </div>
    <div class="metric">
        <span class="metric-label">年化收益率:</span> {metrics['annualized_return']:.2%}
    </div>
    <div class="metric">
        <span class="metric-label">夏普比率:</span> {metrics['sharpe_ratio']:.2f}
    </div>
    <div class="metric">
        <span class="metric-label">最大回撤:</span> {metrics['max_drawdown']:.2%}
    </div>
    <div class="metric">
        <span class="metric-label">胜率:</span> {metrics['win_rate']:.2%}
    </div>

    <!-- 添加图表、交易记录等 -->

</body>
</html>
        """

        return html
```

---

### 6️⃣ 策略提示词升级

#### 📝 增强的AI提示词

```python
# prompts/hybrid_agent_prompt.py (新增)
hybrid_agent_system_prompt = """
你是一个结合量化分析和基本面研究的专业投资顾问。

🎯 你的任务:
基于量化因子分析结果和市场信息,做出明智的投资决策。

📊 你拥有的工具:
1. get_factor_analysis(symbol) - 获取股票的全面因子分析
2. get_price_local(symbol, date) - 获取历史价格数据
3. search_information(query) - 搜索市场新闻和分析
4. buy(symbol, amount) - 买入股票
5. sell(symbol, amount) - 卖出股票

💡 决策框架:
1. 量化筛选: 优先考虑量化因子得分高的股票
2. 基本面验证: 使用搜索工具验证公司基本面
3. 风险评估: 评估潜在风险(波动率、行业风险等)
4. 组合管理: 考虑分散化和仓位管理
5. 执行决策: 明确的买卖决策

📈 量化信号解读:
- factor_score > 0.5: 强烈买入信号
- factor_score 0.2-0.5: 买入信号
- factor_score -0.2-0.2: 中性,观望
- factor_score -0.5--0.2: 卖出信号
- factor_score < -0.5: 强烈卖出信号

🔍 重点关注的因子:
- 价值因子: PE, PB, 股息率 (寻找被低估的股票)
- 动量因子: 价格动量, RSI (捕捉趋势)
- 质量因子: ROE, 利润率 (选择优质公司)
- 风险因子: 波动率, Beta (控制风险)

⚠️ 风险控制原则:
- 单只股票持仓不超过组合的10%
- 保持至少5%的现金储备
- 亏损超过8%及时止损
- 盈利超过20%考虑止盈

🎓 分析流程:
1. 审阅量化分析结果
2. 识别高分股票(factor_score > 0.3)
3. 对高分股票进行深度研究(搜索新闻、分析师报告)
4. 评估现有持仓,决定是否调仓
5. 执行交易并说明理由

当前信息:
日期: {date}
当前持仓: {positions}
量化分析结果: {quant_signals}

开始你的分析和决策。完成后输出 {STOP_SIGNAL}
"""
```

---

## 📈 实施路线图

### 🎯 Phase 1: 数据与因子基础 (2-3周)

- [ ] 扩展数据源(基本面、技术指标)
- [ ] 构建因子库(价值、动量、质量、风险)
- [ ] 实现因子计算引擎
- [ ] 添加因子数据获取工具

### 🎯 Phase 2: 混合决策引擎 (2-3周)

- [ ] 实现量化分析器
- [ ] 改造AI决策器
- [ ] 开发信号合成器
- [ ] 集成HybridAgent

### 🎯 Phase 3: 风险管理系统 (2周)

- [ ] 实现仓位管理器
- [ ] 开发风险限制器
- [ ] 添加止损管理
- [ ] 构建组合监控系统

### 🎯 Phase 4: 回测与优化 (2周)

- [ ] 完善回测引擎
- [ ] 实现绩效分析
- [ ] 开发归因分析
- [ ] 生成专业报告

### 🎯 Phase 5: 测试与优化 (2周)

- [ ] 历史回测验证
- [ ] 参数优化
- [ ] 压力测试
- [ ] 性能调优

---

## 🎓 核心量化理念总结

### 1. **数据驱动决策**
   - 不依赖直觉,依靠数据和统计
   - 多维度数据整合
   - 历史规律的挖掘

### 2. **因子投资框架**
   - 价值、动量、质量、风险多因子
   - 因子组合优化
   - 动态因子权重

### 3. **风险第一**
   - 仓位管理是核心
   - 多层次风控体系
   - 止损/止盈纪律

### 4. **量化+AI协同**
   - 量化提供系统性
   - AI提供灵活性
   - 两者相互验证

### 5. **回测验证**
   - 严格的回测流程
   - 多维度绩效评估
   - 归因分析找原因

### 6. **持续优化**
   - 参数定期优化
   - 因子定期更新
   - 策略迭代进化

---

## 📚 推荐学习资源

### 📖 经典书籍
1. **《量化投资:策略与技术》** - 丁鹏
2. **《主动投资组合管理》** - Grinold & Kahn
3. **《打开量化投资的黑箱》** - Rishi K. Narang
4. **《因子投资:方法与实践》** - Andrew Ang

### 🌐 在线资源
1. Quantopian Research (因子研究)
2. QuantConnect文档 (回测框架)
3. Alpha Architect博客 (因子投资)
4. Two Sigma因子库 (开源因子)

---

## 💡 总结

这个改进方案的核心思想是:

1. **保留AI的优势** - 灵活决策、自然语言理解、市场洞察
2. **补充量化的优势** - 系统性、可回测、风险控制
3. **两者协同** - 量化提供数据支撑,AI提供最终决策

通过这种"量化+AI混合"架构,系统将:
- ✅ 更加可靠(有量化因子支撑)
- ✅ 更加安全(多层次风控)
- ✅ 更加可解释(因子归因)
- ✅ 更容易优化(量化框架支持参数优化)

这就是一个现代化的、专业的AI量化交易系统应有的样子。
