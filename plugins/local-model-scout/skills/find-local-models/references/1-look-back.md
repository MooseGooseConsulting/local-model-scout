# 1. Look back

Find out what's already known, so you don't repeat it.

1. Get the latest `main`. List open pull requests that touch `recipes/` and read those too. They may hold work that hasn't merged.
2. Open `recipes/<hardware>/README.md`. It says what the machine is, what it's for, what's been considered, and the date the last finished pass searched through.
3. Read every recipe in that folder, including the failed ones.
4. If you can reach the machine, look for trials nobody wrote up: model folders, benchmark folders, engine images, notes in other repos on it. Read what you find. Don't change anything.

**No folder for this hardware?** Make one. Look at the machine itself for card model and memory, system memory, driver and OS. Ask what it's for if nobody has said. If you can't ask, assume coding agents with long context, and write that down as an assumption. Name the folder by hardware, like `2x-arc-pro-b70`.

**Done when** you can say what's been tried, what failed and why, and what date to search from.
