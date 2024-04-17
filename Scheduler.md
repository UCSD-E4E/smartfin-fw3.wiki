The Smartfin is intended as a modular data acquisition platform.  As noted in https://github.com/UCSD-E4E/smartfin-fw3/wiki/Smartfin-Publish-Data-Format, there are a number of different data ensemble types.  We anticipate there being more ensemble types as we add more sensors, and as we develop more use cases for the Smartfin platform.

Each ensemble has its own ensemble rate/period.  For instance, we may only need Battery status once every 10 seconds, while we would like Temperature once every second, and IMU data 10 times a second.  Some of these may even have some amount of averaging.

The schedule will be defined as a static table in RAM.  Each element in the table will be a data structure encoding the following information:
- Ensemble Delay (how long to wait after deployment start to execute the first ensemble)
- Sample Interval (how long between consecutive measurements)
- Measurements to Accumulate (how many measurements to accumulate before emitting an ensemble)
- Total Ensembles (how many ensembles to emit per deployment)
- Initialization Function
- Measurement Function
- state information (last measurement timestamp, deployment start timestamp, measurement/ensemble counter, ensemble buffer, etc.)

The scheduling module will also provide two functions:
- `initializeSchedule(scheduleTable, startTime)`
- `getNextEvent(scheduleTable, p_nextEvent, p_nextTime)`

`initializeSchedule` takes the `scheduleTable` and for each element in the `scheduleTable`, sets the deployment start timestamp as `startTime`, resets internal state variables, and executes the initialization function.

`getNextEvent` takes the `scheduleTable` and computes the next element that should be run.  The selected element will be placed in `p_nextEvent` and the timestamp that the element should be executed at should be placed in `p_nextTime`.

Currently, the logic as implemented in https://github.com/UCSD-E4E/smartfin-fw2/blob/324b1749315e2d02d8b2e58c57178e95019c6c31/src/scheduler.cpp#L15 prioritizes the interval between measurements.  That is, if the previous measurement was late, all subsequent measurements will continue to be late.  This will result in an accumulation of phase shift for sampling of periodic signals.

The original logic as implemented in https://github.com/UCSD-E4E/smartfin-fw/blob/159aee826ef3426e9f5db051da91fcaa677a1cc4/src/util.h#L11 prioritizes the interval from the initial measurements.  That is, if the previous measurement was late, subsequent measurements will continue to be timed from the initial measurement.

Analysis in https://github.com/UCSD-E4E/smartfin-fw3/blob/main/docs/sampling_algorithm.ipynb shows that the original logic (labeled Increment) introduces fewer spectral artifacts in the sampled signal, and should be used.