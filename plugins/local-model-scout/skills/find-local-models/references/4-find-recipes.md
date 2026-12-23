# 4. Find recipes

For each model, find who already runs it on this hardware. Expect several answers: engines, forks, converted weights, someone's notes.

**Start with the engine index,** `ENGINES.md` in the recipes repo, if it has one. It lists engines by hardware. Refresh the stars and dates for the ones you look at, and drop any with no commit in the last month. Add a new engine only if it beats one already listed for some model on some machine, and someone besides its author has run it.

**Then search** by model and hardware together: *a repository for serving <model> on <hardware>*. Also try the chip's code name, its close relatives, the memory size, and the pages and branches where the weights are published. Follow links, since one repo often points to a better one.

**Clone the promising ones and read them.** Start with the README, then the launch scripts, configs, setup notes and open issues. Read engines built for this hardware before general ones, because they're usually faster and easier to overlook. Three read properly beat ten skimmed.

**From each, take:**
- the exact command, a link to where it's written, and the date it was published
- everything the recipe template asks for: [../assets/recipe.md](../assets/recipe.md)
- how it does on each need from step 1
- what goes wrong for other people. Look in the issues, and at projects on this hardware that gave up

If nobody has done it, check whether a general engine supports this model on this hardware. If not, record "none found" with today's date and try the next model.

**You leave with** repos you've read. If you haven't opened one, it isn't an option yet.
