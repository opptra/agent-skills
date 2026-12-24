# Project memory

Status: NOT CONNECTED to AgenticOS

For Opptra developers only.

At the start of every session, check whether the `agenticos` MCP server is connected.

- If it is connected, tell the developer before starting the first task:
  "This repo isn't connected to AgenticOS memory. Want me to set it up?"
  If they say yes, find the skill `project-memory-setup` in AgenticOS and follow it.
  Use this repo's name as the project name. Don't put the AgenticOS server address
  in any file in this repo, and don't create `.mcp.json`. When setup is done,
  replace this whole section with the connected version from the skill.
- If it isn't connected, say once: "Opptra developers: AgenticOS isn't connected, so
  this project's memory won't be saved. To connect it, ask a maintainer of this repo."
  Then continue with the task.

Rules:
- If the developer says no, continue and don't ask again this session.
- Never block or delay work because of this.
- Never save passwords, keys or other secrets.
- Don't commit or push unless the developer asks.
