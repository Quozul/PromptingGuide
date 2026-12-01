<div align="center">

# Prompting Guide

**How I prompt AI**

[![AI:0 ZERO](https://img.shields.io/badge/AI-ZERO-grey?style=flat&logoSize=auto&labelColor=13171f)](https://0rwx.com)
[![GitHub License](https://img.shields.io/github/license/Quozul/PromptingGuide)](./LICENSE)

</div>

## What This Is

This is the rules I try to follow when prompting an AI.
Writing a prompt by hand is better than vibe-prompting.
I like to keep prompts short.
For now, this is mostly a draft.

## Rules For Humans

> Those are the rules humans should follow when writing a prompt.

- Keep the context short.
- If the dumbest model can understand your prompt, this is a good prompt.
- If your instructions say "Do X, but not Y." and Y is a subset of X, you probably need to rephrase.
- A good prompt is hand written, short and maintainable.
- Tell the agent what to do, not what to not do.
  - If you ask a model to not do something, it'll probably think about it, and not do it. If you didn't mention it at all, it won't think about it, and not do it either. Let's save some tokens. If it does it anyways, and you can't phrase it in a positive way, then that's the only moment you're allowed to prohibit it.
- Your prompt must be about one single task with a clear finish lane. Split it into clear steps or tasks. (may be applicable to agents as well if using a "manager" agent)
- Reduce token costs by using a large model as the manager and smaller models to actually write the code. The output tokens are what's expensive.
- Do not explain the why to smaller models, it distracts them and fills up their context.
- This readme explains the why because it is intended to be read by humans (or highly capable AI)
- If you have the hardware to, run local AI model to do what uses the most amount of output tokens: writing the actual code.
- Never give examples in your prompts.

### How To Write AGENTS.md

- Write your prompt by hand always, then as soon as you notice a repeated pattern, start your AGENTS.md.
- If your agent makes repeated mistakes, your AGENTS.md is the issue.
- You may briefly describe the tech stack, mainly to tell the agent what tools it must use.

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

_Some of my above instructions don't follow the instructions itself._

> [!NOTE]
> This repository was fully hand written by a human.
> Vibe-prompting has limited interest.
> Though due to the nature of this repository, AI agents may have read it at some point.
