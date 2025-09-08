# Claude Code, explained in plain English

<div align="left">
<figure style="margin:0">
<img src="public/claude_code_logo.jpg" alt="Claude Code Logo" width="600" />
</figure>
</div>

> [!NOTE]
> We codified our learnings from [teaching 200+ AI builders on Maven](https://maven.com/agent-lab/agent-engineering-bootcamp) into this guide

This guide is written by builders, for builders.

## Table of Contents

- [Claude Code, explained in plain English](#claude-code-explained-in-plain-english)
  - [Table of Contents](#table-of-contents)
  - [What is Claude Code](#what-is-claude-code)
  - [How it works](#how-it-works)
  - [How people are using it](#how-people-are-using-it)
    - [Plan mode](#plan-mode)
    - [Sub-agents](#sub-agents)
  - [How to use Claude Code to learn vibe coding](#how-to-use-claude-code-to-learn-vibe-coding)
  - [Using Claude Code (beginner)](#using-claude-code-beginner)
    - [Exploring a codebase](#exploring-a-codebase)
    - [Building features](#building-features)
  - [Automate things with Claude Code (intermediate)](#automate-things-with-claude-code-intermediate)
  - [Claude Code as part of your agentic product (advanced)](#claude-code-as-part-of-your-agentic-product-advanced)
  - [Additional Resources](#additional-resources)

---

## What is Claude Code

Claude Code is a coding agent in the form of a command line interface program.

There are two ways to use it:

- As a tool (Interactive Mode)
- As part of your software/product stack (Claude Code SDK)

You can use it to write code, plan and architect softwares, and more. We'll get into use cases later in this guide.

## How it works

As a tool, Claude Code lets you run a coding agent powered by the latest LLMs from Anthropic. We can all agree that it is the best implementation of a coding agent using Anthropic models to date (compared to more mature products like Cursor, GitHub Copilot and Windsurf)

The agent is given several built-in tools to read files and directories, search the web, and more. It relies heavily on planning before executing / writing code (using an appropriately named tool called "ToDo"). If you're not sure what an agent is, [read up on the popular ReAct pattern](https://arxiv.org/abs/2210.03629)!

Everything underneath the agent is powered by LLMs (at the time of writing, `sonnet` and `opus` models)

Here's the fun part: as an SDK, Claude Code runs headlessly (i.e without an interface) and can be deployed in any sandbox environment (GitHub Actions, E2B, EC2, Vercel Sandbox, Daytona, etc..) It can also run locally on your computer as an automation tool. Many startups are using it this way as part of their agentic products rather than buildig a custom LLM loop.

## How people are using it

If you're using it locally on your machine, in the terminal, you're in "Interactive" mode.

<div align="left">
<figure style="margin:0">
<img src="public/splash.png" alt="Claude Code interactive mode" width="360" />
<figcaption><small><em>Interactive mode in Claude Code</em></small></figcaption>
</figure>
</div>

Like many developers who prefer single-minded focus over multi-tasking and retro-feel of the terminal, you may find more joy in vibe coding using Claude Code than IDE coding agents like Cursor, where you'll be reading code that is centered on screen and prompting in the side panel

### Plan mode

A common way to use Claude Code is to put it into plan mode (read-only, so it doesn't write any code), review the plan, then tell it to write code.

<div align="left">
<figure style="margin:0">
<img src="public/plan_mode.png" alt="Plan mode, which does not allow Claude Code to write to files" width="360" />
<figcaption><small><em>Plan mode in Claude Code</em></small></figcaption>
</figure>
</div>

### Sub-agents

Once you're familiar with basic Claude Code usage, you can look into creating sub-agents, which helps separate the context of the task at hand from the main agent loop for better performance overall! You can view sub-agents as employees of the main agent, with their own responsibilities (or personalities, as Anthropic coined), and are made to tackle very specific tasks (like QA, architectural planning, refactoring based on a new version of the docs, or anything you can think of) Sub-agents can start by either you prompting it to, or at the discretion of the main agent.

## How to use Claude Code to learn vibe coding

Learning vibe-coding is different from learning how to code - you don't necessarily have to learn the syntax of what you're writing. Instead, you focus on what you want the end state to be.

Embracing vibe-coding means your main goal is to accomplish the task at hand without learning how to code. This requires a different mindset, which in turns make one special mode in Claude Code more valuable than the other.

Anthropic had added Explanatory and Learning output styles recently, which helps folks who are new to vibe-coding understand what Claude Code is doing. Although there are two modes, I recommend you only use Explanatory mode when vibe-coding. Using Learning mode means Claude Code will require you to fill in the blanks for code it writes so that you can learn code, which is not the goal here. On the other hand, Explanatory mode lets Claude write code and explain that code in plain English while not slowing you down.

## Using Claude Code (beginner)

### Exploring a codebase

If you're working in an existing codebase, start by asking Claude Code to give you a general understanding of it. Ask for specific things that you're interested in; I usually ask for a simple explanation of how user data flows through an application (e.g Claude would answer with something like "User inputs their credentials through a login page in Next.js, which connects to Clerk for authorization"). Keep asking Claude Code until you get a good sense of where the entrypoint to the codebase is, and how data flows end-to-end.

Another trick is to ask Claude for an architectural diagram. Just say, "draw me a diagram of this project showing data flow". I like to add "data flow" just so I can read it left-to-right, or top-down instead of UML or services diagrams.

### Building features

Before telling Claude to build your feature, depending on the size of it, ask Claude to plan first! Press Shift + Tab to enter read-only plan-mode, then describe the feature in the chatbox. Once the plan is generated, make sure to read it carefully before approving. Depending on your level of experience, you might not know entirely all the steps that Claude Code is planning on doing, so you should ask it to clarify those items.

<div align="left">
<figure style="margin:0 0 32px 0">
<img src="public/plan_mode_1.png" alt="Plan mode, which does not allow Claude Code to write to files" width="360" />
<figcaption><small><em>To enter plan-mode, press Shift + Tab</em></small></figcaption>
</figure>
</div>

</br>

<div align="left">
<figure style="margin:0">
<img src="public/plan_mode_2.png" alt="Plan mode, which does not allow Claude Code to write to files" width="360" />
<figcaption><small><em>Now you can review the plan, decide whether to accept or ask more questions</em></small></figcaption>
</figure>
</div>

## Automate things with Claude Code (intermediate)

Coming Soon!

## Claude Code as part of your agentic product (advanced)

Coming Soon!

## Additional Resources

Coming Soon!
