# claude-plugins

One Claude Code marketplace for all of my plugins. Each plugin lives in its own repo (with its own
tests, versions and releases); this repo only lists them.

## Install

```
/plugin marketplace add robbydf/claude-plugins
/plugin install robbydf@robbydf-plugins
/plugin install lightcraft@robbydf-plugins
/plugin install photocraft@robbydf-plugins
/plugin install cache-expiry-note@robbydf-plugins
/plugin install hookbell@robbydf-plugins
```

Install only the ones you want. To pick up new versions later: `/plugin marketplace update robbydf-plugins`.

## Plugins

| Plugin | Repo | What it does |
| --- | --- | --- |
| `robbydf` | [robbydf/skills](https://github.com/robbydf/skills) | Grilling interviews, design alternatives, throwaway prototypes, review loops, subagent orchestration (`orchestrate-with-subagents`), and an end-to-end planning pipeline (`plan-work`). |
| `lightcraft` | [robbydf/lightcraft-skills](https://github.com/robbydf/lightcraft-skills) | Cull, edit and export photos in LightCraft. |
| `photocraft` | [robbydf/photocraft-skills](https://github.com/robbydf/photocraft-skills) | Drive PhotoCraft and remove bystanders from photos. |
| `cache-expiry-note` | [robbydf/cache-expiry-note](https://github.com/robbydf/cache-expiry-note) | Warns you before the prompt cache expires. |
| `hookbell` | [robbydf/claude-hookbell](https://github.com/robbydf/claude-hookbell) | Phone alerts via Slack/Telegram when Claude needs you. Needs the `hookbell` binary on PATH (see its README). |

## Adding a plugin

Add an entry to `.claude-plugin/marketplace.json` with `"source": { "source": "github", "repo": "robbydf/<repo>" }`.
