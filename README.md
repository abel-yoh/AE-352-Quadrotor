# AE 352 Quadrotor Digital Twin

`Quadrotor Drone Digital Twin.ipynb` integrates the 17-state model and runs the hover, circle, and takeoff-to-landing demonstrations with provisional test parameters. The notebook also runs open-loop sign checks and a separate disturbed-hover test.

## Run the notebook

The pinned packages in `requirements.txt` require Python 3.12 or newer. This notebook was verified with CPython 3.14.6 from Anaconda. Use the same environment for installation and the notebook kernel.

```sh
python -m pip install -r requirements.txt
python -m notebook
```

Run these commands from the project directory. Open `Quadrotor Drone Digital Twin.ipynb` and choose **Restart Kernel and Run All Cells**. Check the printed provisional results, terminal events, and actuator and battery summaries for PG1–PG3.

## Enter physical parameters

Use the active `p = DroneParameters(...)` block in Section 2. Enter documented values using the units in the preceding table. Keep the task-specific test fixtures intact. Run the entire notebook after any change. Input validation rejects infeasible hover, and the mission checks assess tracking, limits, and completion for the selected set.

The default block is for simulation testing. Each mission starts with a fresh battery. PG3 starts at ground-level release with pre-spooled rotors, so the energy tally starts at release and excludes spool-up. Touchdown speed comes from the integrated ground-contact event.

## Export results

Run All displays plots and diagnostics with `EXPORT_RESULTS = False`. To intentionally overwrite the report PNGs and `provisional_performance.csv` in `Figures/` with the current run, set `EXPORT_RESULTS = True` in Section 18 and run the final cell. Restore `False` afterward. The tracked files in `Figures/` are the earlier provisional M3 outputs.
