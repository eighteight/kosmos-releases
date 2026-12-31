# Kosmos 0.1.195: darwin/arm64 performance

Source commit: 57e987031d0d9b95db8d9e7fa373febac5be4bc0

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.191.

Overall medians across 44 operators: FPS 58.13, CPU 35.90%, memory 1393.09 MiB, sustained peak 1440.42 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.195/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.24 | — | 72.14 | 1356.58 | 1411.53 | Full operator | FPS: 58.79 → 58.24 (-0.93%); CPU %: 71.81 → 72.14 (0.46%); memory MiB: 1354.52 → 1356.58 (0.15%); sustained peak memory MiB: 1392.16 → 1411.53 (1.39%) |
| media:picture | 58.92 | — | 12.40 | 864.81 | 1045.33 | Full operator | CPU %: 10.54 → 12.40 (17.73%); memory MiB: 846.98 → 864.81 (2.10%); sustained peak memory MiB: 940.47 → 1045.33 (11.15%) |
| media:audio | 57.98 | — | 100.76 | 1138.84 | 1237.58 | Full operator | FPS: 58.95 → 57.98 (-1.65%); CPU %: 91.30 → 100.76 (10.36%) |
| shader | 58.98 | — | 103.17 | 1505.61 | 1584.69 | Full operator | CPU %: 96.39 → 103.17 (7.03%); sustained peak memory MiB: 1581.13 → 1584.69 (0.23%) |
| granular | 58.01 | — | 40.23 | 1592.06 | 1637.80 | Full operator | FPS: 58.03 → 58.01 (-0.02%); CPU %: 39.51 → 40.23 (1.83%) |
| motion-blur | 58.95 | — | 100.01 | 1545.14 | 1594.66 | Full operator | FPS: 59.00 → 58.95 (-0.09%); CPU %: 92.46 → 100.01 (8.17%) |
| gaussian-blur | 58.91 | — | 36.39 | 1371.66 | 1431.16 | Full operator | FPS: 58.93 → 58.91 (-0.04%) |
| crop | 58.78 | — | 35.41 | 1362.23 | 1412.89 | Full operator | New — no baseline |
| slit-scan | 58.97 | — | 92.12 | 1475.17 | 1538.67 | Full operator | FPS: 59.94 → 58.97 (-1.61%); CPU %: 82.98 → 92.12 (11.02%) |
| feedback | 58.97 | — | 90.22 | 1531.17 | 1571.50 | Full operator | FPS: 59.97 → 58.97 (-1.66%); CPU %: 82.79 → 90.22 (8.99%) |
| levels | 58.94 | — | 33.82 | 1417.67 | 1470.03 | Full operator | CPU %: 33.60 → 33.82 (0.66%) |
| curves | 58.92 | — | 34.48 | 1392.81 | 1437.66 | Full operator | FPS: 58.93 → 58.92 (-0.02%); CPU %: 30.95 → 34.48 (11.41%) |
| hue-saturation | 58.91 | — | 32.76 | 1350.84 | 1443.64 | Full operator | CPU %: 28.82 → 32.76 (13.68%) |
| slow-motion | 58.90 | — | 37.37 | 1891.11 | 1973.99 | Full operator | FPS: 58.95 → 58.90 (-0.09%); CPU %: 33.53 → 37.37 (11.44%) |
| video-input | 58.95 | 29.90 | 39.37 | 1466.05 | 1523.69 | Full operator | FPS: 58.96 → 58.95 (-0.00%); CPU %: 34.63 → 39.37 (13.71%) |
| audio-input | 58.95 | — | 42.73 | 1356.89 | 1369.72 | Full operator | No measured decrease |
| audio-output | 58.97 | — | 58.61 | 1405.64 | 1443.91 | Full operator | No measured decrease |
| display | 57.99 | — | 52.41 | 1497.08 | 1537.42 | Full operator | FPS: 58.95 → 57.99 (-1.64%); CPU %: 48.47 → 52.41 (8.13%) |
| texture-share | 58.92 | — | 29.63 | 1400.45 | 1509.31 | Full operator | CPU %: 27.84 → 29.63 (6.44%); sustained peak memory MiB: 1480.14 → 1509.31 (1.97%) |
| key-trigger | 58.71 | — | 20.08 | 900.69 | 933.89 | Full operator | CPU %: 18.25 → 20.08 (10.04%) |
| osc-in | 57.94 | — | 76.52 | 1181.64 | 1197.91 | Full operator | FPS: 57.96 → 57.94 (-0.03%); CPU %: 75.97 → 76.52 (0.73%); memory MiB: 1139.11 → 1181.64 (3.73%) |
| osc-out | 58.82 | — | 13.33 | 921.92 | 1093.38 | Full operator | sustained peak memory MiB: 1034.88 → 1093.38 (5.65%) |
| table | 58.00 | — | 17.24 | 905.00 | 950.77 | Full operator | sustained peak memory MiB: 950.06 → 950.77 (0.07%) |
| text | 58.93 | — | 33.97 | 1347.33 | 1388.06 | Full operator | FPS: 58.96 → 58.93 (-0.06%); memory MiB: 1343.27 → 1347.33 (0.30%) |
| value | 58.82 | — | 18.18 | 951.02 | 997.06 | Full operator | sustained peak memory MiB: 990.78 → 997.06 (0.63%) |
| value-curve | 58.88 | — | 20.20 | 1009.85 | 1047.05 | Full operator | sustained peak memory MiB: 1039.49 → 1047.05 (0.73%) |
| number-text | 58.97 | — | 20.02 | 971.64 | 1013.16 | Full operator | No measured decrease |
| comparator | 58.01 | — | 20.11 | 981.95 | 1009.44 | Full operator | No measured decrease |
| remap | 56.73 | — | 19.25 | 993.60 | 1060.02 | Full operator | FPS: 57.99 → 56.73 (-2.18%); sustained peak memory MiB: 1028.36 → 1060.02 (3.08%) |
| switch | 55.92 | — | 19.13 | 1002.50 | 1077.92 | Full operator | FPS: 57.95 → 55.92 (-3.51%); sustained peak memory MiB: 1041.99 → 1077.92 (3.45%) |
| waveform | 55.91 | — | 108.54 | 1584.88 | 1599.75 | Full operator | FPS: 58.95 → 55.91 (-5.16%); CPU %: 101.33 → 108.54 (7.12%); memory MiB: 1556.49 → 1584.88 (1.82%); sustained peak memory MiB: 1575.25 → 1599.75 (1.56%) |
| audio-analysis | 54.90 | — | 97.78 | 1314.64 | 1326.44 | Full operator | FPS: 57.92 → 54.90 (-5.22%); CPU %: 90.56 → 97.78 (7.97%); memory MiB: 1292.22 → 1314.64 (1.74%); sustained peak memory MiB: 1310.63 → 1326.44 (1.21%) |
| video-laser | 56.87 | — | 54.23 | 1436.91 | 1611.69 | Full operator | FPS: 58.94 → 56.87 (-3.51%); CPU %: 47.49 → 54.23 (14.20%); sustained peak memory MiB: 1569.89 → 1611.69 (2.66%) |
| contours | 56.83 | — | 30.63 | 1506.06 | 1560.13 | Full operator | FPS: 58.01 → 56.83 (-2.02%) |
| vector-shapes | 55.90 | — | 32.50 | 1382.80 | 1439.97 | Full operator | FPS: 57.99 → 55.90 (-3.61%) |
| model-player | 56.04 | — | 36.59 | 1447.55 | 1502.78 | Full operator | FPS: 58.93 → 56.04 (-4.92%); CPU %: 33.94 → 36.59 (7.81%) |
| wireframe | 55.96 | — | 38.25 | 1393.36 | 1440.88 | Full operator | FPS: 57.04 → 55.96 (-1.88%); CPU %: 35.88 → 38.25 (6.61%) |
| vector-transform | 56.88 | — | 28.69 | 1406.88 | 1438.44 | Full operator | CPU %: 24.92 → 28.69 (15.11%) |
| trim-paths | 56.81 | — | 26.73 | 1419.63 | 1488.13 | Full operator | CPU %: 23.04 → 26.73 (16.04%); sustained peak memory MiB: 1477.75 → 1488.13 (0.70%) |
| vector-image | 56.86 | — | 89.27 | 1708.33 | 1733.60 | Full operator | CPU %: 85.83 → 89.27 (4.01%) |
| laser-output | 56.02 | — | 28.70 | 1423.25 | 1575.66 | GPU preview; Helios unavailable | CPU %: 24.00 → 28.70 (19.58%) |
| speech-to-text | 54.95 | — | 88.30 | 2139.91 | 2151.32 | Full operator | FPS: 54.95 → 54.95 (-0.01%); CPU %: 87.83 → 88.30 (0.54%) |
| prompt-shaper | 56.82 | — | 20.11 | 1090.57 | 1314.67 | Full operator | CPU %: 19.23 → 20.11 (4.57%); sustained peak memory MiB: 1297.63 → 1314.67 (1.31%) |
| stream-diffusion | 56.89 | — | 38.00 | 5464.38 | 5523.29 | Full operator | CPU %: 33.14 → 38.00 (14.68%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 10 | 10 | GPU runtime |
| numbers-and-tables | passed | 3 | 3 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| event-horizon | passed | 1 | 0 | GPU preview; Helios unavailable |
| bouncing-ball | passed | 2 | 2 | GPU runtime |
| game-of-life | passed | 1 | 0 | GPU runtime |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
