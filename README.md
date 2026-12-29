# investigation-game

A detective game you play by chatting with Claude.

**Status:** connection test. There are no cases yet.

## Try it

1. Open https://claude.ai/customize/plugins on the web or desktop app.
2. Choose **Add**, then **Add marketplace**, and enter `prathamnawal/investigation-game`.
3. Add the **Detective** plugin. Connect its **casefile** connector if asked.
4. Start a new chat and say `Start a detective case`.

A working setup replies with a six-character desk code.

In Claude Code:

```
/plugin marketplace add prathamnawal/investigation-game
/plugin install detective@investigation-game
```
