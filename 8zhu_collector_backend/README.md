# 八猪采集器 - 后端服务

![Java](https://img.shields.io/badge/Java-11%2B-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7%2B-green)
![License](https://img.shields.io/badge/License-MIT-orange)
![Version](https://img.shields.io/badge/Version-1.0.0-red)

## 📋 项目简介

八猪采集器后端服务是基于Spring Boot的微服务架构，提供完整的采集任务管理、数据处理、用户权限等功能。

## ✨ 核心特性

- 🏗️ **微服务架构**: Spring Cloud Alibaba微服务解决方案
- 🔐 **安全认证**: JWT + OAuth2.0认证授权
- 📊 **任务调度**: 分布式任务调度和监控
- 🗃️ **多数据源**: 支持MySQL、Redis、Elasticsearch等多种存储
- 📈 **实时监控**: 应用性能监控和业务监控
- 🚀 **高性能**: 响应式编程和缓存优化
- 🛡️ **高可用**: 服务熔断、降级、限流

## 🏗️ 系统架构
┌─────────────────────────────────────────────────────────┐
│ 网关层 │
├─────────────────────────────────────────────────────────┤
│ Spring Cloud Gateway │ 负载均衡 │ 路由转发 │ 限流降级 │
└────────────────────────┬────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────┐
│ 业务层 │
├─────────────────────────────────────────────────────────┤
│ 用户服务 │ 任务服务 │ 数据服务 │ 文件服务 │ 监控服务 │
└────────────────────────┬────────────────────────────────┘
│
┌─────────────────────────────────────────────────────────┐
│ 数据层 │
├─────────────────────────────────────────────────────────┤
│ MySQL │ Redis │ Elasticsearch │ MinIO │ Kafka │
└─────────────────────────────────────────────────────────┘


## 📁 目录结构
8zhu_collector_backend/
├── 8zhu-common/ # 公共模块
│ ├── src/main/java/com/8zhu/common/
│ │ ├── config/ # 公共配置
│ │ ├── constant/ # 常量定义
│ │ ├── domain/ # 领域模型
│ │ ├── exception/ # 异常处理
│ │ ├── utils/ # 工具类
│ │ └── web/ # Web相关
│ └── pom.xml
├── 8zhu-gateway/ # API网关
│ ├── src/main/java/com/8zhu/gateway/
│ │ ├── config/ # 网关配置
│ │ ├── filter/ # 过滤器
│ │ └── GatewayApplication.java # 启动类
│ └── pom.xml
├── 8zhu-auth/ # 认证中心
│ ├── src/main/java/com/8zhu/auth/
│ │ ├── config/ # 安全配置
│ │ ├── controller/ # 控制器
│ │ ├── service/ # 服务层
│ │ ├── security/ # 安全相关
│ │ └── AuthApplication.java # 启动类
│ └── pom.xml
├── 8zhu-user/ # 用户服务
│ ├── src/main/java/com/8zhu/user/
│ │ ├── controller/ # 用户控制器
│ │ ├── service/ # 用户服务
│ │ ├── mapper/ # 数据映射
│ │ └── UserApplication.java # 启动类
│ └── pom.xml
├── 8zhu-task/ # 任务服务
│ ├── src/main/java/com/8zhu/task/
│ │ ├── controller/ # 任务控制器
│ │ ├── service/ # 任务服务
│ │ ├── scheduler/ # 调度器
│ │ ├── manager/ # 任务管理器
│ │ └── TaskApplication.java # 启动类
│ └── pom.xml
├── 8zhu-data/ # 数据服务
│ ├── src/main/java/com/8zhu/data/
│ │ ├── controller/ # 数据控制器
│ │ ├── service/ # 数据服务
│ │ ├── processor/ # 数据处理器
│ │ └── DataApplication.java # 启动类
│ └── pom.xml
├── 8zhu-monitor/ # 监控服务
│ ├── src/main/java/com/8zhu/monitor/
│ │ ├── controller/ # 监控控制器
│ │ ├── service/ # 监控服务
│ │ └── MonitorApplication.java # 启动类
│ └── pom.xml
├── 8zhu-system/ # 系统服务
│ ├── src/main/java/com/8zhu/system/
│ │ ├── controller/ # 系统控制器
│ │ ├── service/ # 系统服务
│ │ └── SystemApplication.java # 启动类
│ └── pom.xml
├── sql/ # 数据库脚本
│ ├── init.sql # 初始化脚本
│ ├── update/ # 更新脚本
│ └── data/ # 测试数据
├── docker/ # Docker配置
│ ├── Dockerfile # Docker构建文件
│ ├── docker-compose.yml # Docker编排
│ └── nginx/ # Nginx配置
├── docs/ # 文档
│ ├── api/ # API文档
│ ├── deployment/ # 部署文档
│ └── database/ # 数据库文档
├── config/ # 配置文件
│ ├── application.yml # 主配置
│ ├── application-dev.yml # 开发配置
│ ├── application-prod.yml # 生产配置
│ └── logback-spring.xml # 日志配置
├── pom.xml # 父POM
├── .gitignore # Git忽略文件
├── README.md # 本文档
└── CHANGELOG.md # 变更日志


## 🚀 快速开始

### 环境要求

- Java 11+
- Maven 3.6+
- MySQL 8.0+
- Redis 6.0+
- Nacos 2.0+ (服务发现)
- Sentinel 1.8+ (流量控制)

### 安装部署

#### 1. 本地开发环境

```bash
# 克隆项目
git clone https://github.com/guoyunch/8zhu_collector.git
cd 8zhu_collector_backend

# 安装依赖
mvn clean install -DskipTests

# 启动MySQL和Redis
docker-compose -f docker/docker-compose-dev.yml up -d

# 启动Nacos
docker run --name nacos -e MODE=standalone -p 8848:8848 -d nacos/nacos-server:2.0.3

# 启动网关服务
cd 8zhu-gateway
mvn spring-boot:run

# 启动用户服务
cd ../8zhu-user
mvn spring-boot:run

# 启动其他服务...
