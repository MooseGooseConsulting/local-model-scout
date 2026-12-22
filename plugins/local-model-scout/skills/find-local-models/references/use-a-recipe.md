# Use a recipe

1. **Say what you're about to do, before you do it.** Add a line under "What we ran" with the date, the exact versions and what you're trying. Push it to a pull request. If the run dies, this is the only trace of it.
2. Make sure nobody else is using the machine. If they are, stop and say so.
3. Follow the recipe. When something breaks, debug it however you like. Try anything.
4. Run its check, then [tune it](8-tune-it.md). Run its harness, as shipped, on the setup you settle on.
5. Finish the line you started: what happened, how fast, what broke. Put each fix under "Problems and fixes", and the things that didn't work too.
6. Set the status:
   - **working:** the harness ran and the answers were good. A server that starts isn't enough.
   - **failed:** it didn't, and here's why.
   - **untested:** not run yet, or changed since it last worked.

   Keep the last working setup in the recipe until a new one does better.
7. If the team keeps a results database, send the numbers there and note the run's name in the recipe.
8. Put the machine back the way you found it, and finish the pull request.
