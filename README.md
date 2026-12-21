# Steven Rorer

I build reliable backend systems for robotics simulations and evaluate AI against checkable telemetry.

## Featured work

All five projects run in [Robot Black Box](https://github.com/steve8659/robot-black-box), a simulated rover platform that connects job execution, telemetry, and incident replay.

| Project | Measured result | See it run |
| --- | --- | --- |
| [Grounded Incident Summaries](https://github.com/steve8659/robot-black-box/tree/main/projects/incident_summaries) · Applied AI | The model-assisted pipeline got **28/30** held-out operator questions right across five recordings. The rules-only baseline got **19/30**. | [Cited answers](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/05_Cited_Operator_QA_Demo.mp4) |
| [Simulation Job Queue](https://github.com/steve8659/robot-black-box/tree/main/projects/simulation_queue) · Backend and platform | Workers recovered an expired lease and rejected a stale result. The acceptance test verified a completed job and cited replay with **585 readings**. | [Worker recovery](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/01_Simulation_Queue_Demo.mp4) |
| [Telemetry Ingestion Load Lab](https://github.com/steve8659/robot-black-box/tree/main/projects/ingestion_load_lab) · Backend performance | At **200 concurrent clients**, median p95 fell from **6.39 s to 5.08 s** in matched local trials. | [Load test](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/02_Telemetry_Ingestion_Load_Demo.mp4) |
| [Telemetry Fault Benchmark](https://github.com/steve8659/robot-black-box/tree/main/projects/telemetry_validation) · Robotics simulation validation | False loss alerts fell from **96 to 0** while finding all **143** missing readings across 60 simulated replays. | [Fault replay](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/03_Telemetry_Fault_Benchmark_Demo.mp4) |
| [Rover Localization Under Sensor Loss](https://github.com/steve8659/robot-black-box/tree/main/projects/localization_lab) · Robotics state estimation | After position fixes returned, position RMSE fell from **0.377 m to 0.045 m** with sensor fusion across eight seeded runs. | [Localization recovery](https://github.com/steve8659/robot-black-box/blob/main/docs/demos/04_Rover_Localization_Demo.mp4) |
