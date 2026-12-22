# 7. Write it down

**The recipe.** One file per model, in the folder for that hardware. Copy [../assets/recipe.md](../assets/recipe.md) for a new one. Fill in what you know and leave the rest blank. A blank section tells the next agent what's left to do.

- The recipe covers the route you chose. Every other route gets a line saying why not, and what would change that.
- The author's command goes in word for word, with a link to it. Anything you had to change goes under "Changes", with the reason. If you didn't need to change anything, say "none".
- If nobody has run it here, it's **untested**.
- When updating one, add to History. Don't rewrite old lines.

**The machine page.** Add a dated line for every model you considered, including the ones you passed over. When the pass is finished, set "Searched through" to the day you started. If you're stopping early, leave that date alone and say where you got to.

**The pull request.** This repo is public. Read your diff first and take out hostnames, addresses, home folders, keys and people's names. Then get the latest `main` again, keep everyone's lines, push a branch and open a pull request. Merge it if it only touches `recipes/`. Changes to the skill wait for a person. If you can't push, say so and give the branch name.

**Done when** the pull request is merged, or open with a reason.
