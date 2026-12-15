# Saved Bed Mesh

Snapshot: 2026-12-15  
Sources: `eddyng.cfg` and `printer.cfg` (`SAVE_CONFIG`, profile `default`).

## Mesh configuration

| Parameter | Value |
|---|---|
| Probe count | 10 x 10 |
| Configured mesh minimum | 5, 10 mm |
| Configured mesh maximum | 215, 215 mm |
| Saved mesh minimum | 5.0, 10.0 mm |
| Saved mesh maximum | 214.97, 214.93 mm |
| Configured scan speed | 200 mm/s |
| Horizontal move Z | 2.0 mm |
| Algorithm | Bicubic |
| Saved mesh interpolation PPS | 2, 2 |
| Saved bicubic tension | 0.2 |
| Adaptive margin | 5.0 mm |

## Saved measurement statistics

- Points: 100
- Minimum: -0.233881 mm
- Maximum: 0.593952 mm
- Range: 0.827833 mm

## Original measurement matrix (mm)

Rows and columns are preserved in the order stored in the configuration.

```csv
0.593952,0.495188,0.407631,0.326944,0.247878,0.162146,0.086744,0.024668,-0.035539,-0.077979
0.484898,0.411313,0.315767,0.235097,0.161741,0.093159,0.015811,-0.041892,-0.089547,-0.153837
0.406141,0.334615,0.260589,0.177425,0.107178,0.046552,-0.028768,-0.085858,-0.138238,-0.205919
0.363897,0.301037,0.224628,0.147987,0.084155,0.027754,-0.041456,-0.100210,-0.149137,-0.226017
0.330014,0.263756,0.194231,0.124965,0.073022,0.008317,-0.059172,-0.108088,-0.159091,-0.233881
0.295194,0.242287,0.174106,0.105521,0.048712,0.003918,-0.060556,-0.100654,-0.145799,-0.216125
0.264162,0.215765,0.154233,0.099555,0.046552,0.006062,-0.045511,-0.083057,-0.121238,-0.180684
0.242682,0.197467,0.138792,0.085911,0.028604,-0.009014,-0.052331,-0.085858,-0.118837,-0.172461
0.250277,0.193805,0.134217,0.084155,0.034337,0.018909,-0.047325,-0.082171,-0.108088,-0.157641
0.265352,0.200324,0.133396,0.082903,0.029454,-0.010426,-0.052768,-0.079817,-0.097834,-0.129640
```

## Limitations

This is a stored mesh, not a new live measurement. The values are specific to this printer and build plate. They are probe-derived height estimates, not independent measurements of mechanical flatness. Do not reuse this matrix on another printer.

See [Credits](../CREDITS.md).
