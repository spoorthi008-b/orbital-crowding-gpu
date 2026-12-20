Orbital Crowding and Collision Screening on the GPU

Screening about 13,900 satellites and debris objects for close approaches using public orbit data,
then estimating collision probabilities with GPU Monte Carlo simulation.

Status
Phases 1 to 4 complete: data, orbit propagation, GPU screening, conjunction analysis, collision probability.

Data : Orbit data (TLEs) from CelesTrak, downloaded on 17 Dec 2026: Starlink, OneWeb, Iridium, weather and
science satellites, plus debris from the Fengyun-1C, Cosmos 2251, Iridium 33 and Cosmos 1408 breakups.
This is a subset, not the full catalog, and about three quarters of it is Starlink. Objects whose TLE was
more than 7 days old were dropped. Screening window: one hour from 18 Dec 2026 09:49 UTC, in 10 second steps.

Phase 1: orbit crowding
![Altitude histogram](altitude_histogram.png)
![3D orbits](orbits_3d.png)

The large spike near 480 km is Starlink, which SpaceX announced it would lower from 550 km during 2026.
Altitude here is distance from Earth's centre minus 6378 km, so it can be off by up to about 20 km depending on latitude.

Phase 2-3: conjunction screening
- 13,876 objects, 360 time steps, tiled PyTorch distance checks on a T4 GPU (about 10 minutes; the same code took about 16 minutes on a CPU).
- Checked first against a slow NumPy reference on a 1,000 object sample: identical results.
- Search distance 85 km, because objects move up to about 150 km between 10 second samples. 586,600 hits from 225,503 distinct pairs.
- Docked or co-orbiting objects (relative speed under 0.5 km/s) were removed because they cant be counted. Fast crossings reach about 15 km/s.
- Closest approach estimated by a straight-line relative-motion model, which matched exact SGP4 re-propagation for the 15 closest pairs.
- Result: 6,496 close fast encounters (under 10 km, over 2 km/s) in one hour. 6,246 are Starlink with Starlink and 115 are debris with debris.

![Conjunction overview](conjunctions_overview.png)

Phase 4: collision probability
- Monte Carlo simulation on the GPU: 1 million samples per encounter, 6,496 encounters (about 6.5 billion samples in about 6 seconds on a T4).
- Checked against the analytic 2D formula: median ratio 1.04 on encounters above 1e-5, and agreement within about 4% on the top five using 50 million samples.
- Under the base assumptions the largest Pc is about 4e-5, 29 encounters are above 1e-5, and none are above 1e-4.

![Pc overview](pc_overview.png)

Example encounter
![Encounter animation](encounter.gif)

The highest-probability encounter in this hour: two debris fragments (Cosmos 2251 and Fengyun-1C) are crossing at about 14.8 km/s, with an estimated miss distance of about 0.8 km. At this zoom the objects look like they collide, but the real gap is shown on the right. This is a screening result, not a collision prediction.

Assumptions (not measured): radial and cross-track error 0.3 km; in-track error 1 km plus 1.5 km per day of
TLE age; combined hard-body radius 10 m; independent Gaussian errors. Results depend strongly on these:
halving or doubling the radius changes every Pc by a factor of 4, and larger uncertainty lowers the
largest Pc (probability dilution). TLEs carry no covariance, so these are screening numbers.

Limitations
- TLE accuracy is about a kilometre or worse. These are not collision predictions.
- The uncertainty values and hard-body radius are assumptions and still need literature references.
- The dataset is a subset and Starlink-heavy. Starlink satellites are operated and can manoeuvre.
- Results have not yet been compared against an independent conjunction service.
- Results depend on the data download date.

Files
- Untitled0.ipynb: Phase 1 (data and crowding plots)
- 02_screening.ipynb: Phases 2 to 4
- active_full.tle: the orbit data used
- conjunctions_under_10km.csv, conjunctions_with_pc.csv, top15_exact_check.csv: results

Authors
Spoorthi Bheemineni and Madhavi Sakhamuri 
