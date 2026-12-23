# 6. Run it

1. **Check the machine is free.** If someone is using it, stop and say so.
2. **Write down what you're about to run,** with exact versions, and save it where it survives: push it, or commit it if there's nowhere to push. If the run dies, that's the only trace.
3. **Get the engine's newest release,** and check whether its instructions have changed since you read them. If a fix you need isn't in a release yet, either note the bug and carry on, or run the newer version and record its exact commit.
4. **Follow its instructions from the beginning,** as written. If you change anything, write down what and why at the top of the recipe. Engines often publish several commands. Use the one for this hardware that also meets the needs from step 1, including how many users at once.
5. **Read the startup log before you test.** An engine can ignore a setting or switch a feature off and carry on. Check that the longest input, the number of users, the helper model and the reuse of earlier input are what the recipe says.
6. **Won't start or breaks?** Debug it however you like. Keep a note of what you tried.
7. **Run the test from step 1 the way the job will be used:** as many users at once, inputs as long, and follow-up turns if it's a conversation. A server that starts hasn't passed anything. If the test only works with its author's engine, adapt how it connects, not what it measures. Watch the system log, and stop if the hardware reports a fault.
8. **Check that the output covers the whole input.** Some setups stop partway or drop the oldest part and still report success.
9. **Read the raw answers behind every failure** before you record it. The model may have been wrong, but it may also have run out of time, or the test or the setup may be at fault.
10. **Compare with the author's numbers,** at the same input length and number of users. Much slower usually means something is wrong here: a feature that's off, a slow link, a power limit. Find out what.
11. **Put the machine back** the way you found it.

| Result | When |
|---|---|
| **works** | The test ran and it meets the must-haves |
| **works, falls short** | The test ran, but it misses a need. Say which |
| **failed** | It didn't run. Say how far it got |

A passing test shows the setup works. It doesn't show that one model is better than another. Published benchmarks do that, in step 3.

**You leave with** a result labeled "ran here".
