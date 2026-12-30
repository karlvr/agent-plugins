# Agent plugins

A plugin marketplace for Claude Code and Codex. Each plugin is in its own repository. This repository contains only the catalog.

| Plugin | Description |
|---|---|
| [connascence](https://github.com/karlvr/connascence) | Judge and reduce the coupling between code components with the connascence taxonomy. |

## Add the marketplace

### Claude Code

```
/plugin marketplace add karlvr/agent-plugins
```

Then install a plugin with `/plugin install <plugin>@karlvr`, or select it in `/plugin`.

### Codex

```
codex plugin marketplace add karlvr/agent-plugins
```

Then open `/plugins` in Codex and install a plugin.

### Other agents

Each plugin repository also works with the [skills CLI](https://skills.sh). See the README of the plugin.

## Updates

The plugins do not have version numbers. Each commit to a plugin repository is a new version of that plugin.

- **Claude Code:** Auto-update is off by default for marketplaces that Anthropic does not publish. To turn it on, run `/plugin`, open **Marketplaces**, select **karlvr**, and turn on auto-update. To update one plugin manually, run `claude plugin update <plugin>@karlvr`.
- **Codex:** Run `codex plugin marketplace upgrade karlvr`.

## Maintenance

Two catalog files list the plugins:

| Agent | Catalog file |
|---|---|
| Claude Code | `.claude-plugin/marketplace.json` |
| Codex | `.agents/plugins/marketplace.json` |

The two files must list the same plugins. When you add or remove a plugin, change both files.
