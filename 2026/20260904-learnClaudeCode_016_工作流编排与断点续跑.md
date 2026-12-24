# 016_工作流编排与断点续跑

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
    messageList -.->|连续三轮未更新清单| reminder[注入 Todo 提醒] --> contextCompact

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

    subgraph background[011 后台任务]
        isBackground{「should_run_background」bash 且指定后台运行？}
        isBackground -->|否| foreground[同步执行并等待结果]
        isBackground -->|是| startBackground[「start_background_task」启动工作线程]
        startBackground -->|立即| taskId[返回后台任务 ID]
        startBackground -.->|异步执行| worker[收集输出或错误]
        worker --> notifications[(后台结果队列)]
    end
    toolRun -.-|命令执行细节| isBackground
    notifications -.->|后续轮次注入完成通知| messageList

    subgraph cron[012 定时调度]
        schedule[「schedule_job」校验 cron 表达式并登记] --> jobs[(定时任务表)]
        jobs --> poll{调度线程：到期且未重复入队？}
        poll -->|是| cronQueue[(待投递队列)]
        poll -->|否| waitTick[等待下次检查] --> poll
        cronQueue --> consume[「consume_cron_queue」取出到期提示]
        ack[「acknowledge_cron_jobs」确认投递] -->|移除一次性任务，保留周期任务| jobs
        restore[「restore_cron_jobs」恢复未确认任务] --> cronQueue
    end
    toolRun -.-|登记、列出或取消| cron
    consume -.->|作为用户消息注入| messageList
    LLM -.->|请求成功| ack

    subgraph team[013 持久队友与消息协作]
        spawn[「spawn_teammate」启动队友线程] --> inbox[读取队友收件箱]
        inbox --> scan{有可认领的任务？}
        scan -->|否| idle[等待消息或新任务] --> inbox
        scan -->|是| claimNext[「claim_next_task」加锁认领]
        claimNext -->|成功| cwd[绑定任务工作目录，可用独立 worktree]
        claimNext -->|竞争失败| scan
        cwd --> teammate[队友在独立消息列表中执行任务]
        teammate -->|完成后释放绑定| inbox
        mailbox[(消息总线：通知、计划审批、关闭请求)] -.-> inbox
        teammate -.->|汇报进度或提交计划| mailbox
    end
    toolRun -.-|创建队友| spawn
    toolRun -.-|发送消息、审批或请求关闭| mailbox
    claimNext -.- claimTask
    teammate -.- completeTask
    mailbox -.->|主 Agent 收件箱| messageList

    subgraph mcp[014 MCP 工具接入]
        connect[「connect_mcp」连接模拟服务] --> clients[(已连接的客户端)]
        clients --> pool[「assemble_tool_pool」合并内置工具与带命名空间的 MCP 工具]
        pool --> handlers[建立工具名到处理函数的映射]
        handlers --> remote[「call_tool」转发到对应服务]
    end
    toolRun -.-|连接服务| connect
    pool -.->|每轮更新可用工具| LLM
    toolRun -.-|按工具名分派| handlers
    remote -.->|外部工具输出| hookPostToolUse

    subgraph recovery[015 集成循环与异常恢复]
        callError{「call_llm」调用异常}
        callError -->|首次提示过长| reactive[「reactive_compact」压缩后重试一次]
        callError -->|无法恢复| abortTurn[记录错误并结束本轮]
        truncated{输出达到 max_tokens}
        truncated -->|首次截断| escalate[提高输出上限]
        truncated -->|再次截断且仍可续写| continuation[保留已有输出并追加续写提示]
        truncated -->|续写次数耗尽| stopRetry[保留输出，结束本轮]
    end
    LLM -.->|调用失败| callError
    abortTurn --> restore
    reactive --> messageList
    LLM -.->|输出截断| truncated
    escalate --> messageList
    continuation --> messageList
    stopRetry --> finalResult
    abortTurn --> finalResult

    subgraph workflow[016 工作流编排与续跑]
        launch[校验工作流与权限，锁定 run_id] --> resume{恢复已有运行？}
        resume -->|是| snapshot[核对快照中的名称与参数，读取 journal]
        resume -->|否| fresh[创建运行记录和 journal]
        snapshot -->|匹配| script[执行预定义脚本：并行分支或流水线]
        fresh --> script
        script --> step{还有 Agent 步骤？}
        step -->|是| cache{检查调用限额与预算后，journal 命中？}
        cache -->|是| reuse[校验并复用已有结果] --> step
        cache -->|否| runAgent[限并发执行子 Agent，校验结构化输出]
        runAgent -->|成功| record[记录结果与 token 用量] --> step
        step -->|否| persist[(保存输出与最终任务状态)]
        runAgent -->|执行失败| persist
    end
    toolRun -.-|调用 workflow 工具| launch
    persist -.->|成功或失败结果| hookPostToolUse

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
    style workflow stroke:#00e5ee, stroke-width:2px
```

## 原仓库参考

- 章节说明：[s16_workflow_runtime/README.zh.md](https://github.com/shareAI-lab/learn-claude-code/blob/main/s16_workflow_runtime/README.zh.md)
- 示例代码：[s16_workflow_runtime/code.py](https://github.com/shareAI-lab/learn-claude-code/blob/main/s16_workflow_runtime/code.py)
- 原仓库：[shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)
