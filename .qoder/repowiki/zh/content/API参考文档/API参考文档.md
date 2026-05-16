# API参考文档

<cite>
**本文档引用的文件**
- [main.go](file://backend/cmd/server/main.go)
- [config.go](file://backend/internal/config/config.go)
- [endpoint.go](file://backend/internal/handler/endpoint.go)
- [openai_gateway_handler.go](file://backend/internal/handler/openai_gateway_handler.go)
- [gateway_handler.go](file://backend/internal/handler/gateway_handler.go)
- [rate_limiter.go](file://backend/internal/middleware/rate_limiter.go)
- [response.go](file://backend/internal/pkg/response/response.go)
- [auth_handler.go](file://backend/internal/handler/auth_handler.go)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)
10. [附录](#附录)

## 简介
本API参考文档面向RESTful API、WebSocket API、Socket API以及IPC/管道通信的客户端与集成开发者，系统性记录：
- RESTful API：HTTP方法、URL模式、请求/响应模式、认证方法
- WebSocket API：连接处理、消息格式、事件类型、实时交互模式
- Socket API：连接协议、数据帧、二进制格式、状态管理
- IPC/管道通信：数据流、消息传递、进程同步
- 协议特定示例、错误处理策略、安全考虑、速率限制、版本信息
- 常见用例、客户端实现指南、性能优化技巧
- 协议特定调试工具与监控方法
- 已弃用功能的迁移指南与向后兼容性说明

## 项目结构
后端基于Gin框架构建，采用分层架构：
- 入口与启动：main.go负责初始化配置、日志、路由注册与服务器启动
- 配置管理：config.go定义运行模式、CORS、安全策略、网关参数、并发与限流等
- 处理器层：endpoint.go定义标准化的入站端点与上游端点映射；gateway_handler.go与openai_gateway_handler.go分别处理通用与OpenAI兼容的网关请求
- 中间件：rate_limiter.go提供基于Redis的速率限制
- 响应封装：response.go提供统一的响应结构与分页格式
- 认证：auth_handler.go提供注册、登录、令牌生成等认证相关接口

```mermaid
graph TB
A["入口: main.go"] --> B["配置: config.go"]
A --> C["路由注册与中间件"]
C --> D["处理器: endpoint.go"]
C --> E["网关处理器: gateway_handler.go"]
C --> F["OpenAI网关处理器: openai_gateway_handler.go"]
C --> G["认证处理器: auth_handler.go"]
C --> H["速率限制中间件: rate_limiter.go"]
E --> I["响应封装: response.go"]
F --> I
G --> I
```

**图表来源**
- [main.go:55-178](file://backend/cmd/server/main.go#L55-L178)
- [config.go:60-94](file://backend/internal/config/config.go#L60-L94)
- [endpoint.go:17-60](file://backend/internal/handler/endpoint.go#L17-L60)
- [gateway_handler.go:37-111](file://backend/internal/handler/gateway_handler.go#L37-L111)
- [openai_gateway_handler.go:28-80](file://backend/internal/handler/openai_gateway_handler.go#L28-L80)
- [auth_handler.go:19-41](file://backend/internal/handler/auth_handler.go#L19-L41)
- [rate_limiter.go:61-81](file://backend/internal/middleware/rate_limiter.go#L61-L81)
- [response.go:14-31](file://backend/internal/pkg/response/response.go#L14-L31)

**章节来源**
- [main.go:55-178](file://backend/cmd/server/main.go#L55-L178)
- [config.go:60-94](file://backend/internal/config/config.go#L60-L94)

## 核心组件
- 版本与构建信息：通过main.go中的版本变量与embedded VERSION文件提供版本号、提交信息与构建时间
- 配置系统：集中定义运行模式、CORS、安全策略、网关参数、并发与限流等
- 端点标准化：endpoint.go提供入站端点标准化与上游端点映射
- 网关处理器：gateway_handler.go与openai_gateway_handler.go处理消息、响应、图像生成等端点
- 速率限制：rate_limiter.go提供基于Redis的限流中间件
- 统一响应：response.go提供统一的响应结构与分页格式
- 认证：auth_handler.go提供注册、登录、令牌生成等

**章节来源**
- [main.go:31-53](file://backend/cmd/server/main.go#L31-L53)
- [config.go:60-94](file://backend/internal/config/config.go#L60-L94)
- [endpoint.go:17-60](file://backend/internal/handler/endpoint.go#L17-L60)
- [gateway_handler.go:37-111](file://backend/internal/handler/gateway_handler.go#L37-L111)
- [openai_gateway_handler.go:28-80](file://backend/internal/handler/openai_gateway_handler.go#L28-L80)
- [rate_limiter.go:61-81](file://backend/internal/middleware/rate_limiter.go#L61-L81)
- [response.go:14-31](file://backend/internal/pkg/response/response.go#L14-L31)
- [auth_handler.go:19-41](file://backend/internal/handler/auth_handler.go#L19-L41)

## 架构总览
系统采用网关模式，统一接收不同平台的请求，进行认证、限流、内容审核、并发控制与使用量记录，再转发到上游平台（如OpenAI、Anthropic、Gemini、Antigravity等）。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Gin as "Gin路由"
participant Auth as "认证中间件"
participant Handler as "网关处理器"
participant Upstream as "上游平台"
participant Redis as "Redis(限流/缓存)"
Client->>Gin : HTTP请求
Gin->>Auth : 验证API Key/会话
Auth-->>Gin : 通过/拒绝
Gin->>Handler : 调用对应处理器
Handler->>Redis : 限流/配额检查
Redis-->>Handler : 结果
Handler->>Upstream : 转发请求
Upstream-->>Handler : 响应
Handler-->>Client : 统一响应格式
```

**图表来源**
- [main.go:131-178](file://backend/cmd/server/main.go#L131-L178)
- [rate_limiter.go:75-122](file://backend/internal/middleware/rate_limiter.go#L75-L122)
- [gateway_handler.go:113-200](file://backend/internal/handler/gateway_handler.go#L113-L200)
- [openai_gateway_handler.go:82-132](file://backend/internal/handler/openai_gateway_handler.go#L82-L132)
- [response.go:32-48](file://backend/internal/pkg/response/response.go#L32-L48)

## 详细组件分析

### RESTful API参考

#### 认证与会话
- 认证方式：API Key（通过请求头或查询参数）与会话令牌
- 认证端点：
  - POST /api/v1/auth/register：邮箱+密码+验证码注册
  - POST /api/v1/auth/send-verify-code：发送邮箱验证码
  - POST /api/v1/auth/login：邮箱+密码登录
- 响应结构：统一响应体包含code、message、reason、metadata与data字段

**章节来源**
- [auth_handler.go:153-200](file://backend/internal/handler/auth_handler.go#L153-L200)
- [auth_handler.go:66-81](file://backend/internal/handler/auth_handler.go#L66-L81)
- [response.go:14-31](file://backend/internal/pkg/response/response.go#L14-L31)

#### 网关端点（OpenAI兼容）
- 端点标准化：
  - 入站端点：/v1/messages、/v1/chat/completions、/v1/responses、/v1/images/generations、/v1beta/models
  - 上游端点映射：根据账户平台将入站端点映射到上游平台对应端点
- 处理器：
  - Messages：处理Anthropic兼容的消息端点
  - Responses：处理OpenAI兼容的Responses端点（支持流式与非流式）
- 请求/响应模式：
  - 请求体：JSON，包含model、stream、messages等字段
  - 响应：统一响应结构，流式响应支持SSE

```mermaid
flowchart TD
Start(["请求进入"]) --> Normalize["标准化入站端点"]
Normalize --> Map["映射上游端点"]
Map --> Validate["校验请求体与字段"]
Validate --> |通过| Forward["转发到上游"]
Validate --> |失败| Error["返回错误响应"]
Forward --> Stream{"是否流式?"}
Stream --> |是| SSE["SSE流式响应"]
Stream --> |否| JSON["JSON响应"]
SSE --> End(["结束"])
JSON --> End
Error --> End
```

**图表来源**
- [endpoint.go:35-104](file://backend/internal/handler/endpoint.go#L35-L104)
- [gateway_handler.go:113-200](file://backend/internal/handler/gateway_handler.go#L113-L200)
- [openai_gateway_handler.go:82-132](file://backend/internal/handler/openai_gateway_handler.go#L82-L132)
- [response.go:32-48](file://backend/internal/pkg/response/response.go#L32-L48)

**章节来源**
- [endpoint.go:17-60](file://backend/internal/handler/endpoint.go#L17-L60)
- [endpoint.go:35-104](file://backend/internal/handler/endpoint.go#L35-L104)
- [gateway_handler.go:113-200](file://backend/internal/handler/gateway_handler.go#L113-L200)
- [openai_gateway_handler.go:82-132](file://backend/internal/handler/openai_gateway_handler.go#L82-L132)
- [response.go:32-48](file://backend/internal/pkg/response/response.go#L32-L48)

#### 速率限制
- 限流策略：基于Redis的滑动窗口计数，支持失败模式（开/闭）
- 中间件：Limit(key, limit, window)与LimitWithOptions
- 失败模式：
  - FailOpen：Redis错误时放行
  - FailClose：Redis错误时拒绝

```mermaid
flowchart TD
A["进入限流中间件"] --> B["生成Redis Key"]
B --> C["Lua脚本原子计数+TTL修复"]
C --> D{"计数是否超过限制?"}
D --> |是| E["返回429 Too Many Requests"]
D --> |否| F["继续处理"]
```

**图表来源**
- [rate_limiter.go:28-59](file://backend/internal/middleware/rate_limiter.go#L28-L59)
- [rate_limiter.go:75-122](file://backend/internal/middleware/rate_limiter.go#L75-L122)

**章节来源**
- [rate_limiter.go:15-27](file://backend/internal/middleware/rate_limiter.go#L15-L27)
- [rate_limiter.go:75-122](file://backend/internal/middleware/rate_limiter.go#L75-L122)

### WebSocket API参考

#### 连接处理与模式
- OpenAI Responses WebSocket：支持v1/v2模式，可配置强制HTTP回退、连接池参数、会话空闲超时等
- 连接模式：store=true/false、复用/新建连接策略、预热生成等
- 入站/出站：支持ingress模式与previous_response_id恢复策略

```mermaid
sequenceDiagram
participant Client as "客户端"
participant WS as "WebSocket连接"
participant Handler as "OpenAI网关处理器"
participant Upstream as "上游WS"
Client->>WS : 建立WebSocket连接
WS->>Handler : 接收消息
Handler->>Upstream : 转发WS消息
Upstream-->>Handler : WS事件/数据
Handler-->>WS : 转发事件/数据
WS-->>Client : 推送事件/数据
```

**图表来源**
- [config.go:763-800](file://backend/internal/config/config.go#L763-L800)
- [openai_gateway_handler.go:82-132](file://backend/internal/handler/openai_gateway_handler.go#L82-L132)

**章节来源**
- [config.go:763-800](file://backend/internal/config/config.go#L763-L800)
- [openai_gateway_handler.go:82-132](file://backend/internal/handler/openai_gateway_handler.go#L82-L132)

### Socket API参考
- 端点与协议：系统通过网关统一处理上游HTTP/WS请求，未直接暴露底层Socket API
- 数据帧与二进制：由上游平台定义，网关进行透传与适配
- 状态管理：通过会话空闲超时、连接池参数与并发槽位管理

**章节来源**
- [config.go:611-720](file://backend/internal/config/config.go#L611-L720)

### IPC/管道通信参考
- 系统未提供专用的IPC/管道通信接口；数据流与消息传递通过HTTP/WS网关统一处理
- 进程同步：通过Redis缓存与限流实现跨进程一致性

**章节来源**
- [rate_limiter.go:61-81](file://backend/internal/middleware/rate_limiter.go#L61-L81)

## 依赖分析
- Gin路由：统一入口与中间件链
- Redis：限流、缓存与幂等记录
- 配置系统：集中管理运行参数与行为开关
- 服务层：网关服务、计费缓存、API Key、使用量记录等

```mermaid
graph TB
Gin["Gin路由"] --> Handler["处理器"]
Handler --> Redis["Redis"]
Handler --> Config["配置系统"]
Handler --> Services["服务层"]
```

**图表来源**
- [main.go:131-178](file://backend/cmd/server/main.go#L131-L178)
- [rate_limiter.go:61-81](file://backend/internal/middleware/rate_limiter.go#L61-L81)
- [config.go:60-94](file://backend/internal/config/config.go#L60-L94)

**章节来源**
- [main.go:131-178](file://backend/cmd/server/main.go#L131-L178)
- [rate_limiter.go:61-81](file://backend/internal/middleware/rate_limiter.go#L61-L81)
- [config.go:60-94](file://backend/internal/config/config.go#L60-L94)

## 性能考虑
- 连接池与并发：
  - 上游HTTP连接池隔离策略：proxy/account/account_proxy
  - 并发槽位TTL、会话空闲超时、SSE ping间隔
- 流式传输：
  - 流数据间隔超时、keepalive间隔、最大行大小
- 缓存与配额：
  - 用户分组倍率缓存TTL、模型列表短缓存TTL
- 图片生成：
  - 独立并发限制、溢出策略（reject/wait）、等待超时与排队上限

**章节来源**
- [config.go:611-720](file://backend/internal/config/config.go#L611-L720)
- [config.go:588-610](file://backend/internal/config/config.go#L588-L610)

## 故障排除指南
- 错误响应格式：统一响应体包含code、message、reason、metadata
- 常见错误：
  - 400：请求体解析失败、字段缺失或类型错误
  - 401：认证失败
  - 403：权限不足或后端模式限制
  - 429：速率限制触发
  - 500：内部错误
- 日志与监控：
  - 内部错误会记录详细日志
  - 运维错误日志表支持按入站/上游端点、请求类型、错误类型筛选

**章节来源**
- [response.go:59-96](file://backend/internal/pkg/response/response.go#L59-L96)
- [auth_handler.go:125-151](file://backend/internal/handler/auth_handler.go#L125-L151)
- [rate_limiter.go:132-137](file://backend/internal/middleware/rate_limiter.go#L132-L137)

## 结论
本API参考文档覆盖了RESTful、WebSocket、Socket与IPC/管道通信的协议细节与实现要点，提供了统一的响应格式、速率限制策略、安全与监控建议，以及性能优化与故障排除指南。建议在生产环境中结合配置系统与Redis缓存实现高可用与可扩展的网关服务。

## 附录

### 版本信息
- 版本号、提交信息与构建时间通过main.go注入与embedded VERSION文件提供

**章节来源**
- [main.go:31-53](file://backend/cmd/server/main.go#L31-L53)

### 安全考虑
- CORS与安全头：默认CSP策略与安全头中间件
- URL白名单：可配置上游主机与私有主机访问策略
- 代理回退：非关键路径可配置代理失败回退直连

**章节来源**
- [config.go:29](file://backend/internal/config/config.go#L29)
- [config.go:541-571](file://backend/internal/config/config.go#L541-L571)

### 速率限制配置
- 限流键、限制次数、时间窗口
- 失败模式：FailOpen/FailClose

**章节来源**
- [rate_limiter.go:75-81](file://backend/internal/middleware/rate_limiter.go#L75-L81)
- [rate_limiter.go:15-27](file://backend/internal/middleware/rate_limiter.go#L15-L27)

### 迁移与兼容性
- 端点标准化：入站端点标准化与上游端点映射，确保多平台兼容
- WebSocket模式：v1/v2模式与强制HTTP回退配置，支持紧急回滚

**章节来源**
- [endpoint.go:35-104](file://backend/internal/handler/endpoint.go#L35-L104)
- [config.go:763-796](file://backend/internal/config/config.go#L763-L796)