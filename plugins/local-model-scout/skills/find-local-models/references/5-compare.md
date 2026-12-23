# 5. Compare

**Make one table.** A row for each option, with what the machine runs now as the first row. The columns are:
- exact checkpoint and the precision of its weights
- precision of the session memory (KV)
- exact engine
- memory used, out of what's available
- **one column for each need from step 1**
- where the numbers came from, using the labels

A gap means "not published" or that you haven't finished reading. Say which.

**Work out the memory** in this order, and stop at the first one that works:
1. The engine's own planner or check command.
2. What the author measured for the same settings.
3. The sum in [memory.md](memory.md).

**Check the format suits the chip.** Each generation of card runs some number formats fast and others slowly or not at all. FP4, for example, only pays off on chips built for it, and mostly in reading speed.

**Check whatever decides it.** Before a number settles the choice, open the test behind it:
- How long were the inputs, by the model's own count?
- Was any of it cached, or the same text repeated?
- One user or many? Is a limit per user, or shared between them?
- Which version, which hardware, which power limit?

If you can't tell, don't let that number decide.

**Check the pieces are current.** Does each commit and revision exist? Is there a newer one? Has a patch it needs been merged since?

**Choose.** Drop anything that fails a must-have. Rank the rest by what matters most for this job, and by how good the evidence is. Say in one line why each of the others lost.

**You leave with** the table and one to try first.
