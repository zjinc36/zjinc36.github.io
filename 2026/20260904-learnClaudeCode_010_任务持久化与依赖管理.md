# 010_任务持久化与依赖管理

## 流程图

> 累积示意：保留前章机制，虚线表示细节或异步通知，不代表本章示例逐一执行。

```mermaid
flowchart TD
    processStart@{shape: rounded, label: "程序启动"}
    userChat@{shape: rounded, label: "「userChat」用户提问"}
    messageList@{shape: rect, label: "「messageList」累积消息列表"}
    LLM@{shape: diamond, label: "「LLM」需要使用工具？"}
    finalResult@{shape: rounded, label: "「finalResult」返回结果"}

    userChat --> messageList
    messageList --> contextCompact[「contextCompact」限制工具结果、裁剪历史、按需摘要]
    contextCompact --> LLM
    LLM -->|是| hookPreToolUse{「PreToolUse」权限检查通过？}
    hookPreToolUse -->|否| toolResult[「toolResult」工具结果或拒绝原因]
    hookPreToolUse -->|是| toolRun[「toolRun」执行工具调用]
    toolRun --> hookPostToolUse[「PostToolUse」处理输出] --> toolResult
    toolResult -.->|回填结果| messageList

    subgraph toolBox[005–007 工具集合]
        todoWrite[「todo_write」更新本轮清单]
        subagent[「subagent」独立上下文执行，仅回传摘要]
        toolSkill[「load_skill」按需加载正文]
    end
    processStart --> skillMeta[扫描 skill，加载名称与摘要]
    skillMeta -.->|目录加入系统提示| LLM
    toolRun -.- toolBox
    toolSkill -.- skillMeta

    subgraph memoryLoadSave[009 跨会话记忆]
        memoryStore[(.memory 记忆存储)] --> loadMemories[「loadMemories」召回相关记录]
        extractMemories[「extractMemories」提取并过滤候选记忆] -->|写入新记录| memoryStore
        extractMemories --> threshold{达到整理阈值？}
        threshold -->|是| consolidate[合并去重并重建索引]
        consolidate -.->|回写| memoryStore
    end
    loadMemories -.->|补充系统提示| LLM
    threshold -->|否| finalResult
    consolidate --> finalResult
    LLM -->|否，本轮结束| extractMemories
    LLM -.->|提示过长，压缩后重试| contextCompact

    subgraph tasks[010 持久任务与依赖]
        createTask[「create_task」记录 blocked_by] --> taskStore[(.tasks/ 任务文件)]
        claimTask{「claim_task」待认领且依赖已完成？}
        taskStore -.->|读取任务和依赖| claimTask
        claimTask -->|否| blocked[拒绝认领，说明原因]
        claimTask -->|是| working[记录 owner，改为 in_progress]
        working -->|保存| taskStore
        working -.->|完成工作后另行调用| completeTask[「complete_task」校验状态和负责人]
        completeTask -->|通过，写入 completed| taskStore
    end
    toolRun -.-|创建、查询、认领或完成| tasks

    style userChat stroke:#ff0000, stroke-width:2px
    style processStart stroke:#ff0000, stroke-width:2px
    style finalResult stroke:#00aa00, stroke-width:2px
    messageList:::blueStrokeColor
    LLM:::turquoise2Color
    toolBox:::navajoWhiteColor
    toolBox:::dashedNode
    memoryLoadSave:::dashedNode
    classDef dashedNode stroke-dasharray: 5 5
    classDef blueStrokeColor stroke:#0000ff
    classDef navajoWhiteColor stroke:#ffdead
    classDef turquoise2Color stroke:#00e5ee
    style tasks stroke:#00e5ee, stroke-width:2px
```

## 原仓库参考

- 章节说明：[s10_task_system/README.zh.md](https://github.com/shareAI-lab/learn-claude-code/blob/main/s10_task_system/README.zh.md)
- 示例代码：[s10_task_system/code.py](https://github.com/shareAI-lab/learn-claude-code/blob/main/s10_task_system/code.py)
- 原仓库：[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)
