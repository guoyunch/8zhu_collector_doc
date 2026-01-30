# 八猪采集器 - Python客户端

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Version](https://img.shields.io/badge/Version-1.0.0-orange)

## 📋 项目简介

八猪采集器Python客户端是一个强大的分布式数据采集框架，支持多种数据源采集，具备高并发、高可用、易扩展等特点。

## ✨ 核心特性

- 🚀 **高性能采集**：支持多线程/协程并发，内置智能调度算法
- 🔌 **多协议支持**：HTTP/HTTPS/WebSocket/API/数据库等多种协议
- 🎯 **智能解析**：支持XPath、CSS选择器、正则表达式等多种解析方式
- 📦 **数据管道**：内置多种数据存储和导出方式
- 🔧 **插件系统**：支持自定义采集器和处理器
- 📊 **实时监控**：提供详细的采集统计和监控信息
- 🛡️ **反爬虫策略**：内置代理池、User-Agent轮换、请求频率控制

## 🏗️ 系统架构
┌─────────────────────────────────────────────────────────┐
│ 应用层 │
├─────────────────────────────────────────────────────────┤
│ 命令行工具 │ Web管理界面 │ API接口 │ 定时任务 │
└─────────────────────────┬───────────────────────────────┘
│
┌─────────────────────────────────────────────────────────┐
│ 核心层 │
├─────────────────────────────────────────────────────────┤
│ 调度引擎 │ 下载器池 │ 解析引擎 │ 数据管道 │ 监控器 │
└─────────────────────────┬───────────────────────────────┘
│
┌─────────────────────────────────────────────────────────┐
│ 基础层 │
├─────────────────────────────────────────────────────────┤
│ 网络请求 │ 数据解析 │ 存储引擎 │ 缓存系统 │ 日志系统 │
└─────────────────────────────────────────────────────────┘


## 📁 目录结构
8zhu_collector_py/
├── src/ # 源代码目录
│ ├── core/ # 核心模块
│ │ ├── init.py
│ │ ├── engine.py # 采集引擎
│ │ ├── scheduler.py # 任务调度器
│ │ ├── downloader.py # 下载器管理
│ │ ├── parser.py # 解析器
│ │ ├── pipeline.py # 数据管道
│ │ └── monitor.py # 监控器
│ ├── spiders/ # 采集器模块
│ │ ├── init.py
│ │ ├── base.py # 基础采集器
│ │ ├── web_spider.py # 网页采集器
│ │ ├── api_spider.py # API采集器
│ │ ├── db_spider.py # 数据库采集器
│ │ └── custom/ # 自定义采集器
│ ├── utils/ # 工具模块
│ │ ├── init.py
│ │ ├── logger.py # 日志工具
│ │ ├── proxy.py # 代理管理
│ │ ├── validator.py # 数据验证
│ │ ├── crypto.py # 加密工具
│ │ ├── cache.py # 缓存工具
│ │ └── helper.py # 辅助函数
│ ├── storage/ # 存储模块
│ │ ├── init.py
│ │ ├── file_storage.py # 文件存储
│ │ ├── database.py # 数据库存储
│ │ ├── redis_storage.py # Redis存储
│ │ └── kafka_producer.py # Kafka生产者
│ ├── middlewares/ # 中间件
│ │ ├── init.py
│ │ ├── proxy_middleware.py # 代理中间件
│ │ ├── retry_middleware.py # 重试中间件
│ │ └── user_agent_middleware.py # UA中间件
│ ├── config/ # 配置文件
│ │ ├── init.py
│ │ ├── settings.py # 主配置
│ │ ├── spiders.yaml # 采集器配置
│ │ └── proxies.yaml # 代理配置
│ └── cli/ # 命令行工具
│ ├── init.py
│ ├── commands.py # 命令定义
│ └── main.py # 入口文件
├── tests/ # 测试目录
│ ├── init.py
│ ├── test_core.py
│ ├── test_spiders.py
│ └── test_utils.py
├── scripts/ # 脚本目录
│ ├── install.sh # 安装脚本
│ ├── start.sh # 启动脚本
│ └── deploy.sh # 部署脚本
├── docs/ # 文档目录
│ ├── api.md # API文档
│ ├── tutorial.md # 教程
│ └── spider_guide.md # 采集器开发指南
├── examples/ # 示例代码
│ ├── basic_spider.py # 基础采集器示例
│ ├── advanced_spider.py # 高级采集器示例
│ └── custom_pipeline.py # 自定义管道示例
├── logs/ # 日志目录
├── data/ # 数据目录
├── requirements.txt # Python依赖包
├── requirements-dev.txt # 开发依赖包
├── setup.py # 安装配置
├── pyproject.toml # 项目配置
├── Dockerfile # Docker配置
├── docker-compose.yml # Docker编排配置
├── .env.example # 环境变量示例
├── .gitignore # Git忽略文件
├── README.md # 本文档
└── CHANGELOG.md # 变更日志

## 🚀 快速开始

### 环境要求

- Python 3.8+
- Redis 6.0+ (可选，用于分布式采集)
- MySQL 8.0+ (可选，用于数据存储)

### 安装方式

#### 1. 使用pip安装

```bash
# 从GitHub安装
pip install git+https://github.com/guoyunch/8zhu_collector.git

# 或从本地安装
git clone https://github.com/guoyunch/8zhu_collector.git
cd 8zhu_collector_py

# 安装依赖
pip install -r requirements.txt

# 复制配置文件
cp .env.example .env
cp config/settings.example.py config/settings.py

# 编辑配置文件
vim .env

# 运行采集器
python -m src.cli run --spider example_spider