# AIOS 详细设计文档

## 1. 文档目标

本文档基于 `docs/aios讨论.md` 的讨论内容，整理出一份面向工程落地的 AI 原生操作系统详细设计。目标不是复述讨论过程，而是将其中的核心判断沉淀为统一的架构、抽象、接口和实施边界。

AIOS 的基本判断是：当计算的主要形态从“确定性指令执行”转向“概率性生成”后，传统操作系统以进程、页、文件、字节流为中心的抽象将无法高效表达模型推理、KV Cache、连续批处理、语义安全和长期记忆。AIOS 因而不是在传统 OS 上补一个 AI 运行时，而是将“推理”提升为内核级一等公民。

## 2. 设计目标与边界

### 2.1 设计目标

1. 以 `InferenceJob` 而非传统进程作为核心调度对象。
2. 以权重、激活、KV Cache 作为内存管理的一等资源，而非统一字节页。
3. 以内核级连续批处理能力提升推理吞吐与时延稳定性。
4. 以显式 `Session` 抽象承载多轮对话的上下文和 KV 生命周期。
5. 以编译期约束加运行时采样干预构建 AI 原生安全模型。
6. 以 Uya 语言为实现载体，保持显式类型、编译期证明和零运行时开销的设计哲学。
7. 为长期演进预留语义记忆、语义总线和多 Agent 协作能力。

### 2.2 非目标

1. 现阶段不尝试替代通用桌面或服务器 OS 的全部职责。
2. 现阶段不要求完整重写所有设备驱动，只要求形成面向 NPU/GPU/CPU 的最小异构执行抽象。
3. 现阶段不要求一次性实现完整知识图谱、梯度同步、分布式训练内核。
4. 现阶段不追求“万能 Agent 平台”，优先解决单机推理运行时的核心路径。
5. MVP 阶段不实现多模型自动路由，所有显式注册入口默认绑定到单一 `default_model`。

## 3. 核心设计原则

### 3.1 计算原则

AIOS 将计算定义为“在上下文和参数空间中的生成过程”，而不是“对指令流的顺序执行”。因此系统核心不再是程序计数器推进，而是：

1. Prompt 注入。
2. Prefill 并行计算。
3. Decode 自回归生成。
4. 生成结果流式输出。
5. 上下文状态在会话内持续累积。

### 3.2 状态原则

AIOS 将状态定义为注意力上下文及其衍生物：

1. 静态状态：模型权重、词表、采样策略模板。
2. 工作状态：KV Cache、当前激活、批次编排信息。
3. 会话状态：多轮对话上下文、生成游标、资源预算。
4. 长期状态：记忆图谱、向量索引、LoRA/微调差分。

### 3.3 调度原则

调度对象从“线程时间片”切换为“推理阶段”：

1. `Prefill` 阶段优先追求并行吞吐。
2. `Decode` 阶段优先追求 token 级低延迟。
3. 调度器需要理解批次、KV 生命周期和硬件带宽约束。
4. 连续批处理必须跨请求形成全局最优，而非局部最优。

### 3.4 安全原则

AIOS 将安全从“阻止非法访问”转为“约束合法生成”：

1. 编译期验证输入模板和能力边界。
2. 运行时在采样前对 logits 分布进行干预。
3. 在必要时监控中间推理轨迹用于审计和阻断。
4. 将安全失败视作语义错误，而非传统段错误或权限错误。

## 4. 总体架构

AIOS 采用五层架构：

```text
┌────────────────────────────────────────────┐
│  Semantic Plane                           │
│  自然语言接口 / Agent 编排 / RAG / 记忆检索 │
├────────────────────────────────────────────┤
│  Generative Plane                         │
│  Session / KV 池 / Phase Scheduler        │
│  Continuous Batching / Speculative Decode │
├────────────────────────────────────────────┤
│  Tensor Plane                             │
│  Tensor MMU / Graph Executor / 设备调度     │
│  权重页 / 激活区 / KV 区 / 向量通信          │
├────────────────────────────────────────────┤
│  Contract Plane                           │
│  Alignment Engine / Capability / 合约验证   │
├────────────────────────────────────────────┤
│  Physical Plane                           │
│  GPU/NPU/CPU / 中断 / 时钟 / 功耗管理       │
└────────────────────────────────────────────┘
```

### 4.1 Semantic Plane

面向用户与 Agent 的语义入口层，负责：

1. Prompt 模板组装。
2. 工具调用与外部知识接入。
3. 多 Agent 编排。
4. 长期记忆查询与回填。

该层不直接控制底层硬件，也不直接管理 KV。MVP 中它通过显式入口描述表和系统合约向生成层提交推理任务；后续若 Uya 支持自定义入口属性，再考虑收敛为 `@model_entry` 一类语法糖。

### 4.2 Generative Plane

AIOS 的主运行时所在层，负责：

1. `InferenceJob` 生命周期管理。
2. `Session` 与 KV Cache 的绑定。
3. `Prefill`/`Decode` 两阶段调度。
4. 连续批处理与动态插批拆批。
5. 流式 Token 分发。

这是 AIOS 相对于传统 OS 的核心差异层。

### 4.3 Tensor Plane

负责张量级资源和执行：

1. 权重驻留和换入换出。
2. KV Cache 分配、压缩和回收。
3. 计算图编排与下发。
4. GPU/NPU/CPU 异构执行。
5. 向量与张量级数据传输。

### 4.4 Contract Plane

负责形式化安全与能力治理：

1. Prompt 模板结构验证。
2. Alignment Contract 校验。
3. Capability 语义权限控制。
4. 采样前 logits 过滤和 early stop。
5. 审计日志与异常轨迹记录。

### 4.5 Physical Plane

提供最小硬件抽象：

1. 设备发现与初始化。
2. DMA、显存映射和中断。
3. 片上/片间带宽管理。
4. 时钟与功耗管理。

## 5. 核心对象模型

### 5.1 Model

`Model` 表示一份持续驻留的模型实例，包含：

1. 权重元信息：层数、头数、上下文长度、量化格式。
2. 设备布局：权重在 CPU/GPU/NPU 上的驻留位置。
3. 推理策略：支持的采样模式、批次限制、并行方式。
4. 安全策略：默认 `AlignmentPolicy`、可用的 capability 集。
5. 标识信息：`model_id`。MVP 中系统仅加载一个 `default_model`，第二阶段再扩展为多模型共存。

### 5.2 InferenceJob

`InferenceJob` 是 AIOS 的核心调度单元，描述一次推理请求：

1. 输入 Prompt。
2. 目标 `ModelId`。MVP 中固定为 `default_model`，后续扩展为显式模型绑定和路由。
3. 所属 `Session`。
4. 当前阶段：`Queued`、`Prefill`、`Decode`、`Completed`、`Failed`。
5. 资源预算：最大 token 数、KV 预算、优先级、超时。
6. 控制信息：`job_id`、取消状态、调用方断连标记。

### 5.3 Session

`Session` 表示多轮会话上下文，是 KV 生命周期和用户上下文的显式句柄：

1. 引用一个 `KVCacheSlot`。
2. 记录当前序列长度。
3. 持有会话级配置和记忆索引。
4. 维护 `session_id`、`state(Open/Closing/Closed)` 和 `active_streams` 计数。
5. 用户句柄离开作用域只表示“不再持有该 Session”；若仍有活跃 `InferenceJob` 或 `TokenStream`，KV 不立即回收。

### 5.4 KVCacheSlot

`KVCacheSlot` 是系统内部资源对象，封装：

1. 层级化 KV 存储位置。
2. 引用计数。计数来源包括 `Session` 句柄、活跃 `TokenStream` 和共享模板引用。
3. 注意力重要性评分。
4. 压缩级别。
5. 当前所属 `Session` 或共享模板。

### 5.5 VerifiedTemplate 与 BoundPrompt

Prompt 安全边界拆分为两个运行时对象。MVP 中它们先作为普通库类型实现，而不是新的 Uya 类型修饰符：

1. `VerifiedTemplate`：在模板装载期或系统启动期通过结构验证的模板，保证用户输入无法逃逸预定义语义边界。
2. `BoundPrompt`：运行时将动态输入绑定到 `VerifiedTemplate` 后生成的 Prompt 实例。
3. `BoundPrompt` 只保证“结构上不逃逸模板边界”，不保证动态输入本身无害；事实性、越狱和有害内容仍由运行时对齐引擎处理。
4. 第二阶段再评估是否把模板安全属性上移到 Uya 类型系统或属性系统。

### 5.6 TokenStream

`TokenStream` 表示流式生成输出。它是 AIOS 运行时库对象，不是 Uya 语言内建类型：

1. 对外至少提供 `next() -> Future<!TokenEvent>` 形式的逐 token 拉取接口。
2. 在整个 decode 生命周期内持有运行时内部的 `SessionLease` 或等价引用计数句柄，保证流未结束时对应 KV 不会被回收。
3. 支持完成信号、取消信号和错误传播。
4. 支持显式 `close/cancel`，调用方断连时必须触发同等取消路径。

### 5.7 AlignmentContract

`AlignmentContract` 描述一个模型入口或 Agent 的安全边界：

1. 输入模板要求。
2. 输出对齐约束。
3. 采样策略上限。
4. 思维链暴露和审计要求。

## 6. 推理生命周期设计

### 6.1 系统启动

系统初始化入口在当前 Uya 中仍使用常规 `export fn main() i32`。C 入口由 `std.runtime.entry` 自动注入，AIOS 运行时在 `main` 中显式完成引导：

1. 加载模型权重。
2. 初始化 `KVPool`。
3. 初始化 `PhaseScheduler`。
4. 构造并注册显式入口描述表。
5. 启动持续运行的推理主循环。

MVP 实施约束如下：

```uya
fn aios_bootstrap() !void {
    // 1. 加载模型与设备后端
    // 2. 初始化 KVPool / Scheduler / AlignmentEngine
    // 3. 构造 EntryDesc 数组并显式注册
    // 4. 进入 serve loop
}

export fn main() i32 {
    aios_bootstrap() catch {
        return 1;
    };
    return 0;
}
```

MVP 中入口表仅保存 `entry_id -> handler -> default_model` 的绑定关系，由普通运行时代码构造。第二阶段再扩展为显式 `model_id`、路由策略和多模型调度；若编译器未来支持自定义入口属性，再考虑自动生成注册表。

### 6.2 请求进入

一次推理请求按如下步骤进入系统：

1. 用户或 Agent 在语义层构造 Prompt。
2. 选择一个已验证的 `VerifiedTemplate`。
3. 将运行时输入绑定到模板，生成 `BoundPrompt`。
4. 生成层创建 `InferenceJob`，绑定 `Session`、`job_id` 和 `default_model`。
5. 调度器返回持有会话引用句柄的 `TokenStream`，并将 Job 放入 `Prefill` 队列。

### 6.3 Prefill 阶段

`Prefill` 负责并行处理完整 Prompt：

1. 将输入 token 编码并填充 KV Cache。
2. 尽量与同模型请求合并为大 batch。
3. 更新 `Session.seq_len`。
4. 若失败则通过 `errdefer` 回滚本次注入。

### 6.4 Decode 阶段

`Decode` 负责逐 token 生成：

1. 调度器维护运行中批次。
2. 每个 forward 步为每个活跃 Job 生成一个 token。
3. 采样前由 Alignment Engine 对 logits 做安全干预。
4. 生成 token 被写入 `TokenStream`。
5. 生成结束条件为 `EOS`、`max_tokens`、`TokenStream.close()`、调用方断连、超时或安全终止。

### 6.5 会话延续与结束

1. 若用户继续对话，则复用同一 `Session`，KV Cache 在原上下文上继续累积。
2. 若用户句柄离开作用域但仍有活跃流，则 `Session` 进入 `Closing` 状态，等待所有活跃 `TokenStream` 结束。
3. 只有在 `active_streams == 0` 且无外部引用后，系统才真正回收或降级对应 KV。
4. 回收不是简单释放，而是按重要性和引用关系决定保留、压缩或标记可重算。

### 6.6 取消与中断

AIOS 需要将取消作为一等控制流，而不是隐含副作用：

1. 取消来源包括用户手动停止、客户端断连、超时、资源仲裁和安全策略终止。
2. 调度器通过 `job_id` 将 Job 标记为 `CancelPending`，并在当前 decode 步完成后停止继续生成。
3. `TokenStream` 在取消后必须向调用方发出完成或取消事件，不能无限悬挂。
4. 取消完成后，运行时内部会话引用句柄和 `KVCacheSlot` 引用计数递减；若会话已处于 `Closing` 且无活跃流，则进入回收路径。

## 7. 子系统详细设计

### 7.1 Phase Scheduler

#### 职责

1. 管理 `Prefill` 和 `Decode` 两类队列。
2. 决定合批、拆批和插批时机。
3. 协调延迟、吞吐、公平性和资源预算。

#### 关键策略

1. 同模型、同设备布局的请求优先合批。
2. `Decode` 批次优先保持稳定，避免频繁抖动。
3. 新请求优先插入下一个可接受的 `Prefill` 窗口。
4. 对长上下文、高优先级、低延迟请求设置不同配额。

#### 对外接口

```uya
interface Scheduler {
    fn register_entries(self: &Self, entries: &[EntryDesc]) !void;
    fn submit(self: &Self, job: &InferenceJob) !TokenStream;
    fn cancel(self: &Self, job_id: JobId) void;
    fn close_session(self: &Self, session_id: SessionId) void;
    fn serve(self: &Self) !void;
    fn release_kv(self: &Self, slot: &KVCacheSlot) void;
}
```

`EntryDesc` 是普通运行时结构体，描述 `entry_id`、handler 和模型绑定。MVP 不依赖编译器自动生成 `EntryRegistry`；第二阶段再评估是否引入 `@model_entry` 语法糖或代码生成。

### 7.2 Tensor MMU

#### 资源分类

AIOS 将内存划分为三类主资源：

1. 权重区：静态大对象，优先驻留高带宽设备内存。
2. 激活区：瞬时高吞吐对象，生命周期随 batch 而变。
3. KV 区：跨步、跨轮持续存在的核心状态。

#### 管理模型

传统 `malloc/free` 不适用于 KV 管理。AIOS 采用：

1. 引用计数代替局部所有权。
2. 注意力重要性评分代替 LRU。
3. 多级压缩代替二元释放。

压缩层级定义如下：

```text
Full(f16/bf16) -> Quantized(int8/int4) -> SparseIndex -> Recompute
```

#### 关键接口

```uya
fn alloc_kv(ctx: &InferenceContext, seq_len: u32, dim: u32) !KV<f16>;
fn compress_window_by_importance(ctx: &InferenceContext, threshold: f32) !void;
fn release_kv(slot: &KVCacheSlot) void;
```

### 7.3 Graph Executor

`GraphExecutor` 负责将生成层提交的推理阶段翻译为设备可执行图：

1. 选择 matmul、attention、all-reduce 等算子后端。
2. 管理 CPU/GPU/NPU 的执行分工。
3. 在 `Prefill` 和 `Decode` 场景下使用不同 kernel 策略。
4. 负责 batch 拼接后的张量布局转换。

### 7.4 Memory Subsystem

长期目标是将文件系统演进为“记忆子系统”，其最小 MVP 先支持：

1. 会话历史压缩摘要。
2. 向量索引检索。
3. 系统提示、工具描述和共享上下文的 KV 模板复用。

长期形态再扩展为：

1. 概念节点。
2. 语义边。
3. 嵌入向量。
4. LoRA/微调差分。

### 7.5 Semantic Bus

`SemanticBus` 用于模型、Agent 和记忆子系统之间传输高层语义对象，而非纯字节流。MVP 阶段先支持：

1. Prompt 和模板传递。
2. Embedding 向量传递。
3. Session 引用和上下文句柄传递。

后续可扩展：

1. KV Cache 分片传递。
2. 隐藏状态共享。
3. 梯度和图分片同步。

## 8. 安全与对齐设计

### 8.1 安全边界重定义

AIOS 认为提示词注入不是越界访问，而是合法输入触发的语义操控。因此安全边界必须从 syscall 层前移到生成路径内部，特别是采样前的 logits 分布层。

### 8.2 编译期对齐验证

MVP 阶段不把模板安全直接编码成新的 Uya 类型限定符，而是先用普通运行时结构体表达“已验证模板”和“已绑定 Prompt”：

```uya
type TemplateId = u32;

struct VerifiedTemplate {
    template_id: TemplateId,
    template_bytes: &[const byte],
}

struct BoundPrompt {
    template_id: TemplateId,
    prompt_bytes: &[const byte],
}

fn bind_prompt(template: &VerifiedTemplate, user_input: &[const byte]) !BoundPrompt;
```

编译期与运行时的职责边界如下：

1. MVP 中“模板结构安全”主要由模板装载器、启动期检查器和测试基线保证，而不是由语言新增 `align`/`template` 语法保证。
2. 运行时 `bind_prompt` 只负责把动态输入安全绑定进已验证模板，不把用户输入本身宣称为“天然安全”。
3. 语义层面的越狱、幻觉和有害内容仍然属于运行时 Alignment Engine 的职责。
4. 第二阶段若 Uya 类型系统支持属性或证明携带，再把 `VerifiedTemplate`/`BoundPrompt` 上移为更强的静态约束。

### 8.3 运行时对齐引擎

`AlignmentEngine` 在采样前提供强制干预：

1. 对有害 token 施加负偏置。
2. 拒绝高风险采样结果并重采样。
3. 在触发越狱模式时提前终止生成。

下面的接口是运行时目标接口，不表示这些类型已经成为 Uya 语言内建：

```uya
interface AlignmentEngine {
    fn verify_prompt_template(self: &Self, template: &[const byte]) !VerifiedTemplate;
    fn bind_prompt(self: &Self, template: &VerifiedTemplate, input: &[const byte]) !BoundPrompt;
    fn apply_alignment_filter(self: &Self, logits: &[f32], policy: &AlignmentPolicy) !void;
    fn monitor_trajectory(self: &Self, checkpoints: &[TrajectoryCheckpoint]) !TrajectorySafety;
}
```

### 8.4 Capability 语义权限

MVP 不新增 `capability SamplingControl { ... }` 一类语言语法，而是复用 `~/uya/uya` 现有 capability runtime，将“语义权限”落到 manifest、权限枚举和运行时校验：

原则如下：

1. 危险能力必须显式声明在 capability manifest 或等价策略对象中。
2. MVP 中未声明能力由运行时 `capability_permission_require(...)` 拒绝，而不是由编译器新增关键字直接拒绝。
3. `SamplingSetTemperature`、`SamplingSetTopP`、`SamplingBypassAlignment` 等权限应作为新的 permission id 纳入现有 capability 体系。
4. 默认禁止绕过对齐过滤器，只有受信入口或运维通道能获得该权限。

## 9. Uya 语言映射

### 9.1 显式入口注册

当前 Uya 没有 `@model_entry` 属性。MVP 采用“显式入口描述表 + 显式注册函数”来表达 AIOS 入口，后续再视编译器能力决定是否收敛为语法糖：

```uya
type EntryHandler = fn(prompt: &BoundPrompt, session: &Session, config: &InferenceConfig) Future<!TokenStream>;

struct EntryDesc {
    entry_id: &[const byte],
    handler: EntryHandler,
}
```

其含义不是“从这里开始执行程序”，而是“注册一种可由推理运行时触发的语义处理入口”。对启用对齐合约的入口，`prompt` 应来自 `VerifiedTemplate -> BoundPrompt` 的绑定链路，而不是把任意原始用户字节直接视为安全输入。

未来如果 Uya 支持自定义属性和编译期注册表生成，可以把这一机制收敛为：

1. `@model_entry` 仅作为 `EntryDesc` 的声明语法糖。
2. 编译器自动生成入口表。
3. runtime 继续消费相同的 `EntryDesc` 抽象，而不是引入第二套入口模型。

### 9.2 显式 Session 生命周期

`Session` 必须显式传递，禁止依赖隐式全局状态。会话句柄结束时只会释放“用户持有权”，不会抢先回收仍被活跃 `TokenStream` 持有的 KV；真正回收取决于 `active_streams` 和会话状态。

### 9.3 异步 Token 流

生成天然是流式异步过程，因此需要：

1. 继续复用现有 `@async_fn`、`Future<!T>`、`@await` 语义表达“等待下一 token”。
2. `TokenStream.next()` 的 MVP 目标签名是 `Future<!TokenEvent>`，这样消费侧可以直接 `try @await stream.next()`。
3. `@frame` 只承担当前 Uya 已支持的异步状态机帧职责，不承担入口注册或流对象建模职责。
4. `TokenStream.close()` 作为取消和断连收敛点，并触发调度器释放相应的会话引用句柄。

### 9.4 错误联合

AIOS 将语义失败映射为显式错误类型：

```uya
error JailbreakAttempt;
error HallucinationDetected;
error GoalHijacking;
error AlignmentTimeout;
error SemanticLeak;
```

### 9.5 张量类型系统

长期目标是在 Uya 中引入显式张量类型，至少描述：

1. 数据类型，如 `f16`、`bf16`、`int8`。
2. 形状。
3. 设备归属。
4. 压缩层级。

示例：

```uya
Tensor<f16, [Batch:4, Seq:2048, Dim:4096], Device.NPU>
```

该语法当前仅为目标形态，不属于现有 Uya 已实现能力。MVP 阶段先用普通结构体、shape 元数据和 runtime 校验承载张量信息。

## 10. 参考执行流程

### 10.1 系统启动流程

1. `main` 加载模型和设备后端。
2. 初始化 `KVPool`、`Scheduler`、`AlignmentEngine`。
3. 构造并注册全部 `EntryDesc`，并统一绑定到 `default_model`。
4. 进入 `serve()` 主循环。

### 10.2 单次请求流程

1. 语义层收到用户输入。
2. 选择 `VerifiedTemplate` 并绑定运行时输入，得到 `BoundPrompt`。
3. 创建 `InferenceJob`，分配 `job_id` 和 `TokenStream`。
4. 进入 `Prefill`，写入 KV。
5. 转入 `Decode`，逐 token 执行：
   1. 前向计算。
   2. logits 安全干预。
   3. 采样。
   4. 输出到 `TokenStream`。
6. `EOS`、取消、断连、超时或终止条件触发完成。
7. 释放运行时内部会话引用句柄，再按策略提交会话状态到长期记忆或仅保留 KV。

### 10.3 连续批处理循环

1. 收集活跃 Job。
2. 形成设备可执行批次。
3. 执行一次 forward。
4. 分发 token 与取消事件。
5. 回收完成或已取消 Job。
6. 接纳新到达 Job 进入下一批次。

## 11. 详细实施 TODO

执行清单已拆分到独立文件 [aios.todo.md](./aios.todo.md)。该文件包含：

1. 带 checkbox 的任务清单。
2. `Uya` 优先任务线。
3. AIOS 核心运行时、对齐、安全、内存、测试与扩展任务。
4. 每个任务的目标、依赖、产出物和验收标准。

设计文档保留“为什么这样设计”和“系统抽象是什么”，执行层面的推进、打勾和阶段跟踪统一放到 `docs/aios.todo.md`。

## 12. 风险与开放问题

### 12.1 主要风险

1. `Uya` 与 AIOS runtime 的边界若未提前冻结，后续每次接口调整都会导致设计和实现双向返工。
2. 采样层安全干预可能带来首 token 时延和 decode 稳定性的额外抖动。
3. KV 压缩或重要性评分若过早进入主链路，可能在没有基准的情况下破坏生成质量。
4. 连续批处理、低延迟、资源公平性之间存在天然张力，需要基准测试而非直觉裁决。
5. 若过早把 `@model_entry`、张量类型、静态对齐证明语言化，可能把原本能在 runtime 解决的问题升级为编译器阻塞项。

### 12.2 开放问题

1. `AlignmentContract` 的形式化语法应停留在运行时策略对象，还是最终进入 Uya 证明系统。
2. `Tensor` 类型系统更适合作为语言内建，还是先以库级 shape 元数据表达。
3. 长期记忆应以内核对象、内核管理服务，还是独立用户态子系统实现。
4. 多模型协同场景下，`Session` 是否允许共享部分 KV、隐藏状态或仅共享摘要。
5. 共享系统提示 KV 模板是否会改变模板验证与 capability 权限边界。

## 13. 结论

AIOS 的核心不是“让传统系统更会跑模型”，而是重写系统最小抽象：用 `InferenceJob` 替代进程，用 `Session`/`KVCache` 替代无结构内存块，用显式入口描述表替代传统单一用户入口，用采样层对齐替代单纯边界防御。现有 Uya 已经提供了实现 MVP 所需的基本地基，包括显式类型、错误联合、现有 capability runtime 和低开销异步机制；真正需要谨慎处理的，不是“还能不能再发明一个语法”，而是先把语言边界与运行时边界稳定下来。

从工程推进角度，AIOS 应按“`Uya` 基线优先、单机闭环优先、运行时先于语法、验证先于扩展”的顺序推进。本文档现在不仅是设计基线，也是一份可直接拆分 issue 的详细 TODO 基线。
