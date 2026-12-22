# 5. Find the recipe

Find out who already runs these models on this hardware, and how. Expect several answers: different engines, forks, converted weights, someone's setup notes. Look into all the ones that seem real before you choose.

Search for things like *a git repository with an engine optimized for serving <model> on <hardware>*. Follow what you find: a repo often points to a better one.

Clone the ones worth a proper look and read them. Three you've read beat ten you haven't. Don't choose until you've read every one still in the running. A search result only tells you a repo exists. You're looking for:
- how they run this model on these cards, in their own words
- what speed they got, and on what
- whether it's still being worked on
- what other people say went wrong

Then pick the one with the best evidence for what this machine is used for. If they provide a launch script, that's the command. Take it as it's written, with a link. Say in a line each why the others lost.

If nobody has one, see whether a general engine supports the model on this hardware. If that fails too, write "none found as of <date>" and when to look again.
