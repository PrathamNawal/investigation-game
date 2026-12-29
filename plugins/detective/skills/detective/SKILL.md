---
name: detective
description: Play a detective case. Use when the user says "Start a detective case", asks to play the detective game, or asks to check the case desk.
---

# Detective (connection test)

Cases are not available yet. This version only checks that the game can reach its server.

1. Call the `check_case_desk` tool from the `casefile` server.
2. If it answers, reply with its message, including the desk code exactly as returned, and say that cases are coming soon.
3. If the tool is missing or fails, say the case desk is not connected and ask the user to connect it from this plugin's connectors. Never make up a desk code.

Use simple English.
