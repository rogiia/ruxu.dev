---
layout: article.njk
title: "Build a Basic AI Agent From Scratch: Skills"
subtitle: ""
category: ai
image: ""
date: 2026-11-30
tags:
  - post
  - article
  - ai
  - agents
---

Previous parts of *Build a Basic AI Agent From Scratch*:
- [Basic Agent](https://www.ruxu.dev/articles/ai/build-a-basic-ai-agent/)
- [Tools](https://www.ruxu.dev/articles/ai/build-an-ai-agent-with-tools/)
- [Long Task Planning](https://www.ruxu.dev/articles/ai/build-an-ai-agent-planning/)
- [Human in the Loop & Security](https://www.ruxu.dev/articles/ai/build-an-ai-agent-human-in-the-loop-security/)
- [Security II](https://www.ruxu.dev/articles/ai/build-an-ai-agent-security-2/)
- [Security III](https://www.ruxu.dev/articles/ai/build-an-ai-agent-security-3/)
- [Memory](https://www.ruxu.dev/articles/ai/build-an-ai-agent-memory/)
- [Session Management](https://www.ruxu.dev/articles/ai/build-an-ai-agent-sessions/)
- [Session Management II](https://www.ruxu.dev/articles/ai/build-an-ai-agent-sessions-2/)
- [Agents and Sub-agents](https://www.ruxu.dev/articles/ai/build-an-ai-agent-agents-subagents/)

> You can find and clone this code in this blog series' <a href="https://github.com/rogiia/basic-agent-harness" target="_blank">GitHub repo</a>, in the `agent-skills/` directory.

In the [previous part](https://www.ruxu.dev/articles/ai/build-an-ai-agent-agents-subagents/) we gave our harness specialist agents. We could switch to a different agent or delegate part of a task to a sub-agent with its own context.

But suppose we just want our general agent to write release notes in a consistent format. Setting up a new agent or tool for this purpose is overkill. Instead, we only need to define a short set of instructions that the agent can look up when it's time to write the notes. We call this a **skill**.

## What Is a Skill?

A **Skill** is a set of instructions that give an agent useful information about how to perform a task. Those instructions are similar to the instructions we already give the agent in the system prompt. The difference between a skill and the system prompt is that the skill is not always loaded in the agent's context. Skills usually describe tasks that the agent will only need to perform a small percentage of the time, so having those instructions always loaded into context might be wasteful.

Even if the instructions for the skill are not loaded into it's context, the list of all skills that the agent is. This way, the agent knows at all times all the skills it has access to, with their descriptions. And it can decide at any point to load the full instructions for a skill into its contexts if it feels like it needs them. It's important to note that the most important aspect for the success of skills in an agent is having a good description. If the agent doesn't know what a skill is for or doesn't understand its purpose, it might not load it when it needs to.

## Defining and Discovering Skills

Each skill will live in a directory with a `SKILL.md` file. Let's add a personal skill that turns meeting notes into decisions and action items:

```text
~/.agent-harness/skills/
  meeting-summary/
    SKILL.md
```

```markdown
---
name: meeting-summary
description: Summarize meeting notes into decisions and action items.
---

Separate decisions from open questions. For each action item, list the owner
and due date if provided. Otherwise, mark them as unspecified.
```

This new file looks very similar to the `SOUL.md` files from the previous chapter, and we reuse their frontmatter parser. 

At startup, `discover_skills()` loads bundled skills first, then skills under `~/.agent-harness/skills/`, and finally project skills if we pass `--skills-dir`. If we have skill collisions by name, a later valid definition with the same name wins. That lets a project substitute its own specific instructions for a skill, without changing the default instructions.

The loader checks that the name is a lowercase slug matching the directory, the description is one printable line, and the instructions aren't empty. It also caps the catalog at 32 skills and each file at 16 KiB. Skills are read into a registry at startup, so to update a skill after an edit, we have to restart the agent.

## Loading a Skill

The registry builds one tool schema, `load_skill`. Its description contains the catalog, and the `name` argument is an enum of registered names. The model doesn't need to know where the skill lives, the tool just loads it. The lookup is just a dictionary read:

```python
def load(self, name: str) -> str:
    skill = self._skills.get(name)
    if skill is None:
        return f"Unknown skill '{name}'. Use a name from the skill catalog."
    return f"Skill: {skill.name}\n\n{skill.instructions}"
```

Suppose we ask, “Use the test-plan skill to draft a test plan for this change.” The model sees that `test-plan` matches and can call `load_skill` with `{"name": "test-plan"}`. The harness validates the call, looks up the Markdown in the registry, and returns it in a `<skill_content>` block. The next model request contains that tool result, so the agent can use the workflow to answer the original question.

The skills tool has to be in the active agent's registry to use skills. If an agent has an explicit tool allowlist, that list must contain `load_skill`. Sub-agents share the startup catalog, but get the tool only if their own allowlist permits it. A CLI `--tools` list that omits `load_skill` disables it for both the main agent and its children.

## Security Considerations

While loading a skill is a read-only action, a loaded skill can lead the model to propose a write or a shell command, which might be harmful. Of course, the shell command will still go through the same checks as any other tool call, so no additional attack surface is created. For example, a release-notes skill can't grant additional permissions to publish a release. Still, that doesn't make arbitrary skills inherently safe. Their text is meant to steer the model, so install only workflows you trust and review a project's skills before opting in.

Another possible security pitfall would be to put secrets in skills. Know that the skill's content will be loaded into the model's context and, once loaded, the instructions will end up in saved session transcripts.

## Let's Test It!

From the harness repository, list the installed skills without starting Docker or calling the model:

```bash
uv run agent-skills/agent.py --list-skills
```

The bundled catalog contains `decision-record`, `release-notes`, and `test-plan`. If you created `meeting-summary`, it should appear as a user skill. To include a trusted project catalog, use `--skills-dir .skills` with the same `<name>/SKILL.md` layout.

Now start the harness and ask it for a test plan:

```text
$ uv run agent-skills/agent.py
You: \skills
You: Use the test-plan skill to draft a test plan for session renaming.
     Renaming must preserve the session ID and transcript. Blank titles
     must be rejected. Don't edit any files or run the tests.
```

Look for a `load_skill` call in the tool trace. The resulting plan should check that a valid title persists, that the session ID and transcript stay the same, and that a blank title is rejected without changing the existing title.

## What You've Built

We can now add new optional instructions to make our agent able to do new things without having to have the instructions always loaded into context. The model sees only the skill names and descriptions until it asks for the full instructions. We need to know when to use skills and when to use agents and subagents: **use a skill to change how the current agent approaches a task that is not the primary task it always does. Create an agent or subagent when the task you want to improve is the main task of the agent or is a task that is best delegated our of the main agent's context.**

## What's next?

In the next chapter, we will add to our agent harness an MCP client. MCP stands for Model Context Protocol. It will allow our agent to discover new tools, skills, agents and data sources without having them directly installed into our agent. MCP will allow our agent to be able to connect to applications like calendars, email, messaging applications, etc. This will expand incredibly the possibilities and usefulness of our agent without much effort from our part. 
