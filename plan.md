# Agentic Robot Dual-System Extension Plan

## Goal Description

在 `/home/dais/workspace/dualsystem` 现有 Dual-System Python 包基础上，扩展一个面向长程机器人任务的 agentic robot 框架。框架由 VLM 作为高层规划器，能够读取长程任务 instruction，按需调用 MCP 工具（例如 `fetch_env`、`monitor`、`execute` 等），基于工具返回结果拆分和选择当前子任务，并把当前子任务 instruction 交给下游 VLA/执行器。执行过程中，框架需要持续接收 monitor 工具返回的子任务状态（`running`、`success`、`failed`），再把状态反馈给 VLM 用于下一步规划。

实现重点是整体框架、模块边界、接口和可测试闭环；具体真机工具能力、具体 perception/action 算法和真实 MCP server 实现暂不纳入范围。

## Acceptance Criteria

- AC-1: 框架提供 agentic 长程任务循环
  - Positive Tests (expected to PASS):
    - 使用 fake VLM 与 fake MCP 工具运行一个长程任务，VLM 先请求环境信息，再生成当前子任务，框架返回包含当前子任务、工具调用记录和 monitor 状态的结构化 step/run 结果。
    - 当 monitor 返回 `running` 时，下一轮规划输入包含上一轮子任务和 `running` 状态，框架允许继续同一子任务或重新规划。
    - 当 monitor 返回 `success` 时，下一轮规划输入包含成功状态，VLM 可以推进到下一个子任务。
    - 当 monitor 返回 `failed` 时，下一轮规划输入包含失败状态和错误信息，VLM 可以选择重试、改写子任务或调用其他工具。
  - Negative Tests (expected to FAIL):
    - monitor 返回未知状态（例如 `doneish`）时，框架不得静默当作成功，必须产生校验错误或结构化失败结果。
    - VLM 输出缺少当前子任务且没有合法工具调用时，框架不得调用下游执行器。

- AC-2: VLM 接口同时支持本地模型与商用大模型 API
  - Positive Tests (expected to PASS):
    - 现有 `dualsystem.vlm.base.VLMClient` 协议继续可用，已有本地 Qwen 与 OpenAI-compatible 适配器不被破坏。
    - 新 agentic planner 输入能够携带 long-horizon instruction、环境摘要、monitor 状态、历史子任务和工具结果。
    - 配置可选择本地模型适配器或 OpenAI-compatible API 适配器，agentic loop 不依赖某个具体厂商类。
  - Negative Tests (expected to FAIL):
    - agentic loop 中直接 import 或硬编码某一个商用 API provider 时，接口边界测试失败。
    - VLM 适配器返回空输出或非法 JSON/工具调用格式时，解析层必须标记 `parse_ok=False` 或抛出可捕获异常，而不是继续执行危险动作。

- AC-3: 工具层通过 MCP 抽象接入
  - Positive Tests (expected to PASS):
    - 新增 MCP 工具客户端抽象，可列出可用工具、调用指定工具，并返回统一的 `ToolResult` 数据结构。
    - fake MCP client 可注册 `fetch_env`、`monitor`、`execute` 等工具，测试无需真实 MCP server 即可覆盖 planner-tool-monitor 闭环。
    - 工具调用参数和返回值保留 JSON-safe 字段，便于适配不同真机配置和不同 MCP server。
  - Negative Tests (expected to FAIL):
    - 调用未注册工具时，框架必须返回结构化工具错误，不得落到 Python `KeyError` 或无提示失败。
    - MCP 工具返回非 JSON-safe 数据时，序列化测试必须暴露问题或转换失败。

- AC-4: 子任务规划和监控反馈是显式状态
  - Positive Tests (expected to PASS):
    - 会话状态记录 long-horizon task、已生成子任务列表、当前子任务、当前子任务索引、最近 monitor 状态、最近工具结果和 step index。
    - 状态可以通过现有 session store 或兼容的数据类序列化/反序列化，恢复后能继续下一轮规划。
    - StepResult 或新增 AgenticStepResult 中包含足够信息用于调试：prompt、VLM raw output、工具调用、monitor status、parse status。
  - Negative Tests (expected to FAIL):
    - 恢复会话时丢失当前子任务或 monitor 状态的测试必须失败。
    - 同一轮内 monitor 状态与子任务 ID 不匹配时，框架必须标记不一致，不能把状态套用到错误子任务。

- AC-5: 下游 VLA/执行器边界保持清晰
  - Positive Tests (expected to PASS):
    - 当前子任务 instruction 通过现有 `ExecutorClient.execute()` 或兼容适配层交给下游执行器。
    - 当 VLM 选择通过 MCP `execute` 工具执行时，执行结果也能进入统一工具结果和 monitor 反馈流程。
    - 执行器输入 metadata 包含 long-horizon task、当前子任务、monitor 状态和 step index，便于下游日志和调试。
  - Negative Tests (expected to FAIL):
    - 框架不得把具体机械臂控制逻辑写进 agentic planner 模块。
    - 执行器失败时不得被当成 monitor 成功状态。

- AC-6: 模块结构简洁且方便增删模块
  - Positive Tests (expected to PASS):
    - 新增模块遵循现有 `dualsystem/core`、`dualsystem/vlm`、`dualsystem/executor` 的风格，优先使用 dataclass、Protocol 和小型纯函数解析器。
    - 新工具或新 VLM 适配器只需实现协议并注册/注入，不需要修改 agentic loop 核心分支。
    - README 或示例包含一个 fake MCP server/client 的最小运行例子。
  - Negative Tests (expected to FAIL):
    - 添加新工具需要修改多个无关模块或硬编码工具名时，结构测试或示例审查失败。
    - 新代码引入与现有包风格不一致的大型全局状态或隐式单例时，代码审查不通过。

- AC-7: 测试覆盖 agentic 闭环关键路径
  - Positive Tests (expected to PASS):
    - `pytest` 覆盖：VLM 输出解析、MCP fake client、monitor 状态转换、agentic loop 单步推进、失败重试/重规划路径、session 恢复。
    - 原有 Dual-System 测试继续通过，直接规划与 subtask selection 模式不发生回归。
  - Negative Tests (expected to FAIL):
    - 缺少 monitor 失败路径测试时，计划验收不通过。
    - 新增 agentic mode 导致原有 `direct` 或 `subtask_selection` planning mode 行为变化时，回归测试失败。

## Path Boundaries

### Upper Bound (Maximum Scope)

可完成一个可运行、可测试的 agentic robot 框架扩展：包括新 agentic loop、MCP 工具客户端协议、fake MCP 工具实现、monitor 状态模型、VLM 工具调用解析、会话状态扩展、配置入口、CLI/示例入口和文档。框架可以模拟 `fetch_env -> plan/select subtask -> execute -> monitor -> replan` 的完整闭环。

### Lower Bound (Minimum Scope)

至少完成核心 Python 接口和 fake-client 闭环：新增 agentic loop、工具协议、monitor 状态数据结构、VLM 输出解析、单步执行测试和最小示例。真实 MCP server、真实机器人执行、真实视觉环境获取可以全部用 fake/stub 替代。

### Allowed Choices

- Can use: Python 3.10+、现有 `dualsystem` 包结构、dataclass、Protocol、pytest、现有 `VLMClient`/`ExecutorClient`、JSON-safe 数据结构、fake MCP client、可选 MCP Python SDK 或轻量适配接口。
- Can use: 新增 `dualsystem/tools` 或 `dualsystem/mcp` 模块来承载工具协议和客户端适配。
- Can use: 配置项新增 `planning_mode="agentic"` 或新增独立 `AgenticRobotLoop`，以最小破坏现有行为为准。
- Cannot use: 真实真机控制作为验收前提。
- Cannot use: 将某个模型厂商、某个真实 MCP server 或某个机械臂实现硬编码进核心循环。
- Cannot use: 用不可测试的自然语言日志替代结构化状态。

## Dependencies and Sequence

### Milestones

1. Milestone 1: 明确现有 Dual-System 扩展点
   - Phase A: 阅读 `dualsystem/core/types.py`、`dualsystem/core/loop.py`、`dualsystem/vlm`、`dualsystem/executor`、`dualsystem/config.py`，确认可复用的数据类和协议。
   - Phase B: 决定新增独立 `AgenticRobotLoop` 还是把 `agentic` 作为第三种 planning mode；优先选择对现有行为影响最小的方案。
   - Phase C: 补一组原有模式回归测试，作为后续修改保护网。

2. Milestone 2: 定义 agentic 状态和工具协议
   - Phase A: 新增 `MonitorStatus`、`ToolCall`、`ToolResult`、`AgenticPlannerInput`、`AgenticPlannerOutput`、`AgenticSessionState`、`AgenticStepResult` 等结构化类型。
   - Phase B: 定义 MCP 工具客户端 Protocol，包含 `list_tools()` 与 `call_tool(name, arguments)`。
   - Phase C: 实现 fake MCP client 和 fake tools，用于单元测试覆盖 `fetch_env`、`monitor`、`execute`。

3. Milestone 3: 实现 VLM 工具调用解析与 prompt
   - Phase A: 新增 agentic prompt，要求 VLM 输出结构化 JSON：可包含 tool calls、current subtask、plan update、stop/continue 决策。
   - Phase B: 实现解析器，支持合法 JSON、常见 code fence 包裹、字段校验和错误回退。
   - Phase C: 测试空输出、非法工具名、缺少子任务、非法 monitor 状态等负向场景。

4. Milestone 4: 实现 agentic loop
   - Phase A: 一轮内把 observation、long-horizon instruction、session state、monitor feedback 和 tool results 拼成 planner input。
   - Phase B: 根据 VLM 输出调用 MCP 工具；对 `fetch_env`、`monitor`、`execute` 采用统一调度，不写具体工具逻辑。
   - Phase C: 根据 monitor 状态更新当前子任务生命周期：`running` 保持或重评估，`success` 推进，`failed` 触发重规划或失败处理。
   - Phase D: 将当前子任务 instruction 交给下游 `ExecutorClient` 或 MCP `execute` 工具，并把执行结果纳入 step result。

5. Milestone 5: 配置、示例和文档
   - Phase A: 更新配置加载，使本地 VLM 和 OpenAI-compatible VLM 都可注入 agentic loop。
   - Phase B: 新增最小示例脚本，演示 fake MCP client 下的长程任务闭环。
   - Phase C: 更新 README 或新增文档，说明模块边界、如何接入真实 MCP server、如何新增工具和 VLM 适配器。

6. Milestone 6: 验证和收尾
   - Phase A: 运行 `pytest`，确认新增测试和原有测试通过。
   - Phase B: 检查所有新增结果对象可 JSON 序列化，日志/trajectory 能记录关键状态。
   - Phase C: 做一次代码审查，确认具体 tool 模块实现仍保持在框架外。

## Implementation Notes

- 代码中不要出现 `AC-1`、`Milestone 1` 等计划术语。
- 优先保持现有包风格：小模块、清晰 Protocol、dataclass、JSON-safe `to_dict()`。
- agentic loop 的核心职责是编排，不负责真实感知、真实控制或真机安全策略。
- monitor 状态应使用受控枚举或校验函数，避免任意字符串在系统里传播。
- 所有工具结果应携带 `tool_name`、`status`、`data`、`error`、`raw_response` 等字段，便于日志和调试。
- MCP SDK 若引入依赖，应做成可选依赖；核心测试使用 fake client，不依赖网络或真实 server。
- 保持中文文档和注释说明统一；代码标识符使用英文。
