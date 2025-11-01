# OKX AI Trading System

🤖 基于人工智能的OKX永续合约自动交易系统

## 📋 项目简介

这是一个基于OpenAI GPT模型的智能交易系统，专门为OKX永续合约市场设计。系统集成了先进的风险控制机制、反趋势追逐策略和智能资金管理功能。

### 🌟 核心特性

- **🧠 AI驱动决策**: 基于GPT-4的智能交易决策引擎
- **📊 多周期分析**: 支持1分钟到日线的多时间框架技术分析
- **🛡️ 严格风险控制**: 内置回撤控制、资金保护和止损机制
- **🚫 反FOMO策略**: 防止追涨杀跌的智能冷却机制
- **💰 智能资金管理**: 动态仓位管理和杠杆控制
- **📈 实时监控**: 完整的交易日志和性能监控

## ⚠️ 重要声明

**本项目仅供学习和研究使用，不构成任何投资建议。加密货币交易存在极高风险，可能导致全部资金损失。使用本系统前请充分了解相关风险。**

## 🚀 快速开始

### 环境要求

- Python 3.10+
- Redis 服务器
- OKX API 账户
- OpenAI API 密钥

### 安装步骤

1. **克隆项目**
```bash
git clone https://github.com/your-username/okx-ai-trader.git
cd okx-ai-trader
```

2. **安装依赖**
```bash
pip install -r requirements.txt
```

3. **配置环境变量**
```bash
cp .env.example .env
# 编辑 .env 文件，填入必要的API密钥
```

4. **启动Redis服务**
```bash
redis-server redis.conf
```

5. **运行系统**
```bash
python run.py
```

## 🔧 配置说明

### 环境变量配置

在 `.env` 文件中配置以下参数：

```env
# OKX API 配置
OKX_API_KEY=your_okx_api_key
OKX_SECRET_KEY=your_okx_secret_key
OKX_PASSPHRASE=your_okx_passphrase
OKX_SANDBOX=false  # 生产环境设为false，测试环境设为true

# OpenAI API 配置
OPENAI_API_KEY=your_openai_api_key
OPENAI_BASE_URL=https://api.openai.com/v1  # 可选，自定义API端点

# Redis 配置
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=your_redis_password  # 可选

# 交易配置
MAX_DAILY_LOSS_RATE=0.05  # 日最大亏损率 5%
MAX_TOTAL_MARGIN_RATE=0.3  # 最大总保证金占比 30%
LEVERAGE_LIMIT=10  # 最大杠杆倍数
```

### 风险控制参数

系统内置多层风险控制机制：

- **回撤控制**: 当未实现PnL达到特定阈值时自动采取保护措施
- **资金保护**: 基于可用余额的资金安全线
- **日损失限制**: 每日最大亏损限制
- **连续亏损保护**: 连续亏损后的强制休息期

## 📊 系统架构

```
okx-trader/
├── app/                    # 核心应用代码
│   ├── ai_trader.py       # AI交易引擎
│   ├── ai_prompt.py       # AI提示词模板
│   ├── compliance_validator.py  # 合规性验证
│   ├── okx_client.py      # OKX API客户端
│   ├── position_manager.py # 仓位管理
│   └── ...
├── logs/                  # 交易日志
├── data/                  # 数据存储
├── scripts/               # 部署脚本
└── requirements.txt       # 依赖包
```

## 🎯 使用指南

### 基本交易流程

1. **系统启动**: 运行 `python run.py` 启动交易系统
2. **市场监控**: 系统自动监控Top10永续合约市场
3. **AI分析**: 基于多周期数据进行智能分析
4. **风险评估**: 执行严格的风险控制检查
5. **交易执行**: 在满足所有条件时执行交易决策
6. **持续监控**: 实时监控仓位和风险状况

### 手动交易指令

系统支持手动交易指令，格式如下：

```json
{
  "action": "open_long",
  "inst_id": "ETH-USDT-SWAP",
  "leverage": 5,
  "price": 2500.0,
  "size": 0.1,
  "stop_loss": 2450.0,
  "take_profit": 2600.0,
  "reason": "详细的分析理由..."
}
```

### 监控和日志

- **实时日志**: 查看 `logs/trader-YYYY-MM-DD.log`
- **错误日志**: 查看 `logs/trader-error-YYYY-MM-DD.log`
- **Redis监控**: 使用Redis客户端查看实时数据

## 🛡️ 风险管理

### 内置保护机制

1. **严格止损**: 每笔交易必须设置止损
2. **仓位限制**: 单个合约最大仓位限制
3. **杠杆控制**: 动态杠杆调整机制
4. **回撤保护**: 多级回撤控制策略
5. **资金保护**: 预留资金安全边际

### 建议的风险参数

- 单笔交易风险: ≤ 1%
- 日最大亏损: ≤ 5%
- 最大杠杆: ≤ 10倍
- 总保证金占比: ≤ 30%

## 🔍 故障排除

### 常见问题

1. **API连接失败**
   - 检查API密钥配置
   - 确认网络连接
   - 验证API权限设置

2. **Redis连接错误**
   - 确认Redis服务运行状态
   - 检查连接参数配置

3. **交易失败**
   - 查看详细错误日志
   - 检查账户余额和权限
   - 验证合约规格参数

### 日志分析

系统提供详细的日志记录：
- `INFO`: 正常操作信息
- `WARNING`: 警告信息
- `ERROR`: 错误信息
- `DEBUG`: 调试信息

## 📈 性能优化

### 系统优化建议

1. **硬件要求**
   - CPU: 2核心以上
   - 内存: 4GB以上
   - 网络: 稳定的互联网连接

2. **软件优化**
   - 定期清理日志文件
   - 监控Redis内存使用
   - 优化API调用频率

## 🤝 贡献指南

欢迎提交Issue和Pull Request！

### 开发环境设置

1. Fork项目到您的GitHub账户
2. 创建功能分支: `git checkout -b feature/new-feature`
3. 提交更改: `git commit -am 'Add new feature'`
4. 推送分支: `git push origin feature/new-feature`
5. 创建Pull Request

### 代码规范

- 遵循PEP 8代码风格
- 添加适当的注释和文档
- 编写单元测试
- 确保所有测试通过

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

## ⚠️ 免责声明

- 本软件按"原样"提供，不提供任何明示或暗示的保证
- 使用本软件进行交易的所有风险由用户自行承担
- 开发者不对任何直接或间接损失承担责任
- 请在充分了解风险的情况下谨慎使用

## 📞 联系方式

- 项目主页: [GitHub Repository](https://github.com/your-username/okx-ai-trader)
- 问题反馈: [Issues](https://github.com/your-username/okx-ai-trader/issues)
- 讨论交流: [Discussions](https://github.com/your-username/okx-ai-trader/discussions)

---

**⚡ 记住：交易有风险，投资需谨慎！**