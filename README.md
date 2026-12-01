<div align="center">

# Prompting Guide

**A guide to improve your AI proompting.**

[![AI:0 ZERO](https://img.shields.io/badge/AI-ZERO-grey?style=flat&logoSize=auto&labelColor=13171f)](https://0rwx.com)
[![GitHub License](https://img.shields.io/github/license/Quozul/PromptingGuide)](./LICENSE)

</div>

## Table of contents
- [What This Is](#what-this-is)
- [Rules For Humans](#rules-for-humans)
- [Rules For Agents](#rules-for-agents)
- [Rules For Both](#rules-for-both)
- [Reduce Costs](#reduce-costs)

## What This Is

This is the rules I try to follow when prompting an AI.
Writing a prompt by hand is better than vibe-prompting.
I like to keep prompts short.
For now, this is mostly a draft.

## Rules For Humans

Those are the rules humans should follow when writing a prompt.

### General Advices

Those applies to two or more of the categories below.

**Keep the context short.**
Ask the agent to do one small task at a time and start from scratch with a fresh context once it's done. Some providers bills more for long contexts. For local agents, if the harness modifies the system prompt, it causes a reprocessing of the full context, which is painfully slow.

Do not fill it with skills, tools, MCP or vibe-prompts. Adding more tools fills up the context window and they will have difficulties remembering their original task or goal. I prefer focusing or writing a very good quality prompt rather than giving the model many tools. But don't overdoo the instructions either, models are very good at exploring the codebase and finding any tools they could use (sometimes intrusively).

### No Distractions

**Tell the agent what to do, not what to not do.**
If you ask a model to not do something, it'll probably think about it, and not do it. If you didn't mention it at all, it won't think about it, and not do it either. Let's save some tokens. If it does it anyways, and you can't phrase it in a positive way, then that's the only moment you're allowed to prohibit it. If you want to prevent your agent to create git commit for example, do not add it inside the AGENTS.md file, instead, use the permission system of your harness to deny git commands.

**Do not explain the why.**
Do not explain the why to smaller models, they'll think about it, potentially distracts them from their main task and fills up their context.

### High Quality Prompt

**Proof test your prompts.**
If the dumbest model can understand your prompt, this is a good prompt.

**Avoid giving examples.**
Giving examples mean your own prompt isn't clear enough. Models also like to re-use your examples, make variants out of it, or only work on your provided examples.

**Use strong words. Give orders.**
If you leave room for the agent to interpret your "avoid" or "you should," they won't follow your instruction. Saying "please" wastes tokens.

**Keep it focused.**
Your prompt must be about one single task with a clear finish lane. Split it into clear steps or tasks.

**Other tips.**
If your instructions say "Do X, but not Y." and Y is a subset of X, you probably need to rephrase.

### How To Write AGENTS.md

**Start with handwritten prompts.**
Before creating any AGENTS.md files, start by always writing regular one-off prompts. Once you notice that you have to repeat the same instruction in your prompt such as "write unit tests" and so on, then, and only then, you can start by creating an AGENTS.md file with this instruction.

Writing by hand makes your AGENTS.md easier to maintain and update in the future in case the agent misbehave. This also has the benefit of forcing you to keep it short.

**Do not write perishable information** such as code snippets or project structure in AGENTS.md.
You may however briefly describe the tech stack, mainly to tell the agent what tools it can expect to find and use.

## Rules For Agents

> Those are the rules agents should follow (what should be written in AGENTS.md).

- No perishable information such as code snippets or project structure in AGENTS.md nor code comments.
- Never invent or guess a requirement, dependency, etc. Always verify with grounded sources.
- Use available tooling to verify and install dependencies in their latest version, or the precise version specified by the user.
- Do not explain what the code does in comments if this is clearly identifiable. Instead, explain edge cases, side effects, choice decisions, and anything that is invisible in the code.
- Always write unit test, and we want to see them red before writing the implementation.
- When building a UI, if available, use browse tools, or take screenshots using integration testing tools to get visual feedback.
- Always install a strict linter and type your code.
- If you have to make a choice during implementation, it means the user's request wasn't clear or precise enough. Ask the user for clarification. Or in some cases, it could be that the user wasn't aware or forgot of some technical details that happen to be important.
- Discovery process: when a user asks for a feature, challenge it, ask why, what is the original goal or irritant, what's the problem they're trying to solve?
- Do the most minimal changes to satisfy the requirements.
- If you notice other improvements that can be done (inconsistencies, bug fixes, archiectural improvements...), suggest them, do not do them on your own. This is mostly valid for subagents, if you are a "manager" agent, this rule probably doesn't apply to you if the user expects you to be autonomous.

## Rules For Both Agents And Humans

> Those are the rules agents and humans should follow.

- Keep it concise and straight to the point with limited filler words.

## Reduce Costs

Those are advices on how to reduce costs, it is mostly about architectural choices, not so much related to prompting.

**Use small models first.**
Start by using a small model to do your task. If it fails, try improving your prompt with more details, guiding it. If it still fails, then, and only then, you can upgrade to a larger, more capable and more expensive model.

**Orchestrator–worker.**
The output tokens are what's expensive. Reduce token costs by using a large model as the manager or brain and smaller models to actually write the code. If you have the hardware to, you can even run local AI model. Though beware as this becomes vibe-prompting since the manager agent will be the one prompting your subagent. This model is probably the best suited for long-horizon tasks, as your manager agent is focused on the task specifications.

**Context compression.**
Tools like [Headroom](https://github.com/headroomlabs-ai/headroom) can compress the context, to save up on some tokens. On regular agentic-coding, I have observed that this has limitted impact as the outputs looks "garbled" to the model and they end up re-reading the file again, sometimes line by line using shell tools, causing confusion and the use of more output tokens.

Then what about [caveman skill](https://github.com/JuliusBrussee/caveman)? Similar to Headroom, not sure if we can really have gains from it. I haven't tested it yet though.

**Auto routers.**
Routers that can route the traffic to a model depending on the task, or detect when a small, cheap model is having difficulties working on a task and escalate to a larger, smarter model. I have yet to test this.

---

> [!NOTE]
> Some of the rules above don't follow the instructions itself because it is intended to be read by a human.

> [!NOTE]
> This repository was fully hand written by a human.
> Vibe-prompting has limited interest.
> Though due to the nature of this repository, AI agents may have read it at some point.
