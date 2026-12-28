# This plugin moved

Codmir's plugins for Claude live in [codmir-labs/mcp](https://github.com/codmir-labs/mcp) now. The plugin that was called `codmir-connector` here is called `codmir` there.

**You have it installed:** in Claude Code, run `/plugin marketplace update codmir` once and start Claude Code again. The plugin then has its new name, also when Claude Code says that a plugin failed to update. Claude may ask you to sign in to Codmir again. If you still see the old name after that, run `/plugin marketplace remove codmir` and follow the next step. In the Claude app, remove the old plugin first.

**You are new here:** in Claude Code, run

```
/plugin marketplace add codmir-labs/mcp
/plugin install codmir@codmir
```

In the Claude app, add the marketplace `codmir-labs/mcp` under Customize, Plugins.

Please open issues and pull requests in [codmir-labs/mcp](https://github.com/codmir-labs/mcp).

Licence: Apache-2.0
