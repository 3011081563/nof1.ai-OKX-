# 开发者贡献指南

## 🎯 欢迎贡献

感谢您对OKX AI交易系统的关注！我们欢迎所有形式的贡献，包括但不限于：

- 🐛 Bug报告和修复
- ✨ 新功能开发
- 📚 文档改进
- 🧪 测试用例添加
- 🎨 UI/UX改进
- 🔧 性能优化
- 🌐 国际化支持

## 📋 贡献类型

### 🐛 Bug修复
- 修复已知问题
- 提高系统稳定性
- 优化错误处理

### ✨ 功能开发
- 新的交易策略
- AI模型改进
- 风险控制增强
- 监控和报警功能

### 📚 文档贡献
- API文档完善
- 使用教程编写
- 代码注释改进
- 翻译工作

### 🧪 测试贡献
- 单元测试编写
- 集成测试添加
- 性能测试优化
- 安全测试加强

## 🚀 快速开始

### 1. 环境准备

#### 1.1 Fork项目
```bash
# 1. 在GitHub上Fork项目到您的账户
# 2. 克隆您的Fork到本地
git clone https://github.com/YOUR_USERNAME/okx-ai-trader.git
cd okx-ai-trader

# 3. 添加上游仓库
git remote add upstream https://github.com/ORIGINAL_OWNER/okx-ai-trader.git
```

#### 1.2 开发环境设置
```bash
# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或
venv\Scripts\activate     # Windows

# 安装开发依赖
pip install -r requirements-dev.txt

# 安装pre-commit钩子
pre-commit install
```

#### 1.3 配置开发环境
```bash
# 复制开发配置
cp .env.example .env.dev

# 编辑开发配置
nano .env.dev
```

### 2. 开发流程

#### 2.1 创建功能分支
```bash
# 同步最新代码
git fetch upstream
git checkout main
git merge upstream/main

# 创建功能分支
git checkout -b feature/your-feature-name
# 或
git checkout -b bugfix/issue-number
```

#### 2.2 开发规范

##### 代码风格
```python
# 使用Black格式化代码
black .

# 使用isort整理导入
isort .

# 使用flake8检查代码质量
flake8 .

# 使用mypy进行类型检查
mypy .
```

##### 提交规范
```bash
# 提交消息格式
<type>(<scope>): <subject>

<body>

<footer>
```

**提交类型 (type):**
- `feat`: 新功能
- `fix`: Bug修复
- `docs`: 文档更新
- `style`: 代码格式化
- `refactor`: 代码重构
- `test`: 测试相关
- `chore`: 构建过程或辅助工具的变动

**示例:**
```bash
git commit -m "feat(trading): add new momentum strategy

- Implement RSI-based momentum detection
- Add configurable parameters for strategy
- Include comprehensive backtesting results

Closes #123"
```

#### 2.3 测试要求

##### 运行测试套件
```bash
# 运行所有测试
pytest

# 运行特定测试文件
pytest tests/test_trading_engine.py

# 运行带覆盖率的测试
pytest --cov=app --cov-report=html

# 运行性能测试
pytest tests/performance/ -v
```

##### 编写测试
```python
# tests/test_new_feature.py
import pytest
from unittest.mock import Mock, patch
from app.new_feature import NewFeatureClass

class TestNewFeature:
    """新功能测试类"""
    
    def setup_method(self):
        """测试前置设置"""
        self.feature = NewFeatureClass()
    
    def test_basic_functionality(self):
        """测试基本功能"""
        result = self.feature.basic_method()
        assert result is not None
        assert isinstance(result, dict)
    
    @patch('app.new_feature.external_api_call')
    def test_with_mock(self, mock_api):
        """测试外部依赖"""
        mock_api.return_value = {"status": "success"}
        result = self.feature.method_with_api_call()
        assert result["status"] == "success"
        mock_api.assert_called_once()
    
    def test_error_handling(self):
        """测试错误处理"""
        with pytest.raises(ValueError):
            self.feature.method_that_should_raise_error(invalid_input=True)
```

## 🏗️ 项目架构

### 目录结构
```
okx-ai-trader/
├── app/                    # 主应用代码
│   ├── __init__.py
│   ├── ai_trader.py       # AI交易核心
│   ├── okx_client.py      # OKX API客户端
│   ├── risk_manager.py    # 风险管理
│   ├── position_manager.py # 仓位管理
│   ├── compliance_validator.py # 合规验证
│   └── utils/             # 工具函数
├── tests/                 # 测试代码
│   ├── unit/             # 单元测试
│   ├── integration/      # 集成测试
│   └── performance/      # 性能测试
├── docs/                 # 文档
├── scripts/              # 脚本工具
├── config/               # 配置文件
├── logs/                 # 日志文件
├── requirements.txt      # 生产依赖
├── requirements-dev.txt  # 开发依赖
├── .pre-commit-config.yaml # 预提交钩子
├── pytest.ini           # 测试配置
├── mypy.ini             # 类型检查配置
└── setup.cfg            # 项目配置
```

### 核心模块说明

#### AI交易引擎 (ai_trader.py)
```python
class AITrader:
    """AI交易引擎核心类
    
    负责：
    - AI决策生成
    - 交易执行
    - 风险控制集成
    - 仓位管理协调
    """
    
    def __init__(self, config: Dict[str, Any]):
        """初始化AI交易引擎"""
        pass
    
    async def analyze_market(self) -> Dict[str, Any]:
        """市场分析"""
        pass
    
    async def make_trading_decision(self) -> TradingDecision:
        """生成交易决策"""
        pass
    
    async def execute_trading_decision(self, decision: TradingDecision) -> bool:
        """执行交易决策"""
        pass
```

#### 风险管理器 (risk_manager.py)
```python
class RiskManager:
    """风险管理器
    
    负责：
    - 风险评估
    - 仓位限制
    - 止损止盈
    - 资金保护
    """
    
    def assess_risk(self, decision: TradingDecision) -> RiskAssessment:
        """风险评估"""
        pass
    
    def validate_position_size(self, size: float, symbol: str) -> bool:
        """验证仓位大小"""
        pass
```

## 🔧 开发工具配置

### VS Code配置
```json
// .vscode/settings.json
{
    "python.defaultInterpreterPath": "./venv/bin/python",
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.linting.mypyEnabled": true,
    "python.formatting.provider": "black",
    "python.sortImports.args": ["--profile", "black"],
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    },
    "files.exclude": {
        "**/__pycache__": true,
        "**/*.pyc": true,
        ".pytest_cache": true,
        ".coverage": true,
        "htmlcov": true
    }
}
```

### Pre-commit配置
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.4.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: check-merge-conflict

  - repo: https://github.com/psf/black
    rev: 23.3.0
    hooks:
      - id: black
        language_version: python3

  - repo: https://github.com/pycqa/isort
    rev: 5.12.0
    hooks:
      - id: isort
        args: ["--profile", "black"]

  - repo: https://github.com/pycqa/flake8
    rev: 6.0.0
    hooks:
      - id: flake8
        args: [--max-line-length=88, --extend-ignore=E203]

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.3.0
    hooks:
      - id: mypy
        additional_dependencies: [types-requests, types-redis]
```

### 测试配置
```ini
# pytest.ini
[tool:pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = 
    -v
    --strict-markers
    --disable-warnings
    --tb=short
markers =
    unit: Unit tests
    integration: Integration tests
    performance: Performance tests
    slow: Slow running tests
```

## 📝 代码规范

### Python代码规范

#### 1. 命名规范
```python
# 类名：PascalCase
class TradingEngine:
    pass

# 函数和变量名：snake_case
def calculate_position_size():
    pass

user_balance = 1000.0

# 常量：UPPER_SNAKE_CASE
MAX_POSITION_SIZE = 10.0
API_TIMEOUT = 30

# 私有成员：前缀下划线
class MyClass:
    def __init__(self):
        self._private_var = None
        self.__very_private = None
```

#### 2. 文档字符串
```python
def calculate_risk_metrics(
    position_size: float,
    entry_price: float,
    stop_loss: float,
    account_balance: float
) -> Dict[str, float]:
    """计算风险指标
    
    Args:
        position_size: 仓位大小
        entry_price: 入场价格
        stop_loss: 止损价格
        account_balance: 账户余额
    
    Returns:
        包含风险指标的字典:
        - risk_amount: 风险金额
        - risk_percentage: 风险百分比
        - reward_risk_ratio: 盈亏比
    
    Raises:
        ValueError: 当输入参数无效时
        
    Example:
        >>> metrics = calculate_risk_metrics(1.0, 100.0, 95.0, 10000.0)
        >>> print(metrics['risk_percentage'])
        0.05
    """
    if position_size <= 0:
        raise ValueError("Position size must be positive")
    
    # 计算逻辑...
    return {
        "risk_amount": risk_amount,
        "risk_percentage": risk_percentage,
        "reward_risk_ratio": reward_risk_ratio
    }
```

#### 3. 类型注解
```python
from typing import Dict, List, Optional, Union, Callable
from dataclasses import dataclass
from enum import Enum

class OrderType(Enum):
    """订单类型枚举"""
    MARKET = "market"
    LIMIT = "limit"
    STOP = "stop"

@dataclass
class TradingDecision:
    """交易决策数据类"""
    symbol: str
    action: str
    size: float
    price: Optional[float] = None
    stop_loss: Optional[float] = None
    take_profit: Optional[float] = None

class TradingEngine:
    """交易引擎类"""
    
    def __init__(self, config: Dict[str, Any]) -> None:
        self.config = config
        self.positions: Dict[str, float] = {}
    
    def execute_order(
        self,
        symbol: str,
        order_type: OrderType,
        size: float,
        price: Optional[float] = None
    ) -> bool:
        """执行订单"""
        # 实现逻辑...
        return True
```

#### 4. 错误处理
```python
import logging
from typing import Optional

logger = logging.getLogger(__name__)

class TradingError(Exception):
    """交易相关错误基类"""
    pass

class InsufficientFundsError(TradingError):
    """资金不足错误"""
    pass

class InvalidOrderError(TradingError):
    """无效订单错误"""
    pass

def place_order(symbol: str, size: float) -> Optional[str]:
    """下单函数
    
    Returns:
        订单ID，如果失败返回None
    """
    try:
        # 验证参数
        if size <= 0:
            raise InvalidOrderError(f"Invalid order size: {size}")
        
        # 检查资金
        if not _check_sufficient_funds(size):
            raise InsufficientFundsError("Insufficient funds for order")
        
        # 执行下单
        order_id = _execute_order_api(symbol, size)
        logger.info(f"Order placed successfully: {order_id}")
        return order_id
        
    except TradingError as e:
        logger.error(f"Trading error: {e}")
        return None
    except Exception as e:
        logger.error(f"Unexpected error placing order: {e}")
        return None
```

### 配置管理规范

#### 配置文件结构
```python
# config/settings.py
from dataclasses import dataclass
from typing import Dict, Any
import os

@dataclass
class APIConfig:
    """API配置"""
    okx_api_key: str
    okx_secret_key: str
    okx_passphrase: str
    okx_sandbox: bool = True
    
@dataclass
class RiskConfig:
    """风险控制配置"""
    max_daily_loss_rate: float = 0.05
    max_position_size: float = 1.0
    leverage_limit: int = 10
    
@dataclass
class AppConfig:
    """应用配置"""
    api: APIConfig
    risk: RiskConfig
    log_level: str = "INFO"
    
    @classmethod
    def from_env(cls) -> 'AppConfig':
        """从环境变量加载配置"""
        return cls(
            api=APIConfig(
                okx_api_key=os.getenv("OKX_API_KEY", ""),
                okx_secret_key=os.getenv("OKX_SECRET_KEY", ""),
                okx_passphrase=os.getenv("OKX_PASSPHRASE", ""),
                okx_sandbox=os.getenv("OKX_SANDBOX", "true").lower() == "true"
            ),
            risk=RiskConfig(
                max_daily_loss_rate=float(os.getenv("MAX_DAILY_LOSS_RATE", "0.05")),
                max_position_size=float(os.getenv("MAX_POSITION_SIZE", "1.0")),
                leverage_limit=int(os.getenv("LEVERAGE_LIMIT", "10"))
            ),
            log_level=os.getenv("LOG_LEVEL", "INFO")
        )
```

## 🧪 测试指南

### 测试分类

#### 1. 单元测试
```python
# tests/unit/test_risk_manager.py
import pytest
from unittest.mock import Mock, patch
from app.risk_manager import RiskManager
from app.models import TradingDecision

class TestRiskManager:
    """风险管理器单元测试"""
    
    def setup_method(self):
        """测试前置设置"""
        self.risk_manager = RiskManager({
            "max_daily_loss_rate": 0.05,
            "max_position_size": 1.0
        })
    
    def test_calculate_position_risk(self):
        """测试仓位风险计算"""
        decision = TradingDecision(
            symbol="BTC-USDT-SWAP",
            action="open_long",
            size=0.5,
            price=50000.0,
            stop_loss=49000.0
        )
        
        risk = self.risk_manager.calculate_position_risk(decision, 10000.0)
        
        assert risk["risk_amount"] == 500.0  # (50000-49000) * 0.5
        assert risk["risk_percentage"] == 0.05  # 500/10000
    
    def test_validate_daily_loss_limit(self):
        """测试日损失限制验证"""
        # 模拟当日已亏损4%
        with patch.object(self.risk_manager, 'get_daily_pnl', return_value=-400.0):
            # 新交易风险1%，总计5%，应该被拒绝
            result = self.risk_manager.validate_daily_loss_limit(100.0, 10000.0)
            assert result is False
            
        # 模拟当日已亏损3%
        with patch.object(self.risk_manager, 'get_daily_pnl', return_value=-300.0):
            # 新交易风险1%，总计4%，应该通过
            result = self.risk_manager.validate_daily_loss_limit(100.0, 10000.0)
            assert result is True
```

#### 2. 集成测试
```python
# tests/integration/test_trading_flow.py
import pytest
import asyncio
from app.ai_trader import AITrader
from app.okx_client import OKXClient

@pytest.mark.integration
class TestTradingFlow:
    """交易流程集成测试"""
    
    @pytest.fixture
    def trader(self):
        """创建测试用的交易器"""
        config = {
            "okx_sandbox": True,  # 使用沙盒环境
            "risk_config": {
                "max_daily_loss_rate": 0.01,  # 测试用较小限制
                "max_position_size": 0.1
            }
        }
        return AITrader(config)
    
    @pytest.mark.asyncio
    async def test_complete_trading_cycle(self, trader):
        """测试完整交易周期"""
        # 1. 市场分析
        market_data = await trader.analyze_market()
        assert market_data is not None
        assert "price" in market_data
        
        # 2. 生成交易决策
        decision = await trader.make_trading_decision()
        assert decision is not None
        
        # 3. 执行交易 (在沙盒环境)
        if decision.action != "hold":
            result = await trader.execute_trading_decision(decision)
            assert result is True
    
    @pytest.mark.asyncio
    async def test_risk_control_integration(self, trader):
        """测试风险控制集成"""
        # 模拟高风险决策
        high_risk_decision = TradingDecision(
            symbol="BTC-USDT-SWAP",
            action="open_long",
            size=10.0,  # 超大仓位
            price=50000.0
        )
        
        # 应该被风险控制拒绝
        result = await trader.execute_trading_decision(high_risk_decision)
        assert result is False
```

#### 3. 性能测试
```python
# tests/performance/test_performance.py
import pytest
import time
import asyncio
from concurrent.futures import ThreadPoolExecutor
from app.ai_trader import AITrader

@pytest.mark.performance
class TestPerformance:
    """性能测试"""
    
    def test_market_analysis_performance(self, trader):
        """测试市场分析性能"""
        start_time = time.time()
        
        # 执行100次市场分析
        for _ in range(100):
            asyncio.run(trader.analyze_market())
        
        end_time = time.time()
        avg_time = (end_time - start_time) / 100
        
        # 平均每次分析应在1秒内完成
        assert avg_time < 1.0
    
    def test_concurrent_requests(self, trader):
        """测试并发请求性能"""
        def make_request():
            return asyncio.run(trader.get_account_balance())
        
        start_time = time.time()
        
        # 并发执行50个请求
        with ThreadPoolExecutor(max_workers=10) as executor:
            futures = [executor.submit(make_request) for _ in range(50)]
            results = [future.result() for future in futures]
        
        end_time = time.time()
        total_time = end_time - start_time
        
        # 50个并发请求应在10秒内完成
        assert total_time < 10.0
        assert len(results) == 50
```

### 测试数据管理

#### 测试夹具 (Fixtures)
```python
# tests/conftest.py
import pytest
from unittest.mock import Mock
from app.okx_client import OKXClient
from app.ai_trader import AITrader

@pytest.fixture
def mock_okx_client():
    """模拟OKX客户端"""
    client = Mock(spec=OKXClient)
    client.get_account_balance.return_value = {
        "USDT": {"available": "10000.0", "frozen": "0.0"}
    }
    client.get_ticker.return_value = {
        "symbol": "BTC-USDT-SWAP",
        "last": "50000.0",
        "bid": "49999.0",
        "ask": "50001.0"
    }
    return client

@pytest.fixture
def sample_market_data():
    """示例市场数据"""
    return {
        "symbol": "BTC-USDT-SWAP",
        "price": 50000.0,
        "volume": 1000000.0,
        "change_24h": 0.02,
        "rsi": 65.0,
        "macd": {"macd": 100.0, "signal": 80.0, "histogram": 20.0}
    }

@pytest.fixture
def test_config():
    """测试配置"""
    return {
        "okx_sandbox": True,
        "risk_config": {
            "max_daily_loss_rate": 0.05,
            "max_position_size": 1.0,
            "leverage_limit": 10
        },
        "ai_config": {
            "model": "gpt-4",
            "temperature": 0.1,
            "max_tokens": 1000
        }
    }
```

## 📊 性能优化指南

### 代码优化

#### 1. 异步编程
```python
import asyncio
import aiohttp
from typing import List, Dict, Any

class OptimizedTrader:
    """优化的交易器"""
    
    def __init__(self):
        self.session = aiohttp.ClientSession()
    
    async def fetch_multiple_symbols(self, symbols: List[str]) -> Dict[str, Any]:
        """并发获取多个交易对数据"""
        tasks = [self.fetch_symbol_data(symbol) for symbol in symbols]
        results = await asyncio.gather(*tasks, return_exceptions=True)
        
        return {
            symbol: result for symbol, result in zip(symbols, results)
            if not isinstance(result, Exception)
        }
    
    async def fetch_symbol_data(self, symbol: str) -> Dict[str, Any]:
        """获取单个交易对数据"""
        async with self.session.get(f"/api/v1/ticker/{symbol}") as response:
            return await response.json()
    
    async def __aenter__(self):
        return self
    
    async def __aexit__(self, exc_type, exc_val, exc_tb):
        await self.session.close()
```

#### 2. 缓存优化
```python
import redis
import json
from functools import wraps
from typing import Any, Callable

class CacheManager:
    """缓存管理器"""
    
    def __init__(self, redis_client: redis.Redis):
        self.redis = redis_client
    
    def cache_result(self, ttl: int = 300):
        """结果缓存装饰器"""
        def decorator(func: Callable) -> Callable:
            @wraps(func)
            async def wrapper(*args, **kwargs):
                # 生成缓存键
                cache_key = f"{func.__name__}:{hash(str(args) + str(kwargs))}"
                
                # 尝试从缓存获取
                cached_result = self.redis.get(cache_key)
                if cached_result:
                    return json.loads(cached_result)
                
                # 执行函数并缓存结果
                result = await func(*args, **kwargs)
                self.redis.setex(cache_key, ttl, json.dumps(result))
                return result
            
            return wrapper
        return decorator

# 使用示例
cache_manager = CacheManager(redis.Redis())

class MarketDataProvider:
    @cache_manager.cache_result(ttl=60)  # 缓存1分钟
    async def get_market_data(self, symbol: str) -> Dict[str, Any]:
        """获取市场数据（带缓存）"""
        # 实际的API调用
        pass
```

#### 3. 内存优化
```python
import gc
from typing import Generator, Iterator
import weakref

class MemoryOptimizedTrader:
    """内存优化的交易器"""
    
    def __init__(self):
        self._observers = weakref.WeakSet()  # 使用弱引用
    
    def process_large_dataset(self, data_source: Iterator) -> Generator:
        """流式处理大数据集"""
        for chunk in self._chunk_data(data_source, chunk_size=1000):
            # 处理数据块
            processed_chunk = self._process_chunk(chunk)
            yield processed_chunk
            
            # 主动垃圾回收
            if len(processed_chunk) > 10000:
                gc.collect()
    
    def _chunk_data(self, data: Iterator, chunk_size: int) -> Generator:
        """将数据分块"""
        chunk = []
        for item in data:
            chunk.append(item)
            if len(chunk) >= chunk_size:
                yield chunk
                chunk = []
        if chunk:
            yield chunk
```

### 数据库优化

#### Redis优化配置
```python
import redis.asyncio as redis
from redis.asyncio.connection import ConnectionPool

class OptimizedRedisClient:
    """优化的Redis客户端"""
    
    def __init__(self):
        # 连接池配置
        self.pool = ConnectionPool(
            host='localhost',
            port=6379,
            max_connections=50,  # 最大连接数
            retry_on_timeout=True,
            socket_keepalive=True,
            socket_keepalive_options={},
            health_check_interval=30
        )
        self.redis = redis.Redis(connection_pool=self.pool)
    
    async def batch_set(self, data: Dict[str, Any], ttl: int = 300):
        """批量设置数据"""
        pipe = self.redis.pipeline()
        for key, value in data.items():
            pipe.setex(key, ttl, json.dumps(value))
        await pipe.execute()
    
    async def batch_get(self, keys: List[str]) -> Dict[str, Any]:
        """批量获取数据"""
        pipe = self.redis.pipeline()
        for key in keys:
            pipe.get(key)
        
        results = await pipe.execute()
        return {
            key: json.loads(result) if result else None
            for key, result in zip(keys, results)
        }
```

## 🚀 提交流程

### 1. 代码检查
```bash
# 运行所有检查
make check

# 或手动运行
black --check .
isort --check-only .
flake8 .
mypy .
pytest --cov=app --cov-fail-under=80
```

### 2. 提交代码
```bash
# 添加更改
git add .

# 提交（会自动运行pre-commit钩子）
git commit -m "feat(trading): add new momentum strategy"

# 推送到您的fork
git push origin feature/momentum-strategy
```

### 3. 创建Pull Request

#### PR模板
```markdown
## 📝 变更描述
简要描述此PR的目的和变更内容。

## 🔧 变更类型
- [ ] Bug修复
- [ ] 新功能
- [ ] 文档更新
- [ ] 性能优化
- [ ] 代码重构
- [ ] 测试改进

## 🧪 测试
- [ ] 添加了新的测试用例
- [ ] 所有现有测试通过
- [ ] 手动测试完成

## 📋 检查清单
- [ ] 代码遵循项目规范
- [ ] 添加了必要的文档
- [ ] 更新了相关配置
- [ ] 考虑了向后兼容性

## 🔗 相关Issue
Closes #123

## 📸 截图/演示
如果适用，请添加截图或演示。

## 📝 额外说明
任何需要特别注意的地方。
```

### 4. 代码审查

#### 审查要点
- **功能正确性**: 代码是否实现了预期功能
- **性能影响**: 是否对系统性能有负面影响
- **安全性**: 是否引入安全风险
- **可维护性**: 代码是否易于理解和维护
- **测试覆盖**: 是否有足够的测试覆盖

#### 响应审查意见
```bash
# 根据审查意见修改代码
git add .
git commit -m "fix: address review comments"
git push origin feature/momentum-strategy
```

## 🏆 贡献者认可

### 贡献者等级

#### 🥉 Bronze Contributor
- 提交1-5个PR
- 修复bug或改进文档
- 获得Bronze徽章

#### 🥈 Silver Contributor  
- 提交6-15个PR
- 添加新功能或重要优化
- 获得Silver徽章和项目感谢

#### 🥇 Gold Contributor
- 提交16+个PR
- 重大功能开发或架构改进
- 获得Gold徽章和特别鸣谢

#### 💎 Core Contributor
- 长期活跃贡献者
- 参与项目规划和决策
- 获得Maintainer权限

### 贡献者权益

- **代码署名**: 在AUTHORS文件中列出
- **特别感谢**: 在README中特别鸣谢
- **优先支持**: 获得技术问题优先解答
- **内测权限**: 提前体验新功能
- **社区荣誉**: 在社区中获得认可

## 📞 获取帮助

### 联系方式

- **GitHub Issues**: 报告bug或请求功能
- **GitHub Discussions**: 技术讨论和问答
- **Email**: dev@okx-ai-trader.com
- **微信群**: 扫描README中的二维码

### 常见问题

#### Q: 如何设置开发环境？
A: 请参考本文档的"快速开始"部分，或查看README.md。

#### Q: 代码风格检查失败怎么办？
A: 运行 `black .` 和 `isort .` 自动格式化代码。

#### Q: 测试失败怎么办？
A: 检查测试日志，确保环境配置正确，必要时联系维护者。

#### Q: 如何添加新的交易策略？
A: 参考现有策略实现，继承基础策略类，并添加相应测试。

---

**🎉 感谢您的贡献！每一个PR都让这个项目变得更好！**