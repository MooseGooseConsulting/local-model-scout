# 8. Tune it

A server that starts isn't a setup worth keeping. Get the most out of the whole machine for the job on its page.

**Decide what you're tuning for.** For coding agents with long context, in this order:
1. Coming back to a full session: how long until it starts answering.
2. How many full sessions it can do that for.
3. Speed per agent with all of them busy.
4. Whether answers are still right with full windows.
5. Reading a long new prompt.

**Start from the authors' setup** for this hardware, on the current version. Read what changed since any older recipe. A limit that shaped the old one may be gone.

**Use all the hardware.** With more than one card, there's more than one way to use them: one model split across the cards, a copy on each, or a different model on each. Splitting gives more memory to one model. Copies often give more total speed. Work out which suits the job, and compare the two closest.

**Then go through what the engine offers:**
- Drafting: usually the biggest gain in speed.
- Where sessions are kept between turns. Do the sum: one session's saved size, times the number of sessions. If that's more than the free system memory, save them to SSD, and check how much each turn writes.
- The format of session memory, and how many sessions it allows.
- Smaller or larger weights, if that buys sessions or quality you need.

Use the documentation and arithmetic to choose. Try the setups that could win, not every combination. Change several things at once if you like, and only separate them if something gets worse.

**Check it full.** Fill every session it claims, then go back to each one. Memory that's reserved isn't the same as a session you can return to.

**Don't wait on things that don't depend on each other.** Search several models at once. Download while you build. If a test needs one card, run a second test on the other. Only keep the machine quiet while you're measuring speed.

**Done when** the recipe says how it does on each of the five, or that it hasn't been checked, and the next thing to try is written down.
