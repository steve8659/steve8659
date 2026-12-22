# Steven Rorer

I build reliable backend systems for robotics simulations and evaluate AI against checkable telemetry.

## Engineering portfolio tracks

| Track | Project | What it proves |
| --- | --- | --- |
| **Tier 2 · API Support Engineering** | [API Incident Repro Kit](https://github.com/steve8659/api-incident-repro-kit) | Six support cases and browser HAR review produce redacted escalation packets. HAR reports count observed HTTP errors in captures up to 64 MiB. |
| **Tier 3 · Infrastructure Escalation Engineering** | [Infrastructure Recovery Lab](https://github.com/steve8659/infrastructure-recovery-lab) | Four local incidents verify recovery through four client probes and six exact records. Independent SQLite snapshots let failover recover incorrect primary data. |
| **CS bachelor’s track · C++ Simulation Engineering** | [2D Disk Collision and Replay Lab](https://github.com/steve8659/rigid-body-replay-lab) | All 721 states replayed. Full-step timing compares sweep-and-prune with direct all-pairs at up to 10,000 disks. |

## Featured work

All five projects run in [Robot Black Box](https://github.com/steve8659/robot-black-box), a simulated rover platform that connects job execution, telemetry, and incident replay.

| Project | Measured result | See it run |
| --- | --- | --- |
| [Grounded Incident Summaries](https://github.com/steve8659/robot-black-box/tree/main/projects/incident_summaries) · Applied AI | Archived operator Q&A scored **25/30** with model assistance and **12/30** with rules, with **63.9 s** median model-request latency. Rules scored **26/40** and Qwen **3/40** on a separate diagnostic task. | [Cited answers](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/05_Cited_Operator_QA_Demo.mp4) |
| [Simulation Job Queue](https://github.com/steve8659/robot-black-box/tree/main/projects/simulation_queue) · Backend and platform | Workers recovered an expired lease and rejected a stale result. The acceptance test verified a completed job and cited replay with **585 readings**. | [Worker recovery](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/01_Simulation_Queue_Demo.mp4) |
| [Telemetry Ingestion Load Lab](https://github.com/steve8659/robot-black-box/tree/main/projects/ingestion_load_lab) · Backend performance | At **200 clients** over ten trials per version, the COPY rewrite cut median HTTP p95 from **14.23 s to 6.64 s**, with socket timeouts down from **455 to 0**. | [Trial evidence](https://github.com/steve8659/robot-black-box/blob/main/projects/ingestion_load_lab/copy-ten-trial-results.json) |
| [Telemetry Fault Benchmark](https://github.com/steve8659/robot-black-box/tree/main/projects/telemetry_validation) · Robotics simulation validation | Replayed **1,088,569** logged observations from physical iRobot platforms and measured how different deadlines changed staleness alerts. | [Recorded log results](https://github.com/steve8659/robot-black-box/blob/main/projects/telemetry_validation/mrclam-cadence-results.json) |
| [Rover Localization Under Sensor Loss](https://github.com/steve8659/robot-black-box/tree/main/projects/localization_lab) · Robotics state estimation | Fused simulated wheel encoders and gyro rates. Under 1°/s gyro bias, calibration cut heading RMSE during a 3.5 s position-fix outage from **4.94° to 2.78°** against uncalibrated fusion. | [Sensor fusion results](https://github.com/steve8659/robot-black-box/blob/main/projects/localization_lab/encoder-gyro-results.json) |
