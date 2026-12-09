---
project_outline: "[[00-project/01-project-outline]]"
title: "Presentation 2: Multiplayer Synchronization"
text-scale: 65%
table-scale: 90%
code-scale: 80%
---

<!-- @slide Title -->
<!-- @scale 110% -->
# Client-Side Prediction and Server Reconciliation in a Multiplayer Game

Presentation 2: Initial Technical Proposal

Author: Volkan Gulsoy  
Neptun: C09332  
Supervisor: Péter Novák  
Project ID: 2026-NP-01

---

<!-- @slide Specification summary -->
<!-- @set-align left -->
## Specification summary

**Research question:** How do prediction and reconciliation affect responsiveness and state consistency under network delay and packet loss?

- Build a small 2D movement environment with one authoritative server and at least two clients.
- Implement local prediction, server reconciliation, and remote-player interpolation.
- Compare synchronization modes using recorded inputs and controlled network profiles.
- Keep combat, matchmaking, persistent worlds, and polished graphics outside the MVP.

This presentation describes the proposed implementation. It does not report completed experiments.

---

<!-- @slide Specification and acceptance criteria -->
<!-- @set-align left -->
## Specification and acceptance criteria

| Required behaviour | How I will check it |
| --- | --- |
| Shared multiplayer session | Two clients join and display both players. |
| Server authority | Invalid movement input cannot directly overwrite the server position. |
| Local prediction | Movement begins on the next local simulation tick without waiting for a reply. |
| Reconciliation | The client restores server state and replays only pending inputs. |
| Remote interpolation | The client displays intermediate positions between buffered snapshots. |
| Reproducible evaluation | Each run exports its mode, network profile, seed, and measurements. |

The specification also covers connection failure, stale messages, buffer limits, and reconnection.

---

<!-- @slide Main user journeys and requirements -->
<!-- @set-align left -->
## Main user journeys and requirements

1. **Join:** start the server, connect two clients, and receive the initial state.
2. **Move:** capture numbered inputs and predict the local player's movement.
3. **Correct:** receive a snapshot, remove acknowledged inputs, and replay pending inputs.
4. **Evaluate:** select network conditions, run a recorded trace, and export measurements.

**Exceptional cases:** show connection failure, reject stale messages, and resynchronize after a prolonged interruption.

The player controls movement. The evaluator configures experiments. The server decides authoritative state.

---

<!-- @slide Initial technical proposal -->
<!-- @set-align left -->
## Initial technical proposal

**Initial choice: Godot with GDScript and ENet networking.**

| Component | Proposed approach | Reason |
| --- | --- | --- |
| Client and server | One Godot project with separate roles | Reuse the movement model and run a server without a game window. |
| Movement | Custom 2D movement with a fixed timestep | Keep movement simple enough to replay consistently. |
| Transport | ENet, using unreliable messages for movement | Expose missing or late movement messages to the experiment. |
| Experiments | Seeded message queues and CSV logs | Repeat network profiles and inspect raw results. |

I will implement prediction and reconciliation explicitly rather than rely on automatic position replication.

The first prototype will verify this choice before supervisor confirmation and version pinning.

---

<!-- @slide Proposed architecture -->
<!-- @set-align left -->
## Proposed architecture

```mermaid
flowchart TD
    C["Client: input and local prediction"] -->|"Numbered inputs"| N["Network simulator: both directions"]
    N --> S["Server: validate and simulate"]
    S -->|"Authoritative snapshots"| N
    N --> R["Client: reconcile local state and interpolate remote state"]
    R -->|"Update local simulation state"| C
```

- Clients and server share the same movement rules.
- The simulator delays or drops movement messages before delivery.
- Rendering uses corrected local state and buffered remote snapshots.
- Each component records events for later analysis.

---

<!-- @slide Messages and simulation timing -->
<!-- @set-align left -->
## Messages and simulation timing

| Message | Main fields |
| --- | --- |
| Input batch | Session ID, player ID, sequence numbers, movement directions |
| Server snapshot | Server tick, player positions, last processed input sequence for each player |
| Session control | Join, initial state, disconnect, and resynchronization messages |

- Each movement command represents one fixed simulation step.
- The server limits accepted movement time and validates direction values.
- Initial settings: **60 movement steps per second** and **20 snapshots per second**.
- Simulation speed does not depend on rendering speed.

These rates are starting settings to validate during prototyping.

---

<!-- @slide Reconciliation: three movement inputs -->
<!-- @set-align left -->
## Reconciliation: three movement inputs

Illustrative example: each valid input moves the player one unit from an initial position of 0.

| Event | Client action |
| --- | --- |
| Player enters W1, W2, W3 | Predict position 3 and keep all three inputs pending. |
| Snapshot reports position 2, acknowledgement W2 | Remove W1 and W2 from the pending buffer. |
| Restore authoritative position 2 | Replay W3 once in local simulation. |
| Replay completes | Display position 3 while W3 remains pending. |
| Later snapshot acknowledges W3 | Remove W3 from the pending buffer. |

Replaying W3 recalculates local state. It does not create a new command or imply that the server rejected W3.

---

<!-- @slide Handling packet loss and old messages -->
<!-- @set-align left -->
## Handling packet loss and old messages

- Keep unacknowledged movement inputs and resend them in bounded batches.
- The server deduplicates inputs and processes sequence numbers in order.
- If an input is missing, buffer later inputs briefly while waiting for retransmission.
- Limit the pending buffer and wait time. A prolonged gap triggers resynchronization.
- Ignore snapshots older than the latest accepted snapshot.
- Start a new session with a fresh state after reconnection.

The same delivery rules will apply in every comparison mode. I will log retransmissions and resynchronizations as experiment outcomes.

---

<!-- @slide Interpolating remote players -->
<!-- @set-align left -->
## Interpolating remote players

The local player supplies known inputs. Other players' future inputs are unknown.

- Store recent authoritative snapshots for each remote player.
- Render remote movement slightly behind the newest estimated server time.
- Calculate intermediate positions between snapshots surrounding that render time.
- If the buffer lacks a newer snapshot, briefly hold the last available position and record the interruption.

**Tradeoff:** a larger buffer can hide more jitter but adds display delay.

I will compare interpolation on and off separately while keeping local synchronization unchanged.

---

<!-- @slide Planned interface and workflow -->
<!-- @set-align left -->
## Planned interface and workflow

| Screen area | Controls or content |
| --- | --- |
| Connection bar | Server address, Connect, connection status |
| Main game view | Local player, remote player, optional authoritative-position marker |
| Experiment panel | Mode, delay, jitter, loss, random seed, interpolation toggle |
| Diagnostics | Round-trip time, pending inputs, corrections, buffer interruptions |
| Run controls | Start, Stop, Export CSV |

**Workflow:** connect both clients, choose a profile, run a recorded input trace, then export results.

The debug marker represents a delayed server snapshot. Its raw distance from the current client position is not automatically a valid error measurement.

---

<!-- @slide Controlled comparison -->
<!-- @set-align left -->
## Controlled comparison

| Mode | Local movement | Snapshot handling |
| --- | --- | --- |
| A: No prediction | Wait for authoritative movement | Display confirmed state. |
| B: Prediction only | Apply inputs immediately | Record acknowledgements but do not reconcile local movement. |
| C: Prediction and reconciliation | Apply inputs immediately | Restore authoritative state and replay pending inputs. |

- Use identical movement traces, simulation rules, and network settings.
- Test one-way delay of **0, 50, 100, and 200 ms** and loss of **0%, 1%, and 5%**.
- Vary snapshot rates separately: **10, 20, and 30 per second**, with simulation fixed at 60 steps per second.
- Include straight movement, stop/start, sharp turns, and boundary collisions.
- Add jitter profiles and run at least five seeds per selected profile and mode.
- Keep remote interpolation fixed for the main comparison, then evaluate its toggle separately.

---

<!-- @slide Measurements and interpretation -->
<!-- @set-align left -->
## Measurements and interpretation

| Metric | Measurement approach |
| --- | --- |
| Input-to-visible response | Local input timestamp to the first rendered frame showing its movement. |
| Prediction error | Compare stored predicted state with authoritative state at the same acknowledged input boundary. |
| Corrections | Count corrections above a declared tolerance per second and measure their magnitude. |
| Computational overhead | Time prediction, reconciliation, and interpolation in milliseconds per tick/frame. |
| Network traffic | Count application-message bytes per second, including resent inputs. |
| Remote movement quality | Record interpolation buffer interruptions and remote display delay. |

Report median and high-percentile values together with failed runs and recovery events.

I will use local monotonic clocks for durations and input identifiers for state matching. Network delay alone does not guarantee prediction error.

---

<!-- @slide Feasibility risks and validation -->
<!-- @set-align left -->
## Feasibility risks and validation

| Risk | Planned response |
| --- | --- |
| Client and server movement differ | Share movement code and check identical input traces before networking experiments. |
| Loss leaves inputs pending indefinitely | Bound buffers, resend missing inputs, and test recovery explicitly. |
| A simple environment produces little divergence | Report this honestly and use documented server corrections to test reconciliation correctness. |
| Smoothing hides simulation errors | Log simulation state separately from displayed position. |
| Simulated conditions differ from real networks | State that conclusions apply to the tested message-level model. |
| Engine integration takes too long | Build a two-client movement spike before adding the full experiment interface. |

Scripted server corrections will be labelled as correctness tests and reported separately from ordinary network trials.

---

<!-- @slide Semester-2 implementation plan -->
<!-- @set-align left -->
## Semester-2 implementation plan

Proposed relative weeks, subject to the actual course calendar and supervisor agreement.

| Weeks | Work | Verifiable milestone |
| --- | --- | --- |
| 1–2 | Confirm stack and build shared movement | Two clients join one server and receive authoritative movement. |
| 3–4 | Add input buffers and local prediction | Prediction mode responds locally and logs pending inputs. |
| 5–6 | Add reconciliation and loss handling | Replay, deduplication, and recovery checks pass. |
| 7–8 | Add interpolation and experiment controls | Toggle interpolation and run seeded network profiles. |
| 9–10 | Execute the comparison matrix | Export repeated runs with configuration and code revision. |
| 11–12 | Analyse results and limitations | Produce comparison plots and explain tradeoffs. |
| 13–14 | Complete documentation and demonstration | Deliver reproducible runs, source code, and final report. |

---

<!-- @slide Open risks and next steps -->
<!-- @set-align left -->
## Open risks and next steps

**Expected deliverables**

- A working 2D prototype with server authority and both clients.
- Three local synchronization modes and remote interpolation.
- Repeatable experiment configurations, raw logs, and analysis.
- Documentation explaining architecture, results, and limitations.

**Decisions to confirm with the supervisor**

- Proposed engine and language, with a pinned version after the initial spike.
- Final simulation rates, timeout limits, and selected experiment profiles.
- Whether to include visual correction smoothing after the required features work.

---

<!-- @slide References and project documents -->
<!-- @set-align left -->
## References and project documents

- [Project specification](02-specification.md): requirements, acceptance criteria, architecture, and interface plan.
- [Project outline](01-project-outline.md): objectives and scope.
- Godot Engine documentation: [High-level multiplayer](https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html).
- Gabriel Gambetta: [Client-Side Prediction and Server Reconciliation](https://www.gabrielgambetta.com/client-side-prediction-server-reconciliation.html).
- Gabriel Gambetta: [Entity Interpolation](https://www.gabrielgambetta.com/entity-interpolation.html).

Course basis: the supplied Presentation 2 template, semester-1 requirements, and project brief 2026-NP-01.

All settings and milestones are proposals for this project. The supervisor still needs to confirm them.