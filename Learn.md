# Lora微调、推理

- 训练：AutoDL 下载训练框架、uv下载依赖、激活环境、加载到数据盘、运行脚本
- 推理：下载推理框架、运行脚本

# Learn Claude Code

## 如何学习

- 从s01开始看文档-->看可视化web-->**跟着敲理解、思考**-->运行看效果
- 用到的sdk不重要，重要的是要理解这个**设计的架构**，不懂的可以问AI，问完保持疑惑可以查阅文档

## s06-subagent

- 子agent拥有独立的messages，并把子agent派生封装成了工具`spawn_subagent`
- 当主agent决定调用这个工具时，子agent启动，并进入子agent独立的循环，子agent只返回结论，消息历史全部丢弃，主agent收到结果继续循环



## S07-权限系统

权限规则：遇到什么tool采取什么决策

权限模式：对权限的控制不同，default：未命中规则时ask用户，auto：简单安全操作跳过，危险再ask

权限决策结果：给出决策和原因

## S08-Hook

event数据结构：

```python
self.hooks = {
    # 当“使用工具前”这个事件触发时
    "PreToolUse": [
        # 如果当前要用的工具叫 'bash'，就在子进程里运行这个安全检查脚本
        {"matcher": "bash", "command": "python scripts/security_check.py"},
        # 如果当前要用的工具叫 'write_file'，就在子进程里运行这个格式化脚本
        {"matcher": "write_file", "command": "npm run lint"}
    ]
}
```

当主程序准备调用 `bash` 工具时：

1. 触发 `"PreToolUse"` 事件。
2. 系统去 `self.hooks` 里找 `"PreToolUse"` 对应的列表。
3. 发现第一个钩子的 `matcher` 是 `"bash"`，与当前工具名匹配。
4. **立刻在后台启动一个子进程**，执行 `python scripts/security_check.py`。

主程序会等待这个子进程运行结束，然后根据它的**退出码（0/1/2）**和**输出内容（stdout/stderr）**，来决定是继续执行 `bash` 命令，还是直接拦截报错。

| hook退出码简单规则 |                          |
| ------------------ | ------------------------ |
| `0`                | 正常继续                 |
| `1`                | 阻止当前动作             |
| `2`                | 注入一条补充消息，再继续 |

## s09-记忆系统

设计思路：

- **存什么** 只存4类：用户偏好、用户纠正反馈、非显而易见的项目事实、外部资源指针    **理由**：代码结构随时可重读，临时状态用完即弃，密钥绝不能碰
- **存储格式** 一个记忆 = 一个 Markdown 文件 + YAML frontmatter **理由** 人可读可编辑，无需数据库依赖，Git 友好
- **生效机制**  动态拼接进 system prompt，每次 LLM 调用前重建 **理由** 无需重启，同会话内 save_memory 后下轮调用立即可见
- **类型分组** user / feedback / project / reference 四分类 **理由** 便于系统提示词中分组展示，也便于后续按类执行不同策略
- **索引限制** MEMORY.md 硬顶 200 行 **理由** 防止系统提示词膨胀到超过 token 窗口，强制做取舍
- **维护策略** DreamConsolidator 定期合并/去重/修剪 **理由**人脑睡眠整合记忆的隐喻——不在线时由后台进程维护

## s10-系统提示词

```text
1. 核心身份和行为说明
2. 工具列表
3. skills 元信息
4. memory 内容
5. CLAUDE.md 指令链
6. 动态环境信息
core
+ tools
+ skills
+ memory
+ claude_md
+ dynamic_context
= final system prompt
```

## s11-错误恢复

## s12-任务系统

相比于s05-todo，s5是对当前会话的任务进行一个规划，而任务系统是把大任务拆分成小任务并保留依赖图，任务可被认领

数据结构:

```python
@dataclass
class Task:
    id: str
    subject: str
    description: str
    status: str # pending | in_progress | completed
    owner: str # Agent 名（多 Agent 场景）
    blockedBy: list[str] # 依赖的任务 ID 列表
```

## s14-Cron Scheduler — 按时间表生产工作

- 程序启动恢复上次持久化的jobs---`load_durable_jobs()`载入到`scheduled_jobs`字典中(注册表)
- 启动deamon线程`cron_scheduler_loop`轮询注册表中有没有job的时间匹配，有的话加入`cron_queue`队列，并根据是否是单次任务来对注册表进行更新
- 用户输入提示词eg：>> 每天早上9点检查服务器状态
- `run_schedule_cron`创建`CronJob` 对象并注册到`schedule_job`中,根据参数判断是否持久化，注册前还包括对cron表达式合法性的验证等
- `cron_scheduler_loop`轮询(调用了写好的匹配算法)
- Agent loop消费队列中的job，并清空队列

## s15: Agent Teams — 一个搞不定，组队来

嵌套函数来做线程--可以捕获外层函数的局部变量

- 用户输入: "写一个登录接口，叫 coder 一起干"

- 主循环`client.messages.create()`调用LLM，LLM返回`spawn_teammate` 调用，决定创建队友

- `run_spawn_teammate("coder", "Python developer", "Write a login API")`创建队友线程，此时Lead主线程和coder线程并行

- ```
  内存:  active_teammates = {"coder": True}
  磁盘:  .mailboxes/lead.jsonl → （空）
         .mailboxes/coder.jsonl → （空）
  ```

- 主线程继续正常工作：

  - tool_result 被追加到 history
    → 继续下一轮内层循环
    → LLM 看到 "Teammate 'coder' spawned"
    → LLM 决定调用 `create_task` 创建任务
    → 或者调用 `send_message` 给 coder 分配工作

- 假设 Lead 的 LLM 决定给 coder 发消息分配工作：LLM 返回 `send_message` 调用`run_send_message("coder", "请写一个登录API，使用 FastAPI")`，调用的是`MessageBus`里的`send`，`BUS = MessageBus()`

- 此时`BUS.send`的内部

  - ```python
    msg = {"from": "lead", "to": "coder", "content": "请写一个登录API，使用 FastAPI",
           "type": "message", "ts": 1743045892.123}
    with open(".mailboxes/coder.jsonl", "a") as f:
        f.write(json.dumps(msg) + "\n")
    ```

- ```python
  之前:
    .mailboxes/coder.jsonl → （不存在）
  
  之后:
    .mailboxes/coder.jsonl → {"from":"lead","to":"coder","content":"请写一个登录API，使用 FastAPI","type":"message","ts":1743045892.123}=
  ```

- coder线程后台运行，进行循环迭代：

  - `BUS.read_inbox("coder")`检查邮件中的信息，不为空则注入消息`messages 追加 "<inbox>...lead说：请写登录API...</inbox>"`，读完即删除，为空则正常调用LLM工作
  - 然后携带这个message进行LLM调用
  - 工作结束，决定发送结果`send_message` 调用`BUS.send("coder", "lead", "登录API已写好，使用了 FastAPI + JWT", "result")`消息写入 `.mailboxes/lead.jsonl`

- ```python
  之前:
    .mailboxes/lead.jsonl → （不存在）
  
  之后:
    .mailboxes/lead.jsonl → {"from":"coder","to":"lead","content":"登录API已写好，使用了 FastAPI + JWT","type":"result","ts":1743045892.456}
  ```

  这个content的内容取决于子agent的system，一般来说简洁回复，然后代码内容已经写到文件中了(最好在发送邮件时告知文件路径)

## s16-Team Protocols — 队友之间要有约定

## s17: Autonomous Agents — 自己看板，自己认领

## s18: Worktree Isolation — 各干各的，互不干扰

## s19: MCP Tools — 外接工具，标准协议

## s20:Comprehensive Agent — 全部机制，归到一个循环

# All in RAG

## 环境配置

- 报错 torch版本出问题----可能是缺乏pip模块，**使用 ensurepip 模块重新激活**，并把pip更新至最新

## 分块策略

- 固定大小分块:(langchain)先按照段落划分、并将分割后的段落合并，当长度超出chunk_size时形成新块,同时通过重叠机制保持上下文的连续性

- 递归分块：它通过一系列层级分隔符（如 `\n\n` -> `\n` -> `.` -> ` `）依次尝试切分。优先保证段落完整，若仍超长则降级到句子级别，最大程度保留了自然语言的逻辑边界。**默认分隔符**：`["\n\n", "\n", " ", ""]`

- 语义分块(langchain  SemanticChunker)：

  - 1.句子分割(基于标点符号)[S1, S2, S3, S4, S5...]

  - 2.上下文感知嵌入:对于列表中的每一个句子，这种方法会将其与前后各 `buffer_size*(默认为1)` 个句子组合起来，然后对这个临时的、更长的组合文本进行嵌入。这样，每个句子最终得到的嵌入向量就融入了其上下文的语义。如针对 **S2**，提取的组合是：`[S1 + S2 + S3]`--->

  - 3.**计算语义距离 (Distance Calculation)：计算每对相邻**句子的嵌入向量之间的余弦距离。这个距离值量化了两个句子之间的语义差异——距离越大，表示语义关联越弱，跳跃越明显。

  - 4.**识别断点 (Breakpoint Identification)**：`SemanticChunker` 会分析所有计算出的距离值，并根据一个统计方法（默认为 `percentile`）来确定一个动态阈值。例如，它可能会将所有距离中第95百分位的值作为切分阈值。所有距离大于此阈值的点，都被识别为语义上的“断点”。

  - 5.**合并成块 (Merging into Chunks)**：最后，根据识别出的所有断点位置，将原始的句子序列进行切分，并将每个切分后的部分内的所有句子合并起来，形成一个最终的、语义连贯的文本块。

  - **断点识别方法 (`breakpoint_threshold_type`)**

    如何定义“显著的语义跳跃”是语义分块的关键。`SemanticChunker` 提供了几种基于统计的方法来识别断点：

    - `percentile` (百分位法 - **默认方法**):
      - **逻辑**: 计算所有相邻句子的语义差异值，并将这些差异值进行排序。当一个差异值超过某个百分位阈值时，就认为该差异值是一个断点。
      - **参数**: `breakpoint_threshold_amount` (默认为 `95`)，表示使用第95个百分位作为阈值。这意味着，只有最显著的5%的语义差异点会被选为切分点。
    - `standard_deviation` (标准差法):
      - **逻辑**: 计算所有差异值的平均值和标准差。当一个差异值超过“平均值 + N * 标准差”时，被视为异常高的跳跃，即断点。
      - **参数**: `breakpoint_threshold_amount` (默认为 `3`)，表示使用3倍标准差作为阈值。
    - `interquartile` (四分位距法):
      - **逻辑**: 使用统计学中的四分位距（IQR）来识别异常值。当一个差异值超过 `Q3 + N * IQR` 时，被视为断点。
      - **参数**: `breakpoint_threshold_amount` (默认为 `1.5`)，表示使用1.5倍的IQR。
    - `gradient` (梯度法):
      - **逻辑**: 这是一种更复杂的方法。它首先计算差异值的变化率（梯度），然后对梯度应用百分位法。对于那些句子间语义联系紧密、差异值普遍较低的文本（如法律、医疗文档）特别有效，因为这种方法能更好地捕捉到语义变化的“拐点”。
      - **参数**: `breakpoint_threshold_amount` (默认为 `95`)。

- 基于文档结构分块：

  - **定义分割规则**: 用户首先需要提供一个标题层级的映射关系，例如 `[ ("#", "Header 1"), ("##", "Header 2") ]`，告诉分块器 `#` 是一级标题，`##` 是二级标题。
  - **内容聚合**: 分块器会遍历整个文档，将每个标题下的所有内容（直到下一个同级或更高级别的标题出现前）聚合在一起。每个聚合后的内容块都会被赋予一个包含其完整标题路径的元数据。
  - 局限：只按标题可能会导致每个分块内容太长，可以采用递归思路，标题、段落、句子这种形式划分

- 其他开源框架可能也会自带分块策略

## 索引构建

### Embedding

- METB榜单

- 多模态嵌入：将不同类型的数据映射到同一个向量空间。bge-visualized-m3 

### Milvus索引

参照All IN RAG第三章第四节内容。索引就是为了加快检索

### Milvus检索

参照All IN RAG第三章第四节内容。检索又有不同的策略

- 索引的目的就是减少计算无效数据的相似度
- 多向量混合检索：计算不同向量字段的的相似度(文本语义的密集向量、关键词匹配的稀疏向量、图像内容的多模态向量)，再根据融合策略进行分数融合

## 索引优化

