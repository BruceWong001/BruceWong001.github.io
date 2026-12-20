---
layout:     post
title:      把实现交给 AI，谁来定义「做对了」？
subtitle:
title-en:   "When AI Writes the Code, Who Decides What 'Correct' Means?"
subtitle-en:
date:       2026-12-19
author:     Bruce Wong
header-img: img/IMG_1406.webp
catalog: true
tags:
    - Agile
    - 随笔
    - AI
    - AI Coding
---

<div class="lang lang-zh" markdown="1">

最近和几位资深开发者聊 AI Coding，大家反复提到几件事。强模型用着顺手，Token 也花得快。换个便宜的模型，有时候改来改去还是做不到预期。代码写完，请 AI 再审一轮，最后自己看时，心里还是没底。

聊完之后，我发现我们很容易把 AI 接进原来的工作方式。开头给一句需求，中间等它把活干完，最后由人看一大段 diff。代码出来得更快了，开发者要做的判断却常常挤到了最后。

我想调整的是人参与的时机。**把一段实现交给 AI 之前，开发者得先想清楚这一步要做什么，什么结果算做对。** 接下来才好决定用哪个模型，以及结果该怎么检查。

![开发者的判断放在哪一步](/img/AI/ai_coding_done_right/where-judgment-sits.svg)

---

## 一、可以请 AI 帮忙分析，需求得自己理解

有时候，我想用最强的模型，是因为任务确实难。有时候，我只是想省掉自己分析需求的工夫。丢给 AI 一句描述，让它读仓库、补全业务规则、写代码，再把测试也补齐。强模型能把整套东西做得很像样，我也很容易把它补上的规则，当成团队早就确认过的决定。

碰到陌生的遗留系统，我愿意用强模型从代码、文档和历史改动里找出约束，再把依据拿来核对。接下来最花脑力的一步，我得自己走一遍。用户究竟要什么，为什么选这条规则，哪个边界还需要找业务方确认？把这一步也交出去，就等于让模型替团队定义「什么结果算做对」。代码和测试都交回来的时候，我只能边看边猜它做了哪些决定。

---

## 二、生成省下的时间，可能花在了 Review 上

如果 AI 几分钟写完代码，接下来我却得花一个下午读 diff，弄清楚它对需求做了哪些假设，再要求它重写，那么「几分钟写完」只说明生成快。团队原本能提前确认的业务决定，此刻要从已经写好的实现里一条条找出来。改动越大，找到之后要重看、重测的地方也越多。

想确认这一点，我会一起看模型花了多少钱、工程师投了多少工时，以及从需求澄清到 PR 合并用了多久。Review 里也可以细看时间花在了哪里。判断接口边界、数据一致性和维护成本，本来就是工程师的工作。如果大半时间都用来确认 AI 按哪套业务规则写的，这些规则就值得在实现前先谈清楚。

---

## 三、两次 AI Review，可能沿用同一个错误前提

我会继续请 AI 做 Code Review。它可以帮我找漏掉的分支、指出值得检查的异常路径。换一个模型也可能发现第一轮没有看到的问题。

模型根据我们给它的代码和上下文生成判断。缺少一条业务规则时，两个模型可能都从同一段代码里推断出同一个错误前提，给出措辞不同、结论一致的审查意见。我会把这类意见当成线索，先查它引用的规则是不是团队确认过的。碰到能写成断言的行为，我会跑一条有明确预期的用例，看程序实际做了什么。

---

## 四、用 TDD 定好验收标准，再选模型做实现

和 AI 结对时，我会按测试驱动开发（TDD）的顺序，先根据需求写出关键用例的输入、预期结果和断言。跑一次测试，确认它因为预期的行为尚未实现而失败，然后把实现交给 AI。测试通过以后，按需要重构，再处理下一条规则。

拿客户导入来说，确认邮箱只在租户内唯一以后，先预置一条属于租户 A 的记录，再用相同邮箱向租户 B 导入。我写两条断言，一条检查导入结果为「新增一条」，另一条检查数据库里确实多了一条属于租户 B 的记录。实现如果用了全局去重，用例就会抓到它。

**对范围明确、能写成验收测试的改动，TDD 可以显著降低我对强模型的依赖。** 断言是人把业务想明白以后写下来的，这部分工夫比换一个更强的模型更要紧。团队已经确定业务规则和验收条件，模型接手的就是一段有明确目标的实现。给它相关代码和能跑的用例，先用成本较低的模型试。断言失败时，模型有具体的输入、预期值和实际结果可用来定位问题。上下文给够了，还是卡在复杂的实现上，再为这一段换强模型。

验收时跑一遍用例，由断言判断结果。测试数据和运行条件可控，CI 下次还能做同一项检查。**实现通过断言就可以了，我 Review 的是断言。** AI 写的代码，我不再逐行读。读代码只能靠推，断言跑一下就有结果。Review 断言时，先看场景选得对不对，再看断言有没有抓住业务真正关心的结果。发现预期需要改，就把规则拿回来讨论。

我认为这是趋势：能写成断言的东西越来越多，逐行读 AI 生成的代码，越来越不值得花时间。涉及设计取舍、兼容性或用例之外的行为，断言暂时覆盖不到，我仍会看相应的实现。

---

## 写在最后

现在如果要把一项功能交给 AI，我会先挑一条最容易被误解的业务规则，找该做决定的人把它说清楚。还在探索，就请 AI 帮忙做个原型供大家讨论。预期已经定了，我就先把第一条断言写下来，再把能跑的用例交给模型。

**You can outsource your thinking, but you cannot outsource your understanding.**

---

</div>

<!--lang-split-->

<div class="lang lang-en" markdown="1">

I've been talking about AI coding with a few senior developers lately, and the same few things keep coming up. The strong models are smooth to work with, and they go through tokens fast. Switch to a cheaper model, and sometimes it goes back and forth with changes and still doesn't do what you expected. Once the code is written, you have AI review it one more round, and when you look at it yourself at the end, you still don't feel sure of it.

After those conversations, I noticed how easily we fit AI into the way we already worked. A one-line requirement at the start, a wait while it does the work, and a person reading a long diff at the end. The code comes out faster, but the judgment developers need to make often gets squeezed to the end.

I want to adjust when the human gets involved. **Before handing a piece of implementation to AI, a developer first has to think through what this step is meant to do and what result counts as right.** After that, it's easier to decide which model to use and how to check the result.

![Where the developer's judgment happens](/img/AI/ai_coding_done_right/where-judgment-sits-en.svg)

---

## AI Can Help with the Analysis, but You Have to Understand the Requirements Yourself

Sometimes I want to use the most capable model because the task really is hard. Sometimes I just want to save myself the work of analyzing the requirements. I give AI a one-line description and let it read the repository, fill in the business rules, write the code, and add the tests as well. A strong model can make the whole package come out looking quite good, and it's easy for me to take the rules it filled in for decisions the team had confirmed long ago.

On an unfamiliar legacy system, I'm willing to use a strong model to find the constraints in the code, the docs, and the change history, and then check the evidence it hands back. The next step takes the most brainpower, and I have to go through it myself. What does the user actually want? Why this rule? Which boundary still needs the business side to confirm? Handing over this step too is the same as letting the model define 'what result counts as right' for the team. By the time the code and tests come back, I can only guess, as I read, which decisions it made.

---

## The Time Saved on Generation May Go into Review

If AI writes the code in a few minutes and I then have to spend an afternoon reading the diff to work out what it assumed about the requirements, and then ask it to rewrite, 'written in a few minutes' only shows that generation was fast. Business decisions the team could have confirmed earlier now have to be found one by one in an implementation that is already written. The larger the change, the more there is to re-review and re-test once they're found.

To see whether that is happening, I look together at how much the model cost, how many hours the engineers put in, and how long it took to get from clarifying the requirements to merging the PR. Inside the review, I can also look closely at where the time went. Judging interface boundaries, data consistency, and maintenance cost is an engineer's job in the first place. If most of the time goes to confirming which set of business rules the AI wrote against, those rules are worth talking through before implementation.

---

## Two AI Reviews May Share the Same Wrong Premise

I'll keep asking AI to do code review. It can help me find branches that were missed and point out exception paths worth checking. A different model may also catch problems the first round didn't see.

A model forms its judgments from the code and context we give it. When a business rule is missing, both models may infer the same wrong premise from the same code and give review comments that differ in wording but agree in conclusion. I treat comments like these as leads and first check whether the rule they cite is one the team confirmed. For behavior that can be written as an assertion, I run a test case with a clear expected result and see what the program actually does.

---

## Set the Acceptance Criteria with TDD, Then Pick a Model to Implement

When I pair with AI, I follow the order of test-driven development (TDD). From the requirements, I first write down the inputs, expected results, and assertions for the key test cases. I run the tests once to confirm that they fail because the expected behavior isn't implemented yet, and then I hand the implementation to AI. Once the tests pass, I refactor as needed and move on to the next rule.

Take customer import. Once it's confirmed that an email address only has to be unique within a tenant, I first set up a record that belongs to tenant A, then import the same email address into tenant B. I write two assertions: one checks that the import result is 'one added', and the other checks that the database really has one more record belonging to tenant B. If the implementation deduplicates globally, the test case catches it.

**For a change with a clear scope that can be written as acceptance tests, TDD can greatly reduce how much I depend on strong models.** A person thinks the business through and writes it down as assertions. That work matters more than switching to a stronger model. The team has already settled the business rules and acceptance conditions. The model takes over an implementation that has a clear goal. I give it the relevant code and test cases it can run, and try a lower-cost model first. When an assertion fails, the model has the specific input, expected value, and actual result to use in locating the problem. If it has enough context and is still stuck on a complicated piece of the implementation, I switch to a strong model for that part.

At acceptance time, I run the test cases and let the assertions judge the results. The test data and run conditions are under control, and CI can run the same check again next time. **An implementation that passes the assertions is enough. I review the assertions.** I no longer read the AI's code line by line. Reading code only lets me infer what it does. An assertion gives a result as soon as it runs. When I review the assertions, I check first whether the scenarios were chosen well, then whether the assertions capture the results the business actually cares about. If an expectation turns out to need changing, I take the rule back for discussion.

I think this is the trend: more and more of what we want can be written as assertions, and reading AI-generated code line by line is less and less worth the time. For design trade-offs, compatibility, or behavior outside the test cases, which assertions don't cover yet, I still look at the relevant implementation.

---

## Closing Thoughts

Now, when I'm about to hand a feature to AI, I first pick the business rule that is easiest to misread and get the person who owns the decision to spell it out. If we're still exploring, I ask AI to put together a prototype for everyone to discuss. Once the expectations are set, I start by writing the first assertion, and then hand the model test cases it can run.

**You can outsource your thinking, but you cannot outsource your understanding.**

---

</div>
<!--en-sync: e3743a5df901-->
