# 6. Run it

1. **Check the machine is free.** If someone is using it, stop and say so.
2. **Write down what you're about to run,** with exact versions, and push it. If the run dies, that's the only trace.
3. **Get the engine's newest release,** and check whether its instructions have changed since you read them.
4. **Follow its instructions from the beginning,** as written.
5. **Won't start or breaks?** Debug it however you like. Keep a note of what you tried.
6. **Run the test from step 1.** A server that starts hasn't passed anything. If the test only works with its author's engine, adapt how it connects, not what it measures.
7. **Check that the output covers the whole input.** Some setups stop partway or drop the oldest part and still report success.
8. **Compare with the author's numbers.** Much slower usually means something is wrong here: a slow link, a power limit, a missing driver feature. Find out what.
9. **Put the machine back** the way you found it.

| Result | When |
|---|---|
| **works** | The test ran and it meets the must-haves |
| **works, falls short** | The test ran, but it misses a need. Say which |
| **failed** | It didn't run. Say how far it got |

**You leave with** a result labeled "ran here".
