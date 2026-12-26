---
layout:     post
title:      把浏览器交给 GitHub Copilot：Power Automate 实战
subtitle:   视频之外：它做不好什么，要留意什么，防线设在哪
title-en:
subtitle-en:
date:       2026-12-26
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

如果我想通过 Power Automate 搭建一个 License 到期提醒流程，能不能直接把需求交给 GitHub Copilot，让它进入 Power Automate 的管理界面，完成流程的配置、运行和验证？

这次我录制了一段实际操作视频：左侧是 VS Code 中的 GitHub Copilot，右侧是内置浏览器里已经登录的 Power Automate 页面。它做成了什么，看视频就够了。这篇文章只写视频没有展开的三件事：它现在做不好什么，实测中要留意什么，把已登录的应用交给它之前，防线应该设在哪几层。

---

<iframe
  src="//player.bilibili.com/player.html?bvid=BV1e5SEzJEQv&cid=44795430858&p=1"
  width="100%"
  height="500"
  frameborder="0"
  allowfullscreen
  title="用 GitHub Copilot 操作内置浏览器搭建 Power Automate 流程">
</iframe>

---

## 一、视频里用的是哪一个功能？

视频里我说的 computer use、browser use 是泛指。这次实际用到的，是 VS Code 的内置浏览器和它自带的 Browser Tools，默认开启，不需要另外安装浏览器 MCP Server。

Agent 自己打开的页面运行在隔离的临时会话里，没有登录状态。像 Power Automate 这样需要登录的页面，要自己先在内置浏览器里登录，再点工具栏的 **Share with Agent** 确认共享。视频右上角的 Sharing with Agent 标识，说明这个页面正在共享。[VS Code 官方文档 · 让 Agent 打开页面](https://code.visualstudio.com/docs/agents/run/browser-tools#_let-the-agent-open-a-page) · [VS Code 官方文档 · 分享已有页面](https://code.visualstudio.com/docs/agents/run/browser-tools#_share-an-existing-page)

名字相近的另外两个功能，这次都没有用到。**Browser Use**（Preview）操作的是电脑上的 Chrome 或 Edge；**Computer Use**（VS Code 里是实验性功能）操作的是桌面应用。[Browser Use 指南](https://code.visualstudio.com/updates/v1_147/#_let-agents-use-your-browser-with-browser-use-preview) · [Computer Use 指南](https://code.visualstudio.com/docs/agents/run/tools#_control-desktop-applications)

## 二、哪些事它现在做不好？

- 登录得你来。HTTP Basic 认证的账号密码，Agent 不能替你提交。它能发现你开着还没共享的标签页，并发来共享请求；在 Autopilot 模式下，这类请求会被自动拒绝。[VS Code 官方文档 · 分享已有页面](https://code.visualstudio.com/docs/agents/run/browser-tools#_share-an-existing-page) · [VS Code 官方文档 · Agent 发起的共享请求](https://code.visualstudio.com/docs/debugtest/integrated-browser#_agent-initiated-share-requests)
- 界面一变，它就可能出错。它可能选错控件、把文字输错位置，动态页面和复杂流程尤其容易卡住；页面状态或时序变了，结果可能不同，任务也可能做不完。[GitHub 文档 · 限制与风险](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/browser-use#limitations-and-risks)
- 做没做完，默认由它自己判断。Autopilot 默认靠 Agent 自己发出完成信号，VS Code 的安全指南也写明，Agent 声明任务完成，不是它满足需求的证明。实验性的 `chat.autopilot.advanced.enabled` 可以让另一个模型按你的原始请求检查进度。[VS Code 官方文档 · Autopilot 模式](https://code.visualstudio.com/docs/agents/run/approvals#_autopilot-mode) · [VS Code 官方文档 · 审批与检查](https://code.visualstudio.com/docs/agents/run/security#_approvals-and-review)
- 它的验证不能当回归测试。浏览器工具提供的是一次会话里的交互式验证；要在 CI 里稳定重复、防止回归，检查得写成 Playwright 或其他自动化测试，放进仓库。[VS Code 官方文档 · 写有效的浏览器 Prompt](https://code.visualstudio.com/docs/agents/run/browser-tools#_write-effective-browser-prompts)
- 桌面应用只能靠 Computer Use，限制也最多。它在 VS Code 里还是实验性功能，本地会话只支持 macOS 和 Windows，不支持 Linux 和远程主机。它能操作工作区之外的应用，开始之前先把含敏感信息的窗口关掉。[VS Code 官方文档 · 控制桌面应用](https://code.visualstudio.com/docs/agents/run/tools#_control-desktop-applications) · [VS Code 官方文档 · 保护凭据和外部服务](https://code.visualstudio.com/docs/agents/run/security#_protect-credentials-and-external-services)
- 能用接口的事，别用界面。GitHub 的建议是：API、MCP、终端命令或浏览器工具能直接完成的事，优先用这些工具，它们给出的信息更结构化，结果也更可预测。网页应用交给浏览器工具，桌面应用才留给 Computer Use。[GitHub 文档 · Computer Use](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/computer-use)

## 三、实测中要留意的地方

- 花的时间比视频长。聊天窗口里的计时最长到 45 分钟，视频剪成了一分半。
- 过程中多次出错。画面里出现过 Browser action failed 和 Main pass failed，还有一次 Fusion 的模型路由失败，它换了个模型接着做。
- 页面提示成功，不等于业务通过。那次运行提示 Your flow ran successfully.，Run summary 里写的却是候选 0、发送 0、错误 0，发邮件的分支根本没有跑到。测试数据要能命中每一个分支，结果要到运行记录里逐步核对。
- 有些步骤还要人来。中间有一次导入，是 Copilot 提问、我来操作，再把结果贴回给它。
- 写在指令里的约束只是指引。视频里我的指令只有两行，能生效是因为测试邮箱、测试工作簿这些边界在之前的对话里已经定好。VS Code 文档说得很直接：给模型的指引不是强制边界。“不要发给真实客户”这句话，要配合测试账号和应用权限才靠得住。[VS Code 官方文档 · 按任务限制访问](https://code.visualstudio.com/docs/agents/run/security#_limit-access-for-the-task)
- 共享出去的页面内容会成为模型的上下文。GitHub 的提醒是：只共享那些你愿意把可见内容提供给 Copilot 的网站和任务。[GitHub 文档 · 限制与风险](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/browser-use#limitations-and-risks)
- 仓库外的改动不会出现在 diff 里。它在 Power Automate 里新建了一个流程，这类改动要到应用里单独检查；停止请求也不会撤销已经完成的操作。[VS Code 官方文档 · 审批与检查](https://code.visualstudio.com/docs/agents/run/security#_approvals-and-review) · [VS Code 官方文档 · 应对意外行为](https://code.visualstudio.com/docs/agents/run/security#_respond-to-unexpected-behavior)

## 四、防线设在哪几层？

| 防线 | 管什么 | 怎么设 |
| --- | --- | --- |
| 页面共享 | Agent 能看到哪些已登录的页面 | 每个页面单独确认，只共享任务需要的；用完再点一次 **Share with Agent**，立即撤销 |
| 会话隔离 | Agent 自己打开的页面 | 默认是隔离的临时会话；不受信任的工作区一律用临时存储 |
| 权限级别 | 哪些操作要先问你 | 视频里用的是 Assisted permissions，由模型判断；`chat.permissions.assisted.instructions` 可以指定必须先问的操作 |
| 沙箱 | 终端命令能读写哪些文件、访问哪些地址 | 视频里它读不了 Downloads 里的 Outlook 测试包，就是这一层在起作用 |
| 应用权限 | 登录身份和连接器凭据能做什么 | 用只有所需权限的凭据；Power Automate 的连接器可以由管理员用数据策略限制 |
| 管理策略 | 这些功能能不能用、能访问哪些域名 | `BrowserChatTools` 策略可以关闭浏览器工具；网络过滤策略对内置浏览器同样生效 |
| 云端沙箱 | Computer Use 会不会碰本机的应用和文件 | 云会话里的 Computer Use（Preview）在托管沙箱里运行，不访问你电脑上的应用和文件 |
{: style="word-break:normal; overflow-wrap:anywhere" }

表中各层的依据：[VS Code 官方文档 · 分享已有页面](https://code.visualstudio.com/docs/agents/run/browser-tools#_share-an-existing-page) · [VS Code 官方文档 · 会话存储](https://code.visualstudio.com/docs/debugtest/integrated-browser#_session-storage) · [VS Code 官方文档 · 权限级别](https://code.visualstudio.com/docs/agents/run/approvals#_permission-levels) · [VS Code 官方文档 · 保护凭据和外部服务](https://code.visualstudio.com/docs/agents/run/security#_protect-credentials-and-external-services) · [Microsoft Learn · 数据策略](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention) · [VS Code 官方文档 · Agent 工具集成策略](https://code.visualstudio.com/docs/enterprise/manage-ai-settings#_control-agent-tool-integrations) · [VS Code 官方文档 · 网络过滤策略](https://code.visualstudio.com/docs/enterprise/manage-ai-settings#_configure-agent-network-filtering) · [VS Code 官方文档 · 控制桌面应用](https://code.visualstudio.com/docs/agents/run/tools#_control-desktop-applications)。沙箱这一层的细节在上一篇[《打开 VS Code 里的 Copilot Sandbox，到底隔离了什么？》](/2026/12/13/github_copilot-sandbox/)里。

Assisted permissions 的审查由模型完成，它也会出错；`chat.permissions.assisted.instructions` 可以指定哪些操作必须先问，比如发送邮件、删除资源、启用定时，但它同样是指引，不是硬性检查。审批时优先选 Allow Once 或 In this Session，含敏感信息或能做高影响操作的应用不要选 Always allow。提示变少，不代表操作更安全。[VS Code 官方文档 · 自定义 Assisted permissions](https://code.visualstudio.com/docs/agents/run/approvals#_customize-assisted-permissions) · [VS Code 官方文档 · 审批与检查](https://code.visualstudio.com/docs/agents/run/security#_approvals-and-review) · [GitHub 文档 · Computer Use](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/computer-use)

网页内容还可能诱导 Agent 做计划外的事。出现确认提示时，核对它实际要点哪里、填什么，不要只看它的解释。由网页内容引起的后续请求，不要只因为网页这么写就批准。出现意外操作时先停下请求，再到应用里检查已经发生的改动。[VS Code 官方文档 · 应对意外行为](https://code.visualstudio.com/docs/agents/run/security#_respond-to-unexpected-behavior)

## 写在最后

视频里我只写了两行指令，是因为测试邮箱、测试数据和验收要求在之前的对话里都已经定好。换一个新会话，我会先备齐这三样，再共享页面。Agent 进入应用之后，判断做没做对，仍然是开发者的事。

**You can outsource your thinking, but you cannot outsource your understanding.**

---

## 官方参考

- [Use browser tools with agents](https://code.visualstudio.com/docs/agents/run/browser-tools)
- [Integrated browser](https://code.visualstudio.com/docs/debugtest/integrated-browser)
- [Manage approvals and permissions](https://code.visualstudio.com/docs/agents/run/approvals)
- [Secure development with AI in VS Code](https://code.visualstudio.com/docs/agents/run/security)
- [Use tools with agents](https://code.visualstudio.com/docs/agents/run/tools)
- [Manage AI settings in enterprise environments](https://code.visualstudio.com/docs/enterprise/manage-ai-settings)
- [About browser use in GitHub Copilot](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/browser-use)
- [About computer use in GitHub Copilot](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/computer-use)
- [Microsoft Learn · Data policies](https://learn.microsoft.com/en-us/power-platform/admin/wp-data-loss-prevention)
