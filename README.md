# investigation-game

A detective game you play by chatting with Claude.

**Status:** early test with three cases. The first reply can take about a minute while the server wakes up.

## Try it

1. Open https://claude.ai/customize/plugins on the web or desktop app.
2. Choose **Add**, then **Add marketplace**, and enter `prathamnawal/investigation-game`.
3. Add the **Detective** plugin, connect **casefile**, and tap **Start playing**. There is no password.
4. In a new chat, say `Start a detective case` (or `Start detective case 2`).

Later, in any new chat, say `Continue my case`. To keep your progress if you reconnect or switch apps,
ask for a `recovery code`.

Without the plugin, add `https://detective-server-eywb.onrender.com/mcp` as a custom connector.

In Claude Code:

```
/plugin marketplace add prathamnawal/investigation-game
/plugin install detective@investigation-game
```
