# Research Desk Agent

A personal AI research agent that shows every step live, asks before it searches or saves, and remembers past research. Built with AI assistance (Claude).

It is one self-contained file, `index.html`, with no build step and no API key.

## What it does

- **Live steps.** Each memory check, web search and calculation appears as it happens, with the reason for it and what it found.
- **Approval first.** By default it asks before searching the web or saving a fact, and you can edit the wording before allowing it. Deleting a fact always needs your approval.
- **Memory.** Finished research is saved automatically and checked before each new question. You can search, add and delete what it remembers.
- **Cited answers.** Claims link to the pages the search returned, and each answer ends with how sure it is and what it could not confirm.
- **Stop and resume.** Finished steps are kept if you stop, reload or hit a usage limit.

## How to run it

The agent runs as a Claude artifact, because it uses Claude's built-in features for AI calls, web search and private storage. Opened from GitHub, GitHub Pages or your own computer, the page loads but research is switched off.

To run your own copy, ask Claude to publish `index.html` as an artifact with these capabilities:

```json
{"sample": {"webSearch": true}, "db": {}, "user": {}, "downloads": {}}
```

Research uses the Claude account of whoever has the page open.

**Do not add an API key to this file.** Anyone who can see the page or the repository could copy it.

## How it works

1. The page checks memory for anything related to the question.
2. Claude picks one next action from a fixed list of tools and returns it as JSON.
3. The page runs that action, pausing for approval where needed, and records the result.
4. Steps 2 and 3 repeat until Claude has enough or reaches the limit: 4, 7 or 11 steps.
5. Claude writes the answer using only the numbered sources that were collected.

| Tool | Permission |
|---|---|
| Search the web | Asks first, can be changed |
| Save a fact | Asks first, can be changed |
| Delete a fact | Always asks |
| Check memory, calculate, ask you a question | Runs by itself |

## Safety

- Text from the web, memory and Claude is escaped before it is shown, and only web links are clickable.
- Citations to sources that do not exist are removed.
- Web text cannot pose as one of the agent's own steps.
- A search containing words from your saved facts that were not in your question always asks first.
- The step limit holds even when a reply is malformed.

## Known limits

- A web page can still contain false information that reaches an answer, and saved answers can influence later research.
- The agent can match a claim to the wrong source. Open the source for anything important.
- The memory check on searches covers saved facts, not everything in past research.
- Testing so far used simulated Claude replies, not an independent security audit.
