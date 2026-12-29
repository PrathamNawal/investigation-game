# investigation-game

A detective game you play by chatting with Claude.

**Status:** early test with three cases. The first reply can take about a minute while the server wakes up.

## Try it

1. Open https://claude.ai/customize/plugins on the web or desktop app.
2. Choose **Add**, then **Add marketplace**, and enter `prathamnawal/investigation-game`.
3. Add the **Detective** plugin. Connect its **casefile** connector if asked.
4. Start a new chat and say `Start a detective case` (or `Start detective case 2`).

A working setup opens a case with its story and a board of people, places and records.

In Claude Code:

```
/plugin marketplace add prathamnawal/investigation-game
/plugin install detective@investigation-game
```
