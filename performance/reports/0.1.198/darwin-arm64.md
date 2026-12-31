# Kosmos 0.1.198: darwin/arm64 performance

Source commit: 2c0642bcb283bbbba35f7baa3ae351453698d44f

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.197.

Overall medians across 44 operators: FPS 57.96, CPU 34.80%, memory 1372.99 MiB, sustained peak 1435.54 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.198/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.90 | — | 69.15 | 1358.41 | 1391.87 | Full operator | FPS: 58.95 → 58.90 (-0.10%); CPU %: 68.33 → 69.15 (1.20%); memory MiB: 1358.23 → 1358.41 (0.01%) |
| media:picture | 57.97 | — | 12.41 | 1012.44 | 1085.31 | Full operator | FPS: 57.98 → 57.97 (-0.00%); CPU %: 10.51 → 12.41 (18.08%); memory MiB: 876.62 → 1012.44 (15.49%); sustained peak memory MiB: 947.94 → 1085.31 (14.49%) |
| media:audio | 57.96 | — | 97.14 | 1185.67 | 1261.31 | Full operator | FPS: 57.97 → 57.96 (-0.00%); CPU %: 96.13 → 97.14 (1.05%); sustained peak memory MiB: 1255.91 → 1261.31 (0.43%) |
| shader | 58.99 | — | 94.22 | 1520.48 | 1578.17 | Full operator | FPS: 58.99 → 58.99 (-0.02%) |
| granular | 58.85 | — | 36.64 | 1611.42 | 1678.30 | Full operator | CPU %: 34.67 → 36.64 (5.68%); memory MiB: 1598.56 → 1611.42 (0.80%); sustained peak memory MiB: 1659.53 → 1678.30 (1.13%) |
| motion-blur | 58.96 | — | 95.30 | 1552.09 | 1596.38 | Full operator | No measured decrease |
| gaussian-blur | 58.89 | — | 34.53 | 1388.69 | 1462.03 | Full operator | FPS: 58.97 → 58.89 (-0.13%); CPU %: 31.86 → 34.53 (8.38%) |
| crop | 58.90 | — | 31.76 | 1365.83 | 1412.77 | Full operator | No measured decrease |
| slit-scan | 58.97 | — | 90.03 | 1498.23 | 1542.64 | Full operator | memory MiB: 1491.63 → 1498.23 (0.44%) |
| feedback | 59.00 | — | 89.11 | 1544.91 | 1588.00 | Full operator | No measured decrease |
| levels | 58.93 | — | 35.53 | 1409.33 | 1449.13 | Full operator | FPS: 58.96 → 58.93 (-0.05%); CPU %: 33.64 → 35.53 (5.63%) |
| curves | 58.94 | — | 34.71 | 1392.59 | 1445.08 | Full operator | CPU %: 33.68 → 34.71 (3.05%); memory MiB: 1392.28 → 1392.59 (0.02%); sustained peak memory MiB: 1437.78 → 1445.08 (0.51%) |
| hue-saturation | 58.89 | — | 31.52 | 1354.55 | 1455.88 | Full operator | sustained peak memory MiB: 1446.99 → 1455.88 (0.61%) |
| slow-motion | 58.91 | — | 35.36 | 1907.49 | 1966.70 | Full operator | No measured decrease |
| video-input | 58.97 | 29.86 | 37.67 | 1473.08 | 1524.77 | Full operator | CPU %: 37.60 → 37.67 (0.17%) |
| audio-input | 58.87 | — | 43.54 | 1357.67 | 1369.09 | Full operator | FPS: 58.93 → 58.87 (-0.09%) |
| audio-output | 58.94 | — | 59.53 | 1397.52 | 1426.00 | Full operator | FPS: 58.94 → 58.94 (-0.00%); CPU %: 58.61 → 59.53 (1.57%) |
| display | 58.92 | — | 54.45 | 1517.94 | 1555.81 | Full operator | No measured decrease |
| texture-share | 58.14 | — | 29.72 | 1417.20 | 1476.05 | Full operator | No measured decrease |
| key-trigger | 57.98 | — | 17.26 | 900.83 | 1026.14 | Full operator | sustained peak memory MiB: 972.10 → 1026.14 (5.56%) |
| osc-in | 57.95 | — | 79.49 | 1187.91 | 1201.56 | Full operator | No measured decrease |
| osc-out | 57.95 | — | 11.63 | 922.53 | 1093.45 | Full operator | CPU %: 11.48 → 11.63 (1.31%) |
| table | 57.95 | — | 15.36 | 919.08 | 963.99 | Full operator | No measured decrease |
| text | 57.99 | — | 34.89 | 1337.20 | 1412.35 | Full operator | CPU %: 33.61 → 34.89 (3.80%); memory MiB: 1336.95 → 1337.20 (0.02%) |
| value | 57.92 | — | 17.37 | 946.05 | 995.02 | Full operator | CPU %: 16.30 → 17.37 (6.59%) |
| value-curve | 57.96 | — | 18.20 | 1003.13 | 1050.14 | Full operator | No measured decrease |
| number-text | 57.95 | — | 18.25 | 978.86 | 1021.20 | Full operator | No measured decrease |
| comparator | 57.94 | — | 18.27 | 984.06 | 1016.39 | Full operator | CPU %: 18.18 → 18.27 (0.47%) |
| remap | 56.99 | — | 18.19 | 990.66 | 1022.78 | Full operator | CPU %: 16.29 → 18.19 (11.72%) |
| switch | 55.87 | — | 17.28 | 1008.16 | 1040.91 | Full operator | FPS: 55.95 → 55.87 (-0.14%) |
| waveform | 55.90 | — | 106.18 | 1605.17 | 1617.61 | Full operator | FPS: 55.90 → 55.90 (-0.00%); CPU %: 101.01 → 106.18 (5.12%) |
| audio-analysis | 54.88 | — | 89.25 | 1342.00 | 1352.55 | Full operator | memory MiB: 1332.89 → 1342.00 (0.68%); sustained peak memory MiB: 1349.46 → 1352.55 (0.23%) |
| video-laser | 56.00 | — | 39.67 | 1570.28 | 1613.00 | Full operator | FPS: 56.01 → 56.00 (-0.02%); CPU %: 37.75 → 39.67 (5.08%); memory MiB: 1449.61 → 1570.28 (8.32%) |
| contours | 56.07 | — | 29.72 | 1605.50 | 1652.21 | Full operator | FPS: 56.83 → 56.07 (-1.35%); memory MiB: 1533.44 → 1605.50 (4.70%); sustained peak memory MiB: 1564.78 → 1652.21 (5.59%) |
| vector-shapes | 55.97 | — | 30.63 | 1412.72 | 1515.72 | Full operator | FPS: 55.99 → 55.97 (-0.03%); memory MiB: 1410.55 → 1412.72 (0.15%); sustained peak memory MiB: 1457.91 → 1515.72 (3.97%) |
| model-player | 55.94 | — | 34.68 | 1376.97 | 1447.53 | Full operator | FPS: 55.94 → 55.94 (-0.00%); CPU %: 33.75 → 34.68 (2.75%) |
| wireframe | 55.93 | — | 38.26 | 1338.81 | 1376.44 | Full operator | FPS: 55.95 → 55.93 (-0.03%) |
| vector-transform | 55.97 | — | 23.83 | 1348.46 | 1410.30 | Full operator | No measured decrease |
| trim-paths | 55.95 | — | 28.65 | 1369.02 | 1420.44 | Full operator | FPS: 55.95 → 55.95 (-0.01%); CPU %: 27.69 → 28.65 (3.46%) |
| vector-image | 56.89 | — | 89.30 | 1693.16 | 1717.08 | Full operator | CPU %: 88.22 → 89.30 (1.22%) |
| laser-output | 55.94 | — | 24.78 | 1403.17 | 1557.24 | GPU preview; Helios unavailable | FPS: 56.00 → 55.94 (-0.11%) |
| speech-to-text | 54.95 | — | 89.97 | 2112.46 | 2132.69 | Full operator | No measured decrease |
| prompt-shaper | 55.92 | — | 17.21 | 1126.06 | 1309.55 | Full operator | FPS: 56.00 → 55.92 (-0.14%); CPU %: 15.36 → 17.21 (12.04%) |
| stream-diffusion | 56.86 | — | 36.03 | 5458.85 | 5504.82 | Full operator | FPS: 56.90 → 56.86 (-0.07%); memory MiB: 5453.13 → 5458.85 (0.10%); sustained peak memory MiB: 5474.68 → 5504.82 (0.55%) |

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
| drop-the-ball | passed | 2 | 2 | GPU runtime |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
