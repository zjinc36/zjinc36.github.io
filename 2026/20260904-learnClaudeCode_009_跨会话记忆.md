# 009_跨会话记忆

- "把以后还会用到的信息留下来。" 文件存储 + 索引 + 相关性选择 + 按需召回。
- Harness 层：Memory 在会话之外保存可复用知识，并在相关任务中取回。

- Agent 开始新会话时，messages 里没有上一次的对话。用户之前说过的编码偏好、项目背景和排查线索，下次任务还可能用到。没有持久存储，这些信息只能由用户重新说一遍。
- 把完整 transcript 留下来适合归档，却不适合每次都发给模型。对话会越来越长，当前任务需要的信息很难定位，旧事实也可能已经过期。Memory 要解决的是两个问题：哪些信息值得跨会话保存，以及当前任务应该取回哪几条。


## memory和skill的区别和联系

两者都采用 **「先看目录，按需加载正文」** 的方式，但写入者和加载时机不同：
  - Skill：人类手写、只读、稳定，是给 Agent 的"操作手册"
  - Memory：Agent 自己从对话里提取、会增删整理，是"自累积的笔记"

| 区别   | Skill                       | Memory                               |
| ------ | --------------------------- | ------------------------------------ |
| 正文   | `skills/<名称>/SKILL.md`（人写） | `.memory/*.md`（AI 提取）              |
| 索引   | 简短清单                    | MEMORY.md 索引                       |
| 元数据 | frontmatter 字段            | frontmatter（name/description/type） |
| 用法   | 启动时加载索引 → 按需读正文 | 同样：选索引 → 按需读正文            |

## memory具体流程

Memory 挂在 agent 循环的两端：**进入循环前召回（读）**，**离开循环后提取（写）**。图中用虚线 `memoryLoadSave` 子图圈出这一类动作：

1. **进入循环 — 召回（读）**：`select_relevant_memories` 根据最近的用户消息和记忆目录挑选最多 5 条记录。`load_memories` 在 2 万字符预算内读取正文，`build_system` 把它们作为背景知识加入系统提示。
2. **循环中**：同一次用户请求复用系统提示。工具结果回到消息列表，不再触发召回。
3. **离开循环 — 提取（写）**：模型不再请求工具且 `Stop` 钩子未要求继续时，`extract_memories` 从对话中提取候选记录。`should_store_memory` 过滤临时或不完整的内容后，将符合条件的记忆（user / feedback / project / reference）写入 `.memory/`。
4. **合并去重（整理）**：只有写入新记忆后才检查记录数。总数达到 10 条时，`consolidate_memories` 才调用模型整理记录并重建索引。

> **关键点**：虚线连接的模型调用不是每轮都会发生。例如，没有可选记录时不调用召回模型，未达到整理阈值时不调用整理模型。

一句话总结：**入环读、出环写、超阈值整理**——记忆是会话外的持久侧路，不打断主循环。

## 流程图

> 累积示意：青色边框突出本章机制，虚线表示关联或反馈。前章机制用于对照，不代表本章示例全部启用。

## 流程图

```mermaid
flowchart TD
    userChat@{shape: rounded, label: "「userChat」用户提问"}
    messageList@{shape: rect, label: "「messageList」累积消息列表"}
    LLM@{shape: diamond, label: "「LLM」记录回复后，是否有工具调用？"}
    finalResult@{shape: rounded, label: "「finalResult」返回结果"}
    userChat --> submit[「UserPromptSubmit」注入上下文]
    LLM -->|否| stopHook{「Stop」是否要求继续？}
    stopHook -->|是，追加指令| messageList
    subgraph contextCompact[008 上下文压缩]
        budget[「tool_result_budget」超预算时转存大结果] --> snip[「snip_compact」归档并裁剪中间消息]
        snip --> micro[「micro_compact」折叠已读的旧结果]
        micro --> overLimit{仍超过 5 万字符？}
        overLimit -->|是| compactHistory[「compact_history」归档并生成历史摘要]
        reactive[「reactive_compact」总结旧历史，保留近期消息] --> budget
    end
    messageList --> budget
    overLimit -->|否| LLM
    compactHistory --> LLM
    LLM -.->|提示过长，最多重试一次| reactive
    LLM -.->|重试仍过长或其他异常| errorExit[抛出异常]
    LLM -->|是，逐个处理| manual{请求 compact？}
    manual -->|是，标记批次结束后压缩| toolResult
    manual -->|否| hookPreToolUse
    hookPreToolUse[「PreToolUse」权限钩子] --> denyList
    allowed --> logHook[记录工具调用] --> toolRun
    toolRun --> hookPostToolUse[「PostToolUse」检查输出大小] --> toolResult
    subgraph permission[003 权限检查]
        denyList{bash 命中拒绝列表？} -->|否| ruleMatch{命中需确认的规则？}
        ruleMatch -->|是| userApprove{用户批准？}
        ruleMatch -->|否| allowed[放行]
        userApprove -->|是| allowed
    end
    denyList -->|是，拒绝| toolResult
    userApprove -->|否，拒绝| toolResult
    toolRun[「toolRun」按工具名分派]
    subgraph toolBox[002 基础工具]
        shell[执行命令：bash]
        files[读写与编辑：read_file、write_file、edit_file]
        findFiles[查找文件：glob]
    end
    toolRun -.- toolBox
    toolResult[「toolResult」按调用 ID 汇总本批结果]
    subgraph todos[005 内存清单]
        todoWrite[「todo_write」最多 20 项，同时最多一项进行中] -->|校验通过| todoList[(内存中的 TODO 列表)]
        count{连续三轮未使用 todo_write？} -->|是| reminder[追加更新提醒，计数归零]
    end
    toolRun -.- todoWrite
    toolResult --> requested{回填后检查本批是否标记了 compact？}
    requested -->|否| count
    requested -->|是| compactHistory
    reminder -.->|结果与提醒| messageList
    count -.->|否，回填结果| messageList
    subgraph subagent[006 子 Agent]
        task[「task」只传入子任务提示] --> childMessages[独立消息列表]
        childMessages --> limit{已执行 30 轮？}
        limit -->|是| timeout[报告达到轮次上限]
        limit -->|否| childLLM{子模型需要工具？}
        childLLM -->|是| childTool[使用子工具集，不能递归调用 task] --> childMessages
        childLLM -->|否| childStop{Stop 要求继续？}
        childStop -->|是，追加指令| childMessages
        childStop -->|否| summary[只返回最终文本，不合并子消息列表]
    end
    toolRun -.- task
    summary -.-> hookPostToolUse
    timeout -.-> hookPostToolUse
    subgraph skills[007 按需加载 Skill]
        processStart([程序启动]) --> scan[扫描各目录的 SKILL.md]
        scan --> skillMeta[提取名称与摘要]
        loadSkill[「load_skill」按名称查找] --> skillDescription[取出完整正文]
    end
    skillMeta -.->|目录加入系统提示| LLM
    toolRun -.- loadSkill
    skillDescription -.->|作为工具输出| hookPostToolUse
    style processStart stroke:#ff0000, stroke-width:2px
    subgraph memoryLoadSave[009 跨会话记忆]
        memoryStore[(.memory 记忆文件与索引)] -.->|读取目录| loadMemories[「load_memories」按相关性召回最多 5 条]
        loadMemories -.- recallLLM[模型筛选，失败时按关键词匹配]
        loadMemories --> buildSystem[「build_system」构建本次请求的系统提示]
        extractMemories{「extract_memories」有通过校验的新记忆？}
        extractMemories -.- extractLLM[模型从对话中提取候选记录]
        extractMemories -->|是，写入文件| memoryStore
        memoryStore -->|写入后| memoryThreshold{记录数达到 10 条？}
        memoryThreshold -->|是| consolidateMemories[「consolidate_memories」合并去重并重建索引]
        consolidateMemories -.- consolidateLLM[模型纠错并清理过期记录]
        consolidateMemories -.->|回写| memoryStore
    end
    submit -->|每个用户请求一次| loadMemories
    buildSystem --> messageList
    stopHook -->|否| extractMemories
    extractMemories -->|否| finalResult
    memoryThreshold -->|否| finalResult
    consolidateMemories --> finalResult
    class recallLLM,extractLLM,consolidateLLM dashedNode
    style userChat stroke:#ff0000, stroke-width:2px
    style finalResult stroke:#00aa00, stroke-width:2px
    style messageList stroke:#0000ff
    style LLM stroke:#00e5ee
    style toolBox stroke:#ffdead, stroke-dasharray: 5 5
    classDef dashedNode stroke:#ffdead, stroke-dasharray: 5 5
    style memoryLoadSave stroke:#00e5ee, stroke-width:2px
```

## 原仓库参考

- 章节说明：[s09_memory/README.zh.md](https://github.com/shareAI-lab/learn-claude-code/blob/main/s09_memory/README.zh.md)
- 示例代码：[s09_memory/code.py](https://github.com/shareAI-lab/learn-claude-code/blob/main/s09_memory/code.py)
- 原仓库：[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)
