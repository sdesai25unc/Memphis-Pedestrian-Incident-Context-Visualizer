# Segment-inheritance jurisdiction method — audit

*Read/compute only · all spatial math in EPSG:32136 · new files; originals untouched.*
  candidate centerline segments near state routes: 3692 of 55141

## Phase 1 — segment ownership tagging

| Ownership | segments | miles |
|---|---|---|
| Interstate (TDOT) | 577 | 136.4 |
| Interstate ramp | 997 | 132.1 |
| TDOT state route | 1695 | 167.9 |
| City of Memphis | 51872 | 5151.3 |

- Raw `state_routes.geojson` mileage: **168.4 mi**; tagged "TDOT state route" centerline mileage: **167.9 mi** (centerline can differ from the single state-route line where a divided road has two carriageways or alignments differ).

- Overlap-fraction (ov10) distribution among candidates:
```
  [0.0, 0.1): 1264
  [0.1, 0.3): 572
  [0.3, 0.6): 80
  [0.6, 0.85): 32
  [0.85, 1.01): 1744
```

- Spot checks (Ownership mix by name key):
    POPLAR     : {'City of Memphis': 263, 'TDOT state route': 108, 'Interstate ramp': 22}
    LAMAR      : {'TDOT state route': 162, 'Interstate ramp': 51, 'City of Memphis': 9}
    SUMMER     : {'TDOT state route': 83, 'City of Memphis': 50}
    UNION      : {'TDOT state route': 77, 'City of Memphis': 26, 'Interstate ramp': 23}
    WINCHESTER : {'City of Memphis': 229, 'Interstate ramp': 34, 'TDOT state route': 1}
    GETWELL    : {'TDOT state route': 64, 'City of Memphis': 39, 'Interstate ramp': 29}
    AIRWAYS    : {'City of Memphis': 65, 'TDOT state route': 19, 'Interstate ramp': 7}
    INTERSTATE : {'Interstate (TDOT)': 577}

- Ambiguous segments to review (30–60% overlap, or >=60% with name mismatch & <85% tight overlap): **143**
```
  N MCLEAN BLVD              ov10=1.00 name_match=False MTFCC=S1400
  E RAINES RD                ov10=1.00 name_match=False MTFCC=S1200
  INTERSTATE 55 W            ov10=1.00 name_match=False MTFCC=S1100
  MADISON AVE TO S DANNY THO ov10=1.00 name_match=False MTFCC=S1630
  EMERGENCY CROSSOVER        ov10=1.00 name_match=False MTFCC=S1740
  EMERGENCY CROSSOVER        ov10=1.00 name_match=False MTFCC=S1740
  E HOLMES RD                ov10=1.00 name_match=False MTFCC=S1400
  RIDGEWAY RD                ov10=1.00 name_match=False MTFCC=S1200
  WEST DR                    ov10=1.00 name_match=False MTFCC=S1400
  EMERGENCY CROSSOVER        ov10=1.00 name_match=False MTFCC=S1740
  E RAINES RD                ov10=1.00 name_match=False MTFCC=S1200
  WINCHESTER RD TO 385 W     ov10=1.00 name_match=False MTFCC=S1630
  CONCORDE RD                ov10=0.99 name_match=False MTFCC=S1400
  S CAMILLA ST               ov10=0.97 name_match=False MTFCC=S1400
  GAYOSO AVE                 ov10=0.97 name_match=False MTFCC=S1400
  MADISON AVE TO S DANNY THO ov10=0.97 name_match=False MTFCC=S1630
  E H CRUMP BLVD TO RIVERSID ov10=0.96 name_match=False MTFCC=S1630
  WINCHESTER RD              ov10=0.96 name_match=False MTFCC=S1200
  MADISON AVE TO S DANNY THO ov10=0.95 name_match=False MTFCC=S1630
  MONROE AVE                 ov10=0.94 name_match=False MTFCC=S1400
```

Wrote shelby_crashes_named_seg.csv, shelby_crashes_classified_seg.csv, deadliest_streets_seg.csv (594 streets).

## Phase 3 — old (distance) vs new (segment) split

**ALL crashes**

| method | City | TDOT | Interstate | Interstate ramp |
|---|---|---|---|---|
| OLD distance (n=1524) | 1127 (74.0%) | 397 (26.0%) | (in City) | (in City) |
| NEW segment, surface (n=1491) | 1182 (79.3%) | 309 (20.7%) | 24 sep. | 9 sep. |

**FATAL crashes**

| method | City | TDOT | Interstate | Interstate ramp |
|---|---|---|---|---|
| OLD distance (n=194) | 133 (68.6%) | 61 (31.4%) | (in City) | (in City) |
| NEW segment, surface (n=182) | 128 (70.3%) | 54 (29.7%) | 10 sep. | 2 sep. |

**Crashes that changed label: 479 of 1524** (reconciles: sum still 1524; fatal 194).

```
  TDOT               -> TDOT state route   : 253
  TDOT               -> City of Memphis    : 137
  City of Memphis    -> TDOT state route   : 56
  City of Memphis    -> Interstate (TDOT)  : 21
  City of Memphis    -> Interstate ramp    : 5
  TDOT               -> Interstate ramp    : 4
  TDOT               -> Interstate (TDOT)  : 3
```

**Wide-arterial old-vs-new** (crash counts by jurisdiction):

| street | OLD City/TDOT | NEW City/TDOT/Int/Ramp |
|---|---|---|
| POPLAR | 35/20 | 34/21/0/0 |
| LAMAR | 3/32 | 0/35/0/0 |
| SUMMER | 7/19 | 1/25/0/0 |
| UNION | 6/39 | 2/43/0/0 |
| JACKSON | 4/19 | 1/22/0/0 |
| PARK | 29/3 | 32/0/0/0 |
| GETWELL | 16/4 | 12/8/0/0 |
| WINCHESTER | 33/0 | 32/0/0/1 |
| AIRWAYS | 10/10 | 14/6/0/0 |

**Join-quality watchlist** — 3 of the 137 TDOT→City crashes sit on a segment that overlaps a state route ≥30% yet was tagged City (possible under-tagged carriageway / name gap — eyeball these; the rest are genuine city cross-streets near intersections):
```
  300968447 E RAINES RD          ov10=1.00 oldDistToSR=3.5m  (35.03850,-89.91717)
  300981287 N BELLEVUE BLVD      ov10=0.90 oldDistToSR=10.5m  (35.15429,-90.01961)
  300953626 JACKSON AVE          ov10=0.39 oldDistToSR=2.8m  (35.17769,-89.93764)
```

**Reframe check:** new surface split City 79.3% vs TDOT 20.7% — City still owns the majority of surface crashes; fatal surface City 70.3% vs TDOT 29.7%.

## Phase 4 — display layer

Wrote `ownership_segments.geojson`: 2968 Memphis state-route/interstate segments (0.89 MB, simplified, EPSG:4326).
