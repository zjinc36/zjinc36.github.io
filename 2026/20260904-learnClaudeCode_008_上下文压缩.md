# 008_上下文压缩

- 上下文总会满，先整理，再总结
- 可以把上下文窗口看作模型当前使用的一张草稿纸（草稿纸的大小固定）。用户消息、模型回复、tool_use 和 tool_result 都会按顺序写在这张纸上。模型每次继续工作时，都要重新读取这些内容。

## 四个函数说明
- toolResultBudget  — 大件先存仓库。
  - 工具输出（读文件、跑命令的结果）可能巨大。一次调了多个工具，所有结果加起来超过 20 万字符时，从最大的开始，把超过 3 万字符的结果完整写到硬盘（ .task_outputs/tool-results/ ），上下文里只留“文件路径 + 前 2000 字预览”
  - 类比：快递箱太大塞不进抽屉 → 箱子存仓库，抽屉里只放一张取货单。内容没丢，要用随时取。
- snipCompact  — 聊天记录太长，剪中间
  - 消息超过 50 条时，先把完整历史存档到  .transcripts/ ，然后只留开头 3 条 + 最近 47 条，中间换成一行“[47 条消息已归档在 xxx]”
  - 类比：聊天记录太长，把中间部分打包存档，只留开头和结尾。
  - 细节：下剪刀时会避开“工具调用”和“工具结果”这对搭档，剪散了 API 会直接报错。
- microCompact  — 看过的旧结果，折叠成一行
  - 模型已经读过的工具结果里，只保留最近 3 条完整的；更早的、超过 120 字符的，正文换成一行占位符： `[Earlier tool result omitted.]`  或  `[已存到某文件]` 。刚产生、模型还没看过的结果绝不动——保证每条新结果至少被完整读一次。
  - 类比：旧聊天里的长文件内容，看过了就折叠成一行摘要。
- compactHistory  — 实在装不下，写备忘录
  - 前三步做完还超 5 万字符时的终极手段：全部历史存档 → 让模型把历史总结成一份简短的事实摘要（目标、决定、文件、剩余工作、用户约束）→ 用一条  `[Compacted]`  消息替换全部历史。
  - 类比：把整本日记浓缩成一页备忘录，原文存档备查。摘要里明确区分“当前用户请求”和“历史摘要”，防止模型把历史里的指令当成命令执行。

前三步是纯文本操作，不花一分钱（不调 API）；只有第四步才多花一次模型调用。所以顺序固定：能转存的先转存，能剪的先剪，能折叠的先折叠，最后才总结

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
    stopHook -->|否| finalResult
    submit --> messageList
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
    style userChat stroke:#ff0000, stroke-width:2px
    style finalResult stroke:#00aa00, stroke-width:2px
    style messageList stroke:#0000ff
    style LLM stroke:#00e5ee
    style toolBox stroke:#ffdead, stroke-dasharray: 5 5
    style contextCompact stroke:#00e5ee, stroke-width:2px
```

## 原仓库参考

- 章节说明：[s08_context_compact/README.zh.md](https://github.com/shareAI-lab/learn-claude-code/blob/main/s08_context_compact/README.zh.md)
- 示例代码：[s08_context_compact/code.py](https://github.com/shareAI-lab/learn-claude-code/blob/main/s08_context_compact/code.py)
- 原仓库：[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)
