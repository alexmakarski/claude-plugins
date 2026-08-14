# Alex Makarski's Claude Code plugins

One marketplace for all of my open-source Claude Code tools. Add it once, install any of them.

```
/plugin marketplace add alexmakarski/claude-plugins
/plugin install <name>@alexmakarski
```

## Plugins

| Install | What it does | Repo |
| --- | --- | --- |
| `seal@alexmakarski` | Multi-phase audit method that finds the vital few things that matter and backs them with verified evidence. | [seal-method](https://github.com/alexmakarski/seal-method) |
| `orca@alexmakarski` | Multi-phase operational diagnostics: Map, Measure, Prioritize, Implement. | [orca-method](https://github.com/alexmakarski/orca-method) |
| `bear@alexmakarski` | Buyer Environment Analysis & Repositioning. Diagnoses why business development stopped working. | [bear-method](https://github.com/alexmakarski/bear-method) |
| `via-negativa@alexmakarski` | Systems audit by subtraction before addition. Three depths plus an isolated red-team critic. | [via-negativa-method](https://github.com/alexmakarski/via-negativa-method) |
| `critic-gauntlet@alexmakarski` | Adversarial multi-model architecture critic. Four AI models argue against your proposal, then synthesize. | [critic-gauntlet](https://github.com/alexmakarski/critic-gauntlet) |
| `waterfall-lint@alexmakarski` | Sequential multi-critic QA loop that scrubs a finished artifact until critics run dry. Sibling of critic-gauntlet: verdict vs scrub. | [waterfall-lint](https://github.com/alexmakarski/waterfall-lint) |

## How it works

Each plugin lives in its own repository and can be installed directly from there. This marketplace is just a single front door that points at all of them, so you do not have to add six separate marketplaces. Updates to any plugin flow through automatically from its source repo.

## Example

```
/plugin marketplace add alexmakarski/claude-plugins
/plugin install critic-gauntlet@alexmakarski
/plugin install bear@alexmakarski
```

## License

Each plugin is MIT licensed in its own repository.
