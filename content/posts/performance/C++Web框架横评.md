+++
title = '2026 年 C++ Web 框架横评：Hical vs Drogon vs Cinatra vs Crow vs Oat++'
date = '2026-05-08'
lastmod = '2026-12-04'
draft = false
tags = ["C++20", "Web框架", "Hical", "Drogon", "Cinatra", "Crow", "Oat++", "框架对比"]
categories = ["性能优化"]
description = "从架构设计、异步模型、内存管理、功能完整度、开发体验和性能数据口径六个维度，横向对比 2026 年主流 C++ Web 框架。"
+++

# 2026 年 C++ Web 框架横评：Hical vs Drogon vs Cinatra vs Crow vs Oat++

> 如果你在 2026 年启动一个需要 C++ Web 服务的项目，面前摆着 Drogon、Cinatra、Crow、Oat++ 和 Hical 五个选择，该怎么选？本文从架构、异步模型、内存管理、功能完整度、开发体验和性能数据口径六个维度横着比一遍。

> Hical 部分基于 v2.7.3 及当前主干。另外四家的功能描述和性能结论沿用原有测试，这次没有重新压测它们。

---

## 一句话概括

| 框架        | 一句话定位                                                              |
| ----------- | ----------------------------------------------------------------------- |
| **Drogon**  | 久经考验的高性能全栈框架，TechEmpower 榜单常客                          |
| **Cinatra** | header-only 的 C++20 协程 HTTP 框架，阿里 yalantinglibs 生态成员        |
| **Crow**    | 极简轻量的微框架，Express.js 风格，上手最快                             |
| **Oat++**   | 零依赖、内置 Swagger 的 API 框架，嵌入式友好                            |
| **Hical**   | 自研 HTTP/WS 栈 + PMR 三层池 + 编译期路由/序列化 + C++26 反射的全栈框架 |

---

## 核心对比表

|                      | Hical                                    | Drogon                  | Cinatra                        | Crow          | Oat++                     |
| -------------------- | ---------------------------------------- | ----------------------- | ------------------------------ | ------------- | ------------------------- |
| **C++ 标准**         | C++20（C++26 就绪）                      | C++17 / C++20           | C++20                          | C++14 / C++17 | C++11+                    |
| **异步模型**         | 协程（`co_await` 全链路）                | 回调 + 协程混合         | 协程（`async_simple::Lazy`）   | 回调          | 自研异步 API              |
| **内存管理**         | PMR 三层内存池                           | 默认分配器              | 默认分配器                     | 默认分配器    | 默认分配器                |
| **HTTP 解析**        | picohttpparser（自研栈）                 | 自研（Trantor）         | 自研                           | 自研          | 自研                      |
| **SSL/TLS**          | 编译期模板分支                           | 运行时分支              | 运行时配置                     | 运行时分支    | 运行时分支                |
| **路由**             | 完美哈希 O(1) + 参数/通配                | 基数树                  | 字符串匹配 + 正则              | 前缀树        | Controller 映射           |
| **中间件**           | 洋葱模型（编译期链 + `useBody`）         | Filter 链               | AOP 切面                       | 基础          | Interceptor               |
| **WebSocket**        | 内置（自研 RFC 6455 + 多帧合批）         | 内置                    | 内置                           | 内置          | 内置                      |
| **SSE / Chunked**    | 内置（`SseSession` + `ChunkedBody`）     | 支持                    | 有限                           | 需手动        | 有限                      |
| **Cookie / Session** | 内置（RFC 6265）                         | 内置                    | 有限                           | 有限          | 有限                      |
| **文件上传**         | 内置（DoS 防护）                         | 内置                    | 内置                           | 需手动        | 内置                      |
| **静态文件**         | 内置（ETag/304 + Range/206）             | 内置                    | 内置                           | 需手动        | 有限                      |
| **ORM**              | 协程化 DB 中间件（MySQL / PostgreSQL）   | 内置（PG/MySQL/SQLite） | 无（生态有 ormpp）             | 无            | 模块化（PG/SQLite/Mongo） |
| **OpenAPI/Swagger**  | 内置（自动生成 + Swagger UI）            | 第三方                  | 无                             | 无            | 内置                      |
| **日志系统**         | 内置（6 级 + 异步双缓冲 + 通道路由）     | 自带（简易）            | 基础                           | 无            | 自带（loggers）           |
| **CORS / 安全头**    | 内置（CORS + Helmet）                    | 内置                    | 需手动                         | 需手动        | 内置                      |
| **鉴权 / 限流**      | 内置（JWT + 令牌桶限流）                 | 第三方                  | 需手动                         | 需手动        | 内置                      |
| **HTTP/2**           | 候选实现（`HICAL_WITH_HTTP2`，默认关）   | 支持                    | 不支持                         | 不支持        | 不支持                    |
| **HTTP 客户端**      | 可选（`HICAL_WITH_HTTP_CLIENT`，默认关） | 内置                    | 内置（协程化）                 | 无            | 内置                      |
| **反射/自动序列化**  | C++26 双轨（原生 + 宏 + 编译期直拼）     | 无                      | 生态有 struct_json/struct_pack | 无            | 宏 DTO 系统               |
| **外部依赖**         | Boost.Asio + OpenSSL + zlib              | Trantor + jsoncpp + ... | 无（可选 OpenSSL）             | Asio          | 零依赖                    |
| **License**          | MIT                                      | MIT                     | MIT                            | BSD-3         | Apache-2.0                |

> 表里「内置」「可选」和「候选实现」的差别是刻意区分的：内置 = 默认构建就有，可选 = 要开 CMake 开关（默认关），候选 = 功能已跑通、验收仍在收尾。

---

## 深度对比

### 1. 异步模型

**这是选框架时最该关注的维度**，因为它决定了你写业务逻辑的方式。

**Hical**：全链路协程。从中间件到路由处理器，都可以用 `co_await`：

```cpp
server.use([](HttpRequest& req, MiddlewareNext next) -> Awaitable<HttpResponse> {
    auto start = std::chrono::steady_clock::now();
    auto res = co_await next(req);  // 协程挂起，不阻塞线程
    auto elapsed = std::chrono::steady_clock::now() - start;
    co_return res;
});
```

全链路协程底下还压着几个不太显眼的优化，对性能影响不小：

- **同步 handler 走 `dispatchSync()` 快速路径**，压根不进协程，省一个协程帧（单请求约 40~130ns）。纯同步的 CRUD 接口基本都跑这条。
- **连续同步中间件在编译期就合成一条链**（`CompileTimeChain`）。`compileTimeRoute` 注册的路由 dispatch 时直接走预构建链，跳过运行时建链。
- **定时器按线程集中管理，不是每条协程一个**。每个 worker 线程一个 `TimerService`，所有挂着的 `co_await sleep()` 共用一个小顶堆加一个定时器。三万协程同时睡 10ms，不会变成三万次 timer 注册和销毁。
- **中间件可以声明自己要请求体**（`useBody()`）。这是给验签这类场景备的：支付回调、Webhook 验签必须拿到原始 body。声明过的中间件排到 body 读取之后，没声明的维持原样——「无效请求不读 body」这层防护照样生效。
- **服务端也有协程 HTTP 客户端**（`HICAL_WITH_HTTP_CLIENT`，默认关）。`HttpClient` 管单连接、`HttpClientPool` 按 endpoint 分桶复用，全程 `co_await`。超时按「离整段绝对截止点还剩多久」算，慢速滴发的对端也拖不出去。

**Drogon**：回调和协程混合。早期 API 基于回调，后来加入了 C++20 协程支持，但很多示例和文档仍以回调为主：

```cpp
// 回调风格
app().registerHandler("/api/status",
    [](const HttpRequestPtr& req,
       std::function<void(const HttpResponsePtr&)>&& callback) {
        auto resp = HttpResponse::newHttpJsonResponse(json);
        callback(resp);
    });

// 协程风格（较新）
app().registerHandler("/api/status",
    [](HttpRequestPtr req) -> Task<HttpResponsePtr> {
        co_return HttpResponse::newHttpJsonResponse(json);
    });
```

**Cinatra**：基于 `async_simple` 协程库的全协程设计。API 清晰，但协程风格与标准 `co_await` 有差异（使用 `Lazy<void>` 而非 `awaitable<T>`）：

```cpp
coro_http_server server(std::thread::hardware_concurrency(), 8080);
server.set_http_handler<GET, POST>("/api/status",
    [](coro_http_request& req, coro_http_response& res) {
        res.set_status_and_content(status_type::ok, "OK");
    });
server.sync_start();
```

**Crow**：纯回调/同步。API 简洁但不支持协程：

```cpp
CROW_ROUTE(app, "/api/status")([]() {
    return crow::response(200, "OK");
});
```

**Oat++**：自研异步模型。使用自己的协程抽象而非标准 `co_await`：

```cpp
ENDPOINT("GET", "/api/status", getStatus) {
    return createResponse(Status::CODE_200, "OK");
}
```

**结论**：如果你要写大量异步逻辑（数据库查询、RPC 调用、文件 I/O），Hical 的全链路协程体验最一致。Cinatra 也是协程优先设计，但使用 `async_simple` 而非标准 Boost.Asio 协程。Drogon 也支持协程但历史包袱较重。Crow 和 Oat++ 在这方面较弱。

补一句实话：Hical 的 `HICAL_WITH_HTTP_CLIENT` 跟 Cinatra、Drogon 的客户端不是一个成熟度。不支持 HTTP/2（除非同时开 H2 构建）、不跟重定向、没有 cookie jar、不做 range 下载和流式响应，连接池按 `host:port` 分桶但不做负载均衡。够用，但别按「全功能客户端」去理解它。

---

### 2. 内存管理

这是 Hical 差异化最大的领域。

**Hical 的 PMR 三层池**：

| 层级   | 作用域 | 分配器类型                         | 特点                           |
| ------ | ------ | ---------------------------------- | ------------------------------ |
| 全局池 | 进程级 | `synchronized_pool_resource`       | 跨线程共享，有锁               |
| 线程池 | 线程级 | `thread_local unsynchronized_pool` | 零锁竞争                       |
| 请求池 | 请求级 | `monotonic_buffer_resource`        | 只分配不释放，请求结束整体回收 |

HTTP 请求处理中的 Buffer、JSON 对象、响应体全部走 PMR，请求结束后请求池整体释放 —— 不需要逐个 `delete`，也不会产生内存碎片。

除了这三层，长连接还有两处专门的设计：

- **空闲连接不占读缓冲**。读缓冲在 `ReadBufferPool` 里（线程本地无锁池，`BufferHandle` 负责借还），连接空闲时手里一块都没有，来了请求才借。单条空闲长连接约 8 KB。
- **集中式空闲扫描**（`IdleScanner`）。不是「每连接一个定时器协程」那种跑法：每 io_context 一个定时器 + 侵入式双链表扫一遍，扫描项嵌在协程栈上，零堆分配。10000 条连接只有一次调度。

这两条叠起来的效果有硬数据：HttpArena 的 `connections-1m` 档，**一百万条 keep-alive 连接常驻 16.3 GiB 峰值内存，平均约 17 KiB 一条**，窗口结束时全部连接还在、零建连错误。TLS 1.3 版本同样一百万条，79.9 GiB——贵在每条 `ssl::stream` 一构造就 eager 分配两个 17KB 记录缓冲，跟收发数据与否无关。

**其他框架**：Drogon、Cinatra、Crow、Oat++ 都使用标准 `new/delete`。Cinatra 作为 header-only 框架，追求轻量级，内存管理依赖智能指针和栈分配。在高并发场景下，全局堆分配器的锁竞争会成为瓶颈。

一个容易忽略的细节：Hical 的 `recommendedMaxConnections()` 是分档估的，明文按每连接约 16KB 算，TLS 要调用带 `isTls` 的那个重载——不然按明文口径配 TLS，会低估约 2.6 倍，跑起来才发现内存超。

**这意味着什么？** 大多数 CRUD 应用差别不大。但你要碰上这些场景就不一样了：
- 高并发短请求（如游戏服务器 API、IoT 数据采集）
- 海量长连接（推送、IM、在线状态），内存按「每连接几千字节」算总账
- 内存敏感环境（嵌入式、容器化部署需要控制内存上限）
- 长时间运行不重启（内存碎片会随时间累积）

PMR 的收益是实打实的。前两条在 Hical 上能量出来，后两条属于架构上的长期好处，短期压测看不出来。

---

### 3. 功能完整度

**Drogon 最全**。内置 ORM、HTTP/2、CSP 模板渲染、gzip/brotli 压缩、Redis 客户端，基本是个全家桶。想要开箱即用，先看它。

**Hical 次之**。网络层的底子是：移除 Boost.Beast，自研 picohttpparser 的零拷贝 HTTP 解析栈和完整 RFC 6455 WebSocket，Cookie、Session、静态文件、文件上传、permessage-deflate 全都内置。周边能力按版本铺开：

| 版本   | 能力                                                                                                                    |
| ------ | ----------------------------------------------------------------------------------------------------------------------- |
| v2.6.5 | `Expect: 100-continue`、`ReadBufferPool`                                                                                |
| v2.6.6 | Chunked 响应、SSE（`SseSession`）、Gzip 压缩、令牌桶限流、通配路由 `*path`、Helmet 安全头、健康检查端点                 |
| v2.6.7 | `ConfigLoader`（JSON + 环境变量）、内置 JWT 鉴权中间件、DTO 校验装饰器                                                  |
| v2.6.8 | 编译期完美哈希路由、编译期直序列化 `jsonFrom`、`CompileTimeChain`、NUMA 拓扑感知                                        |
| v2.7.0 | PostgreSQL 后端（libpq）、`peerAddr()`                                                                                  |
| v2.7.1 | 真正接通的 SSL/TLS 会话、C++26 反射注解框架、指定监听地址                                                               |
| v2.7.2 | 零 DOM 的 `JsonWriter`、集中式 `TimerService`、中间件 `useBody()`、周期性任务 `addPeriodicTask()`、**协程 HTTP 客户端** |
| v2.7.3 | 请求/响应分离的 Schema 生成（`inputSchema`/`outputSchema`）、`hical new` 脚手架、**HTTP/2 候选实现**                    |

挑几个选型时真会用到的展开说：

- **数据库**不再只有 MySQL，v2.7.0 加了 PostgreSQL 后端，走 libpq 的 `PQexecPrepared` 服务端预编译，接进同一套协程连接池、事务、慢查询日志。跟 MySQL 有三处语义差异得留意：占位符用 `$1` 而不是 `?`、自增主键必须 `INSERT ... RETURNING` 才拿得到 `insertId`（PG 没有 `last_insert_id()`）、`charset` 字段对 PG 无意义。
- **序列化**分三条路，看场景挑：`json()` 吃手里已有的 `boost::json::value`；`jsonFrom<T>()` 吃形状编译期就定死的 DTO，纯字符串拼接、零堆分配、最快；`jsonWriter()` 吃运行时才知道长什么样的响应（分页列表现拼、树形深度不定），不建 DOM、不碰堆，但嵌套配对得自己管。
- **路由**的静态表是编译期算好的完美哈希（djb2 + 乘法 + 位移 + 一次字符串比较，没有除法取模），miss 才回退查表。参数路由和通配路由走另一套。
- **HTTP/2** 是候选实现，默认关（`HICAL_WITH_HTTP2`），TLS ALPN 协商，复用现有路由/请求/响应/中间件。启用要装静态 nghttp2 `>=1.70,<2`。验收还在收尾，别当成生产版用。

**Cinatra 轻量但功能聚焦**。header-only 设计集成成本极低，内置 HTTP 客户端（协程化）是一大特色。但 Cookie/Session、ORM、OpenAPI、日志等模块需要依赖外部生态（如 qicosmos 的 ormpp、yalantinglibs 的 struct_json）。适合"只需要一个高性能 HTTP 层"的场景。

**Oat++ 特色鲜明**。零依赖 + 内置 Swagger 文档生成，对 API 开发特别友好。ORM 以模块化形式提供。

**Crow 最精简**。核心只有路由和 JSON，Cookie/Session 有限，静态文件和文件上传需自行实现。

> Hical 的「全」有个前提：这套东西是短时间内补齐的，面铺到了，打磨深度不如 Drogon 那种几年迭代出来的。新特性尤其是 HTTP/2 和 PG 后端，建议先自己验一遍再上量。

---

### 4. 开发体验

#### 上手难度

| 框架    | 上手难度 | 原因                                              |
| ------- | -------- | ------------------------------------------------- |
| Crow    | 最低     | 类 Express API，几乎零学习曲线                    |
| Cinatra | 较低     | header-only + 类 Express API，但需了解协程语法    |
| Hical   | 较低     | API 风格与 Crow 类似，但需了解协程语法            |
| Oat++   | 中等     | 宏定义较多，DTO 系统有学习成本                    |
| Drogon  | 中高     | 功能丰富意味着概念多，回调/协程双模式增加选择成本 |

Hical 的上手成本不高。`hical new` 脚手架（`python scripts/hical.py new demo-api`）生成的 C++20 工程直接链已安装的 `hical::hical_core`，自带 CTest 路由测试，不用从零搭 CMake。配置也能用 `ConfigLoader`，JSON 文件或字符串加载，`HICAL_` 前缀的环境变量自动覆盖，`get<T>("db.host", "localhost")` 一条就拿到值。

#### 编译速度

Hical 和 Drogon 都依赖 Boost，模板实例化慢（Hical 靠编译防火墙和显式实例化缓了一轮）。编译期组件（完美哈希路由表、编译期序列化）把一部分运行时开销挪到编译期，代价是模板实例化更多，换来热路径上的收益。

Cinatra 是 header-only，集成简单，但 C++20 协程模板编译也不快。Crow 依赖 Asio（可以用 standalone 版），编译较快。Oat++ 零依赖，编译最快。

基础设施要求也得算进上手成本：Hical **CMake 最低 3.28**（主 CI 用 4.x 验证，另留了一个 3.28.4 的矩阵项），服务端 Boost 最低 1.82，启用生产 HTTP 客户端要 1.86+（用到了 `cancel_after` 那套取消 API）。

#### 错误信息

C++20 Concepts（Hical 在用）编译报错时比 SFINAE 那套传统模板好读太多。你会看到「类型 X 不满足 EventLoopLike 概念」，而不是三屏模板展开。

---

### 5. 前瞻性

| 特性           | Hical                     | Drogon | Cinatra | Crow   | Oat++  |
| -------------- | ------------------------- | ------ | ------- | ------ | ------ |
| C++20 Concepts | 核心使用                  | 不使用 | 不使用  | 不使用 | 不使用 |
| C++26 反射     | 双轨就绪                  | 不支持 | 不支持  | 不支持 | 不支持 |
| PMR 内存池     | 核心架构                  | 不使用 | 不使用  | 不使用 | 不使用 |
| C++20 协程     | 全链路                    | 混合   | 全链路  | 不支持 | 不支持 |
| 编译期组件     | ✓（路由/序列化/中间件链） | 不使用 | 不使用  | 不使用 | 不使用 |
| NUMA 感知      | 可选                      | 不使用 | 不使用  | 不使用 | 不使用 |
| 自研 HTTP 栈   | ✓                         | ✓      | ✓       | ✓      | ✓      |

编译期组件指完美哈希路由、编译期序列化和 `CompileTimeChain`；NUMA 感知走 `HICAL_WITH_NUMA`，启动时检测拓扑、线程按节点均匀分布、PMR 优先本地节点分配，单路或 WSL 自动退化成 UMA。

Hical 是目前唯一照着 C++20/26 新特性从零设计的 Web 框架（Concepts + 反射 + PMR + 编译期组件）。Cinatra 也是 C++20 协程优先，但不碰 Concepts 和 PMR。两家都代表了 C++ Web 框架的现代化方向，Hical 把语言特性挖得更深一些。代价是要新编译器：**GCC 14+ / Clang 17+ / MSVC 2022+**。C++26 反射那条路还得等编译器真落地 P2996，二进制接口和注解语法都在变，这也是为什么 Hical 一直拿 C++20 宏那套当主力。

---

### 6. 性能数据怎么读

这一节讲讲这些数字是怎么来的。C++ Web 框架的性能对比，最大的坑不在框架，在环境——同一份二进制换个虚拟化配置，成绩能差好几倍。所以先把口径摆清楚，再聊谁快谁慢。

#### 先定口径

本地压测用 wrk（4 线程 / 100 并发 / 30 秒），宿主机 i7-11700K（8 核 16 线程），VirtualBox 里跑 Ubuntu 24.04、每个容器 4 CPU + 1GB，宿主 Hyper-V 关闭、网卡 virtio-net。这套配置是踩过坑才定下来的：早先在 Hyper-V 还开着、网卡不是 virtio-net 的时候测，数字会系统性偏低——同一份二进制、同一套脚本，环境修好之后 Hello World 能从十几万跳回五十多万。复盘过程写在[《C++ Web 框架性能实测》]({{< relref "posts/performance/C++Web框架性能实测.md" >}})和[《C++ Web 框架高并发性能测试》]({{< relref "posts/performance/C++web框架高并发性能测试.md" >}})里，那两篇也都以修好之后的口径为准。

两个口径别混用：

| 口径                                     | Hical Hello World   | 说明                                                     |
| ---------------------------------------- | ------------------- | -------------------------------------------------------- |
| 本地 wrk（宿主 Hyper-V 关 + virtio-net） | **562,810 QPS**     | 本文采用的口径，跟 Cinatra/Drogon 同一台机器、同一个工具 |
| HttpArena（64 核裸机、5 秒一轮）         | **3,020,737 req/s** | 独立基准，不是同一台机器，不能直接换算                   |

两边差 5 倍多，全是硬件和虚拟化层造成的，跟代码没关系。别把两边混着看，也别拿 HttpArena 的数算「比谁快几倍」。

#### 本地 wrk 数据

| 场景                              | Hical   | Cinatra | 备注                              |
| --------------------------------- | ------- | ------- | --------------------------------- |
| Hello World（4 核容器，100 并发） | 562,810 | 605,123 | Cinatra 第一，Hical 第二，差 7.5% |
| JSON 响应（4 核容器）             | 534,547 | 567,065 | 同上                              |

这个差距有一半左右是因为每请求多推了 69 字节（Hical 175 B vs Cinatra 106 B），大头在响应头：Hical 约 162 B，Cinatra 约 93 B，它默认不发 `Date`。论单位带宽效率（MB/s 产出），Hical 反而更高（93.93 MB/s vs 61.17 MB/s）。**在 4 核容器上 Hical 是第二，不是第一**，Hello World 落后 Cinatra 7.5%，但领先 Drogon 9.1%。

#### HttpArena 榜单

HttpArena 是套独立基准，同一台机器、同一个负载发生器跑所有框架，国外开发者拿它做横比挺多的。玩法是固定 profile，再加上「offer rate 钉死、比每请求 CPU 成本」这类抹平机器差异的档位。Hical 在榜上的主要数字：

| 分类      | Profile              | 并发      | 吞吐                 | P99       |
| --------- | -------------------- | --------- | -------------------- | --------- |
| 连接      | `baseline`           | 4,096     | 3,020,737 req/s      | 1.77 ms   |
| 连接      | `pipelined`          | 4,096     | **17,800,586 req/s** | 5.83 ms   |
| 并发      | `async`（10ms 等待） | 32,000    | 1,901,227 req/s      | 19.30 ms  |
| 并发      | `connections-1m` †   | 1,000,000 | 249,999 req/s        | 142.0 µs  |
| 工作负载  | `json-comp`          | 4,096     | 384,905 req/s        | 242.90 ms |
| 工作负载  | `json-tls`           | 4,096     | 876,028 req/s        | 53.56 ms  |
| 工作负载  | `8gbit`（流式回显）  | 512       | 49,319 req/s         | 137.0 µs  |
| 数据库    | `async-db`           | 1,024     | 113,906 req/s        | 60.30 ms  |
| WebSocket | `echo-ws`            | 4,096     | 3,532,620 msg/s      | 1.71 ms   |
| WebSocket | `echo-ws-pipeline`   | 4,096     | **38,747,190 msg/s** | 2.41 ms   |

† `connections-1m` 是限速档：每连接每 4 秒一个请求，钉在 250,000 req/s，249,999 是实际送达量，不是吞吐上限。

亮眼的地方先说：

- **Pipelined HTTP/1.1 17.80 M req/s**——一次 read 里攒到的 N 个 pipelined 请求只写一次，不用每个响应跑一趟 syscall。
- **批量 WebSocket 38.75 M msg/s**——同样的思路用在帧上，一次 read 里的多帧合成一次写。
- **一百万连接常驻 16.3 GiB**——就是前面内存那节说的三级 PMR + 连接级读写池 + 「空闲连接不持读缓冲」叠出来的。TLS 版 79.9 GiB。

还有个容易忽略的：**钉死 100 万 req/s 负载下，每请求 CPU 成本 22.64 µs（全线程合计，直接从 cgroup v2 的 `cpu.stat` 读，不是采样）**，p99 176 µs。这个口径回答的是「饱和时贵不贵」，跟「峰值能跑多高」是两码事。

#### 榜单的另一面

榜单不能只看好看的那半。九月那次快照（commit `b959d4ee`）记下的另一面是：Hical 在 `type = experimental` 组里，四个 WebSocket 档拿了组内第一（那几档只有 3 个实现参与，分母不大），但同一档放到全站比，管线化两项落后同项最快十几倍，`json-comp`/`json-tls` 落后 3~4 倍，`async-db` 落后约 2.9 倍。

到十二月这组数字涨到上面的 17.8M / 38.75M，靠的是把「pipelined 响应攒成一条写」和「WS 多帧合成一次写」做掉。**这俩恰好也是原本最差的两块。**

> 别拿九月的倍数去套十二月的新数，那是两个不同 commit 的快照。想知道今天的相对位置，得上榜单页重新拉同期的其他实现。

一句话总结：**Hical 的强项是基础吞吐、海量连接和 WebSocket 批量回显；JSON 序列化和数据库这几档属于中下游，跟强项不在一个水平线。** 选型时按你实际压得最狠的那个场景对号入座，别只看总表。

#### 怎么用这些数字

1. **别跨机器比绝对值**。56 万（8 核 16 线程宿主机、每容器 4 核）和 302 万（64 核裸机）差 5 倍多，这个差距是硬件和虚拟化层给的，不是框架。换个宿主机这些数还会动。
2. **本地横比只看同环境的**。本文那张表是 4 核容器 + wrk，这么比才有意义：Hical 第二，跟 Cinatra 差 7.5%。
3. **HttpArena 看的是「同一台机器上的相对位置」和「限速档的 CPU 成本」**，不是你的生产吞吐。榜单是活的，任何转述都带日期，跨日期比倍数没意义。

---

## 选型建议

### 选 Drogon，如果你需要：
- 生产级全栈框架，功能最全
- 内置 ORM，直接操作数据库
- HTTP/2 支持
- 大社区、多文档、TechEmpower 背书

### 选 Cinatra，如果你需要：
- header-only 极简集成（零编译库依赖）
- C++20 协程优先的现代 API
- 内置协程化 HTTP 客户端（GET/POST/文件上传下载/WebSocket）
- 阿里 yalantinglibs 生态（struct_json、struct_pack、coro_rpc）
- 快速原型验证 + 高性能兼得

### 选 Crow，如果你需要：
- 最快上手、最小学习成本
- 轻量级微服务或原型验证
- 不需要协程和高级特性

### 选 Oat++，如果你需要：
- 零外部依赖、极致可移植
- 内置 Swagger/OpenAPI 文档
- 嵌入式或受限环境

### 选 Hical，如果你需要：
- 自研零拷贝 HTTP/WebSocket 栈（picohttpparser + RFC 6455），本地 4 核容器约 56 万 QPS，同环境排第二；HttpArena 64 核裸机 baseline 302 万 req/s
- 海量长连接（一百万条常驻 16.3 GiB，每条约 17 KiB；空闲连接不持读缓冲）
- 全链路协程异步（`co_await` 从中间件到路由，同步 handler 走 `dispatchSync` 零协程帧，连续同步中间件编译期合并）
- PMR 三层内存池 + 编译期组件（完美哈希路由 / 编译期序列化 / `CompileTimeChain`）
- C++26 反射自动序列化/路由注册（C++20 宏兼容，另有零 DOM 的 `JsonWriter` 给运行时成形的响应）
- 协程化数据库中间件（MySQL + PostgreSQL，连接池 + 自动事务 + PreparedStatement 缓存 + 慢查询检测）
- 内置 OpenAPI 3.0 文档自动生成 + Swagger UI，请求/响应 Schema 可分开生成
- 内置鉴权与防护（JWT、令牌桶限流、Helmet 安全头、CORS、健康检查端点）
- 生产级日志系统（异步双缓冲写盘 + trace-id + 命名通道路由 + 动态级别调整）
- 要主动调别人接口：可选的协程 HTTP 客户端（`HICAL_WITH_HTTP_CLIENT`，注意上面说的边界）
- SO_REUSEPORT 多 acceptor + 连接级 atomic 超时 + 集中式 `IdleScanner`
- HTTP/2（候选实现，需要静态 nghttp2，建议先自己验再上量）

---

## 一个更务实的视角

框架选型不能光看功能列表。问自己几个问题：

1. **团队的 C++ 标准线在哪？** 项目还在 C++14/17 的话，Hical 和 Cinatra 的 C++20 要求就是门槛。Drogon（C++17）或 Crow（C++14）更保险。

2. **要 ORM 吗？** 需要完整的实体映射，Drogon 开箱即用。Hical 内置的是协程化 DB 中间件（MySQL + PostgreSQL 连接池 + 自动事务 + PreparedStatement 缓存 + 慢查询检测），以写 SQL 为主，不做实体映射。Cinatra 生态有 ormpp，得额外接。Crow 得自己找库。

3. **瓶颈在内存还是 I/O？** 海量长连接和内存占用，Hical 优势最大（一百万条约 16.3 GiB）。纯 HTTP 短请求吞吐，同环境下 Hical 排第二、落后 Cinatra 约 7.5%，别指望它领先。这 7.5% 主要是每请求多推 69 字节响应头，单位带宽效率反而更高，但单看 QPS 就是第二。

4. **要 HTTP 客户端吗？** Cinatra 和 Drogon 内置的客户端功能完整。Hical 也有（默认关，要开 `HICAL_WITH_HTTP_CLIENT`），但不支持 HTTP/2（除非同时开 H2 构建）、不跟重定向、无 cookie jar、不做流式响应和负载均衡。调几个内部接口够用，拿它做通用 HTTP 客户端就勉强了。Crow 得另找。

5. **能接受候选实现吗？** Hical 的 HTTP/2 和 PG 后端都是最近补的，功能覆盖了，打磨深度有限。上生产先自己验，或者等一两个版本。

---

## 链接

- **Hical**: [GitHub](https://github.com/Hical61/Hical) | [HttpArena 榜单](https://http-arena.com/frameworks/hical/) | [快速上手]({{< relref "posts/hical/Hical-quick-rest-api.md" >}}) | [DB 中间件]({{< relref "posts/hical/hical-mysql-crud.md" >}}) | [日志系统]({{< relref "posts/hical/Hical日志系统完全指南.md" >}}) | [OpenAPI]({{< relref "posts/hical/hical-openapi-swagger.md" >}}) | [自研 HTTP/WS 栈]({{< relref "posts/hical/hical-native-http-ws-stack.md" >}})
- **Drogon**: [GitHub](https://github.com/drogonframework/drogon)
- **Cinatra**: [GitHub](https://github.com/qicosmos/cinatra) | [yalantinglibs](https://github.com/alibaba/yalantinglibs)
- **Crow**: [GitHub](https://github.com/CrowCpp/Crow)
- **Oat++**: [GitHub](https://github.com/oatpp/oatpp)

---

> 我是 Hical 的作者，写对比难免带点偏好。数据基于 **v2.7.3**（2026-11 发布，加上主干上还没发的改动），性能数字来自本地 4 核容器 wrk 实测和 HttpArena 公开榜单。另外四家的功能描述和性能结论沿用原有测试，这次没重测。
>
> 还有个偏差得自己承认：这文章写在 Hical 上，功能清单天然比另外四家细一大截。真拿它做决策，请把功能表当成「Hical 有什么」来看，另外四家还是以官方文档为准。
