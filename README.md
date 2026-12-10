# AE 352 Quadrotor Digital Twin

`Quadrotor Drone Digital Twin.ipynb` integrates the 17-state model and runs the hover, circle, and takeoff-to-landing demonstrations with the final team-supplied physical parameters. The notebook also runs open-loop sign checks and a separate disturbed-hover test.

## Run the notebook

The pinned packages in `requirements.txt` require Python 3.12 or newer. This notebook was verified with CPython 3.14.6 from Anaconda. Use the same environment for installation and the notebook kernel.

```sh
python -m pip install -r requirements.txt
python -m notebook
```

Run these commands from the project directory. Open `Quadrotor Drone Digital Twin.ipynb` and choose **Restart Kernel and Run All Cells**. Check the printed results, terminal events, and actuator and battery summaries for PG1–PG3.

## Enter physical parameters

Use the active `p = DroneParameters(...)` block in Section 2. Enter documented values using the units in the preceding table. Keep the task-specific test fixtures intact. Run the entire notebook after any change. Input validation rejects infeasible hover, and the mission checks assess tracking, limits, and completion for the selected set.

The active set uses 19.536 Wh of usable battery energy (80% of 24.42 Wh nominal), a slender-rod inertia estimate for one propeller, and a constant combined motor/ESC efficiency of 0.68 based on near-hover operation.

Each mission starts with a fresh battery. PG3 starts at ground-level release with rotors at 101% of hover speed. The energy tally excludes pre-release spool-up. Touchdown speed comes from the integrated ground-contact event. The reduced model omits wind, fuselage drag, variable rotor inflow, and rotor–body gyroscopic coupling.

The four motor shaft torques drive the rotor-speed states and are the only flight inputs. Under the retained yaw model they also create an instantaneous body reaction, which is relevant to a literal reading of ER2's rotor-speed-only wording.

## Verified results

All 30 code cells and the existing tests passed in a fresh Anaconda CPython 3.14.6 kernel with the existing controller gains. The documented engineering tracking bands apply to simulated performance. The 0.01 m/s touchdown speed cap comes from the project specification.

| Goal | Result | Measured performance | Used / remaining |
|---|---|---|---|
| PG1 | PASS | 120 s at 1 m, zero sampled altitude error and drift | 3.882 / 15.654 Wh |
| PG2 | PASS | 60 s with peak radius, speed and altitude errors of 0.002887 m, 0.004162 m/s and 0.00000242 m | 1.941 / 17.595 Wh |
| PG3 | PASS | Both legs took 5 s and averaged 1.00116 m/s. Both three-second holds stayed in band. Yaw changed −90.00016°. Touchdown occurred at 158 s at 0.00800 m/s. | 5.121 / 14.415 Wh |

PG3 reached the commanded tilt limit at 138 of 7,902 recorded times. All three goals stayed within the rotor speed and shaft torque limits. The separate disturbed-hover test recovered by 2.68 s and reached the zero-torque bound at one recorded time. All checks passed again with tighter solver tolerances and finer integration and output steps. The largest PG3 position change at common sample times was 4.43e-6 m.

## Export results

Run All displays plots and diagnostics with `EXPORT_RESULTS = False`. To overwrite the nine report PNGs and [final_performance.csv](Figures/final_performance.csv) with the current run, set `EXPORT_RESULTS = True` in Section 18 and run the final cell. Restore `False` afterward. The files in `Figures/` reflect the M4 run.

## AI assistance

OpenAI Codex applied the team-supplied parameters, ran the notebook and independent numerical checks, regenerated the report artifacts, and drafted the M4 documentation. ChatGPT ran an independent review of the final results.
