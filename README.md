Orbital Crowding and Collision Screening

GPU-accelerated analysis of satellite and debris orbits using public data.

Current Status
Phases 1 to 3 complete: data loading, orbit propagation (SGP4), altitude crowding analysis, and GPU pairwise screening.

Phase 1: 
Data : Orbit data (TLEs) from CelesTrak, downloaded on 18th Dec 2026. It includes Starlink, OneWeb, Iridium, weather and science satellites, plus debris from the Fengyun-1C, Cosmos 2251, Iridium 33 and Cosmos 1408 breakups. This is a subset, not the full catalog, and it is Starlink-heavy (about three quarters of the objects).

Results for phase 1:
![Altitude histogram](altitude_histogram.png)
![3D orbits](orbits_3d.png) 

The large spike near 480 km is Starlink, which SpaceX has been moving down from 550 km during 2026.
Altitude is computed as distance from Earth's centre minus 6378 km, so it can be off by up to
about 20 km depending on latitude.

Phase 2-3: conjunction screening
- 13,876 objects, 1 hour, 10 s steps, tiled PyTorch screening on a T4 GPU (about 10 minutes)
- 586,600 hits within 85 km; 6,496 close fast encounters (<10 km, >=2 km/s)
- Linear closest-approach estimates match exact SGP4 re-propagation for the top 15 pairs
- Screening-grade only: TLE accuracy is about 1 km or worse, so these are not collision predictions

Results for phase 2-3: 
![Conjunction overview](conjunctions_overview.png)

Authors
spoorthi bheemineni and madhavi sakhamuri 
