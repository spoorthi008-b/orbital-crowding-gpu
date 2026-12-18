Orbital Crowding and Collision Screening

GPU-accelerated analysis of satellite and debris orbits using public data.

Current Status
Phase 1 complete: data loading, orbit propagation (SGP4) and altitude crowding analysis.
Next: GPU pairwise screening for close approaches, then collision-probability estimation.

Data : 
Orbit data (TLEs) from CelesTrak, downloaded on 18th Dec 2026. It includes Starlink, OneWeb,
Iridium, weather and science satellites, plus debris from the Fengyun-1C, Cosmos 2251,
Iridium 33 and Cosmos 1408 breakups. This is a subset, not the full catalog, and it is
Starlink-heavy (about three quarters of the objects).

Results so far
![Altitude histogram](altitude_histogram.png)
![3D orbits](orbits_3d.png)

The large spike near 480 km is Starlink, which SpaceX has been moving down from 550 km during 2026.
Altitude is computed as distance from Earth's centre minus 6378 km, so it can be off by up to
about 20 km depending on latitude.

Authors
spoorthi bheemineni and madhavi sakhamuri 
