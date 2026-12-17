# Infinite Possibility Engine

A skill for asking an AI: *"is there another way to do this?"*

Most evaluations check whether an answer is right. This one does not. It asks what else could have been done — and follows each alternative until it diverges from the path you actually took.

> Local optimum at every step does not mean global optimum.

## What it does

Give it three things:

1. **Goal** — what the project is trying to be
2. **Steps taken** — how you got here
3. **Current node** — what this step is doing right now

It then asks three questions, each one aimed at the whole project rather than this step:

- If you did this differently, which later steps would change?
- This step is optimal now — does it lock out options later?
- Step back: is there a route that avoids this cost entirely?

## The rule that makes it work

Saying "you could use B instead" is not an answer. Every alternative must be pushed forward a few steps until it reaches a **divergence point** — the step where its outcome stops matching the original path. Alternatives that never reach one are dropped.

## Output format

```
Alternative: <one line>
Path: step 1 ... → step 2 ... → step 3 ...
Divergence: step N, where it stops matching the original
After divergence: which is better, and at what cost
Downstream: what else this change breaks or unlocks
Spin-off: <a sub-project this reveals, or none>
```

## Usage

Copy `SKILL.md` into your skills directory (`.workbuddy-ai/skills/`, `~/.claude/skills/`, etc.), or paste it into a chat as a system prompt.

See [`examples/nanogpt.md`](examples/nanogpt.md) for a full run.

## What it is not

- It does not score or grade. Judging right/wrong turns it into a rubric, and rubrics reward the path already taken.
- It does not pick for you. It produces a second opinion; you still decide.
- If a node genuinely has no alternative, it says so instead of inventing one.

---

# 无限可能性引擎

一个让 AI 拷问项目的 skill：**还有没有别的做法？**

大多数评估测的是"对不对"。这个不测。它只问"还能怎么做"——并且把每条替代方案一直推到它和你实际走的路分开的那一步。

> 每一步的最优，不等于全局的最优。

## 它做什么

给它三样：

1. **目标** —— 这个项目想做成什么
2. **已走的步骤** —— 怎么走到这一步的
3. **当前节点** —— 这一步现在是怎么做的

然后问三个问题，每一问都冲着全局，不许停在局部：

- 换个做法，后面哪几步会变？
- 这一步现在最优，会不会锁死后面的选项？
- 退一步看，有没有一条路能绕开现在这个代价？

## 让它成立的那条规矩

光说"可以改成 B"不算方案。每条替代做法必须往下推几步，走到一个**分叉点**——从这一步开始，它的结果和原方案不一样了。推不到分叉点的替代，直接删掉。

## 输出格式

```
替代做法：<一句话>
往下走：第 1 步 … → 第 2 步 … → 第 3 步 …
分叉点：第 N 步，从这里开始和原方案不一样
分叉之后：谁更优，代价是什么
下游影响：这条改动会改掉后面什么
可拆出来的子项目：<如果有，没有就写"无">
```

## 怎么用

把 `SKILL.md` 放进你的 skills 目录（`.workbuddy-ai/skills/`、`~/.claude/skills/` 之类），或者直接当 system prompt 贴进对话。

完整跑一遍的例子见 [`examples/nanogpt.md`](examples/nanogpt.md)。

## 它不是什么

- 不打分。评对错就变成判卷了，而判卷只会奖励已经走过的那条路。
- 不替你做决定。它出的是第二份答案，拍板的还是你。
- 如果这个节点真的没有别的路，它会直说，不硬凑。
