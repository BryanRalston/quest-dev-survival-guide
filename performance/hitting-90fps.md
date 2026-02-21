# Hitting 90fps on Quest 3

## The Short Version

We went from 76fps average to 91fps average. The single biggest win wasn't clever code — it was deleting things. Fewer renderers, smaller shadow maps, less geometry. On Quest, subtraction is optimization.

## Where We Started

- **76.7 fps average**, dipping to 49 fps minimum
- 662 active renderers
- 63,000 triangles
- 4096px shadow map
- ~137 decorative objects (trees, bushes, rocks, ferns, flowers, logs, mushrooms)
- CPU frame time: 14.08ms

Quest 3 needs to render at 90fps (11.1ms per frame) to avoid reprojection. We were nowhere close under load.

## What We Tried That Didn't Work

**GPU Instancing alone**: We enabled it everywhere. It helped batching but didn't move the needle enough. Draw calls went down, but per-frame CPU cost from scene scanning was still too high.

**Code-only optimization first**: We spent a build cycle optimizing C# code — caching references, throttling raycasts, pooling allocations. Got cpu_frame_ms from 11.2 to 7.35 (good!), but total frame time was still dominated by rendering. We were optimizing the wrong layer.

**Shader complexity reduction**: Tried simpler shaders. Marginal gains. The bottleneck wasn't shader cost — it was object count.

## What Actually Worked

### 1. Cut Decorative Objects by 50% (Biggest Win)

This felt wrong. We'd built a beautiful forest environment. Cutting it in half seemed like giving up. But the numbers don't lie.

| Object | Before | After | Cut |
|--------|--------|-------|-----|
| Trees | 30 | 15 | 50% |
| Bushes | 12 | 6 | 50% |
| Rocks | 12 | 6 | 50% |
| Ferns | 12 | 6 | 50% |
| Flowers | 8 | 4 | 50% |
| Logs | 4 | 2 | 50% |
| Mushrooms | 4 | 2 | 50% |
| Ground cover | 15 | 8 | 47% |
| Distant trees | 10 | 6 | 40% |
| Mountain peaks | 30 (2 rings) | 10 (1 ring) | 67% |

**Result**: Renderers dropped from 662 to 372 (-44%). The scene still looks good. Players don't count trees.

### 2. Shadow Map: 4096 → 1024

URP shadow map resolution is a silent killer on mobile. 4096px shadows look great on PC. On Quest, nobody notices the difference between 1024 and 4096, but the GPU absolutely does.

**Where to change it**: Your URP Asset (e.g., `Quality URP Config.asset`), under Shadows → Shadow Resolution.

### 3. Reduce Agent Scene Scans

If you have any system that calls `FindObjectsByType<Renderer>()` or similar, check how often. We had multiple agents scanning every 3-5 seconds. Changed to:

- Scene quality scans: 5s → 15s (with stagger offsets so they don't all fire on the same frame)
- Graphics profiler: 3s → 10s
- Build quality: 3s → 8s (reads blackboard instead of scanning)
- Environment designer: 5s → 12s

Even better: **cache and share results**. We built a `ResourcePool` that caches `FindObjectsByType` results with a TTL (2s for renderers, 5s for lights/materials). Saved 20-30 redundant scans per minute.

### 4. Input System Throttling

- Raycast every 2nd frame instead of every frame (45Hz is fine for laser pointers)
- Cache UI collider lookups (avoid `GetComponentInParent` every frame)
- Cache `TryGetChildControl` references on XR controllers

**Result**: CPU frame time dropped 35% from these alone.

## Final Numbers

| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Avg FPS | 76.7 | 91.2 | +19% |
| Min FPS | 49 | 60 | +23% |
| CPU frame ms | 14.08 | 11.12 | -21% |
| Renderers | 662 | 372 | -44% |
| Triangles | 63k | 34k | -46% |
| Decorations | 137 | 65 | -53% |

## The Lesson

On Quest, your art budget is your performance budget. No amount of code optimization will save you from too many objects in the scene. Start by asking "what can I remove?" before asking "what can I optimize?"

## The Caveat: 72fps Floor

Quest 3 has Dynamic Performance Management (DPM). Under sustained load, it throttles the display from 90Hz to 72Hz to manage thermals. This happens at ~43°C after about 15 minutes of active use. You cannot prevent this in code. When idle, you'll see 89-90fps. Under load, you'll see 71-72fps. This is normal. Don't chase it.

## Setup: 90Hz Display Mode

Make sure you're actually requesting 90Hz in the first place:

1. **DisplayUtilitiesFeature** must be enabled in `Assets/XR/Settings/OpenXR Package Settings.asset`
2. Use `displaySubsystem.TryRequestDisplayRefreshRate(90)` via `UnityEngine.XR.OpenXR.Features.Meta`
3. Remove Quest 1 from `AndroidManifest.xml` supportedDevices (Quest 1 caps at 72Hz and forces compatibility mode)

Don't try to use reflection to find the extension methods. Use the direct API calls from the Meta OpenXR package.
