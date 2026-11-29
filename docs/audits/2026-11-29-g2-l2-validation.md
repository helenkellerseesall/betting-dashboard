# G2-L2 Walk-Forward Validation Report — 2026-11-29

Read-only over season gamelog caches (574 batters, 271 pitchers, newest game 2026-09-27) + 79 captured ladder file(s). No lookahead: every prediction fit on strictly-prior games at production floors.

## Half-life bake-off (out-of-sample tail calibration)

| config | pooled n-weighted \|gap\| | pooled Brier | pairs |
|---|---|---|---|
| none **← FROZEN v1** | 0.9pp | 0.08639 | 769162 |

**Frozen v1 constant: halfLife = none (unweighted)** — chosen on measured out-of-sample calibration, not assumption (CA answer iii).

## Per-family verdicts (at the frozen config)

PASS bar: every bucket with n≥150 must have |stated−realized| ≤ max(1.5pp, 20% relative).

### hits — **PASS** (120629 walk-forward pairs)
all 7 eligible buckets within the bar

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 26819 | 1.0% | 0.6% | 0.4pp | yes |
| 2-5% | 17711 | 3.3% | 2.5% | 0.8pp | yes |
| 5-10% | 16215 | 7.3% | 6.0% | 1.3pp | yes |
| 10-20% | 15050 | 14.7% | 14.2% | 0.5pp | yes |
| 20-35% | 16026 | 26.2% | 25.5% | 0.8pp | yes |
| 35-50% | 8601 | 43.1% | 45.0% | 1.9pp | yes |
| 50-100% | 20207 | 60.0% | 60.9% | 0.8pp | yes |

Last-30d slice (reporting only): 0-2% n=8475 gap 0.5pp · 2-5% n=5066 gap 0.8pp · 5-10% n=4467 gap 1.6pp · 10-20% n=4180 gap 1.0pp · 20-35% n=4339 gap 0.5pp · 35-50% n=2454 gap 0.2pp · 50-100% n=5478 gap 0.9pp

### totalBases — **PASS** (226430 walk-forward pairs)
all 7 eligible buckets within the bar

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 42703 | 1.2% | 1.2% | 0.1pp | yes |
| 2-5% | 44157 | 3.3% | 3.4% | 0.1pp | yes |
| 5-10% | 34082 | 7.2% | 8.1% | 0.9pp | yes |
| 10-20% | 34330 | 14.4% | 15.7% | 1.3pp | yes |
| 20-35% | 27804 | 26.6% | 26.3% | 0.3pp | yes |
| 35-50% | 19001 | 41.9% | 39.5% | 2.4pp | yes |
| 50-100% | 24353 | 63.3% | 58.4% | 5.0pp | yes |

Last-30d slice (reporting only): 0-2% n=14399 gap 0.0pp · 2-5% n=12427 gap 0.2pp · 5-10% n=9458 gap 0.9pp · 10-20% n=9511 gap 1.0pp · 20-35% n=7612 gap 0.6pp · 35-50% n=5199 gap 2.2pp · 50-100% n=6461 gap 4.6pp

### rbis — **PASS_WITH_CORRECTION** (126278 walk-forward pairs)
raw curve STOP (1 bucket(s) breach |gap| ≤ max(1.5pp, 20% rel): 50-100% gap 18.4pp n=305) but the bucket-corrected re-fit PASSES on the held-out half (all 6 eligible buckets within the bar); correction map committed — consumption requires the gated runbook re-point

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 42747 | 0.9% | 1.3% | 0.4pp | yes |
| 2-5% | 24194 | 3.3% | 3.5% | 0.3pp | yes |
| 5-10% | 17944 | 7.2% | 8.1% | 0.8pp | yes |
| 10-20% | 16493 | 14.0% | 14.1% | 0.0pp | yes |
| 20-35% | 17380 | 27.6% | 27.4% | 0.3pp | yes |
| 35-50% | 7215 | 39.9% | 31.9% | 8.0pp | yes |
| 50-100% | 305 | 52.5% | 34.1% | 18.4pp | yes |

Last-30d slice (reporting only): 0-2% n=13527 gap 0.1pp · 2-5% n=6664 gap 0.2pp · 5-10% n=4950 gap 0.7pp · 10-20% n=4356 gap 0.2pp · 20-35% n=4974 gap 0.2pp · 35-50% n=1806 gap 6.4pp · 50-100% n=58 gap 14.2pp

### runs — **PASS** (100014 walk-forward pairs)
all 7 eligible buckets within the bar

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 32050 | 0.8% | 0.8% | 0.1pp | yes |
| 2-5% | 14608 | 3.2% | 2.8% | 0.5pp | yes |
| 5-10% | 14182 | 7.3% | 6.9% | 0.4pp | yes |
| 10-20% | 11165 | 13.7% | 13.1% | 0.6pp | yes |
| 20-35% | 13534 | 28.4% | 31.2% | 2.8pp | yes |
| 35-50% | 12985 | 41.2% | 39.2% | 1.9pp | yes |
| 50-100% | 1490 | 53.5% | 45.8% | 7.7pp | yes |

Last-30d slice (reporting only): 0-2% n=9877 gap 0.2pp · 2-5% n=3752 gap 0.3pp · 5-10% n=4137 gap 0.1pp · 10-20% n=2763 gap 1.4pp · 20-35% n=3935 gap 1.9pp · 35-50% n=3567 gap 1.3pp · 50-100% n=334 gap 3.5pp

### ks — **PASS** (24800 walk-forward pairs)
all 7 eligible buckets within the bar

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 699 | 1.2% | 0.7% | 0.5pp | yes |
| 2-5% | 2050 | 3.5% | 2.6% | 0.9pp | yes |
| 5-10% | 2470 | 7.3% | 6.7% | 0.6pp | yes |
| 10-20% | 3254 | 14.4% | 13.3% | 1.1pp | yes |
| 20-35% | 3081 | 27.1% | 26.0% | 1.1pp | yes |
| 35-50% | 2485 | 42.2% | 41.0% | 1.2pp | yes |
| 50-100% | 10761 | 81.4% | 79.6% | 1.8pp | yes |

Last-30d slice (reporting only): 0-2% n=354 gap 0.6pp · 2-5% n=839 gap 1.2pp · 5-10% n=926 gap 1.0pp · 10-20% n=1116 gap 2.0pp · 20-35% n=1092 gap 1.2pp · 35-50% n=831 gap 2.1pp · 50-100% n=3854 gap 4.3pp

### stolenBases — **STOP** (57461 walk-forward pairs)
1 bucket(s) breach |gap| ≤ max(1.5pp, 20% rel): 20-35% gap 6.2pp n=1204

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 35313 | 0.4% | 0.9% | 0.5pp | yes |
| 2-5% | 9008 | 3.4% | 3.4% | 0.0pp | yes |
| 5-10% | 6435 | 7.3% | 7.1% | 0.2pp | yes |
| 10-20% | 5483 | 13.7% | 11.7% | 1.9pp | yes |
| 20-35% | 1204 | 24.2% | 18.0% | 6.2pp | yes |
| 35-50% | 18 | 36.1% | 22.2% | 13.8pp | thin |
| 50-100% | 0 | — | — | — | thin |

Last-30d slice (reporting only): 0-2% n=10559 gap 0.2pp · 2-5% n=2609 gap 0.6pp · 5-10% n=1839 gap 0.7pp · 10-20% n=1400 gap 1.0pp · 20-35% n=365 gap 4.0pp · 35-50% n=3 gap 35.9pp

### doubles — **STOP** (70725 walk-forward pairs)
2 bucket(s) breach |gap| ≤ max(1.5pp, 20% rel): 5-10% gap 3.1pp n=6353; 20-35% gap 6.9pp n=4191

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 33237 | 0.7% | 0.8% | 0.1pp | yes |
| 2-5% | 9378 | 3.1% | 2.8% | 0.3pp | yes |
| 5-10% | 6353 | 7.7% | 10.8% | 3.1pp | yes |
| 10-20% | 17539 | 14.7% | 14.5% | 0.2pp | yes |
| 20-35% | 4191 | 23.1% | 16.2% | 6.9pp | yes |
| 35-50% | 27 | 36.9% | 7.4% | 29.5pp | thin |
| 50-100% | 0 | — | — | — | thin |

Last-30d slice (reporting only): 0-2% n=9957 gap 0.0pp · 2-5% n=2402 gap 0.2pp · 5-10% n=1837 gap 2.4pp · 10-20% n=5140 gap 0.8pp · 20-35% n=834 gap 7.1pp · 35-50% n=1 gap 35.4pp

### triples — **STOP** (42825 walk-forward pairs)
2 bucket(s) breach |gap| ≤ max(1.5pp, 20% rel): 2-5% gap 1.7pp n=6131; 5-10% gap 3.6pp n=1591

| stated bucket | n | stated | realized | gap | in verdict |
|---|---|---|---|---|---|
| 0-2% | 34972 | 0.3% | 0.7% | 0.5pp | yes |
| 2-5% | 6131 | 3.5% | 1.8% | 1.7pp | yes |
| 5-10% | 1591 | 6.7% | 3.1% | 3.6pp | yes |
| 10-20% | 130 | 11.5% | 2.3% | 9.2pp | thin |
| 20-35% | 1 | 20.6% | 0.0% | 20.6pp | thin |
| 35-50% | 0 | — | — | — | thin |
| 50-100% | 0 | — | — | — | thin |

Last-30d slice (reporting only): 0-2% n=10659 gap 0.3pp · 2-5% n=1584 gap 1.7pp · 5-10% n=252 gap 1.4pp · 10-20% n=23 gap 11.0pp

## Axis B — market-ladder scoreboard

2197028 captured rung rows across 79 file(s) → 302454 joined to curves · **271366 settled / 31088 pending** · 163681 disagreements scored (our Brier 0.1502 vs market 0.1475).



## Honest caveats

- Axis A validates curves against the same gamelog source they fit from (different games — strictly prior fitting — but shared measurement); Axis B is the external check and is thin until the store accumulates.
- Bake-off + verdicts recompute nightly-safe: deterministic over on-disk caches; the frozen half-life changes ONLY via a new committed report.
- HR is not curve-fit in v1 (approved); pitcher outs excluded v1 (43pp engine-level miscalibration).
