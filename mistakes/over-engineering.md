# Over-Engineering: A Confession

## What We Built

An agent swarm system for a VR brick-building game. 21 phases. 18 on-device agents. 19 companion agents. 68 analyzers. A karma system. A neural evolution layer. A consciousness framework. A sentience infrastructure. A genetic algorithm that evolves agent configurations across sessions. A dream engine that synthesizes cross-session insights. An immune system that validates blackboard writes. An anomaly fingerprinter with 41-dimension feature vectors.

For a game where you stack bricks.

## How It Happened

It started reasonable. Phase 1: a performance monitoring agent. Makes sense — Quest 3 has tight performance constraints, automated monitoring helps. Phase 2: a scene quality scanner. Also reasonable. Phase 3: companion agents that use Claude to analyze screenshots. Cool, useful for development.

Then it kept going. Each phase was individually justifiable. "Well, we have agents now, they need a reputation system." "Well, we have reputation, we need a way to evolve configurations." "Well, we have evolution, we need consensus protocols." Every step was logical. The destination was absurd.

By Phase 21, we had more infrastructure monitoring the game than game.

## What Was Actually Valuable

Honest assessment of all 21 phases:

**Worth it:**
- GraphicsProfilerAgent — caught real performance regressions
- SceneQualityAgent — found rendering issues before we did
- InputLatencyAgent — detected input lag spikes
- Test framework (84 scenarios) — prevented actual bugs from shipping
- ResourcePool (Phase 21) — the shared cache actually *improved* performance
- KarmaTracker — useful concept, terrible first three implementations

**Intellectually interesting, practically unnecessary:**
- SwarmDNA / genetic evolution
- EmergentRuleEngine
- SwarmNarrator
- AnomalyFingerprinter
- ConsensusProtocol
- SwarmDreamEngine
- AttentionDirector
- Most of the 68 analyzers

**Actively harmful:**
- Karma system shipped 3 bugs because the complexity exceeded our ability to reason about it
- Multiple agents calling FindObjectsByType independently caused performance issues that we then had to build ResourcePool to fix (solving a problem we created)

## The Pattern

The pattern is: **building is more fun than evaluating**. Starting a new phase gives you a dopamine hit. Asking "should this exist?" does not. So you keep building.

The other pattern: **local justification, global absurdity**. Each individual decision makes sense in isolation. But zoom out and you've built a consciousness framework for a brick game. Nobody ever stopped and asked "wait, what are we doing?"

## What We'd Do Differently

1. **Cap it.** Decide up front: "this system gets 5 agents max." Constraints force prioritization.
2. **Justify with player impact.** Before building anything, answer: "how does the person wearing the headset benefit?" If the answer is indirect or theoretical, don't build it.
3. **Measure the cost of complexity.** Every system you add is a system you maintain. Every abstraction is a thing that can break in ways you didn't predict (see: karma death spiral x3).
4. **Build the boring version first.** A simple threshold check is less exciting than a genetic algorithm. It's also more reliable, more debuggable, and ships in an hour instead of a week.

## The Takeaway

Over-engineering isn't a technical problem. It's a discipline problem. The code works fine. The architecture is sound. The tests pass. But none of that means it should exist.

The best optimization we made in the entire project was deleting half the trees in the forest. Not adding a system. Removing things. That should have been the lesson from the start.
