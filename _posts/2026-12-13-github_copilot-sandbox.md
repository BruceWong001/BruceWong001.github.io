---
layout:     post
title:      打开 VS Code 里的 Copilot Sandbox，到底隔离了什么？
subtitle:
title-en:   "Copilot Sandbox in VS Code: What Does It Actually Isolate?"
subtitle-en:
date:       2026-12-13
author:     Bruce Wong
header-img: img/IMG_1514.WEBP
header-mask: 0.45
catalog: true
tags:
    - 技术解析
    - AI
    - AI Coding
    - Copilot
    - AI Security
---

<div class="lang lang-zh" markdown="1">

最近我用 VS Code 里的 GitHub Copilot 开发一个 Power Automate 项目。在左边的 Copilot Chat 中展开左下角的权限菜单时，我看到权限选项下面还有一个 **Sandboxing for terminal** 开关。

![VS Code 的 Permissions 菜单与 Sandboxing for terminal 开关](/img/copilot/vscode-copilot-sandbox-toggle.webp)

*图来自 [VS Code 1.141 发行说明](https://code.visualstudio.com/updates/v1_141#_sandboxing-in-the-copilot-agent-host)（[CC BY 3.0](https://creativecommons.org/licenses/by/3.0/us/)）*

看到 Sandbox 这个名字，我第一反应是：打开之后，Copilot 会不会换到一个独立的环境里跑命令？

不会。命令还在原来的执行环境里跑，不需要你另建容器，变的只是能读写哪些文件、能连哪些网络地址。

沙箱里的进程还是用你的账号在执行机器上跑，它不是虚拟机，不是用户账号级别的隔离，也不能替代终端安全防护。[VS Code 官方文档 · 沙箱的作用范围](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_understand-the-sandbox-boundary)

---

## 同一句「帮我跑测试」，会发生什么？

假设我刚打开一个项目，让 Copilot 执行 `npm test`。这条命令会启动项目定义的测试脚本，脚本可能还会调用测试框架生成覆盖率报告。假如报告被配置为写到工作区外的一份共享目录，谁来决定脚本能不能写进去？

**沙箱在执行机器上，对 Agent 启动的终端命令及其子进程施加文件和网络访问规则。** 本机会话仍用本机的执行环境，远程会话在远程执行端应用规则。即使脚本里的写文件动作没有单独出现在聊天里，子进程也受同样的规则约束。共享目录若在当前策略里是只读的，测试可以读取里面的数据，写入报告时会被拦住。[VS Code 官方文档 · 沙箱的作用范围](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_understand-the-sandbox-boundary)

这时再看旁边的 **Assisted permissions**，就容易理解了。它让模型评估哪些工具调用需要你确认。你同意执行 `npm test`，命令仍按沙箱策略运行；哪怕选了 **Allow all**，沙箱里的只读目录也依然只读。命令在沙箱里跑不通时，界面如果另外提供 **Allow Outside Sandbox**，那是授权这一次操作在沙箱之外运行；批准范围是整个会话的话，后面的终端命令都不再受沙箱限制。[VS Code 官方文档 · 审批与沙箱](https://code.visualstudio.com/docs/agents/run/approvals#_sandbox-agent-commands) · [VS Code 官方文档 · 沙箱之外的运行审批](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_control-approval-and-fallback-behavior)

---

## 哪些判断只看开关容易出错？

**「开了沙箱，Copilot 就只能访问当前项目，而且没网。」** 当前工作目录默认可写，部分开发工具目录和缓存也在默认访问范围内。**出站网络默认允许**，只是本地网络默认关闭。如果任务需要限制联网，可以单独关闭出站访问，或者设置能访问的域名。即使只允许指定域名，命令对那个服务能做哪些操作，还要看它拿得到什么凭据，以及服务授予这些凭据什么权限。沙箱里的进程默认仍能使用你的 Git 凭据和 GitHub CLI 登录态。[文件访问](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_configure-file-system-access) · [网络访问](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_configure-network-access) · [Git 凭据](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_control-git-credentials)

**「终端受限，所有工具就都走这一套规则。」** 除了终端及其子进程，这个沙箱也可以覆盖由会话管理的 MCP 服务和语言服务器。其他工具可能有各自的权限检查。遇到一个具体动作，我会先看 Copilot 用的是终端命令、内置工具，还是连接到了某个外部服务。另外，这个开关只管 Copilot 会话，Claude、Codex 会话各有各的沙箱配置。[VS Code 官方文档 · 沙箱的作用范围](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_understand-the-sandbox-boundary) · [VS Code 官方文档 · 各家 Agent 的沙箱](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_sandboxing-by-harness)

**「在沙箱里点 Test，邮件也只是模拟发送。」** 回到开头那个 Power Automate 项目里的流程。沙箱在这里能管到的，是发往云端的那条请求，VS Code 的出站和域名限制对沙箱里的终端命令和集成浏览器都生效。云端接受请求之后，流程就按自己的配置和连接权限执行。假如里面有 Outlook 的 **Send an email (V2)**，发出去的就是一封真实邮件。调试这样的流程时，我会先把收件人改成自己的测试邮箱。[VS Code 官方文档 · 网络访问](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_configure-network-access) · [Microsoft Learn · 测试云端流程](https://learn.microsoft.com/en-us/power-automate/get-started-with-cloud-flows#test-your-cloud-flow)

---

## 打开之后，怎么知道规则真的生效了？

在 Copilot Chat 输入框下方打开权限菜单，启用 **Sandboxing for terminal**，接着在**聊天框**里输入 `/sandbox policy`。VS Code 会在编辑器里打开报告，显示执行机器、沙箱状态、文件路径权限和网络策略。这个开关只作用于当前会话；新会话默认不开启，想改默认值用设置项 `chat.agent.sandbox.enabled`。[VS Code 官方文档 · 开启沙箱并查看实际策略](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_turn-on-sandboxing-where-commands-run)

用之前先看执行端平台支不支持：目前 macOS、Linux 和 WSL2 上是 Preview，Windows 上还是 Experimental，macOS 要 15 及以上。组织也可能通过托管策略强制开启沙箱、锁住这个开关。[平台可用性](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_check-platform-availability) · [组织管理的沙箱](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_when-your-organization-manages-sandboxing)

如果下次测试跑到一半，Copilot 提示无法把报告写进共享目录，我会先查报告里这个路径的权限。只需要看这次的测试结果，把输出改到工作区里通常就够了。如果脚本只是要**读取**共享测试数据，界面提供路径授权时，可以只给它需要的目录加只读权限。[VS Code 官方文档 · 路径授权范围](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_choose-the-scope-of-a-path-approval)

---

## 写在最后

打开这个开关，Copilot 还是在原来的环境里跑命令，只是多了一层文件和网络上的限制。它主要管终端命令和子进程；出站网络默认是通的，Git 凭据也默认带在身上。下次打开之后，不妨跑一次 `/sandbox policy`，看一眼实际生效的规则。

**You can outsource your thinking, but you cannot outsource your understanding.**

---

## 官方参考

- [Sandbox Copilot agent sessions](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)
- [Manage approvals and permissions](https://code.visualstudio.com/docs/agents/run/approvals)
- [Visual Studio Code 1.141 发行说明](https://code.visualstudio.com/updates/v1_141#_sandboxing-in-the-copilot-agent-host)
- [Microsoft Learn · Get started with cloud flows](https://learn.microsoft.com/en-us/power-automate/get-started-with-cloud-flows#test-your-cloud-flow)

</div>

<!--lang-split-->

<div class="lang lang-en" markdown="1">

Recently I was using GitHub Copilot in VS Code on a Power Automate project. When I opened the permissions picker in the lower-left corner of the Copilot Chat panel on the left, I noticed one more toggle below the permission levels: **Sandboxing for terminal**.

![The Permissions menu in VS Code with the Sandboxing for terminal toggle](/img/copilot/vscode-copilot-sandbox-toggle.webp)

*Screenshot from the [VS Code 1.141 release notes](https://code.visualstudio.com/updates/v1_141#_sandboxing-in-the-copilot-agent-host) ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/us/))*

Seeing the name Sandbox, my first thought was: once it's on, does Copilot run its commands in a separate environment of its own?

No. The commands still run in the same execution environment, and you don't need to create a container. What changes is which files they can read and write, and which network destinations they can reach.

Sandboxed processes still run under your account on the machine where commands run. It isn't a virtual machine or a user-account boundary, and it doesn't replace endpoint security. [VS Code docs · Understand the sandbox boundary](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_understand-the-sandbox-boundary)

---

## What Happens When You Say "Run the Tests"?

Suppose I've just opened a project and ask Copilot to run `npm test`. That command starts the test script the project defines, and the script may in turn call the test framework to generate a coverage report. If the report is configured to go into a shared folder outside the workspace, who decides whether the script may write there?

**On the machine where commands run, the sandbox applies file and network access rules to terminal commands started by the agent and to their child processes.** A local session keeps using the local environment, and for a remote session the rules apply on the remote machine. Even if the script's file write never shows up on its own in the chat, the child process follows the same rules. If the shared folder is read-only in the current policy, the test can read the data there, and writing the report gets blocked. [VS Code docs · Understand the sandbox boundary](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_understand-the-sandbox-boundary)

That makes the **Assisted permissions** level next to the toggle easier to understand. It has a model assess which tool calls need your confirmation. You can approve `npm test` and the command still runs under the sandbox policy. Even with **Allow all** selected, a read-only folder in the sandbox stays read-only. When a command can't run inside the sandbox, the UI may also offer **Allow Outside Sandbox**, which lets that one operation run outside the sandbox. If you approve it for the whole session, later terminal commands are no longer restricted by the sandbox. [VS Code docs · Sandbox agent commands](https://code.visualstudio.com/docs/agents/run/approvals#_sandbox-agent-commands) · [VS Code docs · Approval and fallback behavior](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_control-approval-and-fallback-behavior)

---

## Where the Toggle Misleads You

**"With the sandbox on, Copilot can only touch the current project and has no network."** The working directory is writable by default, and some developer-tool directories and caches are accessible by default too. **Outbound network access is allowed by default**; only local-network access is off by default. If a task needs restricted network access, you can turn outbound access off, or set which domains it can reach. Even with only specific domains allowed, what a command can do on that service still depends on which credentials it can get hold of, and on what those credentials are allowed to do there. Sandboxed processes can still use your Git credentials and your GitHub CLI sign-in by default. [File access](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_configure-file-system-access) · [Network access](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_configure-network-access) · [Git credentials](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_control-git-credentials)

**"The terminal is restricted, so every tool follows the same rules."** Besides the terminal and its child processes, this sandbox can also cover MCP servers and language servers managed for the session. Other tools may have their own permission checks. When I look at a specific action, I first check whether Copilot used a terminal command, a built-in tool, or a connection to an external service. This toggle only applies to Copilot sessions. Claude and Codex sessions each have their own sandbox configuration. [VS Code docs · Understand the sandbox boundary](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_understand-the-sandbox-boundary) · [VS Code docs · Sandboxing by harness](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_sandboxing-by-harness)

**"Clicking Test inside the sandbox only simulates the email."** Back to the flow in that Power Automate project from the start. What the sandbox can govern here is the request sent to the cloud. VS Code's outbound and domain rules apply to both terminal commands and the integrated browser in the sandboxed session. Once the cloud accepts the request, the flow runs by its own configuration and connection permissions. If it contains Outlook's **Send an email (V2)**, a real email goes out. When I debug a flow like this, I change the recipient to my own test mailbox first. [VS Code docs · Network access](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_configure-network-access) · [Microsoft Learn · Test your cloud flow](https://learn.microsoft.com/en-us/power-automate/get-started-with-cloud-flows#test-your-cloud-flow)

---

## Turning It On and Checking What Took Effect

Open the permissions picker under the Copilot Chat input box, turn on **Sandboxing for terminal**, then type `/sandbox policy` in the **chat input**. VS Code opens a report in the editor showing the machine where commands run, the sandbox state, file path permissions, and the network policy. The toggle only affects the current session; new sessions start with sandboxing off, and the `chat.agent.sandbox.enabled` setting changes that default. [VS Code docs · Turn on sandboxing where commands run](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_turn-on-sandboxing-where-commands-run)

Before you rely on it, check whether the platform running your commands is supported. Right now the capability is in Preview on macOS, Linux, and WSL2, and still Experimental on Windows. macOS needs version 15 or later. Your organization may also use managed settings to require sandboxing and lock the toggle. [Check platform availability](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_check-platform-availability) · [When your organization manages sandboxing](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_when-your-organization-manages-sandboxing)

The next time Copilot reports halfway through a test that it can't write the report to the shared folder, I'll check that path's permissions in the report first. If I only need to see this test run's output, moving the output into the workspace is usually enough. If the script only needs to **read** shared test data, and the UI offers a path approval, grant read-only access to just the folder it needs. [VS Code docs · Choose the scope of a path approval](https://code.visualstudio.com/docs/agents/run/agent-sandboxing#_choose-the-scope-of-a-path-approval)

---

## Closing Thoughts

With the sandbox on, Copilot still runs commands in the same environment. It just adds a layer of file and network restrictions. It mainly covers terminal commands and their child processes. Outbound network access is on by default, and so is access to your Git credentials. The next time you turn it on, run `/sandbox policy` and look at the rules that are actually in effect.

**You can outsource your thinking, but you cannot outsource your understanding.**

---

## Official References

- [Sandbox Copilot agent sessions](https://code.visualstudio.com/docs/agents/run/agent-sandboxing)
- [Manage approvals and permissions](https://code.visualstudio.com/docs/agents/run/approvals)
- [Visual Studio Code 1.141 release notes](https://code.visualstudio.com/updates/v1_141#_sandboxing-in-the-copilot-agent-host)
- [Microsoft Learn · Get started with cloud flows](https://learn.microsoft.com/en-us/power-automate/get-started-with-cloud-flows#test-your-cloud-flow)

</div>
<!--en-sync: c4ef4d8a1f40-->
