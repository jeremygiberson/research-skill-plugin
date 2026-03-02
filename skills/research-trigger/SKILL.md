---
name: research-trigger
description: Use when the user asks to research, investigate, or figure out something about their codebase or a technical topic. Triggers on phrases like "research ...", "investigate ...", "figure out how ...", "look into ...", "dig into ...", "find out how ...", or "understand how ...". Launches the /research-codebase command workflow for thorough, structured research.
---

# Research Trigger

The user is asking you to research or investigate a topic. You MUST use the `/research-codebase` command to handle this request.

## When This Applies

The user said something like:
- "Research how X works"
- "Investigate the Y system"
- "Figure out how Z is implemented"
- "Look into the authentication flow"
- "Dig into the database layer"
- "Find out how the API handles errors"
- "I need to understand how X connects to Y"

## What To Do

1. Acknowledge the user's research question briefly.
2. Invoke the `/research-codebase` command using the Skill tool with `skill: "research-codebase"`.
3. Follow the research-codebase workflow exactly as defined — it will handle decomposition, sub-agent dispatch, synthesis, and document generation.

## Important

- Do NOT attempt to answer the research question yourself inline.
- Do NOT skip the structured research workflow in favor of a quick answer.
- The `/research-codebase` command produces a thorough, documented research artifact — that is the expected output.
- If the user's request also involves web research, the research-codebase workflow already supports that via the web-search-researcher agent.
