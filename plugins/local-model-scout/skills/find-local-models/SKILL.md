---
name: find-local-models
description: Finds newer, better or faster models for hardware someone owns, finds the engine that serves each one there, and records how in a shared recipe. Use when asked what to run on a GPU or machine, whether a new model works on it, to find an engine or recipe for a model, to run a search or "scout" pass for a machine, to serve a model from a recipe, or to check whether recipes are out of date.
---

# Find local models

Start from a machine. End with a recipe another agent can use without repeating your search.

The recipes live in a git repo, not in this skill's folder. If you're already in a checkout of `local-model-scout`, use it. Otherwise clone `https://github.com/MooseGooseConsulting/local-model-scout` and work there. The repo is public, so it doesn't say how to reach anyone's machine. Get that from the person asking, or their own notes.

## Pick the job

- **Search for something better:** the steps below.
- **Serve a model from a recipe:** [references/use-a-recipe.md](references/use-a-recipe.md)
- **Check whether recipes are out of date:** [references/keep-current.md](references/keep-current.md)

## A search pass

Do these in order. Open each file when you reach that step. Each step uses what the last one found, so finish one before starting the next. Inside a step, do independent work at the same time, like searching several models at once.

1. [Look back](references/1-look-back.md): what is this machine, and what's been tried on it?
2. [New models](references/2-new-models.md): what's come out?
3. [Benchmarks](references/3-benchmarks.md): how good are they?
4. [Shortlist](references/4-shortlist.md): which are worth an engine search, and why?
5. [Engines](references/5-engines.md): what serves them on this hardware?
6. [Check the sources](references/6-check-sources.md): is each piece what it claims to be today?
7. [Write it down](references/7-write-it-down.md): the recipe, the machine page, the pull request.
8. [Tune it](references/8-tune-it.md): get the most out of the whole machine. Needs access to it.

## Two things that go wrong

- **Packing steps together.** One search that asks for new models that fit in 64 GB with good benchmarks and an engine finds none of them well. Search for one thing at a time.
- **Working from memory.** Models, forks and patches change weekly. If you didn't read it today, look it up.

Follow leads and debug as you like. When you leave the steps, write down what you found.
