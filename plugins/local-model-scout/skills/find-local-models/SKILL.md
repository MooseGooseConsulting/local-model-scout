---
name: find-local-models
description: Finds newer, better or faster models for hardware someone owns, finds the engine that serves each one there, and records how in a shared recipe. Use when asked what to run on a GPU or machine, whether a new model works on it, to find an engine or recipe for a model, to run a search or "scout" pass for a machine, to serve a model from a recipe, or to check whether recipes are out of date.
---

# Find local models

**Find a recipe somebody already got running on this hardware. Run it exactly as they wrote it. Stop there.**

People who build engines for a card publish the command that works best on it. That command is the answer. Your job is to find the right one for the best current model, run it, and write down how it went. Don't design your own setup, combine flags from different places, or tune.

Change something only when the published command won't start or doesn't do what the machine is for. Make the smallest change that fixes that, and write down what and why.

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
5. [The recipe](references/5-find-the-recipe.md): who already runs this model on this hardware? Clone their repo and read it.
6. [Compare and fit](references/6-compare-and-fit.md): checkpoint, quant, KV and memory for each option, side by side. How many sessions really fit? Then choose.
7. [Check the sources](references/7-check-sources.md): is each piece what it claims to be today?
8. [Write it down](references/8-write-it-down.md): the comparison, the recipe, the pull request.
9. [Run it](references/use-a-recipe.md), as published, if you can reach the machine.

## What goes wrong

- **Tinkering.** If you're choosing flags, you've left the job. Go back to the published command.
- **Skimming.** Reading search results, summaries or matching lines and calling it reading the repo.
- **Packing steps together.** One search that asks for new models that fit in 64 GB with good benchmarks and an engine finds none of them well. Search for one thing at a time.
- **Working from memory.** Models, forks and patches change weekly. If you didn't read it today, look it up.

Follow leads and debug as you like. When you leave the steps, write down what you found.
