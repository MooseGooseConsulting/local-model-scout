# 5. The recipe

Find a published recipe for each pick: a repo that serves this model, on this hardware, with the exact command and the speed its author measured. One model per search.

Take the one made for the same cards, and the same number of them, on the newest release. Copy the command word for word and link to the line it's on. Check the engine's setup guide and release notes too, since the best command is often there and not in the README.

**First, something tuned.** Search for: *a git repository with an engine optimized for serving <model> on <hardware>*. Use the names listed on the machine page, since people rarely use the full product name. Rank repos with launch commands and speeds measured on that hardware. Read the README of anything that looks real.

There may be several. They're often built from each other: a fork, a plugin, a patch that hasn't merged, someone's converted weights. Note what each one is made of.

**Then the models you already have.** Do the same search for every model with a recipe, and every one marked "none found" whose date has come up. A better engine for a good model is as useful as a new model.

**Nothing tuned?** Try the general engines on the machine page, one search each: *<engine> support for <model> on <hardware>*. Release notes, issues and pull requests are the best evidence.

**Still nothing?** That's a result. Write "none found as of <date>", what you searched, and when to look again. Two weeks is reasonable for a new model. Then try the next candidate from step 4.

**Done when** every pick has a published command with a link to it, or a dated "none found".
