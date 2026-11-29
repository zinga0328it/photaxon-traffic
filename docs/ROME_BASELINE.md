# Rome reference experiment (reported by maintainer)

2026-11-29. SUMO 1.28.0. Central Rome bounding box (west,south,east,north): 12.45,41.88,12.53,41.93. Geofabrik central Italy OSM extract dated 2026-11-28. Converted with tls.guess and junctions.join. 1544 tlLogic entries (programs, not necessarily unique controllers). Synthetic passenger demand, randomTrips seed 42, 0–3600 seconds, period 2 seconds. Routing emitted 92 warnings for invalid routes; final run reported 1800 inserted vehicles. Reconcile routing warnings with actual route file before drawing conclusions.

Reported run: 4891 s simulated, 15.96 s processing, mean route length 4644.26 m, speed 7.28 m/s, duration 661.60 s, waiting 216.78 s, time loss 305.06 s, departure delay 0.11 s; one yield teleport. SUMO reported four lanes in ten unsafe green phases and conversion reported 24 unbuilt traffic-light programs. These are unresolved limitations. This is an observed reference, not a certified safe baseline or real traffic measurement. Raw data and run logs remain local; no raw files uploaded here.

Map data © OpenStreetMap contributors, ODbL. Record provenance and comply with applicable redistribution terms.
