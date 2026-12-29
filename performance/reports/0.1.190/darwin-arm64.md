# Kosmos 0.1.190: darwin/arm64 performance

Source commit: facdab8a95eea48550a7612a668c6dd2b86eef2c

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.189.

Overall medians across 43 operators: FPS 55.95, CPU 32.70%, memory 1419.53 MiB, sustained peak 1461.38 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.190/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.40 | — | 73.09 | 1332.80 | 1392.94 | Full operator | memory MiB: 1259.25 → 1332.80 (5.84%); sustained peak memory MiB: 1288.31 → 1392.94 (8.12%) |
| media:picture | 57.94 | — | 12.44 | 982.51 | 1146.31 | Full operator | FPS: 57.95 → 57.94 (-0.01%); CPU %: 8.70 → 12.44 (42.96%); memory MiB: 867.26 → 982.51 (13.29%); sustained peak memory MiB: 953.87 → 1146.31 (20.17%) |
| media:audio | 58.95 | — | 95.34 | 1166.03 | 1235.36 | Full operator | FPS: 58.95 → 58.95 (-0.01%); CPU %: 91.60 → 95.34 (4.08%) |
| shader | 59.91 | — | 96.42 | 1543.41 | 1586.61 | Full operator | No measured decrease |
| granular | 58.87 | — | 37.50 | 1620.45 | 1690.83 | Full operator | No measured decrease |
| motion-blur | 59.94 | — | 92.36 | 1586.49 | 1612.61 | Full operator | No measured decrease |
| gaussian-blur | 58.91 | — | 31.11 | 1406.33 | 1461.08 | Full operator | No measured decrease |
| slit-scan | 59.94 | — | 85.46 | 1488.59 | 1557.14 | Full operator | FPS: 59.94 → 59.94 (-0.00%) |
| feedback | 59.03 | — | 90.28 | 1552.88 | 1601.19 | Full operator | CPU %: 87.64 → 90.28 (3.02%) |
| levels | 58.97 | — | 35.47 | 1424.41 | 1467.34 | Full operator | CPU %: 35.46 → 35.47 (0.03%) |
| curves | 58.95 | — | 32.55 | 1409.50 | 1460.03 | Full operator | FPS: 58.95 → 58.95 (-0.01%) |
| hue-saturation | 58.08 | — | 30.64 | 1373.33 | 1423.86 | Full operator | No measured decrease |
| slow-motion | 58.85 | — | 34.57 | 1899.11 | 1962.72 | Full operator | No measured decrease |
| video-input | 55.92 | 29.90 | 40.72 | 1458.60 | 1533.14 | Full operator | FPS: 57.97 → 55.92 (-3.54%); CPU %: 36.08 → 40.72 (12.85%) |
| audio-input | 55.95 | — | 43.59 | 1370.42 | 1375.49 | Full operator | FPS: 58.93 → 55.95 (-5.05%) |
| audio-output | 56.93 | — | 58.52 | 1437.49 | 1461.38 | Full operator | FPS: 58.94 → 56.93 (-3.41%) |
| display | 55.90 | — | 51.99 | 1576.44 | 1619.66 | Full operator | FPS: 58.95 → 55.90 (-5.17%); CPU %: 50.28 → 51.99 (3.41%) |
| texture-share | 56.03 | — | 23.93 | 1501.33 | 1541.69 | Full operator | FPS: 58.90 → 56.03 (-4.87%); memory MiB: 1484.38 → 1501.33 (1.14%); sustained peak memory MiB: 1524.78 → 1541.69 (1.11%) |
| key-trigger | 55.94 | — | 17.30 | 933.69 | 1050.16 | Full operator | FPS: 57.92 → 55.94 (-3.43%); CPU %: 16.31 → 17.30 (6.07%) |
| osc-in | 55.91 | — | 84.32 | 1167.75 | 1183.63 | Full operator | FPS: 57.99 → 55.91 (-3.59%); CPU %: 74.92 → 84.32 (12.55%) |
| osc-out | 55.94 | — | 9.57 | 949.38 | 1043.61 | Full operator | FPS: 57.94 → 55.94 (-3.45%) |
| table | 55.90 | — | 14.36 | 940.75 | 978.42 | Full operator | FPS: 57.96 → 55.90 (-3.56%) |
| text | 56.75 | — | 32.70 | 1347.55 | 1441.88 | Full operator | FPS: 57.96 → 56.75 (-2.09%); CPU %: 32.67 → 32.70 (0.11%) |
| value | 55.94 | — | 14.36 | 975.30 | 1055.35 | Full operator | FPS: 57.96 → 55.94 (-3.49%) |
| value-curve | 55.89 | — | 17.21 | 1041.55 | 1135.83 | Full operator | FPS: 57.98 → 55.89 (-3.60%); CPU %: 16.31 → 17.21 (5.47%); sustained peak memory MiB: 1082.63 → 1135.83 (4.91%) |
| number-text | 55.88 | — | 16.28 | 1005.44 | 1031.50 | Full operator | FPS: 57.89 → 55.88 (-3.46%) |
| comparator | 55.91 | — | 16.30 | 1013.69 | 1039.86 | Full operator | FPS: 57.94 → 55.91 (-3.50%); CPU %: 16.30 → 16.30 (0.00%) |
| remap | 55.90 | — | 16.27 | 1025.13 | 1098.44 | Full operator | FPS: 57.91 → 55.90 (-3.47%); CPU %: 15.38 → 16.27 (5.72%) |
| switch | 55.87 | — | 17.24 | 1043.83 | 1128.27 | Full operator | FPS: 57.97 → 55.87 (-3.62%); memory MiB: 1037.33 → 1043.83 (0.63%); sustained peak memory MiB: 1061.72 → 1128.27 (6.27%) |
| waveform | 55.94 | — | 108.14 | 1595.99 | 1612.35 | Full operator | FPS: 58.96 → 55.94 (-5.12%); CPU %: 100.40 → 108.14 (7.71%); memory MiB: 1569.02 → 1595.99 (1.72%); sustained peak memory MiB: 1602.89 → 1612.35 (0.59%) |
| audio-analysis | 54.96 | — | 94.24 | 1331.91 | 1338.10 | Full operator | FPS: 57.96 → 54.96 (-5.17%); CPU %: 88.60 → 94.24 (6.37%); memory MiB: 1320.55 → 1331.91 (0.86%) |
| video-laser | 55.93 | — | 39.60 | 1539.00 | 1589.21 | Full operator | FPS: 58.92 → 55.93 (-5.06%); CPU %: 38.74 → 39.60 (2.22%); memory MiB: 1482.02 → 1539.00 (3.85%) |
| contours | 56.72 | — | 32.58 | 1567.38 | 1619.10 | Full operator | FPS: 58.93 → 56.72 (-3.75%); CPU %: 29.86 → 32.58 (9.09%); memory MiB: 1557.14 → 1567.38 (0.66%); sustained peak memory MiB: 1594.92 → 1619.10 (1.52%) |
| vector-shapes | 55.95 | — | 30.68 | 1419.53 | 1507.06 | Full operator | FPS: 57.98 → 55.95 (-3.49%); sustained peak memory MiB: 1505.99 → 1507.06 (0.07%) |
| model-player | 55.89 | — | 30.66 | 1478.35 | 1508.85 | Full operator | FPS: 57.94 → 55.89 (-3.55%) |
| wireframe | 55.97 | — | 37.66 | 1416.08 | 1461.16 | Full operator | FPS: 57.99 → 55.97 (-3.49%); CPU %: 35.60 → 37.66 (5.80%) |
| vector-transform | 55.98 | — | 24.86 | 1448.06 | 1470.42 | Full operator | FPS: 58.06 → 55.98 (-3.58%); CPU %: 22.03 → 24.86 (12.84%); memory MiB: 1447.41 → 1448.06 (0.05%) |
| trim-paths | 55.94 | — | 22.95 | 1454.21 | 1487.06 | Full operator | FPS: 58.00 → 55.94 (-3.55%); memory MiB: 1449.64 → 1454.21 (0.31%) |
| vector-image | 54.90 | — | 87.37 | 1749.33 | 1792.96 | Full operator | FPS: 57.88 → 54.90 (-5.15%); CPU %: 86.64 → 87.37 (0.83%) |
| laser-output | 55.91 | — | 24.93 | 1490.30 | 1621.30 | GPU preview; Helios unavailable | FPS: 58.00 → 55.91 (-3.60%); CPU %: 24.21 → 24.93 (2.98%); memory MiB: 1460.52 → 1490.30 (2.04%) |
| speech-to-text | 54.97 | — | 87.37 | 2157.54 | 2224.05 | Full operator | FPS: 57.93 → 54.97 (-5.11%); memory MiB: 2134.89 → 2157.54 (1.06%); sustained peak memory MiB: 2179.83 → 2224.05 (2.03%) |
| prompt-shaper | 55.85 | — | 16.28 | 1148.32 | 1345.64 | Full operator | FPS: 57.96 → 55.85 (-3.63%); memory MiB: 1148.11 → 1148.32 (0.02%) |
| stream-diffusion | 55.97 | — | 36.15 | 5459.40 | 5511.13 | Full operator | FPS: 58.97 → 55.97 (-5.08%) |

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
