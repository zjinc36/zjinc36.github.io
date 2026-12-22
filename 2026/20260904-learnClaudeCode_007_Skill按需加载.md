# 007_Skill按需加载

## 流程图

> 累积示意：青色边框突出本章机制，虚线表示关联或反馈。前章机制用于对照，不代表本章示例全部启用。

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
    messageList --> LLM
    LLM -->|是，逐个处理| hookPreToolUse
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
    toolResult --> count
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
    style skills stroke:#00e5ee, stroke-width:2px
```

## 原仓库参考

- 章节说明：[s07_skill_loading/README.zh.md](https://github.com/shareAI-lab/learn-claude-code/blob/main/s07_skill_loading/README.zh.md)
- 示例代码：[s07_skill_loading/code.py](https://github.com/shareAI-lab/learn-claude-code/blob/main/s07_skill_loading/code.py)
- 原仓库：[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)

原仓库 `skills/` 目录提供四个按需加载的 skill：

- [agent-builder](https://github.com/shareAI-lab/learn-claude-code/blob/main/skills/agent-builder/SKILL.md)：设计、构建 Agent
- [code-review](https://github.com/shareAI-lab/learn-claude-code/blob/main/skills/code-review/SKILL.md)：结构化代码审查
- [mcp-builder](https://github.com/shareAI-lab/learn-claude-code/blob/main/skills/mcp-builder/SKILL.md)：构建 MCP Server
- [pdf](https://github.com/shareAI-lab/learn-claude-code/blob/main/skills/pdf/SKILL.md)：处理 PDF 文件
