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

## Decisions, 2026-12-23
- **One skill for this job.** Two older ones covered the same ground, so the useful parts moved here: search by release date and check what a fine-tune was built on (step 2), match the number format to the chip (step 5), get sampling, template and thinking settings right before judging a model (step 6), and a rough speed limit (memory.md). Left out: home-made test prompts, sweeps over settings, ranking models by our own runs, and finding models by searching Hugging Face.
- **Step 1 checks what's really running.** A page once recommended a new setup for a machine that already had that model in use, chosen after a comparison nobody had looked for.

## Tested
Add a dated line for each test.

- **2026-12-21, an unrelated job:** choosing a setup to transcribe long meetings with several speakers on a 16 GB Mac mini, with no access to the machine. It followed steps 1 to 5 and 7 in order and skipped 6 for the right reason. The table's columns came from the job. It cloned 18 repos and listed how much of each it read. It nearly picked a setup that silently stops partway through long recordings, and found that in the issues. Gaps it reported, now fixed: setups made of several models, no fallback when nobody can answer, templates that only suited language models, short-clip scores, and output that stops early. Not re-run since.
- **2026-12-22, a named model on a real machine:** getting one model running on two graphics cards for coding agents. It followed steps 1, 4, 5, 6 and 7, and skipped 2 and 3 as the table says. It ran the author's command, tested it, found that a recorded failure was a mistake in the check, and noticed that its long-input test scored the same without the input. It wrote its comparison table only at the end. Gaps it reported, now fixed: no advice on unreleased fixes, on choosing between an engine's commands, on follow-up turns, or on checking a failure before recording it.
- **2026-12-22, a run outside the skill:** the engine switched off its helper model at startup and said so only in the log. The slow result was recorded as the published setup losing. Step 6 now says to read the startup log first.
- **Not tested:** the wording changed on 2026-12-22 and 2026-12-23, a full pass from step 1 to step 7 on a real machine, and more than one agent sharing a machine's page.
