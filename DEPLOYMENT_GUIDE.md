# 部署配置指南

## 📋 概述

本指南详细说明了OKX AI交易系统的部署配置过程，包括环境准备、依赖安装、配置设置和部署方案。

## 🏗️ 系统架构

```
部署架构图
┌─────────────────────────────────────────────────────────┐
│                    OKX AI Trading System                │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   AI Engine │  │ Risk Manager│  │ Position Mgr│     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │ OKX Client  │  │ Data Fetcher│  │ Compliance  │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
├─────────────────────────────────────────────────────────┤
│                    Redis Cache                          │
├─────────────────────────────────────────────────────────┤
│                 External Services                       │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐     │
│  │   OKX API   │  │ OpenAI API  │  │   Logging   │     │
│  └─────────────┘  └─────────────┘  └─────────────┘     │
└─────────────────────────────────────────────────────────┘
```

## 🔧 环境要求

### 硬件要求

| 组件 | 最低配置 | 推荐配置 | 生产环境 |
|------|----------|----------|----------|
| CPU | 2核心 | 4核心 | 8核心+ |
| 内存 | 4GB | 8GB | 16GB+ |
| 存储 | 20GB SSD | 50GB SSD | 100GB+ SSD |
| 网络 | 10Mbps | 50Mbps | 100Mbps+ |

### 软件要求

```bash
# 操作系统支持
- Ubuntu 20.04+ (推荐)
- CentOS 8+
- Windows 10+ (开发环境)
- macOS 11+ (开发环境)

# 必需软件
- Python 3.10+
- Redis 6.0+
- Git 2.0+
- Docker 20.0+ (可选)
- Docker Compose 2.0+ (可选)
```

## 🚀 快速部署

### 方案1: Docker部署 (推荐)

#### 1.1 准备Docker环境
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install docker.io docker-compose
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER

# CentOS/RHEL
sudo yum install docker docker-compose
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER

# 重新登录以应用用户组更改
logout
```

#### 1.2 克隆项目
```bash
git clone https://github.com/your-username/okx-ai-trader.git
cd okx-ai-trader
```

#### 1.3 配置环境变量
```bash
# 复制环境变量模板
cp .env.example .env

# 编辑配置文件
nano .env
```

#### 1.4 启动服务
```bash
# 构建并启动所有服务
docker-compose up -d

# 查看服务状态
docker-compose ps

# 查看日志
docker-compose logs -f okx-trader
```

### 方案2: 本地部署

#### 2.1 安装Python环境
```bash
# 使用pyenv管理Python版本 (推荐)
curl https://pyenv.run | bash
pyenv install 3.10.11
pyenv global 3.10.11

# 或直接安装Python
sudo apt install python3.10 python3.10-pip python3.10-venv
```

#### 2.2 创建虚拟环境
```bash
# 创建虚拟环境
python -m venv venv

# 激活虚拟环境
# Linux/Mac
source venv/bin/activate
# Windows
venv\Scripts\activate
```

#### 2.3 安装依赖
```bash
# 升级pip
pip install --upgrade pip

# 安装项目依赖
pip install -r requirements.txt
```

#### 2.4 安装Redis
```bash
# Ubuntu/Debian
sudo apt install redis-server
sudo systemctl start redis-server
sudo systemctl enable redis-server

# CentOS/RHEL
sudo yum install redis
sudo systemctl start redis
sudo systemctl enable redis

# macOS
brew install redis
brew services start redis

# Windows (使用WSL或Docker)
docker run -d -p 6379:6379 redis:alpine
```

#### 2.5 配置和启动
```bash
# 配置环境变量
cp .env.example .env
nano .env

# 启动系统
python run.py
```

## ⚙️ 详细配置说明

### 环境变量配置

#### .env文件完整配置
```env
# ================================
# OKX API 配置
# ================================
OKX_API_KEY=your_okx_api_key_here
OKX_SECRET_KEY=your_okx_secret_key_here
OKX_PASSPHRASE=your_okx_passphrase_here
OKX_SANDBOX=false
OKX_BASE_URL=https://www.okx.com

# ================================
# OpenAI API 配置
# ================================
OPENAI_API_KEY=sk-your_openai_api_key_here
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4
OPENAI_MAX_TOKENS=2000
OPENAI_TEMPERATURE=0.1

# ================================
# Redis 配置
# ================================
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_MAX_CONNECTIONS=20
REDIS_SOCKET_TIMEOUT=5

# ================================
# 交易配置
# ================================
# 风险控制参数
MAX_DAILY_LOSS_RATE=0.05
MAX_TOTAL_MARGIN_RATE=0.3
LEVERAGE_LIMIT=10
SINGLE_TRADE_RISK=0.01

# 交易开关
TRADING_ENABLED=false
AUTO_TRADING_ENABLED=false
PAPER_TRADING=true

# 仓位管理
MAX_POSITIONS=5
MIN_POSITION_SIZE=0.01
MAX_POSITION_SIZE=1.0

# ================================
# 系统配置
# ================================
# 日志配置
LOG_LEVEL=INFO
LOG_ROTATION=100MB
LOG_RETENTION=30 days
LOG_FORMAT=detailed

# 监控配置
HEALTH_CHECK_INTERVAL=60
METRICS_ENABLED=true
ALERT_ENABLED=true

# 性能配置
WORKER_THREADS=4
MAX_CONCURRENT_REQUESTS=10
REQUEST_TIMEOUT=30

# ================================
# 安全配置
# ================================
# API限制
API_RATE_LIMIT=100
API_BURST_LIMIT=200

# 访问控制
ALLOWED_IPS=127.0.0.1,192.168.1.0/24
ADMIN_TOKEN=your_admin_token_here

# 加密配置
SECRET_KEY=your_secret_key_for_encryption
ENCRYPTION_ALGORITHM=AES-256-GCM

# ================================
# 通知配置
# ================================
# 邮件通知
EMAIL_ENABLED=false
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=your_email@gmail.com
SMTP_PASSWORD=your_app_password
EMAIL_RECIPIENTS=admin@example.com

# 微信通知
WECHAT_ENABLED=false
WECHAT_WEBHOOK=https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxx

# 钉钉通知
DINGTALK_ENABLED=false
DINGTALK_WEBHOOK=https://oapi.dingtalk.com/robot/send?access_token=xxx
```

### Redis配置优化

#### redis.conf配置文件
```conf
# 基础配置
port 6379
bind 127.0.0.1
protected-mode yes
timeout 300

# 内存配置
maxmemory 2gb
maxmemory-policy allkeys-lru

# 持久化配置
save 900 1
save 300 10
save 60 10000
rdbcompression yes
rdbchecksum yes
dbfilename dump.rdb

# 日志配置
loglevel notice
logfile /var/log/redis/redis-server.log

# 安全配置
requirepass your_redis_password_here

# 性能优化
tcp-keepalive 300
tcp-backlog 511
databases 16
```

### Nginx反向代理配置 (可选)

```nginx
# /etc/nginx/sites-available/okx-trader
server {
    listen 80;
    server_name your-domain.com;
    
    # 重定向到HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name your-domain.com;
    
    # SSL配置
    ssl_certificate /path/to/your/cert.pem;
    ssl_certificate_key /path/to/your/key.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512;
    
    # 安全头
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header X-XSS-Protection "1; mode=block";
    
    # API代理
    location /api/ {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # 静态文件
    location /static/ {
        alias /path/to/okx-trader/static/;
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

## 🐳 Docker配置详解

### Dockerfile优化
```dockerfile
# 多阶段构建
FROM python:3.10-slim as builder

# 设置工作目录
WORKDIR /app

# 安装系统依赖
RUN apt-get update && apt-get install -y \
    gcc \
    g++ \
    && rm -rf /var/lib/apt/lists/*

# 复制依赖文件
COPY requirements.txt .

# 安装Python依赖
RUN pip install --no-cache-dir --user -r requirements.txt

# 生产镜像
FROM python:3.10-slim

# 创建非root用户
RUN groupadd -r trader && useradd -r -g trader trader

# 设置工作目录
WORKDIR /app

# 复制Python依赖
COPY --from=builder /root/.local /home/trader/.local

# 复制应用代码
COPY --chown=trader:trader . .

# 设置环境变量
ENV PATH=/home/trader/.local/bin:$PATH
ENV PYTHONPATH=/app
ENV PYTHONUNBUFFERED=1

# 切换到非root用户
USER trader

# 健康检查
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD python -c "import redis; r=redis.Redis(host='redis'); r.ping()" || exit 1

# 启动命令
CMD ["python", "run.py"]
```

### docker-compose.yml完整配置
```yaml
version: '3.8'

services:
  # Redis服务
  redis:
    image: redis:7-alpine
    container_name: okx-redis
    restart: unless-stopped
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
      - ./redis.conf:/usr/local/etc/redis/redis.conf
    command: redis-server /usr/local/etc/redis/redis.conf
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 30s
      timeout: 10s
      retries: 3
    networks:
      - okx-network

  # 主应用服务
  okx-trader:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: okx-trader
    restart: unless-stopped
    depends_on:
      redis:
        condition: service_healthy
    environment:
      - REDIS_HOST=redis
      - REDIS_PORT=6379
    volumes:
      - ./logs:/app/logs
      - ./data:/app/data
      - ./.env:/app/.env:ro
    networks:
      - okx-network
    healthcheck:
      test: ["CMD", "python", "-c", "import requests; requests.get('http://localhost:8000/health')"]
      interval: 60s
      timeout: 10s
      retries: 3

  # 监控服务 (可选)
  prometheus:
    image: prom/prometheus:latest
    container_name: okx-prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--web.console.libraries=/etc/prometheus/console_libraries'
      - '--web.console.templates=/etc/prometheus/consoles'
    networks:
      - okx-network
    profiles:
      - monitoring

  # Grafana服务 (可选)
  grafana:
    image: grafana/grafana:latest
    container_name: okx-grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin123
    volumes:
      - grafana_data:/var/lib/grafana
      - ./monitoring/grafana/dashboards:/etc/grafana/provisioning/dashboards
      - ./monitoring/grafana/datasources:/etc/grafana/provisioning/datasources
    networks:
      - okx-network
    profiles:
      - monitoring

volumes:
  redis_data:
  prometheus_data:
  grafana_data:

networks:
  okx-network:
    driver: bridge
```

## 🔧 生产环境部署

### 系统服务配置

#### systemd服务文件
```ini
# /etc/systemd/system/okx-trader.service
[Unit]
Description=OKX AI Trading System
After=network.target redis.service
Requires=redis.service

[Service]
Type=simple
User=trader
Group=trader
WorkingDirectory=/opt/okx-trader
Environment=PATH=/opt/okx-trader/venv/bin
ExecStart=/opt/okx-trader/venv/bin/python run.py
ExecReload=/bin/kill -HUP $MAINPID
Restart=always
RestartSec=10
StandardOutput=journal
StandardError=journal
SyslogIdentifier=okx-trader

# 安全设置
NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/opt/okx-trader/logs /opt/okx-trader/data

[Install]
WantedBy=multi-user.target
```

#### 启用和管理服务
```bash
# 重载systemd配置
sudo systemctl daemon-reload

# 启用服务
sudo systemctl enable okx-trader

# 启动服务
sudo systemctl start okx-trader

# 查看状态
sudo systemctl status okx-trader

# 查看日志
sudo journalctl -u okx-trader -f

# 重启服务
sudo systemctl restart okx-trader

# 停止服务
sudo systemctl stop okx-trader
```

### 日志轮转配置

#### logrotate配置
```bash
# /etc/logrotate.d/okx-trader
/opt/okx-trader/logs/*.log {
    daily
    missingok
    rotate 30
    compress
    delaycompress
    notifempty
    create 644 trader trader
    postrotate
        systemctl reload okx-trader
    endscript
}
```

### 监控和报警

#### 系统监控脚本
```bash
#!/bin/bash
# /opt/okx-trader/scripts/monitor.sh

# 配置
SERVICE_NAME="okx-trader"
LOG_FILE="/opt/okx-trader/logs/monitor.log"
ALERT_EMAIL="admin@example.com"

# 检查服务状态
check_service() {
    if ! systemctl is-active --quiet $SERVICE_NAME; then
        echo "$(date): Service $SERVICE_NAME is not running" >> $LOG_FILE
        systemctl start $SERVICE_NAME
        echo "Service restarted" | mail -s "OKX Trader Service Alert" $ALERT_EMAIL
    fi
}

# 检查内存使用
check_memory() {
    MEMORY_USAGE=$(ps -o pid,ppid,cmd,%mem,%cpu --sort=-%mem -C python | grep okx-trader | awk '{print $4}')
    if (( $(echo "$MEMORY_USAGE > 80" | bc -l) )); then
        echo "$(date): High memory usage: $MEMORY_USAGE%" >> $LOG_FILE
        echo "High memory usage: $MEMORY_USAGE%" | mail -s "OKX Trader Memory Alert" $ALERT_EMAIL
    fi
}

# 检查磁盘空间
check_disk() {
    DISK_USAGE=$(df /opt/okx-trader | tail -1 | awk '{print $5}' | sed 's/%//')
    if [ $DISK_USAGE -gt 85 ]; then
        echo "$(date): High disk usage: $DISK_USAGE%" >> $LOG_FILE
        echo "High disk usage: $DISK_USAGE%" | mail -s "OKX Trader Disk Alert" $ALERT_EMAIL
    fi
}

# 执行检查
check_service
check_memory
check_disk
```

#### crontab定时任务
```bash
# 编辑crontab
crontab -e

# 添加监控任务
*/5 * * * * /opt/okx-trader/scripts/monitor.sh
0 2 * * * /opt/okx-trader/scripts/backup.sh
0 0 * * 0 /opt/okx-trader/scripts/cleanup.sh
```

## 🔒 安全加固

### 防火墙配置
```bash
# UFW配置
sudo ufw enable
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 允许SSH
sudo ufw allow ssh

# 允许Redis (仅本地)
sudo ufw allow from 127.0.0.1 to any port 6379

# 允许HTTP/HTTPS (如果需要)
sudo ufw allow 80
sudo ufw allow 443

# 查看状态
sudo ufw status verbose
```

### SSL/TLS配置
```bash
# 生成自签名证书 (开发环境)
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/ssl/private/okx-trader.key \
    -out /etc/ssl/certs/okx-trader.crt

# 设置权限
sudo chmod 600 /etc/ssl/private/okx-trader.key
sudo chmod 644 /etc/ssl/certs/okx-trader.crt
```

### 用户权限设置
```bash
# 创建专用用户
sudo adduser --system --group --home /opt/okx-trader trader

# 设置目录权限
sudo chown -R trader:trader /opt/okx-trader
sudo chmod -R 750 /opt/okx-trader

# 设置敏感文件权限
sudo chmod 600 /opt/okx-trader/.env
sudo chmod 600 /opt/okx-trader/logs/*.log
```

## 🚨 故障排除

### 常见问题解决

#### 1. Redis连接失败
```bash
# 检查Redis状态
sudo systemctl status redis

# 检查Redis配置
redis-cli ping

# 查看Redis日志
sudo tail -f /var/log/redis/redis-server.log

# 重启Redis
sudo systemctl restart redis
```

#### 2. API连接问题
```bash
# 测试网络连接
curl -I https://www.okx.com

# 检查API密钥
python -c "
import os
from app.okx_client import OKXClient
client = OKXClient()
print(client.get_account_balance())
"

# 查看API调用日志
grep "API" /opt/okx-trader/logs/trader-$(date +%Y-%m-%d).log
```

#### 3. 内存不足
```bash
# 查看内存使用
free -h
ps aux --sort=-%mem | head

# 清理系统缓存
sudo sync && sudo sysctl vm.drop_caches=3

# 重启服务
sudo systemctl restart okx-trader
```

#### 4. 磁盘空间不足
```bash
# 查看磁盘使用
df -h
du -sh /opt/okx-trader/*

# 清理日志文件
sudo find /opt/okx-trader/logs -name "*.log" -mtime +7 -delete

# 清理临时文件
sudo find /tmp -name "*okx*" -mtime +1 -delete
```

### 调试模式启动
```bash
# 启用调试模式
export LOG_LEVEL=DEBUG
export PYTHONPATH=/opt/okx-trader

# 前台运行查看详细日志
cd /opt/okx-trader
python run.py

# 使用调试器
python -m pdb run.py
```

## 📊 性能优化

### 系统优化
```bash
# 内核参数优化
echo 'net.core.somaxconn = 65535' >> /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' >> /etc/sysctl.conf
echo 'vm.swappiness = 10' >> /etc/sysctl.conf
sysctl -p

# 文件描述符限制
echo '* soft nofile 65535' >> /etc/security/limits.conf
echo '* hard nofile 65535' >> /etc/security/limits.conf
```

### 应用优化
```python
# 配置文件优化建议
OPTIMIZATION_CONFIG = {
    # 连接池优化
    "redis_max_connections": 50,
    "http_max_connections": 20,
    
    # 缓存优化
    "cache_ttl": 300,
    "cache_max_size": 1000,
    
    # 并发优化
    "worker_threads": 8,
    "max_concurrent_requests": 15,
    
    # 内存优化
    "gc_threshold": (700, 10, 10),
    "max_memory_usage": "2GB"
}
```

## 📋 部署检查清单

### 部署前检查
- [ ] 服务器资源充足 (CPU/内存/磁盘)
- [ ] 网络连接稳定
- [ ] 防火墙规则配置正确
- [ ] SSL证书有效 (如果使用HTTPS)
- [ ] 备份策略已制定

### 配置检查
- [ ] 环境变量配置完整
- [ ] API密钥有效且权限正确
- [ ] Redis配置优化
- [ ] 日志轮转配置
- [ ] 监控报警设置

### 安全检查
- [ ] 用户权限最小化
- [ ] 敏感文件权限正确
- [ ] 网络访问控制
- [ ] 数据加密配置
- [ ] 审计日志启用

### 功能测试
- [ ] 基础功能正常
- [ ] API连接测试
- [ ] 数据库连接测试
- [ ] 交易功能测试 (模拟环境)
- [ ] 监控报警测试

### 性能测试
- [ ] 负载测试
- [ ] 内存泄漏检查
- [ ] 响应时间测试
- [ ] 并发处理测试
- [ ] 故障恢复测试

---

**🎯 部署成功后，请务必进行充分的测试，确保系统稳定运行后再投入生产使用！**