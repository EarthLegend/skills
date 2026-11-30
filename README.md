# skills

Legend agent skills and plugins for geospatial search over satellite and aerial imagery. This repository is a Claude plugin marketplace named `legend`.

## Plugins

| Plugin | What it does |
|---|---|
| [`legend-geo`](plugins/legend-geo) | Connects Claude to the Legend Geo server, which searches, views, classifies and checks places on Earth from imagery embeddings, and adds the skills that use it. |

Each plugin's README lists its skills, and covers what it needs, what it costs and its limits. Release notes are in [CHANGELOG.md](CHANGELOG.md).

## Install

**Claude Code:**

```
claude plugin marketplace add EarthLegend/skills
claude plugin install legend-geo@legend
```

To update later, run `claude plugin marketplace update legend`, then `claude plugin update legend-geo@legend`.

Installed it before the rename, as `lgnd-geo@lgnd`? Remove that first with `claude plugin uninstall lgnd-geo@lgnd` and `claude plugin marketplace remove lgnd`, then install as above.

**claude.ai and Claude Desktop:** go to Customize → Plugins → Add marketplace, add `EarthLegend/skills`, then install the plugin you want.

**Other agents:** each plugin's `.mcp.json` names its MCP server, and its `skills/*/SKILL.md` files are plain instructions. Add the server to your agent's MCP configuration and give the agent the skill.

## Layout

```
.claude-plugin/marketplace.json   the marketplace: one entry per plugin
plugins/<plugin>/                 one installable plugin: its manifest, MCP server, README and skills
CHANGELOG.md                      one entry per release
```

`plugins/`, `marketplace.json` and the changelog entries are published from Legend's source repository. Each release replaces them, so edits made to them here would be lost.

To report a problem, open an issue with the plugin and its version, the question you asked, and what came back.

## License

[MIT](LICENSE)
