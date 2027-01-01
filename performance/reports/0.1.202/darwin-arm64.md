# Kosmos 0.1.202: darwin/arm64 performance

Source commit: c78c2c9238a806501b7b746d099773c48fde1221

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.198.

Overall medians across 48 operators: FPS 58.90, CPU 42.72%, memory 1151.41 MiB, sustained peak 1174.59 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.202/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.95 | — | 70.93 | 1352.64 | 1416.52 | Full operator | CPU %: 69.15 → 70.93 (2.57%); sustained peak memory MiB: 1391.87 → 1416.52 (1.77%) |
| media:picture | 57.95 | — | 13.60 | 975.50 | 1163.19 | Full operator | FPS: 57.97 → 57.95 (-0.04%); CPU %: 12.41 → 13.60 (9.55%); sustained peak memory MiB: 1085.31 → 1163.19 (7.18%) |
| media:audio | 58.03 | — | 62.88 | 715.56 | 746.52 | Full operator | No measured decrease |
| shader | 58.93 | — | 55.48 | 1044.64 | 1073.36 | Full operator | FPS: 58.99 → 58.93 (-0.10%) |
| granular | 58.94 | — | 63.38 | 1226.11 | 1234.19 | Full operator | CPU %: 36.64 → 63.38 (72.99%) |
| motion-blur | 58.84 | — | 58.39 | 1146.13 | 1160.39 | Full operator | FPS: 58.96 → 58.84 (-0.21%) |
| gaussian-blur | 58.92 | — | 55.12 | 1090.97 | 1104.28 | Full operator | CPU %: 34.53 → 55.12 (59.64%) |
| crop | 58.97 | — | 55.02 | 1082.67 | 1091.91 | Full operator | CPU %: 31.76 → 55.02 (73.27%) |
| slit-scan | 58.88 | — | 56.31 | 1093.13 | 1102.48 | Full operator | FPS: 58.97 → 58.88 (-0.15%) |
| feedback | 58.94 | — | 56.16 | 1115.64 | 1132.50 | Full operator | FPS: 59.00 → 58.94 (-0.09%) |
| levels | 58.94 | — | 61.32 | 1185.25 | 1212.09 | Full operator | CPU %: 35.53 → 61.32 (72.59%) |
| curves | 58.90 | — | 54.68 | 1075.78 | 1090.88 | Full operator | FPS: 58.94 → 58.90 (-0.07%); CPU %: 34.71 → 54.68 (57.53%) |
| hue-saturation | 58.95 | — | 57.19 | 1071.23 | 1085.50 | Full operator | CPU %: 31.52 → 57.19 (81.46%) |
| slow-motion | 58.94 | — | 64.87 | 1577.80 | 1594.44 | Full operator | CPU %: 35.36 → 64.87 (83.45%) |
| video-input | 58.96 | 29.79 | 60.68 | 1225.69 | 1237.70 | Full operator | FPS: 58.97 → 58.96 (-0.01%); CPU %: 37.67 → 60.68 (61.11%) |
| audio-input | 58.92 | — | 73.40 | 1271.77 | 1284.72 | Full operator | CPU %: 43.54 → 73.40 (68.60%) |
| audio-output | 57.96 | — | 107.07 | 1230.81 | 1268.74 | Full operator | FPS: 58.94 → 57.96 (-1.66%); CPU %: 59.53 → 107.07 (79.86%) |
| display | 57.94 | — | 72.40 | 1291.25 | 1311.80 | Full operator | FPS: 58.92 → 57.94 (-1.67%); CPU %: 54.45 → 72.40 (32.96%) |
| texture-share | 58.93 | — | 38.25 | 1156.70 | 1178.58 | Full operator | CPU %: 29.72 → 38.25 (28.69%) |
| key-trigger | 57.98 | — | 9.56 | 735.36 | 837.20 | Full operator | FPS: 57.98 → 57.98 (-0.01%) |
| osc-in | 57.95 | — | 9.55 | 746.78 | 787.19 | Full operator | No measured decrease |
| osc-out | 58.01 | — | 10.54 | 760.09 | 782.11 | Full operator | No measured decrease |
| table | 58.00 | — | 8.63 | 762.78 | 795.89 | Full operator | No measured decrease |
| text | 58.91 | — | 45.77 | 1139.19 | 1158.38 | Full operator | CPU %: 34.89 → 45.77 (31.17%) |
| value | 57.98 | — | 9.55 | 789.05 | 864.63 | Full operator | No measured decrease |
| value-curve | 58.03 | — | 11.45 | 932.05 | 976.10 | Full operator | No measured decrease |
| number-text | 58.89 | — | 8.59 | 809.31 | 863.70 | Full operator | No measured decrease |
| comparator | 57.97 | — | 7.64 | 821.97 | 868.95 | Full operator | No measured decrease |
| remap | 57.97 | — | 8.58 | 831.02 | 874.13 | Full operator | No measured decrease |
| switch | 57.96 | — | 8.61 | 841.64 | 887.39 | Full operator | No measured decrease |
| waveform | 58.93 | — | 70.52 | 1164.20 | 1170.61 | Full operator | No measured decrease |
| audio-analysis | 58.00 | — | 43.34 | 889.30 | 904.45 | Full operator | No measured decrease |
| video-laser | 58.93 | — | 75.29 | 1229.99 | 1250.10 | Full operator | CPU %: 39.67 → 75.29 (89.79%) |
| contours | 58.96 | — | 64.91 | 1258.64 | 1273.25 | Full operator | CPU %: 29.72 → 64.91 (118.38%) |
| ocean | 57.96 | — | 55.78 | 1786.55 | 1795.66 | Full operator | New — no baseline |
| location | 57.97 | — | 7.64 | 1067.44 | 1190.28 | Full operator | New — no baseline |
| date | 57.99 | — | 7.64 | 1072.60 | 1115.16 | Full operator | New — no baseline |
| clouds | 58.96 | — | 41.92 | 1492.13 | 1505.94 | Full operator | New — no baseline |
| vector-shapes | 58.94 | — | 42.09 | 1445.72 | 1463.69 | Full operator | CPU %: 30.63 → 42.09 (37.44%); memory MiB: 1412.72 → 1445.72 (2.34%) |
| model-player | 58.02 | — | 34.39 | 1472.28 | 1484.75 | Full operator | memory MiB: 1376.97 → 1472.28 (6.92%); sustained peak memory MiB: 1447.53 → 1484.75 (2.57%) |
| wireframe | 58.92 | — | 48.35 | 1487.30 | 1494.83 | Full operator | CPU %: 38.26 → 48.35 (26.38%); memory MiB: 1338.81 → 1487.30 (11.09%); sustained peak memory MiB: 1376.44 → 1494.83 (8.60%) |
| vector-transform | 58.94 | — | 20.95 | 1506.78 | 1518.14 | Full operator | memory MiB: 1348.46 → 1506.78 (11.74%); sustained peak memory MiB: 1410.30 → 1518.14 (7.65%) |
| trim-paths | 58.94 | — | 24.89 | 1483.77 | 1505.88 | Full operator | memory MiB: 1369.02 → 1483.77 (8.38%); sustained peak memory MiB: 1420.44 → 1505.88 (6.01%) |
| vector-image | 58.90 | — | 28.63 | 1575.46 | 1589.42 | Full operator | No measured decrease |
| laser-output | 58.94 | — | 27.69 | 1587.85 | 1593.92 | GPU preview; Helios unavailable | CPU %: 24.78 → 27.69 (11.71%); memory MiB: 1403.17 → 1587.85 (13.16%); sustained peak memory MiB: 1557.24 → 1593.92 (2.36%) |
| speech-to-text | 59.00 | — | 14.62 | 1924.55 | 2007.66 | Full operator | No measured decrease |
| prompt-shaper | 58.00 | — | 10.52 | 1175.74 | 1216.27 | Full operator | memory MiB: 1126.06 → 1175.74 (4.41%) |
| stream-diffusion | 58.94 | — | 41.93 | 5528.63 | 5549.54 | Full operator | CPU %: 36.03 → 41.93 (16.37%); memory MiB: 5458.85 → 5528.63 (1.28%); sustained peak memory MiB: 5504.82 → 5549.54 (0.81%) |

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
| open-sea | passed | 4 | 4 | GPU runtime |
| above-the-clouds | passed | 3 | 3 | GPU runtime |
| bouncing-ball | passed | 2 | 2 | GPU runtime |
| game-of-life | passed | 1 | 0 | GPU runtime |
| drop-the-ball | passed | 2 | 2 | GPU runtime |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
