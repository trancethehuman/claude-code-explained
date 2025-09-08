# Claude Code, explained in plain English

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

Like many developers who prefer single-minded focus over multi-tasking and retro-feel of the terminal, you may find more joy in vibe coding using Claude Code than IDE coding agents like Cursor, where you'll be reading code that is centered on screen and prompting in the side panel

### Plan mode

A common way to use Claude Code is to put it into plan mode (read-only, so it doesn't write any code), review the plan, then tell it to write code.

### Sub-agents

Once you're familiar with basic Claude Code usage, you can look into creating sub-agents, which helps separate the context of the task at hand from the main agent loop for better performance overall! You can view sub-agents as employees of the main agent, with their own responsibilities (or personalities, as Anthropic coined), and are made to tackle very specific tasks (like QA, architectural planning, refactoring based on a new version of the docs, or anything you can think of) Sub-agents can start by either you prompting it to, or at the discretion of the main agent

## How to use Claude Code to learn vibe coding

Learning vibe-coding is different from learning how to code - you don't necessarily have to learn the syntax of what you're writing. Instead, you focus on what you want the end state to be. Anthropic had added Explanatory and Learning output styles recently, which helps folks who are new to vibe-coding understand what Claude Code is doing.

## Using Claude Code (beginner)

Getting started with Claude Code is straightforward. This section covers the basics of setting up your environment, understanding the interface, and performing your first coding tasks with Claude Code assistance.

_[Content placeholder - Add step-by-step beginner tutorial, setup instructions, and basic usage examples]_

## Automate things with Claude Code (intermediate)

Once you're comfortable with the basics, you can start automating repetitive coding tasks, generating boilerplate code, and creating custom workflows. This section explores intermediate techniques for maximizing productivity.

_[Content placeholder - Add automation examples, workflow configurations, and intermediate techniques]_

## Claude Code as part of your agentic product (advanced)

For advanced users and product teams, Claude Code can be integrated into larger systems and workflows. This section covers API usage, custom integrations, and building agentic applications that leverage Claude Code's capabilities.

_[Content placeholder - Add advanced integration examples, API documentation, and agentic product development guides]_

## Additional Resources

This section contains helpful links, documentation, community resources, and other materials to further your understanding and usage of Claude Code.

_[Content placeholder - Add links to official documentation, tutorials, community forums, GitHub repositories, and other relevant resources]_
