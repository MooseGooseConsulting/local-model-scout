# 6. Run it

1. **Check the machine is free.** If someone is using it, stop and say so.
2. **Write down what you're about to run,** with exact versions, and save it where it survives: push it, or commit it if there's nowhere to push. If the run dies, that's the only trace.
3. **Get the engine's newest release,** and check whether its instructions have changed since you read them. If a fix you need isn't in a release yet, either note the bug and carry on, or run the newer version and record its exact commit.
4. **Follow its instructions from the beginning,** as written. If you change anything, write down what and why at the top of the recipe. Engines often publish several commands. Use the one for this hardware that also meets the needs from step 1, including how many users at once.
5. **Get the model's own settings right.** Look up what its maker says about sampling, chat template, thinking mode and tool-call format, and check whether the template has been fixed since release. Set them where the recipe doesn't. Many thinking models loop at temperature 0.
6. **Read the startup log before you test.** An engine can ignore a setting or switch a feature off and carry on. Check that the longest input, the number of users, the helper model and the reuse of earlier input are what the recipe says.
7. **Won't start, breaks or talks nonsense?** Debug it however you like, and keep a note of what you tried. Nonsense usually means a wrong template or setting, so don't blame the model until you've ruled that out.
8. **Run the test from step 1 the way the job will be used:** as many users at once, inputs as long, and follow-up turns if it's a conversation. A server that starts hasn't passed anything. If the test only works with its author's engine, adapt how it connects, not what it measures. Watch the system log, and stop if the hardware reports a fault.
9. **Check that the output covers the whole input.** Some setups stop partway or drop the oldest part and still report success.
10. **Read the raw answers behind every failure** before you record it. The model may have been wrong, but it may also have run out of time, or the test or the setup may be at fault.
11. **Compare with the author's numbers,** at the same input length and number of users. Much slower usually means something is wrong here: a feature that's off, a slow link, a power limit. Find out what. With no author's number, use the rough limit in [memory.md](memory.md#how-fast-it-could-write).
12. **Put the machine back** the way you found it.

| Result | When |
|---|---|
| **works** | The test ran and it meets the must-haves |
| **works, falls short** | The test ran, but it misses a need. Say which |
| **failed** | It didn't run. Say how far it got |

A passing test shows the setup works. It doesn't show that one model is better than another. Published benchmarks do that, in step 3.

**You leave with** a result labeled "ran here".
