# Kosmos 0.1.191: darwin/arm64 performance

Source commit: f95212d85a99a7f7864fd50cc92fdc63e72b11f0

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.190.

Overall medians across 43 operators: FPS 58.00, CPU 34.45%, memory 1418.36 MiB, sustained peak 1480.14 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.191/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.79 | — | 71.81 | 1354.52 | 1392.16 | Full operator | memory MiB: 1332.80 → 1354.52 (1.63%) |
| media:picture | 57.90 | — | 10.54 | 846.98 | 940.47 | Full operator | FPS: 57.94 → 57.90 (-0.07%) |
| media:audio | 58.95 | — | 91.30 | 1181.78 | 1252.91 | Full operator | FPS: 58.95 → 58.95 (-0.00%); memory MiB: 1166.03 → 1181.78 (1.35%); sustained peak memory MiB: 1235.36 → 1252.91 (1.42%) |
| shader | 58.97 | — | 96.39 | 1533.36 | 1581.13 | Full operator | FPS: 59.91 → 58.97 (-1.57%) |
| granular | 58.03 | — | 39.51 | 1601.84 | 1639.52 | Full operator | FPS: 58.87 → 58.03 (-1.44%); CPU %: 37.50 → 39.51 (5.34%) |
| motion-blur | 59.00 | — | 92.46 | 1566.84 | 1601.44 | Full operator | FPS: 59.94 → 59.00 (-1.57%); CPU %: 92.36 → 92.46 (0.10%) |
| gaussian-blur | 58.93 | — | 36.61 | 1404.30 | 1475.72 | Full operator | CPU %: 31.11 → 36.61 (17.68%); sustained peak memory MiB: 1461.08 → 1475.72 (1.00%) |
| slit-scan | 59.94 | — | 82.98 | 1493.91 | 1553.30 | Full operator | memory MiB: 1488.59 → 1493.91 (0.36%) |
| feedback | 59.97 | — | 82.79 | 1574.59 | 1612.98 | Full operator | memory MiB: 1552.88 → 1574.59 (1.40%); sustained peak memory MiB: 1601.19 → 1612.98 (0.74%) |
| levels | 58.85 | — | 33.60 | 1447.70 | 1502.84 | Full operator | FPS: 58.97 → 58.85 (-0.20%); memory MiB: 1424.41 → 1447.70 (1.64%); sustained peak memory MiB: 1467.34 → 1502.84 (2.42%) |
| curves | 58.93 | — | 30.95 | 1441.03 | 1492.00 | Full operator | FPS: 58.95 → 58.93 (-0.03%); memory MiB: 1409.50 → 1441.03 (2.24%); sustained peak memory MiB: 1460.03 → 1492.00 (2.19%) |
| hue-saturation | 58.00 | — | 28.82 | 1407.45 | 1486.89 | Full operator | FPS: 58.08 → 58.00 (-0.14%); memory MiB: 1373.33 → 1407.45 (2.48%); sustained peak memory MiB: 1423.86 → 1486.89 (4.43%) |
| slow-motion | 58.95 | — | 33.53 | 1954.89 | 1992.16 | Full operator | memory MiB: 1899.11 → 1954.89 (2.94%); sustained peak memory MiB: 1962.72 → 1992.16 (1.50%) |
| video-input | 58.96 | 16.37 | 34.63 | 1470.24 | 1550.27 | Full operator | memory MiB: 1458.60 → 1470.24 (0.80%); sustained peak memory MiB: 1533.14 → 1550.27 (1.12%) |
| audio-input | 58.05 | — | 43.78 | 1376.42 | 1397.67 | Full operator | CPU %: 43.59 → 43.78 (0.43%); memory MiB: 1370.42 → 1376.42 (0.44%); sustained peak memory MiB: 1375.49 → 1397.67 (1.61%) |
| audio-output | 58.97 | — | 58.74 | 1433.05 | 1453.08 | Full operator | CPU %: 58.52 → 58.74 (0.38%) |
| display | 58.95 | — | 48.47 | 1516.17 | 1565.91 | Full operator | No measured decrease |
| texture-share | 57.99 | — | 27.84 | 1455.60 | 1480.14 | Full operator | CPU %: 23.93 → 27.84 (16.35%) |
| key-trigger | 57.93 | — | 18.25 | 914.61 | 1043.66 | Full operator | CPU %: 17.30 → 18.25 (5.49%) |
| osc-in | 57.96 | — | 75.97 | 1139.11 | 1218.67 | Full operator | sustained peak memory MiB: 1183.63 → 1218.67 (2.96%) |
| osc-out | 58.01 | — | 17.50 | 945.55 | 1034.88 | Full operator | CPU %: 9.57 → 17.50 (82.89%) |
| table | 57.97 | — | 18.32 | 927.70 | 950.06 | Full operator | CPU %: 14.36 → 18.32 (27.54%) |
| text | 58.96 | — | 38.86 | 1343.27 | 1414.81 | Full operator | CPU %: 32.70 → 38.86 (18.83%) |
| value | 57.96 | — | 19.15 | 960.05 | 990.78 | Full operator | CPU %: 14.36 → 19.15 (33.33%) |
| value-curve | 57.98 | — | 21.13 | 1016.52 | 1039.49 | Full operator | CPU %: 17.21 → 21.13 (22.83%) |
| number-text | 57.98 | — | 20.28 | 986.74 | 1020.99 | Full operator | CPU %: 16.28 → 20.28 (24.52%) |
| comparator | 57.95 | — | 20.13 | 1002.42 | 1026.41 | Full operator | CPU %: 16.30 → 20.13 (23.53%) |
| remap | 57.99 | — | 19.38 | 1010.89 | 1028.36 | Full operator | CPU %: 16.27 → 19.38 (19.12%) |
| switch | 57.95 | — | 20.23 | 1027.58 | 1041.99 | Full operator | CPU %: 17.24 → 20.23 (17.39%) |
| waveform | 58.95 | — | 101.33 | 1556.49 | 1575.25 | Full operator | No measured decrease |
| audio-analysis | 57.92 | — | 90.56 | 1292.22 | 1310.63 | Full operator | No measured decrease |
| video-laser | 58.94 | — | 47.49 | 1534.52 | 1569.89 | Full operator | CPU %: 39.60 → 47.49 (19.93%) |
| contours | 58.01 | — | 36.44 | 1570.55 | 1627.74 | Full operator | CPU %: 32.58 → 36.44 (11.87%); memory MiB: 1567.38 → 1570.55 (0.20%); sustained peak memory MiB: 1619.10 → 1627.74 (0.53%) |
| vector-shapes | 57.99 | — | 34.45 | 1417.97 | 1506.00 | Full operator | CPU %: 30.68 → 34.45 (12.32%) |
| model-player | 58.93 | — | 33.94 | 1468.53 | 1530.22 | Full operator | CPU %: 30.66 → 33.94 (10.68%); sustained peak memory MiB: 1508.85 → 1530.22 (1.42%) |
| wireframe | 57.04 | — | 35.88 | 1418.36 | 1457.89 | Full operator | memory MiB: 1416.08 → 1418.36 (0.16%) |
| vector-transform | 55.95 | — | 24.92 | 1418.08 | 1487.78 | Full operator | FPS: 55.98 → 55.95 (-0.06%); CPU %: 24.86 → 24.92 (0.23%); sustained peak memory MiB: 1470.42 → 1487.78 (1.18%) |
| trim-paths | 55.90 | — | 23.04 | 1442.66 | 1477.75 | Full operator | FPS: 55.94 → 55.90 (-0.07%); CPU %: 22.95 → 23.04 (0.36%) |
| vector-image | 55.88 | — | 85.83 | 1733.55 | 1767.13 | Full operator | No measured decrease |
| laser-output | 55.95 | — | 24.00 | 1462.27 | 1603.63 | GPU preview; Helios unavailable | No measured decrease |
| speech-to-text | 54.95 | — | 87.83 | 2154.89 | 2164.03 | Full operator | FPS: 54.97 → 54.95 (-0.04%); CPU %: 87.37 → 87.83 (0.52%) |
| prompt-shaper | 55.94 | — | 19.23 | 1119.67 | 1297.63 | Full operator | CPU %: 16.28 → 19.23 (18.10%) |
| stream-diffusion | 56.02 | — | 33.14 | 5478.30 | 5526.46 | Full operator | memory MiB: 5459.40 → 5478.30 (0.35%); sustained peak memory MiB: 5511.13 → 5526.46 (0.28%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 9 | 9 | GPU runtime |
| numbers-and-tables | passed | 3 | 3 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| event-horizon | passed | 1 | 0 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
