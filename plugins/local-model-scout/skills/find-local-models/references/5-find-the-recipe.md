# 5. Find the recipe

Find out who already runs these models on this hardware, and how. Expect several answers: different engines, forks, converted weights, someone's setup notes. Look into all the ones that seem real before you choose. Read the engines built for this hardware first. Going with a general engine like vLLM or llama.cpp needs a reason: the specialized ones don't run this model, or lose on something this machine needs.

Search for things like *a git repository with an engine optimized for serving <model> on <hardware>*. Try the memory size as well as the card's name, like *64 GB Strix Halo*. Look on Hugging Face too: some recipes live on a model's page, or on one of its branches. Follow what you find: a repo often points to a better one.

Clone the ones worth a proper look and read them. Three you've read beat ten you haven't. A search result only tells you a repo exists. You're looking for:
- how they run this model on these cards, in their own words
- what speed they got, and on what
- whether it does what this machine is used for, like how many sessions at once and how much context
- whether it's still being worked on
- what other people say went wrong, including the open issues on the engine

From each one, note the checkpoint and its quant, the drafter, KV quant, context, sessions at once, memory used, speed, and the command. If they provide a launch script, that's the command, and the rest is usually inside it. Don't choose yet. The next step compares them.

If nobody has one, see whether a general engine supports the model on this hardware. If that fails too, write "none found as of <date>" and when to look again.
