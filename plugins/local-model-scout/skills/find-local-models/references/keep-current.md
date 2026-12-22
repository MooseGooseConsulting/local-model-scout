# Keep recipes current

For each recipe, ask every repo, branch and checkpoint in it: have you moved since the version we last saw? That's quick. Only read the ones that say yes.

For each one that moved:

1. Find out what changed. Release notes and merged pull requests say more than commit lists.
2. Does it matter here? Faster, simpler, fixes a problem we hit, or breaks something?
3. Add a dated line to History, and update the newest version seen.
4. If it changes the instructions, update them and mark that setup **untested**. Leave the last working one in place.

Nothing moved? Update the date you checked and leave everything else alone.

Then finish with step 7, [Write it down](7-write-it-down.md).
