# 5. Find the recipe

For each model you picked, find a repo that already runs it on this hardware. Then clone it and read it. A search result tells you the repo exists. It doesn't tell you how to use it.

1. **Search**, one model at a time: *a git repository with an engine optimized for serving <model> on <hardware>*. Use the names on the machine page.
2. **Choose** the repo made for the same cards and the same number of them, still being worked on, with speeds its author measured on that hardware.
3. **Clone its newest version.**
4. **Read the README from the first line to the last.** Don't search it for keywords, and don't have another agent summarize it. Then read the setup page for your hardware, if it links one. If the README is thin, read the launch scripts, example configs, release notes and recent issues.
5. **Take the command it gives for your cards and your model,** word for word. If the repo has its own way of picking the command for you, use that. Link to the line it came from.

If the repo gives no command for this model on this hardware, it isn't the recipe. Go to the next repo. Don't build a command out of pieces.

Do the same for models that already have a recipe, and for any marked "none found" whose date has come up.

**Nobody has one?** Try the general engines on the machine page the same way: clone, read, take their command. Still nothing? Write "none found as of <date>", what you searched, and when to look again. Then try the next model.

**Done when** each pick has a cloned repo you've read, and its command with a link, or a dated "none found".
