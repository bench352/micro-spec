# micro-spec

An opinionated **software development skill** that generates human-reviewable ~~slop~~ spec and reviewable code.

## Optimized for human readability

A human can only read so many lines of code before they go "LGTM" on a PR without figuring out what it does. Now it's worse: AI agent can easily write thousands of lines in minutes.

`micro-spec` solves that by telling your AI agent to keep each task small, so small that you can probably **review the code yourself and verify the underlying logic** before it ships. It does that in two ways:

- Limiting the size of the spec document being generated
- Limiting the size of the code being generated (inspired by Google's [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html) approach)

And it does more than just give the AI agent a word/line count. `micro-spec` comes with opinionated suggestions on how the AI agent should write a spec that makes the human understand what's going on, adopting ideas from leading frameworks like the [C4 model](https://c4model.com/) and [Simplified Technical English](https://asd-ste100.org/).

## Works for a single task, a user story, as well as the whole project from start to finish, in your own project or someone else's

`micro-spec` is designed to **work on tasks of any scale**. Whether you want to use it within a team where you only work on part of the code, or you want to build a new project from scratch, `micro-spec` has you covered, and it respects your team's conventions without forcing a new structure.

## ~~Battery~~ Software development lifecycle included

Yes, `micro-spec` comes with the lifecycle you can use right away for a fresh project if you're too lazy to choose one yourself. It is designed to let you **scaffold everything you need to get the development started**, then you'll iterate on it. The development lifecycle is as follows:

```mermaid
flowchart LR
    bootstrap --> skeleton[walking skeleton]
    skeleton --> spec[spec a change]
    spec --> gate{approve?}
    gate -->|yes| build[work / afk]
    gate -->|no| spec
    build --> review[review]
    review --> spec
```

Your project always starts with a [**walking skeleton**](https://wiki.c2.com/?WalkingSkeleton) (the smallest end-to-end implementation of your project as a proof of concept), then each **change** (one feature-sized unit of work split into tasks) runs the development cycle. Learn more about how it works in [Getting started](#getting-started-with-micro-spec) below.

## Get `micro-spec` for your AI harness

```bash
npx skills add bench352/micro-spec
```

Requires [gh-cli](https://cli.github.com/) with [stack-pr plugin](https://github.com/github/gh-stack).

---

## Getting started with `micro-spec`

Prompt the AI agent based on what you're working on:

### Working on a simple task

Use `plan` mode to let your agent present its implementation plan right in the reply, just like the "Plan" mode in most agentic coding tools. For example:

```
plan implementation for <a task/goal you are trying to complete>
```

The AI agent starts implementing it after you approve the plan.

### Working on a new user story or feature

Use `new change` mode to turn the story into a folder containing the specification in a `README.md` plus bite-sized task files:

```
use micro-spec to spec this story: <story link or paste>
```

After you are happy with the specification, tell your AI agent how much you want it to work on its own:

```
work on <change>              # One task per turn
afk on <change>               # All tasks within one turn*
resolve review on <change>    # You/someone else comments on the PRs and the AI agent resolves them on the corresponding branch
```

*`afk` mode lets your AI agent implement all the tasks in the change in order as [stacked PRs](https://docs.github.com/en/pull-requests/get-started/about-stacked-prs). It stops when there's real blockers that prevent it from implementing further.

### Starting a new project from scratch

```
bootstrap this project: <describe your idea here, no matter how clear or vague it is>
```

After AI agent finishes discussing the bootstrap with you, you can start your project in any way you like above. Or, if you are feeling the ***vibe*** and you want AI agent to reach the finish line on its own:

```
vibe
```
