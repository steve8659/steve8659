# Steven Rorer

I build reliable backend systems for robotics simulations and evaluate AI against checkable telemetry.

## Engineering portfolio tracks

| Track | Project | What it proves |
| --- | --- | --- |
| **Tier 2 · API Support Engineering** | [API Incident Repro Kit](https://github.com/steve8659/api-incident-repro-kit) | Four HTTP reproductions and a HAR review produce redacted, request-correlated escalation packets with SQL evidence. |
| **Tier 3 · Infrastructure Escalation Engineering** | [Infrastructure Recovery Lab](https://github.com/steve8659/infrastructure-recovery-lab) | Rollback and failover restore four client probes and verify six exact records after two failure modes. |
| **CS bachelor’s track · C++ Simulation Engineering** | [2D Disk Collision and Replay Lab](https://github.com/steve8659/rigid-body-replay-lab) | All 721 states replayed. Full-step timing compares sweep-and-prune with direct all-pairs at up to 10,000 disks. |

## Featured work

All five projects run in [Robot Black Box](https://github.com/steve8659/robot-black-box), a simulated rover platform that connects job execution, telemetry, and incident replay.

| Project | Measured result | See it run |
| --- | --- | --- |
| [Grounded Incident Summaries](https://github.com/steve8659/robot-black-box/tree/main/projects/incident_summaries) · Applied AI | On 30 fresh held-out questions across five recordings, the model-assisted path scored **25/30** and rules alone scored **12/30**. [Benchmark](https://github.com/steve8659/robot-black-box/tree/main/projects/incident_summaries/qa_fresh) | [Cited answers](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/05_Cited_Operator_QA_Demo.mp4) |
| [Simulation Job Queue](https://github.com/steve8659/robot-black-box/tree/main/projects/simulation_queue) · Backend and platform | Workers recovered an expired lease and rejected a stale result. The acceptance test verified a completed job and cited replay with **585 readings**. | [Worker recovery](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/01_Simulation_Queue_Demo.mp4) |
| [Telemetry Ingestion Load Lab](https://github.com/steve8659/robot-black-box/tree/main/projects/ingestion_load_lab) · Backend performance | At **200 concurrent clients**, median p95 fell from **6.39 s to 5.08 s** in matched local trials. | [Load test](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/02_Telemetry_Ingestion_Load_Demo.mp4) |
| [Telemetry Fault Benchmark](https://github.com/steve8659/robot-black-box/tree/main/projects/telemetry_validation) · Robotics simulation validation | A **1-second grace window** cut false alerts from **212 to 72** and found all **302** losses across 84 matched replays. | [Original replay demo](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/03_Telemetry_Fault_Benchmark_Demo.mp4) |
| [Rover Localization Under Sensor Loss](https://github.com/steve8659/robot-black-box/tree/main/projects/localization_lab) · Robotics state estimation | After a **3.5 s** outage with persistent bias, drift fell from **0.215 m to 0.064 m** with bias estimation on matched inputs. The study spans three routes and six outage durations. | [Original recovery demo](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/04_Rover_Localization_Demo.mp4) |
