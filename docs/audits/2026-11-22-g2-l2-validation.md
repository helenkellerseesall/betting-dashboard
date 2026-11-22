# G2-L2 Walk-Forward Validation Report — 2026-11-22

Read-only over season gamelog caches (574 batters, 271 pitchers, newest game 2026-09-27) + 79 captured ladder file(s). No lookahead: every prediction fit on strictly-prior games at production floors.

## Half-life bake-off (out-of-sample tail calibration)

| config | pooled n-weighted \|gap\| | pooled Brier | pairs |
|---|---|---|---|
| none **← FROZEN v1** | 0.9pp | 0.08632 | 817846 |

**Frozen v1 constant: halfLife = none (unweighted)** — chosen on measured out-of-sample calibration, not assumption (CA answer iii).

## Per-family verdicts (at the frozen config)

PASS bar: every bucket with n≥150 must have |stated−realized| ≤ max(1.5pp, 20% relative).

### hits — **PASS** (128664 walk-forward pairs)
all 7 eligible buckets within the bar

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 29280 | 1.0% | 0.6% | 0.3pp | yes |
| 2-5% | 18891 | 3.2% | 2.5% | 0.8pp | yes |
| 5-10% | 17157 | 7.3% | 6.2% | 1.2pp | yes |
| 10-20% | 15971 | 14.7% | 14.3% | 0.5pp | yes |
| 20-35% | 17026 | 26.3% | 25.8% | 0.4pp | yes |
| 35-50% | 9178 | 43.3% | 45.8% | 2.5pp | yes |
| 50-100% | 21161 | 59.9% | 60.8% | 0.8pp | yes |

Last-30d slice (reporting only): 0-2% n=8539 gap 0.5pp · 2-5% n=5047 gap 0.8pp · 5-10% n=4490 gap 1.7pp · 10-20% n=4156 gap 0.9pp · 20-35% n=4360 gap 0.5pp · 35-50% n=2468 gap 0.3pp · 50-100% n=5464 gap 1.0pp

### totalBases — **PASS** (240250 walk-forward pairs)
all 7 eligible buckets within the bar

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 46238 | 1.2% | 1.3% | 0.1pp | yes |
| 2-5% | 46707 | 3.3% | 3.5% | 0.2pp | yes |
| 5-10% | 36156 | 7.2% | 8.2% | 1.1pp | yes |
| 10-20% | 36137 | 14.4% | 15.8% | 1.5pp | yes |
| 20-35% | 29641 | 26.6% | 26.7% | 0.1pp | yes |
| 35-50% | 19768 | 42.0% | 39.7% | 2.3pp | yes |
| 50-100% | 25603 | 63.1% | 58.4% | 4.7pp | yes |

Last-30d slice (reporting only): 0-2% n=14477 gap 0.0pp · 2-5% n=12459 gap 0.2pp · 5-10% n=9468 gap 0.9pp · 10-20% n=9512 gap 1.1pp · 20-35% n=7603 gap 0.5pp · 35-50% n=5244 gap 2.3pp · 50-100% n=6423 gap 4.4pp

### rbis — **PASS_WITH_CORRECTION** (133851 walk-forward pairs)
raw curve STOP (1 bucket(s) breach |gap| ≤ max(1.5pp, 20% rel): 50-100% gap 18.4pp n=281) but the bucket-corrected re-fit PASSES on the held-out half (all 6 eligible buckets within the bar); correction map committed — consumption requires the gated runbook re-point

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 45762 | 0.9% | 1.3% | 0.4pp | yes |
| 2-5% | 25535 | 3.3% | 3.6% | 0.4pp | yes |
| 5-10% | 18944 | 7.2% | 8.0% | 0.8pp | yes |
| 10-20% | 17163 | 14.0% | 14.2% | 0.1pp | yes |
| 20-35% | 18617 | 27.6% | 27.2% | 0.4pp | yes |
| 35-50% | 7549 | 39.8% | 32.1% | 7.7pp | yes |
| 50-100% | 281 | 52.2% | 33.8% | 18.4pp | yes |

Last-30d slice (reporting only): 0-2% n=13604 gap 0.1pp · 2-5% n=6621 gap 0.3pp · 5-10% n=4972 gap 0.6pp · 10-20% n=4318 gap 0.0pp · 20-35% n=5025 gap 0.2pp · 35-50% n=1793 gap 6.4pp · 50-100% n=58 gap 14.2pp

### runs — **PASS** (106170 walk-forward pairs)
all 7 eligible buckets within the bar

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 34269 | 0.8% | 0.8% | 0.1pp | yes |
| 2-5% | 15696 | 3.2% | 2.9% | 0.3pp | yes |
| 5-10% | 14757 | 7.3% | 7.1% | 0.2pp | yes |
| 10-20% | 11818 | 13.6% | 13.0% | 0.6pp | yes |
| 20-35% | 14577 | 28.4% | 31.3% | 2.9pp | yes |
| 35-50% | 13657 | 41.2% | 39.4% | 1.8pp | yes |
| 50-100% | 1396 | 53.3% | 45.0% | 8.3pp | yes |

Last-30d slice (reporting only): 0-2% n=9971 gap 0.2pp · 2-5% n=3750 gap 0.4pp · 5-10% n=4132 gap 0.3pp · 10-20% n=2770 gap 1.6pp · 20-35% n=3968 gap 2.0pp · 35-50% n=3548 gap 1.2pp · 50-100% n=323 gap 3.4pp

### ks — **PASS** (26552 walk-forward pairs)
all 7 eligible buckets within the bar

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 768 | 1.2% | 0.9% | 0.3pp | yes |
| 2-5% | 2243 | 3.5% | 2.5% | 1.0pp | yes |
| 5-10% | 2614 | 7.3% | 6.8% | 0.5pp | yes |
| 10-20% | 3504 | 14.5% | 13.6% | 0.8pp | yes |
| 20-35% | 3269 | 27.1% | 26.9% | 0.2pp | yes |
| 35-50% | 2643 | 42.2% | 41.2% | 1.0pp | yes |
| 50-100% | 11511 | 81.4% | 79.8% | 1.6pp | yes |

Last-30d slice (reporting only): 0-2% n=382 gap 0.6pp · 2-5% n=856 gap 1.5pp · 5-10% n=914 gap 0.8pp · 10-20% n=1145 gap 1.7pp · 20-35% n=1081 gap 1.2pp · 35-50% n=837 gap 2.8pp · 50-100% n=3883 gap 4.4pp

### stolenBases — **STOP** (61252 walk-forward pairs)
1 bucket(s) breach |gap| ≤ max(1.5pp, 20% rel): 20-35% gap 5.9pp n=1408

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 37677 | 0.4% | 0.9% | 0.5pp | yes |
| 2-5% | 9538 | 3.4% | 3.2% | 0.2pp | yes |
| 5-10% | 6982 | 7.3% | 7.0% | 0.3pp | yes |
| 10-20% | 5639 | 13.7% | 11.5% | 2.1pp | yes |
| 20-35% | 1408 | 24.7% | 18.8% | 5.9pp | yes |
| 35-50% | 8 | 36.7% | 0.0% | 36.7pp | thin |
| 50-100% | 0 | — | — | — | thin |

Last-30d slice (reporting only): 0-2% n=10641 gap 0.2pp · 2-5% n=2601 gap 0.7pp · 5-10% n=1826 gap 0.7pp · 10-20% n=1392 gap 1.1pp · 20-35% n=373 gap 3.9pp · 35-50% n=1 gap 35.2pp

### doubles — **STOP** (75220 walk-forward pairs)
2 bucket(s) breach |gap| ≤ max(1.5pp, 20% rel): 5-10% gap 3.4pp n=6774; 20-35% gap 7.3pp n=4430

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 35428 | 0.7% | 0.8% | 0.1pp | yes |
| 2-5% | 9998 | 3.1% | 2.9% | 0.2pp | yes |
| 5-10% | 6774 | 7.8% | 11.1% | 3.4pp | yes |
| 10-20% | 18562 | 14.7% | 14.5% | 0.2pp | yes |
| 20-35% | 4430 | 23.1% | 15.8% | 7.3pp | yes |
| 35-50% | 28 | 36.7% | 10.7% | 26.0pp | thin |
| 50-100% | 0 | — | — | — | thin |

Last-30d slice (reporting only): 0-2% n=9963 gap 0.0pp · 2-5% n=2440 gap 0.2pp · 5-10% n=1869 gap 2.3pp · 10-20% n=5094 gap 0.8pp · 20-35% n=854 gap 7.2pp · 35-50% n=1 gap 35.4pp

### triples — **STOP** (45887 walk-forward pairs)
2 bucket(s) breach |gap| ≤ max(1.5pp, 20% rel): 2-5% gap 1.6pp n=6665; 5-10% gap 3.7pp n=1711

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 37411 | 0.3% | 0.7% | 0.5pp | yes |
| 2-5% | 6665 | 3.5% | 1.9% | 1.6pp | yes |
| 5-10% | 1711 | 6.6% | 3.0% | 3.7pp | yes |
| 10-20% | 100 | 11.4% | 3.0% | 8.4pp | thin |
| 20-35% | 0 | — | — | — | thin |
| 35-50% | 0 | — | — | — | thin |
| 50-100% | 0 | — | — | — | thin |

Last-30d slice (reporting only): 0-2% n=10697 gap 0.3pp · 2-5% n=1580 gap 1.7pp · 5-10% n=247 gap 1.2pp · 10-20% n=21 gap 11.0pp

## Axis B — market-ladder scoreboard

2197028 captured rung rows across 79 file(s) → 303634 joined to curves · **272342 settled / 31292 pending** · 164674 disagreements scored (our Brier 0.1501 vs market 0.1474).



## Honest caveats

- Axis A validates curves against the same gamelog source they fit from (different games — strictly prior fitting — but shared measurement); Axis B is the external check and is thin until the store accumulates.
- Bake-off + verdicts recompute nightly-safe: deterministic over on-disk caches; the frozen half-life changes ONLY via a new committed report.
- HR is not curve-fit in v1 (approved); pitcher outs excluded v1 (43pp engine-level miscalibration).
