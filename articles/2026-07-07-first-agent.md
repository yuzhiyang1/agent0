# 5 分钟手搓第一个 Agent：Agent 其实没那么神秘

我以前听到 Agent 这个词，脑子里自动冒出来的是一整套很大的东西：大模型、工具调用、记忆、规划、工作流、LangChain、MCP、向量数据库……

听起来很高级，也很容易让人劝退。

但我后来自己拆了一遍，突然有个很强烈的感觉：

如果只是写出第一个最小 Agent，它其实没有那么复杂。

标题里的“5 分钟”，不是说 5 分钟从零学会 AI，也不是说 5 分钟掌握所有 Agent 框架。更准确地说是：如果你已经有一点编程基础，并且理解了 3 个基础概念，手搓一个最小 Agent，真的就是几分钟的代码量。

这 3 个概念是：

- Prompt
- Tool
- Loop

Prompt 是告诉模型“你是谁、你要怎么回答、什么时候该调用工具”。

Tool 是程序提前准备好的能力，比如查天气、读文件、算数字、查数据库。

Loop 是让模型不要只回答一次，而是可以“思考一下要不要调用工具，拿到工具结果后，再继续决定下一步”。

我一开始真正愣住的地方就在这里：

最小版本的 Agent，本质上就是一个会调用工具的循环。

下面用 Java 写一个极简版。

这不是生产代码，也不是推荐大家在真实项目里这么裸写。真实项目里应该使用更稳定的 JSON Schema、function calling、错误重试和日志。但作为第一个 Agent，它足够把骨架露出来。

```java
public String run(String userTask) {
    List<Message> messages = new ArrayList<>();

    // 这是 Agent 的规则：要么调用工具，要么给出最终答案。
    messages.add(new Message("system",
            "你是一个极简 Agent。\n" +
            "如果需要调用工具，请严格输出：ACTION 工具名 参数\n" +
            "如果已经可以回答，请严格输出：FINAL 答案\n" +
            "可用工具：" + tools.keySet()
    ));

    messages.add(new Message("user", userTask));

    // 最多循环 5 次，避免 Agent 一直跑下去。
    for (int i = 0; i < 5; i++) {
        String reply = llm.chat(messages);

        // 模型认为任务完成了，就返回最终答案。
        if (reply.startsWith("FINAL ")) {
            return reply.substring("FINAL ".length());
        }

        // 模型决定调用工具。
        if (reply.startsWith("ACTION ")) {
            String action = reply.substring("ACTION ".length()).trim();
            int spaceIndex = action.indexOf(' ');

            String toolName = spaceIndex < 0 ? action : action.substring(0, spaceIndex);
            String input = spaceIndex < 0 ? "" : action.substring(spaceIndex + 1);

            Tool tool = tools.get(toolName);
            String observation = tool == null
                    ? "工具不存在：" + toolName
                    : tool.run(input);

            // 把工具执行结果塞回上下文，让模型基于结果继续判断。
            messages.add(new Message("assistant", reply));
            messages.add(new Message("tool", toolName + " => " + observation));
        }
    }

    return "Agent 已达到最大循环次数，任务还没有完成。";
}
```

如果只看代码，你会发现它没有什么神秘的地方。

它做的事情很朴素：

模型先看用户任务。

如果能直接回答，就输出 FINAL。

如果需要外部能力，就输出 ACTION。

Java 程序解析 ACTION，调用对应工具。

工具结果再丢回给模型。

模型继续决定下一步。

这就是一个最小 Agent 的基本形态。

它和普通聊天机器人的区别在于：普通聊天机器人通常只是“你问一句，它答一句”。而 Agent 多了一层动作能力。它可以先判断“我现在不知道，需要查一下”，然后调用工具，拿到结果，再继续回答。

当然，这个例子离真正可用的 Agent 还差很远。

真实项目里，难点不是写出第一个 Agent，而是让它稳定工作。比如模型输出格式乱了怎么办？工具参数传错了怎么办？循环跑飞了怎么办？调用失败要不要重试？日志怎么记录？成本怎么控制？用户怎么知道它刚才做了什么？

这些问题才是 Agent 工程化真正麻烦的地方。

但第一步没有那么吓人。

我现在更愿意把 Agent 理解成一种很普通的程序结构：

大模型负责判断下一步，代码负责提供可执行的工具，循环负责把它们串起来。

如果你已经会 Java，甚至不需要一上来就学一堆框架。先手搓一个最小版本，反而更容易理解框架到底在帮你封装什么。

这也是我觉得 Agent 有意思的地方。

它看起来像一个很大的概念，但当你把它拆开，会发现第一块积木非常小。小到你真的可以在几分钟里写出来。

然后问题就变成了另一个：

当一个程序开始能自己判断下一步、自己调用工具、自己根据结果继续行动时，它和我们以前写的普通程序，边界到底在哪里？

这个问题，我觉得才刚刚开始有意思。
