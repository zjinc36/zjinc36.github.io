# 005_待办清单管理

- 准备一张TODO_LIST。这个是在当前循环的内存中
- 连续三轮工具调用都没有使用 `todo_write` 时，程序向消息列表追加提醒并重置计数。是否更新清单仍由模型决定。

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
    style userChat stroke:#ff0000, stroke-width:2px
    style finalResult stroke:#00aa00, stroke-width:2px
    style messageList stroke:#0000ff
    style LLM stroke:#00e5ee
    style toolBox stroke:#ffdead, stroke-dasharray: 5 5
    style todos stroke:#00e5ee, stroke-width:2px
```

## 原仓库参考

- 章节说明：[s05_todo_write/README.zh.md](https://github.com/shareAI-lab/learn-claude-code/blob/main/s05_todo_write/README.zh.md)
- 示例代码：[s05_todo_write/code.py](https://github.com/shareAI-lab/learn-claude-code/blob/main/s05_todo_write/code.py)
- 原仓库：[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)
