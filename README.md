# Local model scout

New models come out every week. Whether one runs well on your hardware depends on engines, forks, patches and converted weights that change just as often. This is a skill that lets an agent work that out, and a set of recipes so the next agent doesn't start over.

Give it a machine. It looks at what's been tried there, finds newer models and the engines that serve them, and writes a recipe: which weights, which pieces from which repos, how to build it, how to serve it, what was run, and what broke.

## Recipes

- [2x Intel Arc Pro B70](recipes/2x-arc-pro-b70/README.md)
- [RTX 5090](recipes/rtx-5090/README.md)

## Use it

**Claude Code**
```
claude plugin marketplace add MooseGooseConsulting/local-model-scout
claude plugin install local-model-scout@local-model-scout
```
Then ask: *"Run a search pass for my two Arc B70s"*, or *"What's the best way to serve Qwen4 on this machine?"*

**Codex and others:** clone the repo and start the agent inside it. The skill is linked at `.agents/skills/`.

Search works best with [Exa](https://exa.ai) connected. Without it, the agent uses its own web search.

## Add a recipe

Send a pull request with one file per model, in a folder named for the hardware. Failed attempts are welcome, since they save someone else the evening. Leave out hostnames, addresses and keys.

MIT licensed.
