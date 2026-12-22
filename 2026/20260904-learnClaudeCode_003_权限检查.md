# 003_权限检查

## 流程图

```mermaid
flowchart TD
    userChat@{shape: rounded, label: "「userChat」用户提问"}
    messageList@{shape: rect, label: "「messageList」累积消息列表"}
    LLM@{shape: diamond, label: "「LLM」记录回复后，是否有工具调用？"}
    finalResult@{shape: rounded, label: "「finalResult」返回结果"}
    userChat --> messageList
    LLM -->|否| finalResult
    messageList --> LLM
    LLM -->|是，逐个检查| denyList
    subgraph permission[003 权限检查]
        denyList{bash 命中拒绝列表？} -->|否| ruleMatch{命中需确认的规则？}
        ruleMatch -->|是| userApprove{用户批准？}
        ruleMatch -->|否| allowed[放行]
        userApprove -->|是| allowed
    end
    denyList -->|是，拒绝| toolResult
    userApprove -->|否，拒绝| toolResult
    allowed --> toolRun
    toolRun[「toolRun」按工具名分派]
    subgraph toolBox[002 基础工具]
        shell[执行命令：bash]
        files[读写与编辑：read_file、write_file、edit_file]
        findFiles[查找文件：glob]
    end
    toolRun -.- toolBox
    toolRun --> toolResult
    toolResult[「toolResult」按调用 ID 汇总本批结果]
    toolResult -.->|回填工具结果| messageList
    style userChat stroke:#ff0000, stroke-width:2px
    style finalResult stroke:#00aa00, stroke-width:2px
    style messageList stroke:#0000ff
    style LLM stroke:#00e5ee
    style toolBox stroke:#ffdead, stroke-dasharray: 5 5
    style permission stroke:#00e5ee, stroke-width:2px
```

## 原仓库参考

- 章节说明：[s03_permission/README.zh.md](https://github.com/shareAI-lab/learn-claude-code/blob/main/s03_permission/README.zh.md)
- 示例代码：[s03_permission/code.py](https://github.com/shareAI-lab/learn-claude-code/blob/main/s03_permission/code.py)
- 原仓库：[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)
