# 更新记录

## 2026-11-10

> 代码编写于 2026-11-09，本次推送于 2026-11-10。

**本次推送内容：实现 SSE 流式对话与会话管理接口；停用原 Nacos 动态提示词配置**

### 新增（14 个文件）

**AI 对话（SSE 流式）**
- `aigc/controller/ChatController.java` — `POST /chat`，`text/event-stream` 流式返回
- `aigc/service/ChatService.java`、`aigc/service/impl/ChatServiceImpl.java` — `ChatClient.prompt().stream()` 逐段封装为事件，末尾追加 STOP
- `aigc/dto/ChatDTO.java` — 请求体 `question` / `sessionId`
- `aigc/vo/ChatEventVO.java` — 流式事件体 `eventData` / `eventType`
- `aigc/enums/ChatEventTypeEnum.java` — DATA(1001) / STOP(1002) / PARAM(1003)

**会话管理**
- `aigc/controller/SessionController.java` — `POST /session` 新建会话、`GET /session/hot` 热门示例
- `aigc/service/ChatSessionService.java`、`aigc/service/impl/ChatSessionServiceImpl.java` — UUID 生成会话 ID、随机抽示例、持久化
- `aigc/entity/ChatSession.java` — `chat_session` 表实体
- `aigc/mapper/ChatSessionMapper.java` — MyBatis-Plus `BaseMapper`
- `aigc/vo/SessionVO.java` — 会话响应体（含内嵌 `Example`）
- `aigc/config/SessionProperties.java` — 绑定 `tj.ai.session`（title / describe / examples）

**基础配置**
- `config/SpringAIConfig.java` — 装配 `ChatClient` Bean，挂 `SimpleLoggerAdvisor`

### 修改（3 个文件）
- `config/AIProperties.java`、`config/SystemPromptConfig.java` — **整体注释停用**（保留原 Nacos 动态系统提示词设计代码，暂不启用）
- `resources/application-local.yml` — 新增 `nacos:aigc-service.yaml` 配置导入

### 文档
- `README.md` — 按当前实现重写功能说明与目录结构，标注动态提示词机制已停用
- `CHANGELOG.md` — 本文件，记录更新日期与推送内容

### 安全核查
无硬编码密钥；仓库内仅保留教学环境的 Nacos 默认口令 `nacos/nacos` 与内网地址示例值。

---

## 2026-11-11

> 代码编写于 2026-11-10，本次推送于 2026-11-11。本地已有 3 个提交：`69d7f75`、`b5534d8`、`ca1111a`。

**本次推送内容：接入 Nacos 系统提示词；实现大模型"停止生成"接口，并从本地 ConcurrentHashMap 优化为 Redis（Redisson）方案。**

### 1、在 Nacos 中配置提示词

- **重新启用** `config/SystemPromptConfig.java` 与 `config/AIProperties.java`（11-10 曾被整体注释停用），恢复从 Nacos 拉取系统提示词 + `Listener` 热更新 + `AtomicReference` 缓存的机制。
- `resources/application.yml` 新增配置：
  - `tj.ai.prompt.system.chat`：`data-id: system-chat-message.txt`、`group: DEFAULT_GROUP`、`timeout-ms: 20000`
  - `spring.ai.dashscope.api-key` 等 DashScope 基础项
- `resources/application-local.yml`：Nacos config 指定 `namespace: ""`；本服务配置导入改为 `optional:nacos:${spring.application.name}.yaml`（配置不存在也允许启动）；移除上一版新增的 `nacos:aigc-service.yaml`。
- `aigc/service/impl/ChatServiceImpl.java`：注入 `SystemPromptConfig`，在 `ChatClient.prompt()` 中通过 `.system(...)` 设置系统提示词，并用 `.param("now", DateUtil.now())` 注入当前时间参数，支持提示词模板占位符。

> 提示词正文放在 Nacos 的 `system-chat-message.txt` 配置里，**不进代码仓库**，改提示词无需重启服务。

### 2、使用 ConcurrentHashMap 完成大模型停止的接口开发（第一版）

- `aigc/controller/ChatController.java` 新增 `POST /chat/stop?sessionId=xxx`；`aigc/service/ChatService.java` 新增 `stop(String sessionId)`。
- `ChatServiceImpl` 用静态 `Map<String, Boolean> GENERATE_STATUS = new ConcurrentHashMap<>()` 记录各会话生成状态：
  - `doFirst` 首段输出前置 `true`；`doOnError` / `doOnComplete` 清除标记
  - `takeWhile` 每读一段就检查标记，`false` 时终止 `Flux` 流
  - `stop()` 直接 `remove(sessionId)` 让流在下一次检查时停下
- 用 `ConcurrentHashMap` 保证并发读写线程安全；代码注释里已注明局限：**仅单机内存有效，分布式环境需换 Redis**。

### 3、优化：使用 Redis 完成大模型停止的接口开发（当前版本）

- `pom.xml` 新增 `org.redisson:redisson` 依赖。
- `ChatServiceImpl` 去掉 `ConcurrentHashMap`，改用 `RedissonClient.getRBucket<Boolean>`：
  - key 格式 `aigc:generate:status:{sessionId}`，**设置 10 分钟过期**，防止会话异常结束时 key 泄漏
  - `doFirst` 写入 `true`；`doOnError` / `doOnComplete` 删除；`takeWhile` 从 Redis 读状态决定是否继续
  - `stop()` 删除该 key，`takeWhile` 下一次检查读不到 `true` 即终止流
- **价值**：停止信号存在共享 Redis 中，`stop()` 可由集群任意节点调用并广播，解决第 2 版单机内存方案在分布式部署下失效的问题。

### 其他改动

- `src/test/java/` 下新增 `test.java`、`algo/Sorts.java`、`algo/SortsTest.java` —— **算法练习沙箱**（直接跑 `main()` / 单元测试，不启动 Spring Boot），与 AIGC 服务无关，仅作为练习代码一并收录。
- `README.md` 同步更新：动态提示词由"已停用"改回"已启用"，补充停止生成接口与 Redis 方案说明。
- `CHANGELOG.md` 追加本节。

### 安全核查

- 无真实硬编码密钥；仅保留教学环境 `nacos/nacos` 默认口令与内网地址。
- ⚠️ `application.yml` 中 `spring.ai.dashscope.api-key` 为占位字符串 `sk-placeholder-for-local-dev`（**非真实密钥**），本地开发请替换为环境变量或 Nacos 配置，切勿把真实 API Key 提交进仓库。

---

## 2026-11-14

> 代码编写于 2026-11-13 ~ 11-14，本次推送于 2026-11-14。本地已有提交：`8b3fc3d`（4、完成了会话记忆功能）。

**本次推送内容：完成多轮会话记忆功能（基于 Redis 持久化的 Spring AI ChatMemory），并补充历史消息查询接口。**

### 新增 / 修改（13 个文件，+355 行）

**`aigc/memory/` 新包 —— 自定义 Redis 记忆存储**
- `RedisChatMemoryRepository.java` — 实现 Spring AI `ChatMemoryRepository` SPI，用 Redis List 存会话消息（key `CHAT:{conversationId}`），实现 `findConversationIds` / `findByConversationId` / `saveAll` / `deleteByConversationId`
- `MyMessage.java` — 序列化中间 DTO（扁平承载 messageType / textContent / metadata / media / toolCalls / toolResponses / params）
- `MessageUtil.java` — `Message ⇄ JSON` 双向转换，`toMessage()` 按 `MessageType` 分派还原四类具体消息
- `package-info.java` — 包级 `@NonNullApi` / `@NonNullFields`

**配置与装配**
- `aigc/config/SpringAIConfig.java`（新增）— 装配 `ChatMemoryRepository` → `MessageWindowChatMemory`（`maxMessages` 由 `tj.ai.memory.max` 注入）→ `MessageChatMemoryAdvisor`，并把记忆 Advisor 挂进 `ChatClient.defaultAdvisors`
- `resources/application.yml` — 新增 `tj.ai.memory.max: 100`
- `aigc/service/ChatService.java` — 新增静态方法 `getConversationId(sessionId)`，规则 `userId_sessionId`
- `aigc/service/impl/ChatServiceImpl.java` — 对话时 `.advisors(a -> a.param(ChatMemory.CONVERSATION_ID, conversationId))` 运行时传入对话 ID

**历史消息查询**
- `aigc/controller/SessionController.java` — 新增 `GET /session/{sessionId}`
- `aigc/service/ChatSessionService.java` / `impl/ChatSessionServiceImpl.java` — `chatMemory.get(conversationId)` 后过滤只保留 USER / ASSISTANT，转 `MessageVO`
- `aigc/vo/MessageVO.java`、`aigc/enums/MessageTypeEnum.java` — 历史消息响应体与业务枚举（USER=1 / ASSISTANT=2）

### 文档
- `README.md` — **新增「会话记忆（重点）」大章节**：Spring AI ChatMemory 三层抽象表、装配链路、Redis 存储设计、**7 个难点重点**（Message 接口多态序列化、`saveAll` 全量覆盖语义、对话 ID 隔离、窗口策略、历史查询类型过滤、与停止生成共用 Redis、包级非空约束）、已知问题与改进方向、消息存储格式示例；同步更新接口表、技术栈、目录结构、配置说明
- `CHANGELOG.md` — 追加本节

### ⚠️ 本次发现的代码隐患
- 曾存在**两个 `SpringAIConfig`**：`com.tianji.config`（旧版，仅 `loggerAdvisor`）与 `com.tianji.aigc.config`（新版，含记忆 Advisor），都是 `@Configuration` 且都定义 `chatClient` / `loggerAdvisor` Bean → 可能触发 `BeanDefinitionOverrideException`，或装配到不带记忆 Advisor 的 `ChatClient` 导致记忆失效。**当日已修复，见下方补充推送**。
- 其他改进点（`KEYS` 命令阻塞风险、`saveAll` 非原子、Redis List 无 TTL、按条数而非 Token 裁剪）仍待优化 —— 详见 README「已知问题与改进方向」。

### 安全核查
无新增硬编码密钥；沿用教学环境 `nacos/nacos` 默认口令、`sk-placeholder-for-local-dev` 占位符与内网地址示例值。

---

## 2026-11-14（补充推送）：删除重复配置类，修复 Bean 冲突

- **删除** `src/main/java/com/tianji/config/SpringAIConfig.java`（旧版，只装配 `ChatClient` + `SimpleLoggerAdvisor`，不含记忆 Advisor）。
- **保留** `src/main/java/com/tianji/aigc/config/SpringAIConfig.java` 作为 `ChatClient` 与 `MessageChatMemoryAdvisor` 的**唯一装配点**，消除 Bean 定义冲突，确保会话记忆链路一定生效。
- `com.tianji.config` 包仍保留 `AIProperties.java` 与 `SystemPromptConfig.java`（Nacos 提示词配置），不受影响。
- 文档同步：`README.md` 把「已知问题」里的冲突项标记为已修复、目录结构去掉旧版条目；`CHANGELOG.md` 追加本节。
- 安全核查：纯删除操作，无新增内容与密钥。

---

## 2026-11-14（第 5 项）：解决「停止生成导致会话记忆丢失」bug

> 依据语雀《（一）基本对话与课程咨询》第 10 章「解决bug」（10.1 bug重现 / 10.2 bug解决）分析总结。本地提交：`2eae70c` + 本次补充修复。

**bug 介绍**：停止生成、会话记忆单独测试都正常，组合起来出问题——点「停止」后，大模型已输出的内容不写入 Redis 记忆，下一轮对话丢失这段回答。复现方式：在 `RedisChatMemoryRepository#saveAll` 与 `ChatServiceImpl#chat` 打断点，正常流会调 `saveAll` 两次（USER + ASSISTANT），点停止后只调一次（仅 USER）。

**根因**：停止靠 `takeWhile` 返回 false **中断（cancel）Flux** 实现；Flux 被 cancel 后 Spring AI 的 `MessageChatMemoryAdvisor` 不触发 `ChatMemory.add()`，自然不调 `ChatMemoryRepository#saveAll()`。文档注明「不确定是 Spring AI 故意设计还是版本问题（1.0.0 当时为最新版）」。

**解决方案**：框架不记就自己记——`StringBuilder` 在 `map` 中累积每段流式文本；`doOnCancel` 在流中断时手动 `chatMemory.add(conversationId, new AssistantMessage(content))`；只补 ASSISTANT 一条（USER 已由框架首次 `saveAll` 写入）。
⚠️ **重点**：`doOnCancel` 必须放在 `takeWhile` **之上**，否则 cancel 信号传不到、回调不生效。

**本次推送代码**（`ChatServiceImpl.java`）
- `2eae70c`：注入 `ChatMemory`、新增 `outputBuilder`、`map` 中 append、`doOnCancel` → `saveStopHistoryRecord()` → `chatMemory.add(...)`
- 补充修复：
  - 空内容跳过——刚发起就立刻停止时 `outputBuilder` 为空，避免写入空 `AssistantMessage`
  - `doOnError` 异常中断同样补写已输出内容
  - `AtomicBoolean historySaved` 保证 cancel / error 场景下只补写一次
- `application.yml` 新增 `tj.ai.memory.type: redis`（预留记忆类型配置，当前代码尚未读取）

**文档**：按确认采用从简方案，`README.md` 不扩写章节，本节记录 bug 与解决方案。

## 2026-11-18

> 推送于 2026-11-18。为后续大模型应用开发的 Function Calling 工具调用准备数据源接口。

**本次推送内容：新增 tj-api 微服务的课程服务 Feign 客户端（与 tj-aigc 并列的另一个微服务）**

### 新增（4 个文件，路径 `src/main/java/com/tianji/api/client/course/`）
- `CourseClient.java` — 课程服务核心接口：按课程 ID 查完整信息/基础信息/索引数据、按老师查出题讲课数、按小节查媒资、按媒资查引用次数、批量查课程简单信息
- `CatalogueClient.java` — 按目录 ID 列表批量查询目录基础信息
- `CategoryClient.java` — 查询全部一级课程分类
- `SubjectClient.java` — 按学科 ID 列表查询学科信息

### 说明
- 四个接口均通过 `@FeignClient(value = "course-service")` 调用课程微服务，是大模型工具调用（Function Calling）对接课程数据的入口。
- 作为 tj-api 微服务代码，与现有 `com.tianji.aigc` 包并列存放，保留原始包路径 `com.tianji.api.client.course`，便于后续按相同结构继续补充其他 Feign 客户端。

### 安全核查
纯接口声明，无密钥、无本地绝对路径、无旧品牌字样。

---

## 2026-11-18（Function Calling 工具接入）

> 推送于 2026-11-18。本地 commit 的课程查询工具代码，与上一批 course Feign 客户端配套。

**本次推送内容：接入 Function Calling，大模型可自主调用课程查询工具，并把工具结果回填到前端**

### 新增（4 个文件）
- `aigc/tools/CourseTools.java` — `@Tool` 标注的 `queryCourseById` 工具，通过 `CourseClient.baseInfo()` 查询课程，并把结果按「requestId + 字段名」存入 `ToolResultHolder`
- `aigc/tools/result/CourseInfo.java` — 工具返回的课程 VO，用 `@JsonPropertyDescription` 描述字段供大模型理解；价格分转元并四舍五入
- `aigc/config/ToolResultHolder.java` — `ConcurrentHashMap` 工具结果保持器，按 requestId 隔离并发请求，支持 put/get/remove
- `aigc/constants/Constant.java` — 工具描述、参数描述、REQUEST_ID 上下文 key 常量

### 修改（2 个文件）
- `aigc/config/SpringAIConfig.java` — `ChatClient` 增加 `.defaultTools(courseTools)`，注册默认工具
- `aigc/service/impl/ChatServiceImpl.java` — 生成 requestId 并经 `.toolContext()` 传给工具；流结束后用 `.concatWith()` 读取工具结果，以 `PARAM` 事件回填前端，随后发送 STOP

### 工作原理
1. 大模型识别用户意图后自主调用 `queryCourseById`，工具把结构化课程结果存入 `ToolResultHolder`（key = 请求 id）。
2. SSE 流结束前，`ChatServiceImpl` 按同一个 requestId 取出结果，追加一个 `PARAM` 事件推送给前端，前端可据此渲染课程卡片等结构化 UI。
3. `ToolResultHolder.remove()` 及时清理，避免内存泄漏。

### 说明
- 工具结果通过 `ToolContext` 传递 requestId，实现「同一次请求内工具 → 服务」的数据串联，避免多用户并发串数据。
- 与上一批 `com.tianji.api.client.course` 四个 Feign 客户端配套使用；这些客户端保留在仓库中未改动。

### 安全核查
无密钥、无本地绝对路径、无旧品牌字样。

---

## 2026-11-18（交易服务 Feign 客户端）

> 推送于 2026-11-18。与上一批 course 客户端、Function Calling 工具同属 tj-api 微服务对外接口。

**本次推送内容：新增 trade-service（交易服务）Feign 客户端及降级工厂，扩展大模型可调用的工具体系**

### 新增（4 个文件，路径 `src/main/java/com/tianji/api/client/trade/`）
- `TradeClient.java` — 交易服务核心接口：统计课程报名人数、统计学生报名课程数、检查当前用户是否已报名、统计课程购买/退款状态、预下单（生成订单 id 与可用优惠券）
- `CartClient.java` — 购物车接口：添加课程到购物车
- `fallback/TradeClientFallback.java` — 交易服务降级工厂，异常时返回空 Map / false / 空 DTO，避免雪崩
- `fallback/CartClientFallback.java` — 购物车降级工厂，异常时记录日志并静默返回

### 说明
- 与 `course` 包并列，均指向 `trade-service`，通过 `@FeignClient` 的 `contextId` 区分 trade / cart。
- 带 `fallbackFactory` 降级：微服务调用失败时返回安全默认值，是大模型工具调用链路的容错基础。
- 后续可作为 Function Calling 工具（如「查询课程报名人数」「检查我是否已报名」）的数据源。

### 安全核查
纯接口声明与降级实现，无密钥、无本地绝对路径、无旧品牌字样。

---

## 2026-11-18（预下单工具接入）

> 推送于 2026-11-18。用户本地完成"预下单（预下载）"功能后提交。

**本次推送内容：新增订单预下单 Function Calling 工具，扩展工具上下文以透传用户身份**

### 新增（2 个文件）
- `aigc/tools/OrderTools.java` — `@Tool` 标注的 `prePlaceOrder` 工具（描述"购买课程预下单操作"），调用 `TradeClient.prePlaceOrder()` 完成预下单；从 `ToolContext` 取 userId 通过 `UserContext.setUser()` 注入身份，避免 Feign 调用 401；结果存入 `ToolResultHolder`
- `aigc/tools/result/PrePlaceOrder.java` — 预下单结果 VO，``@JsonPropertyDescription` 描述订单字段供大模型理解；金额分转元保留两位，优惠券名按单券/叠加券格式化，计算实付金额

### 修改（6 个文件）
- `aigc/config/SpringAIConfig.java` — ChatClient 注入并注册 `OrderTools`（`.defaultTools(courseTools, orderTools)`）
- `aigc/constants/Constant.java` — 新增 `USER_ID` 上下文 key、`PRE_PLACE_ORDER` 工具描述、`COURSE_IDS` 参数描述
- `aigc/service/impl/ChatServiceImpl.java` — 从 `UserContext` 取 userId，`.toolContext()` 同时透传 requestId 与 userId（供工具注入身份）；保留 PARAM 事件回填逻辑
- `aigc/config/ToolResultHolder.java`、`aigc/tools/CourseTools.java`、`aigc/tools/result/CourseInfo.java` — 随工具类调整（保持结果与 requestId 映射机制）

### 工作原理
1. 用户表达购买意图 → 大模型调用 `prePlaceOrder` 工具，工具从上下文拿到 userId 注入 `UserContext`，再 Feign 调用 trade-service 预下单。
2. 预下单结果（金额/优惠/订单 id）存入 `ToolResultHolder`，流结束前由 `ChatServiceImpl` 以 `PARAM` 事件回填前端，供渲染下单确认卡片。
3. requestId 串联同一请求内的工具结果，userId 透传解决工具调用链路的身份认证。

### 安全核查
无密钥、无本地绝对路径、无旧品牌字样。

---

## 2026-11-18（历史消息保留工具外部参数）

> 推送于 2026-11-18。修复「查看历史会话时丢失课程卡片 / 订单卡片」的问题：把工具调用产生的结构化参数随助手消息一起持久化。

**本次推送内容：工具外部参数写入会话历史并随历史消息回传前端，同时修复两处工具类隐患**

### 新增（1 个文件）
- `aigc/memory/MyAssistantMessage.java` — 继承 `AssistantMessage`，扩展 `params` 字段，使助手消息可携带工具产生的结构化数据（课程/订单卡片）

### 修改（9 个文件）
- `aigc/service/impl/ChatServiceImpl.java` — 流结束（finishReason=STOP）时以 messageId 为 key 存 `requestId` 到 `ToolResultHolder`；`.toolContext()` 透传 requestId + userId；工具结果仍以 PARAM 事件回填前端
- `aigc/memory/MessageUtil.java` — `toJson()` 存历史时按 messageId→requestId 取出 params 写入 `MyMessage` 并清理 messageId 映射；`toMessage()` 反序列化助手消息时用 `MyAssistantMessage` 还原 params
- `aigc/service/impl/ChatSessionServiceImpl.java` — 读取历史消息时，若为 `MyAssistantMessage` 则把 params 一并放入 `MessageVO` 返回前端
- `aigc/constants/Constant.java` — 新增 `STOP`、`ID` 常量
- `aigc/config/SpringAIConfig.java` — **修复隐患**：移除重复的 `.defaultTools(courseTools)`，只保留 `.defaultTools(courseTools, orderTools)`
- `aigc/config/ToolResultHolder.java`、`aigc/tools/CourseTools.java`、`aigc/tools/OrderTools.java`、`aigc/tools/result/CourseInfo.java`、`aigc/tools/result/PrePlaceOrder.java` — 随参数持久化链路调整（结果存入 holder 供历史消息读取）

### 工作原理
1. 工具（CourseTools / OrderTools）把结果以 requestId 为 key 存入 `ToolResultHolder`，同时当前流以 PARAM 事件实时回填前端。
2. 大模型输出结束（STOP）时，把「本次消息 messageId → requestId」的映射也存入 holder。
3. 会话记忆持久化（`MessageUtil.toJson`）时：用 messageId 查到 requestId，再用 requestId 取出 params，写入 `MyMessage.params` 一起存进 Redis；随后清理临时映射。
4. 回放历史（`MessageUtil.toMessage` + `ChatSessionServiceImpl.queryBySessionId`）时：用 `MyAssistantMessage` 还原 params，经 `MessageVO.params` 返回前端，历史消息也能渲染课程/订单卡片。

### 安全核查
无密钥、无本地绝对路径、无旧品牌字样。

---

## 2026-11-21（RAG 增强：向量存储 + QuestionAnswerAdvisor）

> 推送于 2026-11-21。本次为 RAG（检索增强生成）能力接入，含**详细代码分析**与**待修复问题清单**。

---

### 一、本次推送内容

**新增依赖（pom.xml）**
- `spring-ai-starter-vector-store-redis` — Spring AI Redis 向量存储 starter
- `jedis` — Redis Java 客户端（VectorStore 底层依赖）

**新增文件（2 个）**
- `aigc/controller/EmbeddingController.java` — 向量库管理接口，`@ConditionalOnBean(VectorStore.class)` 条件下才注册
  - `POST /embedding` — 批量写入文档到向量库
  - `GET /embedding` — 文本向量化
  - `DELETE /embedding` — 按 id 删除向量
  - `GET /embedding/search` — 相似度检索（topK=5）
  - `GET /embedding/search/all` — 检索全部（topK=999）
- `aigc/service/impl/ChatServiceeImpl.java` — ChatService 的 RAG 增强实现，替代原 `ChatServiceImpl`

**删除文件（1 个）**
- `aigc/service/impl/ChatServiceImpl.java` — 被 `ChatServiceeImpl` 取代（避免两个 `@Service` 同时实现 `ChatService` 导致启动冲突）

**未推送的"修改"（10 个）**
- SpringAIConfig / ToolResultHolder / Constant / MessageUtil / MyAssistantMessage / ChatSessionServiceImpl / CourseTools / OrderTools / CourseInfo / PrePlaceOrder：经 `diff --strip-trailing-cr` 核验，与远端内容**完全一致**，仅 CRLF/LF 行尾符差异，故未推送。

---

### 二、RAG 设计与数据流分析

**核心链路**
1. 离线灌库：`EmbeddingController.saveVectorStore()` 把文本转成 `Document` 写入 Redis VectorStore。
2. 在线检索：`ChatServiceeImpl` 构造 `QuestionAnswerAdvisor`，配置相似度阈值 0.6、topK=6，随 prompt 注入 Advisor。
3. 增强生成：用户提问时，Advisor 先从向量库召回相关文档，拼接进上下文，再交给大模型生成答案——答案基于私有知识，而非仅靠模型参数。

**关键设计点**
- `@ConditionalOnBean(VectorStore.class)`：向量库 Bean 不存在时 Controller 不注册，服务仍可启动（优雅降级思路是对的）。
- Advisor 放在 `.advisors(advisor -> advisor.advisors(qaAdvisor).param(...))`：与 ChatMemory Advisor 共存，检索增强 + 多轮记忆叠加。
- 保留了之前所有能力：SSE 流式、停止生成、Function Calling 工具、历史消息参数回填。

---

### 三、⚠️ 待修复问题清单（本次按原样推送，代码当前无法编译/启动）

**P0 — 编译失败：`EmbeddingController.java`**
1. 缺少 import：`@GetMapping`、`@DeleteMapping`、`SearchRequest`、`EmbeddingResponse` 均未导入。
2. `embed()` 方法调用 `this.embeddingModel.embedForResponse(...)`，但类中**未声明 `embeddingModel` 字段**（只声明了 `vectorStore`），需要注入 `EmbeddingModel`。

**P0 — 启动失败：`ChatServiceeImpl.java`**
3. 类名拼写：`ChatServiceeImpl`（多一个 e），建议改回 `ChatServiceImpl`。
4. `ragEnabled` 字段声明为 `private final boolean` 但从未使用；`@RequiredArgsConstructor` 会把它加入构造器，Spring 注入 boolean 类型 Bean 会失败。
5. `qaAdvisor` 是实例字段初始化器，引用的 `this.vectorStore` 在 Lombok 构造器注入 final 字段**之前**执行，此时 `vectorStore` 为 null，构建 Advisor 会 NPE。应改为在构造器内或 `@PostConstruct` 中初始化，并判空。
6. `vectorStore` 为 final 强依赖：未配置 VectorStore 时 `ChatServiceeImpl` 无法注入，与 `@ConditionalOnBean` 的优雅降级设计矛盾。建议用 `ObjectProvider<VectorStore>` 或 `@Autowired(required=false)`。

**P1 — 配置**：Redis VectorStore 需要连接配置（spring.ai.vectorstore.redis.*），请确认 Nacos 配置已就绪。

---

### 四、建议修复顺序
1. 补全 `EmbeddingController` 的 import + 注入 `EmbeddingModel`。
2. `ChatServiceeImpl` 改名 `ChatServiceImpl`，删除 `ragEnabled`，用 `ObjectProvider<VectorStore>` 延迟获取，在构造器内判空后再建 `QuestionAnswerAdvisor`。
3. 本地编译通过后再推一次修复版。

---

## 2026-11-22（RAG 修复落地 + 会话列表功能）

> 推送于 2026-11-22。承接 11-21 的代码分析，修复 RAG 全部编译/启动问题，并新增历史会话列表接口。

---

### 一、RAG 修复（上批"待修复清单"全部落地）

**版本统一（关键根因修复）**
- 前置条件（本地父工程 `F:/yangsheng/poject/heima-new-tjxt/pom.xml`，不在本仓库）：`spring-ai.version` 从 `1.0.0-M6` 改为 `1.0.0`。
- 原因：`spring-ai-alibaba-starter-dashscope:1.0.0.2` 写死依赖 Spring AI 正式版 1.0.0，混用 M6 导致 `ChatClientBuilderConfigurer` Bean 找不到、启动失败。
- 本仓库 pom：`spring-ai-redis-store-spring-boot-starter`（M6 才有）→ `spring-ai-redis-store`；新增 `spring-ai-advisors-vector-store`。

**修改（3 个文件）**
- `config/SpringAIConfig.java` — 手写 `@Bean @Lazy @ConditionalOnProperty(tj.ai.rag.enabled=true)` 的 `VectorStore`（RedisVectorStore.builder）；用 `DefaultJedisClientConfig` 只设 password，修复空 user 导致的 WRONGPASS。
- `controller/EmbeddingController.java` — 补全 import（GetMapping/DeleteMapping/SearchRequest/EmbeddingResponse）+ 注入 `EmbeddingModel` 字段；条件注解改 `tj.ai.rag.enabled=true`（默认关闭，避免启动触发 embedding 调用）。
- `service/impl/ChatServiceeImpl.java`（删除）→ `ChatServiceImpl.java`（新增，修正拼写）：
  - 类名去掉多余的 e；删除无用 `ragEnabled`；构造器加 `@Autowired` 并去掉 `@RequiredArgsConstructor`（双构造器导致 autowire 失败）。
  - `QuestionAnswerAdvisor` import 改为正式版新包 `...advisor.vectorstore`。
  - RAG Advisor 改惰性获取（`getQaAdvisor()` + volatile + 双重检查），向量库连不上/API Key 无效时自动降级为普通聊天，不再拖垮启动。
  - `requestId`/`userId` 从实例字段改为每次请求生成，修复并发串数据 + Map.of null NPE。

**验证**：编译 BUILD SUCCESS；真实启动 `Started AIGCApplication in 20.517s`，三个报错（ChatClientBuilderConfigurer / WRONGPASS / InvalidApiKey）全部消失。

**启用方式**：默认 RAG 关闭。需配置有效 DashScope API Key 后，加 `tj.ai.rag.enabled=true` 开启。

---

### 二、历史会话列表功能（新增）

- `vo/ChatSessionVO.java`（新增）— 会话列表 VO（sessionId / title / updateTime）。
- `controller/SessionController.java` — 新增 `GET /session/history`（历史会话列表）、`DELETE /session/history`（删除会话）、`PUT /session/history`（改标题）。
- `service/ChatSessionService.java` — 新增 `update()`、`queryHistorySession()`、`deleteHistorySession()`、`updateTitle()` 接口。
- `service/impl/ChatSessionServiceImpl.java` — 实现：按当前用户查会话（标题非空、按更新时间倒序、LIMIT 30）；首次聊天异步生成标题（取前 100 字）；按用户+会话id 安全删除/改标题。

### 三、配置
- `resources/application-local.yml` — 注释掉 nacos shared-redis 导入，改本地 Redis（host/port/password/client-type: jedis）。

### 四、安全核查
无真实密钥；`application-local.yml` 中 Redis 口令 `123456` 为教学环境弱口令示例（与 nacos/nacos 同类），非生产凭据。

---

## 2026-11-29（多智能体路由架构）

> 推送于 2026-11-29。本地 commit `c44a801 问题修复`，引入多智能体（Agent）体系，ChatService 从单一实现升级为「策略可切换」架构。

---

### 一、架构总览：三种聊天模式可切换

通过 `tj.ai.chat-type` 配置在三种实现间切换（`application.yml` 新增 `chat-type: ENHANCE`）：
- `ENHANCE` — 原增强聊天（`ChatServiceImpl`，加了 `@ConditionalOnProperty(havingValue="ENHANCE")`）
- `ROUTE` — 多智能体路由（`AgentServiceImpl`）
- `APP` — 预留

两种 ChatService 实现均用 `@ConditionalOnProperty` 互斥，避免 Bean 冲突。

### 二、多智能体体系（新增 7 个 Agent 类）

**核心抽象**
- `agent/Agent.java` — 智能体接口：processStream / process / getAgentType / stop 四大能力；模板方法钩子 systemMessage() / tools() / advisors() / toolContext() / systemMessageParams() 提供默认空实现。
- `agent/AbstractAgent.java` — 抽象基类，模板方法模式封装通用流程：更新会话时间 → 构造 ChatClient 请求 → SSE 流式输出 → 停止标记（`ConcurrentHashMap GENERATE_STATUS`，注释标明分布式场景可换 Redis）→ 中断补写历史 → 工具结果 PARAM 事件回填。子类只需覆写钩子。
- `enums/AgentTypeEnum.java` — 5 种智能体类型：ROUTE（路由）/ RECOMMEND（推荐）/ CONSULT（咨询）/ BUY（购买）/ KNOWLEDGE（知识讲解），支持按名称反查。

**路由调度**
- `service/impl/AgentServiceImpl.java` — `@ConditionalOnProperty(chat-type=ROUTE)`。先用 ROUTE 智能体判断意图（非流式 `process()`），解析出 AgentType，再从 Spring 容器（`SpringUtil.getBeansOfType(Agent.class)`）找到对应 Agent 执行 `processStream()`；找不到则直接返回路由结果。

**业务智能体**
- `RouteAgent` — 路由分发，加载 route-agent 系统提示词
- `ConsultAgent` — 课程咨询：**RAG 增强**（QuestionAnswerAdvisor threshold=0.6/topK=6）+ CourseTools 工具 + 透传 userId/requestId
- `BuyAgent` — 课程购买：OrderTools 预下单工具
- `RecommendAgent` — 课程推荐
- `KnowledgeAgent` — 知识讲解

### 三、Nacos 系统提示词（新增 5 个 txt）
- `nacos/{route,recommend,buy,consult,knowledge}-agent-system-message.txt`
- `application.yml` 新增 extension-configs 引用这些 data-id；`SystemPromptConfig` 提供 `getXxxAgentSystemMessage()` 读取。

### 四、配置与代码迁移
- `config/AIProperties.java`、`config/SystemPromptConfig.java` 从 `com.tianji.config` **迁入 `com.tianji.aigc.config`**（旧路径 2 文件已删除，保持包结构统一）。
- `SpringAIConfig` — 注释掉 `.defaultTools(courseTools, orderTools)`，工具改由各 Agent 的 `tools()` 钩子按场景提供。
- `ChatServiceImpl` — import 改	aigc 包版 SystemPromptConfig；加 ENHANCE 条件注解。
- 新增 5 个 `src/test/java/agent/*Test.java` 各智能体单测。

### 五、说明
- 本次 16 个"SHA 变化"文件中，13 个经 `diff --strip-trailing-cr` 确认仅 CRLF/LF 行尾符差异，内容一致，未推送（避免无意义 diff）。
- 仅行尾符的包括：ToolResultHolder / Constant / SessionController / MessageUtil / MyAssistantMessage / ChatSessionService / ChatSessionServiceImpl / CourseTools / OrderTools / CourseInfo / PrePlaceOrder / ChatSessionVO / application-local.yml。
- course/trade 两组 Feign 客户端（远端独有）完整保留。

### 六、安全核查
无密钥、无本地绝对路径、无旧品牌字样。Nacos 提示词为业务文案，无敏感信息。

---

## 2026-11-29（Bug 修复：历史记录泄露路由智能体内部输出）

> 推送于 2026-11-29。参考语雀文档「（三）多智能体协同工作」4. bug解决，修复多智能体模式下历史对话记录显示异常。

### 一、Bug 说明（原因）

多智能体协同工作已实现：用户提问先经【路由智能体】判断意图（输出 BUY / RECOMMEND 等智能体名称），再转发给对应业务智能体处理。

**问题**：查看历史对话记录时，**路由智能体输出的内容也被记录了下来并显示给用户**。这段内容（如 "BUY"、"RECOMMEND"）是内部路由转发的实现细节，用户根本不该看到——它既不是用户的问题，也不是真正的回答，属于脏数据，破坏历史记录的连贯性和准确性。

**根因**：路由智能体调用 `process()`（非流式）时，Spring AI 的 `MessageChatMemoryAdvisor` 会把它的输入（用户问题）和输出（智能体名称）成套自动写入 Redis 会话记忆。随后业务智能体的回答也写入记忆。于是历史里多出一对「用户问题 + 智能体名称」的内部记录。

### 二、解决办法：自定义 RecordOptimizationAdvisor 清理内部记录

核心思路：监控大模型输出，若检测到内容是某个智能体名称，就把这一对内部记录从 Redis 中删掉。共 5 步（与语雀文档一致）：

**第一步：新增 `advisor/RecordOptimizationAdvisor.java`**
- 实现 `BaseAdvisor`，在 `after()` 回调里取大模型输出文本，用 `AgentTypeEnum.agentNameOf(text)` 判断是否为智能体名称（BUY/RECOMMEND 等）。
- 若是，则从上下文取 `conversationId`，调用 `myChatMemoryRepository.optimization(conversationId)` 清理记录。
- `getOrder()` 返回 `Advisor.DEFAULT_CHAT_MEMORY_PRECEDENCE_ORDER - 100`，**保证在 MessageChatMemoryAdvisor 之后执行 after 清理**（文档表述为"配置在 MessageChatMemoryAdvisor 之前"，指 Advisor 链顺序设置——务必保证大模型响应已写入 Redis 之后再由本 Advisor 清理，这是数据一致性的关键）。

**第二步：新增 `advisor/package-info.java`**
- 声明 `@NonNullApi` / `@NonNullFields`，消除 IDEA 对空值的警告。

**第三步：新增 `memory/MyChatMemoryRepository.java`**
- 定义 `optimization(String conversationId)` 接口，注释说明：删除最后 2 条消息（路由智能体存入的），保证历史消息完整性。

**第四步：`RedisChatMemoryRepository` 实现该接口**
- 类声明加 `implements ChatMemoryRepository, MyChatMemoryRepository`。
- `optimization()` 实现：`stringRedisTemplate.boundListOps(redisKey).rightPop(2)` —— 从 Redis 列表右侧弹出 2 条（用户问题 + 智能体名称这一对）。

**第五步：`SpringAIConfig` 装配使其生效**
- `redisChatMemoryRepository()` 返回类型由 `ChatMemoryRepository` 改为 `RedisChatMemoryRepository`（暴露 optimization 能力）。
- 新增 `@Bean recordOptimizationAdvisor(MyChatMemoryRepository)`。
- `chatClient.defaultAdvisors(loggerAdvisor, messageChatMemoryAdvisor, recordOptimizationAdvisor)` —— 注册新 Advisor。

### 三、其他
- `ChatServiceImpl`：构造器参数格式化（无功能变化），一并同步保持一致。
- 本次 39 个"SHA 变化"文件中，36 个经 `diff --strip-trailing-cr` 确认仅 CRLF/LF 行尾符差异，内容一致，未推送。
- course/trade 两组 Feign 客户端（远端独有）完整保留。

### 四、安全核查
无密钥、无本地绝对路径、无旧品牌字样。

---

## 2026-12-05（新增 MCP Client 项目）

> 推送于 2026-12-05。将独立的 Spring AI MCP Client 示例项目作为 `src/main/java/com/tianji/mcp-client/` 子目录并入 AIGC 仓库，与 tj-aigc 主线并列。

### 一、项目定位

一个基于 **Spring AI 1.0.0** 的 MCP 客户端示例：大模型走 OpenCode 兼容 OpenAI 接口（glm-5.3 模型），通过 stdio 挂载多个 MCP Server，实现「大模型调用外部工具」。SSE 流式返回回答。

### 二、目录结构（`src/main/java/com/tianji/mcp-client/`）

- `pom.xml` — 聚合父 POM（Spring Boot 3.3.5 + Spring AI BOM 1.0.0），管理子模块 `my-spring-ai-mcp-client`
- `my-spring-ai-mcp-client/pom.xml` — 子模块：spring-boot-starter-web + spring-ai-starter-model-openai + spring-ai-starter-mcp-client-webflux
- `MCPClientApplication.java` — 启动类，打印访问地址
- `config/SpringAIConfig.java` — 核心装配：
  - `ChatClient` 注入 `ToolCallbackProvider`，`defaultToolCallbacks(provider.getToolCallbacks())` 让大模型自动获得 MCP 工具
  - 两个 `Customizer`（RestClient/WebClient）给 OpenCode 请求加 session/UA 头
- `controller/ChatController.java` — `POST /chat/stream`，SSE 流式
- `service/ChatService(Impl).java` — 调 ChatClient 流式输出，流尾追加 `[END]` 标记
- `dto/ChatDTO.java` — 请求体
- `application.yml` — OpenCode 接口配置（api-key 走环境变量 `${OPENCODE_API_KEY}`）+ MCP client 配置（toolcallback 开启、stdio servers-configuration 指向 mcp-servers.json）
- `mcp-servers.json` — 3 个 MCP Server：playwright（浏览器控制）、amap-maps（高德地图）、redis（Redis 操作）
- `.gitignore` — 忽略 target/.idea/.vscode

### 三、MCP 工作原理
1. 启动时 `spring-ai-starter-mcp-client-webflux` 读取 `mcp-servers.json`，用 npx 拉起各 MCP Server 进程（stdio 通信）。
2. Spring AI 把各 Server 暴露的 tool 聚合成 `ToolCallbackProvider` Bean。
3. `ChatClient.defaultToolCallbacks()` 把这些 tool 注册给大模型；用户提问时模型可自主选择调用（如"打开浏览器搜索 XX"、"查 IP 归属地"、"操作 Redis"）。
4. 流式回答经 SSE 推给前端。

### 四、安全处理（推送前本地已改）
- **Redis MCP 连接串**：原硬编码内网地址+口令 → 改为占位符 `${REDIS_URL}`，避免内网地址和弱口令进公开仓库。
- **高德 API Key**：原为 `xxxxxx` 占位符，保持。
- **OpenCode API Key**：走环境变量 `${OPENCODE_API_KEY}`，保持。
- **旧品牌清理**：`SpringAIConfig` 里 HTTP header 值 `heima-mcp-client` → `spring-ai-mcp-client`。

> ⚠️ 运行注意：`mcp-servers.json` 是 stdio 配置，其中 `${REDIS_URL}` 不会被 Spring 占位符机制自动替换（该 JSON 由 MCP client 直接读取）。实际使用时需将环境变量渲染进该文件，或改回具体连接串（注意别提交真实凭据）。

### 五、与 AIGC 仓库的关系
作为并列子目录并入，不改动原有 tj-aigc 主线代码；course/trade Feign 客户端完整保留。

### 六、安全核查
无真实密钥、无本地绝对路径进仓库、无旧品牌字样（详见第四节处理）。

---

## 2026-12-05（MCP Client 支持本地 SSE MCP Server）

> 推送于 2026-12-05。本地 commit `e16ca8b 使用本地服务`，MCP Client 从纯 stdio 模式扩展为 stdio + SSE 混合模式。

### 改动内容（仅 1 个文件）

- `src/main/java/com/tianji/mcp-client/my-spring-ai-mcp-client/src/main/resources/application.yml` — `spring.ai.mcp.client` 新增：
  - `type: ASYNC` — MCP 客户端类型改为异步（支持 SYNC / ASYNC）
  - `sse.connections.server1.url: http://localhost:8101` — 增加一个 SSE 模式的 MCP Server 连接，指向本地 8101 端口

### 说明
- 原先只配了 `stdio.servers-configuration: classpath:mcp-servers.json`（通过 npx 拉起 playwright / amap-maps / redis 三个本地进程）。
- 现在同时支持连接**独立的 MCP Server 服务**（SSE 协议，localhost:8101），两类工具源会被 Spring AI 一起聚合成 ToolCallbackProvider 供大模型调用。
- 这就是 commit 名「使用本地服务」的含义：从纯本地进程调用，扩展到可连已运行的 MCP Server 服务。

### 甄别说明
本地 11 个文件的 SHA 都变了，但经 `diff --strip-trailing-cr` 确认仅 `application.yml` 有实质改动，其余 10 个只是 CRLF/LF 行尾符差异，未推送。

### 安全核查
api-key 仍走环境变量 `${OPENCODE_API_KEY}`；SSE 地址为 localhost，无敏感信息。

---


## 2026-12-05（仓库内移动 MCP Client 目录）

> 操作于 2026-12-05。将 `mcp-client/` 整体移动到 `src/main/java/com/tianji/mcp-client/`，属于仓库结构整理，代码内容不变。

- 移动范围：11 个文件，原路径 `mcp-client/**` → 新路径 `src/main/java/com/tianji/mcp-client/**`。
- 实现方式：Git Data API 复用原 blob SHA（内容零改动），仅调整 tree 中的路径条目，一次 commit 原子完成。
- CHANGELOG 中历史条目里的路径引用已同步更新为新路径，避免记录与仓库结构不符。
- 根目录原有 tj-aigc 主线（pom.xml / src / .gitignore / README.md / CHANGELOG.md）不受影响。

---

## 2026-12-05（MCP Client 接入高德 MCP + 第二个 SSE Server）

> 推送于 2026-12-05。本地两个 commit（`7dfa71f 使用高德服务`、`5dcc7c0 其他MVC`）的变化，推送到新路径 `src/main/java/com/tianji/mcp-client/`。

### 改动内容（3 个文件）

**新增 `config/McpConfig.java`**
- 通过 `HttpClientSseClientTransport.builder("https://mcp.amap.com").sseEndpoint("/sse?key=xxxxxxx")` 接入**高德地图官方 MCP 服务**（SSE 模式）。
- 返回 `List<NamedClientMcpTransport>`（命名 "amap"），由 Spring AI 聚合为工具供大模型调用。高德 key 为占位符 `xxxxxxx`。

**`application.yml`**
- `sse.connections` 新增 `server2: http://localhost:8201`（在原有 server1:8101 基础上，新增第二个本地 SSE MCP Server）。

**`mcp-servers.json`**
- stdio 配置新增 `itcast-mcp-server`：用 java -jar 启动本地 MCP Server（jar 路径和 java 命令均改为占位符，见下）。

### 安全处理（推送前本地已改）
- `mcp-servers.json` 新增项原本含**本地绝对路径**（JDK 安装路径 + 本地 jar 路径）→ 改为占位符 `${JAVA_CMD}` / `${ITCAST_MCP_SERVER_JAR}`，避免本地路径进公开仓库。
- 高德 key 为占位符 `xxxxxxx`；Redis URL 仍是 `${REDIS_URL}`；OpenCode key 走环境变量。

> ⚠️ 运行注意：`mcp-servers.json` 是 stdio 配置，`${REDIS_URL}` / `${JAVA_CMD}` / `${ITCAST_MCP_SERVER_JAR}` 不会被 Spring 占位符机制自动替换，实际使用需先渲染环境变量到该文件。

### 甄别说明
本地 12 个文件 SHA 变化，经 `diff --strip-trailing-cr` 确认仅上述 3 个有实质改动，其余 9 个只是 CRLF/LF 行尾符差异，未推送。

---

## 2026-12-05（新增 MCP Server 项目）

> 推送于 2026-12-05。将独立 MCP Server 项目并入 `src/main/java/com/tianji/mcp-service/`，与 `mcp-client/` 同级——两者配套：client 调用 server 暴露的工具。

### 一、项目定位

基于 **Spring AI 1.0.0** 的 MCP Server 示例，一个聚合 POM 下含 3 个子模块，分别演示 MCP 的三种传输模式：

| 模块 | 传输模式 | 端口 | 暴露工具 |
|---|---|---|---|
| `itcast-mcp-server-service` | SSE（ASYNC） | 8101 | 天气查询（WeatherService） |
| `itcast-mcp-server-sse` | SSE（ASYNC） | 8201 | 开班计划查询（ItcastService） |
| `itcast-mcp-server-stdio` | stdio（SYNC） | 无（web-application-type: none） | 开班计划查询（ItcastService） |

### 二、核心实现

- **工具声明**：用 `@Tool(description=...)` + `@ToolParam` 标注方法，大模型据此理解工具用途。
  - `WeatherService.getWeather(cityId)` — 调公开天气 API（t.weather.itboy.net），解析为 WeatherDTO（城市/温度/高低温/空气质量/PM2.5）。
  - `ItcastService.queryClassPlanByCity(cityName)` / `queryClassPlanBySubject(subjectName)` — 按城市/学科查开班计划。
- **工具注册**：各模块 `config/McpConfig.java` 用 `ToolCallbacks.from(bean)` 把 @Tool 方法转成 `List<ToolCallback>` Bean，Spring AI MCP Server 自动暴露给客户端。
- **三种启动类**：MCPServerApplication / SSEMCPServerApplication / StdioMCPServerApplication，分别对应普通 Web、SSE、stdio 模式。
- **stdio 特殊配置**：关闭 web 容器、关闭 banner（避免污染 stdio 协议输出）、关闭控制台日志。

### 三、与 mcp-client 的配套关系
- `mcp-client` 的 `application.yml` 里 `sse.connections.server1: http://localhost:8101` → 对应本项目的 **service 模块**。
- `server2: http://localhost:8201` → 对应本项目的 **sse 模块**。
- `mcp-servers.json` 里的 itcast-mcp-server（java -jar）→ 对应本项目的 **stdio 模块**。
- 三者构成完整的 MCP 客户端-服务端联调示例。

### 四、安全核查
无密钥、无本地绝对路径进入仓库（敏感项仅在本地 .idea，未推送）；天气/开班计划 API 为公开测试接口。

---


## 2026-12-05（MCP 双项目移入 src/main/java/com/tianji）

> 操作于 2026-12-05。按用户要求，将 `mcp-client` 和 `mcp-service` 从 `java/com/tianji/` 剪切到 `src/main/java/com/tianji/`，与 tj-aigc 主线的 `aigc/`、`api/` 包并列。

- 移动范围：mcp-client 12 个文件 + mcp-service 19 个文件 = **31 个文件**。
- 新路径：`src/main/java/com/tianji/mcp-client/**`、`src/main/java/com/tianji/mcp-service/**`。
- 实现方式：Git Data API 复用原 blob SHA（代码内容零改动），旧路径设 null 删除、新路径新增，一次 commit 原子完成。
- CHANGELOG 中历史条目的 7 处路径引用已同步更新为新路径。
- 仓库根目录 tj-aigc 主线（pom.xml / src / .gitignore / README.md / CHANGELOG.md）不受影响。

---
