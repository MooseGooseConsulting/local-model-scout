# Brief: find-local-models

Why this skill is shaped the way it is. For whoever edits it, not for the agent using it.

**Kind:** workflow. **Shape:** questions first, then steps in order, with ways back.
**Job:** given a machine and what it's for, find a setup somebody already proved on similar hardware, run it as they wrote it, test it, and record it.
**Not for:** hosted models, training, fine-tuning, writing an engine.

## What an expert does that a novice skips
1. Asks what the machine is for before searching, and lets that decide what to compare and how to test.
2. Looks at what's newly released before thinking about hardware or engines.
3. Searches for one thing at a time.
4. Reads the repo, including launch scripts, and not only search results.
5. Works out whether it fits before downloading.
6. Opens the test behind the number that decides the pick.
7. Runs it unchanged first.

## Decisions, 2026-12-21
- **Rewritten, not patched.** The first version took 13 edits in one evening, one for each problem as it came up. It ended up with one evening's models, cards and context lengths built in.
- **No model, engine or card names in the skill.** They go stale, and they steer the search. They belong in the recipes.
- **No default job.** One machine's requirement had been copied onto every machine. Needs now come from step 1.
- **Every number has a label saying where it came from.** Agents had been presenting authors' claims as recommendations.
- **Ends with a run.** Searching alone kept producing tables of things nobody had tried.
- **A claim that decides the pick gets checked.** One published "262K-token" test turned out to be about 143K tokens, and it had already changed a recommendation.
- **Memory formula in its own file,** read only when the engine and the author give nothing better.
- **No tuning step, no search scripts.** Both were tried or proposed, and turned down.

## Tested
See the bottom of this file. Add a dated line for each test.
