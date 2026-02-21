# The Karma Death Spiral: How We Shipped the Same Bug Three Times

## The Concept

Agents in our swarm have a karma score (0-1000, starting at 500). Good behavior (sending telemetry, resolving alerts) earns karma. Bad behavior (exceptions, false positives, silence) costs karma. High karma agents get cheaper execution budgets. Low karma agents get suspended.

Sounds elegant. Shipped broken three times.

## Version 1 (Build 24): The Suspension Trap

**The bug**: When an agent's karma dropped below 200, it got suspended (skipped during execution). But suspended agents still received a "silence penalty" (-10/min) for not sending telemetry. They couldn't send telemetry because they were suspended. Karma dropped to 0 and stayed there forever.

**Why we missed it**: We tested the happy path. Agents that work correctly never get suspended, so we never saw what happens after suspension. The feedback loop only manifests in the failure state.

**The fix**: Exempt suspended agents from silence penalties. Add a session-start recovery that resets all agents to Active (500). Add heartbeat snapshots every 10 seconds so agents have a baseline income.

**What we should have done**: Written down the state machine. Suspension → can't act → penalized for not acting → deeper suspension. It's obvious on paper. We didn't put it on paper.

## Version 2 (Build 28): The Math Problem

**The bug**: After fixing v1, agents could now recover from suspension. But the numbers didn't work. Budget-skip penalty (-5) + natural decay (-5/min) meant agents lost 10 points per minute. Snapshot bonus was only +1 per heartbeat. Even perfectly functioning agents couldn't earn fast enough to stay healthy.

**Why we missed it**: We tested whether agents *could* earn karma (they could — +1 at a time). We didn't calculate whether they could earn *enough*. The income/expense ratio was underwater.

**The fix**: Removed budget-skip penalty entirely. Reduced decay from 5/min to 2/min. Increased snapshot bonus from +1 to +3. After fix: agents earn ~+18/min from snapshots, lose ~-2/min from decay. Net positive. All agents reached Elite within 27 minutes.

**What we should have done**: Basic arithmetic. Income per minute vs. expense per minute. If expense > income, the system is broken regardless of how elegant the code is.

## Version 3 (Build 30): The Silent Agent

**The bug**: SwarmPulseAgent was a new agent added in Phase 19. It wrote directly to the blackboard but never sent snapshot messages through the message bus. The KarmaTracker only awards karma for messages it sees. PulseAgent was doing its job perfectly but getting zero credit, slowly decaying into suspension.

**Why we missed it**: We assumed all agents followed the same messaging pattern. PulseAgent was written by a different work session (effectively a different "developer") who didn't know about the snapshot convention. There was no compile-time enforcement that agents must send snapshots.

**The fix**: Added a `PULSE_SNAPSHOT` message type. Registered it in the snapshot types list. Added a `SendSnapshot()` call from `PublishBlackboard()`. PulseAgent immediately started earning karma.

**What we should have done**: Made the snapshot requirement impossible to forget. Either an abstract base class method that forces implementation, or a runtime warning when an agent hasn't sent any messages in N seconds.

## The Meta-Pattern

Three versions of the same fundamental mistake: **not modeling the system dynamics before shipping.**

- v1: Didn't think about feedback loops in failure states
- v2: Didn't do the arithmetic on income vs. expense
- v3: Didn't enforce the contract that makes the system work

Each fix was correct and each fix was insufficient because we were patching symptoms without understanding the system as a whole. We treated karma like a feature to implement, not a dynamic system to model.

## What a Karma System Actually Needs

If we were starting over:

1. **Write the math first.** What's the steady-state karma for an agent that does everything right? What about one that fails 10% of the time? If the steady state is "death," your system is broken.

2. **Test the failure modes, not just the success modes.** What happens when an agent is suspended? What happens when the companion server is offline? What happens when a new agent type doesn't know the conventions?

3. **Make the contracts enforceable.** If agents must send snapshots, make that a compile-time requirement, not a runtime convention.

4. **Simulate before shipping.** Run the numbers for 1000 ticks with different failure rates. You'll find the death spirals on paper instead of in production.

5. **Have a circuit breaker.** If all agents are in Probation or Suspended, something is systemically wrong. Detect this and reset, don't let the whole swarm die.

## The Human Lesson

We didn't ship this bug three times because we're bad at coding. The code worked exactly as written every time. We shipped it three times because we were too eager to move on to the next phase. Fix it, see green tests, ship it, start Phase N+1. We never sat with the system long enough to understand it.

Slow down. Do the math. Model the dynamics. The bug you ship three times costs more than the one you prevent once.
