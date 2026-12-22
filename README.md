# Steven Rorer

I build reliable backend systems for robotics simulations and evaluate AI against checkable telemetry.

## Engineering portfolio tracks

| Track | Project | What it proves |
| --- | --- | --- |
| **Tier 2 · API Support Engineering** | [API Incident Repro Kit](https://github.com/steve8659/api-incident-repro-kit) | Six support cases cover five live HTTP reproductions and a HAR review. The lost-order case traces a committed write and a safe retry. |
| **Tier 3 · Infrastructure Escalation Engineering** | [Infrastructure Recovery Lab](https://github.com/steve8659/infrastructure-recovery-lab) | Four local incidents cover rollback, failover, and data integrity. A Kubernetes rollout drill verifies recovery from client-facing 404s. |
| **CS bachelor’s track · C++ Simulation Engineering** | [2D Disk Collision and Replay Lab](https://github.com/steve8659/rigid-body-replay-lab) | All 721 states replayed. Full-step timing compares sweep-and-prune with direct all-pairs at up to 10,000 disks. |

## Featured work

All five projects run in [Robot Black Box](https://github.com/steve8659/robot-black-box), a simulated rover platform that connects job execution, telemetry, and incident replay.

| Project | Measured result | See it run |
| --- | --- | --- |
| [Grounded Incident Summaries](https://github.com/steve8659/robot-black-box/tree/main/projects/incident_summaries) · Applied AI | On 30 fresh held-out questions across five recordings, the model-assisted path scored **25/30** and rules alone scored **12/30**. [Benchmark](https://github.com/steve8659/robot-black-box/tree/main/projects/incident_summaries/qa_fresh) | [Cited answers](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/05_Cited_Operator_QA_Demo.mp4) |
| [Simulation Job Queue](https://github.com/steve8659/robot-black-box/tree/main/projects/simulation_queue) · Backend and platform | Workers renew active simulation leases. The same worker completed jobs on both sides of a PostgreSQL restart. | [Worker recovery](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/01_Simulation_Queue_Demo.mp4) |
| [Telemetry Ingestion Load Lab](https://github.com/steve8659/robot-black-box/tree/main/projects/ingestion_load_lab) · Backend performance | At **200 concurrent clients**, the COPY rewrite lowered median p95 from **13.84 s to 5.45 s** across ten alternating pairs. | [Load test](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/02_Telemetry_Ingestion_Load_Demo.mp4) |
| [Telemetry Fault Benchmark](https://github.com/steve8659/robot-black-box/tree/main/projects/telemetry_validation) · Robotics observability | The detector processed **166,758** original IMU and odometry messages with recorded sequence numbers and timestamps. | [Original replay demo](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/03_Telemetry_Fault_Benchmark_Demo.mp4) |
| [Rover Localization Under Sensor Loss](https://github.com/steve8659/robot-black-box/tree/main/projects/localization_lab) · Robotics state estimation | In one low-traction setting, calibrated fusion reduced outage position RMSE from **0.100 m to 0.048 m** across 72 matched runs. | [Original recovery demo](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/04_Rover_Localization_Demo.mp4) |
