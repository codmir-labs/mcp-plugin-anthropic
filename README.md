# This plugin moved

Codmir's plugins for Claude live in [codmir-labs/mcp](https://github.com/codmir-labs/mcp) now. The plugin that was called `codmir-connector` here is called `codmir` there.

**You have it installed:** in Claude Code, run `/plugin marketplace update codmir` once and start Claude Code again. The plugin then has its new name, and Claude may ask you to sign in to Codmir again. If you still see the old name after that, also in the Claude app, uninstall it and follow the next step.

**You are new here:** in Claude Code, run

```
/plugin marketplace add codmir-labs/mcp
/plugin install codmir@codmir
```

In the Claude app, add the marketplace `codmir-labs/mcp` under Customize, Plugins.

Please open issues and pull requests in [codmir-labs/mcp](https://github.com/codmir-labs/mcp).

Licence: Apache-2.0
