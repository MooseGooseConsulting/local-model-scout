# 1. The job

Everything later is judged against this, so get it from this machine and this person. Don't carry it over from another machine's page.

**What's already known.** Recipes live in a git repo, one folder per kind of machine. Use the checkout you're in if it has a `recipes/` folder. Otherwise ask where theirs is, or start one from [../assets/machine.md](../assets/machine.md). Read the machine's page, every recipe in its folder, failed ones included, and any open pull requests. A recorded failure can be a mistake, so before one rules out a strong option, find out what it was judged on.

**The machine.** Look at it yourself if you can reach it. Ask if you can't. If nobody answers, use the maker's published specs and mark them as assumptions.
- each accelerator, and how much of its memory is really usable
- how fast the cards connect to the system and to each other
- system memory, free disk and how fast it is, processor
- driver, operating system, power limits
- what else is using it right now

**The job.** If the page doesn't answer these, ask:
- What will it do?
- How many people or programs will use it at the same time?
- How long are the inputs, usually and at worst?
- What matters most: better answers, speed, or less upkeep?
- Is anything ruled out, like a license or closed source?

If nobody can answer, choose the plainest reading of the request and mark it as an assumption.

**What it runs now.** Its exact setup and measured results. This is what a new one has to beat. Get it from the machine itself, and from wherever its services are set up. The recipe page may be behind. Check what's already downloaded, and whether someone has already picked or compared models for it.

**The test.** Find a public test people already use for this kind of job, and plan to run it as it ships. It should do real tasks, with inputs about as long as the real ones, and give you quality and speed together. Prompts you made up, answers cut short and sweeps over settings produce numbers that don't tell you how it does the job. If the point is reading long inputs, run it once with the input left out as well: a score that doesn't drop isn't measuring that. If no public test covers part of the job, say that part is untested.

**You leave with** must-haves that a setup passes or fails, what decides between the ones that pass, and the test. Someone else should be able to apply them and reach the same answer.
