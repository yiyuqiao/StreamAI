# StreamAI

基于 Go 构建的 AI 服务集成平台，支持多模型接入、RAG 检索增强、流式响应与异步任务队列。

## 一、项目简介

StreamAI 是一个基于 Gin + Vue.js + RabbitMQ 构建的 AI 服务集成平台，目标是实现：

多模型统一接入（GPT / Ollama 等）

流式对话（SSE）

RAG（Retrieval-Augmented Generation）检索增强

异步任务处理（图像 / 语音）

JWT 鉴权与会话管理

可扩展通信协议设计（基于 MCP-go）

项目从 v1 演进至 v2，在原有基础上引入 RAG、MCP 协议与多模态能力。

## 二、核心特性
### 1️⃣ 多模型统一接入

封装 AI 调用层，统一模型接口：

支持 GPT-4 API 调用

支持本地 Ollama 模型

可扩展新增模型 Provider

通过 aihelper 进行模型抽象，业务层不直接依赖具体模型实现。

### 2️⃣ RAG 检索增强

在 v2 中新增 RAG 模块：

文本向量化

向量数据库存储

相似度 Top-K 检索

上下文拼接增强生成

流程：
```bash
用户问题
   ↓
文本向量化
   ↓
向量库相似度检索
   ↓
拼接上下文
   ↓
大模型生成回答
```
引入检索后，在知识问答场景下回答相关性明显提升。

### 3️⃣ 流式响应优化（SSE）

支持两种模式：

同步一次性返回

SSE 流式逐 token 输出

支持动态切换：
```bash
if stream {
    useSSE()
} else {
    normalResponse()
}
```
优势：

降低用户等待时间

提升交互体验

支持长文本输出场景

### 4️⃣ RabbitMQ 异步任务处理

将高耗时任务拆分：

图像识别

语音处理

TTS 任务

实现：

请求响应与后台任务解耦

消息入队 → Worker 消费

支撑单机 800+ QPS（本地压测）

避免同步阻塞导致接口超时。

### 5️⃣ JWT 鉴权与会话管理

实现：

JWT 登录鉴权

中间件拦截验证

会话持久化

Redis 缓存会话

支持：

多端登录

会话历史存储

用户权限区分

### 6️⃣ MCP-go 可扩展协议设计

在 v2 中引入 MCP-go：

实现 client/server 结构

支持多客户端统一接入

便于未来扩展更多 AI 服务

实现思想：

抽象统一协议层

服务端作为 AI 服务聚合网关

客户端通过 MCP 协议接入

增强系统可扩展性。

## 三、系统架构
```bash
                ┌──────────────┐
                │  Vue 前端    │
                └───────┬──────┘
                        │ HTTP / SSE
                        ▼
                ┌──────────────┐
                │   Gin Server │
                └───────┬──────┘
        ┌───────────────┼────────────────┐
        ▼               ▼                ▼
    AI Helper        RabbitMQ         JWT Middleware
        │               │
        ▼               ▼
   GPT / Ollama     Worker Consumer
        │
        ▼
   RAG 模块
        │
        ▼
    向量数据库
```
## 四、技术栈
  技术	作用
  Gin	HTTP 服务
  Vue.js	前端界面
  RabbitMQ	异步任务队列
  SSE	流式输出
  向量数据库	RAG 检索
  JWT	身份鉴权
  MCP-go	可扩展协议
  MySQL	数据持久化
  Redis	会话缓存

## 五、项目结构
整体目录
```bash
StreamAI
├── StreamAI-v1
└── StreamAI-v2
```

### v2 目录结构（当前主版本）
```bash
StreamAI-v2
├── common
│   ├── aihelper
│   ├── rag
│   ├── rabbitmq
│   ├── mcp
│   │   ├── client
│   │   └── server
│   ├── redis
│   └── mysql
├── controller
│   ├── session
│   ├── image
│   ├── tts
│   └── user
├── service
│   ├── session
│   ├── image
│   └── file
├── dao
├── middleware
│   └── jwt
├── router
└── vue-frontend
```
### 分层设计：

  controller：接口层
  
  service：业务逻辑
  
  dao：数据访问
  
  common：基础能力封装
  
  middleware：鉴权控制

## 六、部署方式
环境依赖
  
  Go 1.20+
  
  MySQL
  
  Redis
  
  RabbitMQ
  
  Node.js

启动后端
```bash
cd StreamAI-v2
go run main.go
```
启动前端
```bash
cd vue-frontend
npm install
npm run dev
```
