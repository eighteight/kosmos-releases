# Kosmos 0.1.197: darwin/arm64 performance

Source commit: 6068b12b258b8d3ebb8dda19f979d249272dad90

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.195.

Overall medians across 44 operators: FPS 56.87, CPU 33.72%, memory 1404.53 MiB, sustained peak 1458.78 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.197/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.95 | — | 68.33 | 1358.23 | 1410.92 | Full operator | memory MiB: 1356.58 → 1358.23 (0.12%) |
| media:picture | 57.98 | — | 10.51 | 876.62 | 947.94 | Full operator | FPS: 58.92 → 57.98 (-1.60%); memory MiB: 864.81 → 876.62 (1.37%) |
| media:audio | 57.97 | — | 96.13 | 1198.45 | 1255.91 | Full operator | FPS: 57.98 → 57.97 (-0.02%); memory MiB: 1138.84 → 1198.45 (5.23%); sustained peak memory MiB: 1237.58 → 1255.91 (1.48%) |
| shader | 58.99 | — | 98.91 | 1521.34 | 1593.63 | Full operator | memory MiB: 1505.61 → 1521.34 (1.05%); sustained peak memory MiB: 1584.69 → 1593.63 (0.56%) |
| granular | 57.98 | — | 34.67 | 1598.56 | 1659.53 | Full operator | FPS: 58.01 → 57.98 (-0.06%); memory MiB: 1592.06 → 1598.56 (0.41%); sustained peak memory MiB: 1637.80 → 1659.53 (1.33%) |
| motion-blur | 58.95 | — | 96.11 | 1563.48 | 1613.97 | Full operator | FPS: 58.95 → 58.95 (-0.00%); memory MiB: 1545.14 → 1563.48 (1.19%); sustained peak memory MiB: 1594.66 → 1613.97 (1.21%) |
| gaussian-blur | 58.97 | — | 31.86 | 1398.69 | 1463.86 | Full operator | memory MiB: 1371.66 → 1398.69 (1.97%); sustained peak memory MiB: 1431.16 → 1463.86 (2.29%) |
| crop | 58.08 | — | 33.44 | 1366.48 | 1429.02 | Full operator | FPS: 58.78 → 58.08 (-1.21%); memory MiB: 1362.23 → 1366.48 (0.31%); sustained peak memory MiB: 1412.89 → 1429.02 (1.14%) |
| slit-scan | 58.97 | — | 91.26 | 1491.63 | 1560.36 | Full operator | FPS: 58.97 → 58.97 (-0.00%); memory MiB: 1475.17 → 1491.63 (1.12%); sustained peak memory MiB: 1538.67 → 1560.36 (1.41%) |
| feedback | 58.99 | — | 90.27 | 1561.58 | 1609.61 | Full operator | CPU %: 90.22 → 90.27 (0.06%); memory MiB: 1531.17 → 1561.58 (1.99%); sustained peak memory MiB: 1571.50 → 1609.61 (2.43%) |
| levels | 58.96 | — | 33.64 | 1421.13 | 1459.66 | Full operator | memory MiB: 1417.67 → 1421.13 (0.24%) |
| curves | 58.91 | — | 33.68 | 1392.28 | 1437.78 | Full operator | FPS: 58.92 → 58.91 (-0.03%); sustained peak memory MiB: 1437.66 → 1437.78 (0.01%) |
| hue-saturation | 58.80 | — | 32.60 | 1373.58 | 1446.99 | Full operator | FPS: 58.91 → 58.80 (-0.19%); memory MiB: 1350.84 → 1373.58 (1.68%); sustained peak memory MiB: 1443.64 → 1446.99 (0.23%) |
| slow-motion | 58.02 | — | 37.57 | 1924.44 | 2001.53 | Full operator | FPS: 58.90 → 58.02 (-1.48%); CPU %: 37.37 → 37.57 (0.53%); memory MiB: 1891.11 → 1924.44 (1.76%); sustained peak memory MiB: 1973.99 → 2001.53 (1.40%) |
| video-input | 58.95 | 29.89 | 37.60 | 1491.13 | 1533.24 | Full operator | FPS: 58.95 → 58.95 (-0.01%); memory MiB: 1466.05 → 1491.13 (1.71%); sustained peak memory MiB: 1523.69 → 1533.24 (0.63%) |
| audio-input | 58.93 | — | 43.64 | 1389.13 | 1396.02 | Full operator | FPS: 58.95 → 58.93 (-0.04%); CPU %: 42.73 → 43.64 (2.14%); memory MiB: 1356.89 → 1389.13 (2.38%); sustained peak memory MiB: 1369.72 → 1396.02 (1.92%) |
| audio-output | 58.94 | — | 58.61 | 1446.39 | 1473.72 | Full operator | FPS: 58.97 → 58.94 (-0.05%); memory MiB: 1405.64 → 1446.39 (2.90%); sustained peak memory MiB: 1443.91 → 1473.72 (2.06%) |
| display | 58.92 | — | 55.18 | 1546.83 | 1618.77 | Full operator | CPU %: 52.41 → 55.18 (5.29%); memory MiB: 1497.08 → 1546.83 (3.32%); sustained peak memory MiB: 1537.42 → 1618.77 (5.29%) |
| texture-share | 58.02 | — | 32.58 | 1448.81 | 1521.36 | Full operator | FPS: 58.92 → 58.02 (-1.54%); CPU %: 29.63 → 32.58 (9.94%); memory MiB: 1400.45 → 1448.81 (3.45%); sustained peak memory MiB: 1509.31 → 1521.36 (0.80%) |
| key-trigger | 57.97 | — | 19.19 | 911.05 | 972.10 | Full operator | FPS: 58.71 → 57.97 (-1.27%); memory MiB: 900.69 → 911.05 (1.15%); sustained peak memory MiB: 933.89 → 972.10 (4.09%) |
| osc-in | 57.94 | — | 79.54 | 1202.05 | 1234.31 | Full operator | FPS: 57.94 → 57.94 (-0.01%); CPU %: 76.52 → 79.54 (3.95%); memory MiB: 1181.64 → 1202.05 (1.73%); sustained peak memory MiB: 1197.91 → 1234.31 (3.04%) |
| osc-out | 55.97 | — | 11.48 | 935.66 | 1104.19 | Full operator | FPS: 58.82 → 55.97 (-4.84%); memory MiB: 921.92 → 935.66 (1.49%); sustained peak memory MiB: 1093.38 → 1104.19 (0.99%) |
| table | 55.88 | — | 16.26 | 925.44 | 969.10 | Full operator | FPS: 58.00 → 55.88 (-3.65%); memory MiB: 905.00 → 925.44 (2.26%); sustained peak memory MiB: 950.77 → 969.10 (1.93%) |
| text | 55.99 | — | 33.61 | 1336.95 | 1453.13 | Full operator | FPS: 58.93 → 55.99 (-4.99%); sustained peak memory MiB: 1388.06 → 1453.13 (4.69%) |
| value | 55.98 | — | 16.30 | 961.30 | 1059.20 | Full operator | FPS: 58.82 → 55.98 (-4.83%); memory MiB: 951.02 → 961.30 (1.08%); sustained peak memory MiB: 997.06 → 1059.20 (6.23%) |
| value-curve | 55.93 | — | 20.99 | 1019.75 | 1102.52 | Full operator | FPS: 58.88 → 55.93 (-5.01%); CPU %: 20.20 → 20.99 (3.91%); memory MiB: 1009.85 → 1019.75 (0.98%); sustained peak memory MiB: 1047.05 → 1102.52 (5.30%) |
| number-text | 55.94 | — | 19.13 | 989.81 | 1031.52 | Full operator | FPS: 58.97 → 55.94 (-5.14%); memory MiB: 971.64 → 989.81 (1.87%); sustained peak memory MiB: 1013.16 → 1031.52 (1.81%) |
| comparator | 55.97 | — | 18.18 | 999.05 | 1019.88 | Full operator | FPS: 58.01 → 55.97 (-3.53%); memory MiB: 981.95 → 999.05 (1.74%); sustained peak memory MiB: 1009.44 → 1019.88 (1.03%) |
| remap | 55.92 | — | 16.29 | 1010.89 | 1057.52 | Full operator | FPS: 56.73 → 55.92 (-1.43%); memory MiB: 993.60 → 1010.89 (1.74%) |
| switch | 55.95 | — | 18.19 | 1009.52 | 1046.86 | Full operator | memory MiB: 1002.50 → 1009.52 (0.70%) |
| waveform | 55.90 | — | 101.01 | 1618.41 | 1631.44 | Full operator | FPS: 55.91 → 55.90 (-0.01%); memory MiB: 1584.88 → 1618.41 (2.12%); sustained peak memory MiB: 1599.75 → 1631.44 (1.98%) |
| audio-analysis | 54.05 | — | 92.16 | 1332.89 | 1349.46 | Full operator | FPS: 54.90 → 54.05 (-1.54%); memory MiB: 1314.64 → 1332.89 (1.39%); sustained peak memory MiB: 1326.44 → 1349.46 (1.74%) |
| video-laser | 56.01 | — | 37.75 | 1449.61 | 1637.00 | Full operator | FPS: 56.87 → 56.01 (-1.52%); memory MiB: 1436.91 → 1449.61 (0.88%); sustained peak memory MiB: 1611.69 → 1637.00 (1.57%) |
| contours | 56.83 | — | 35.40 | 1533.44 | 1564.78 | Full operator | FPS: 56.83 → 56.83 (-0.00%); CPU %: 30.63 → 35.40 (15.58%); memory MiB: 1506.06 → 1533.44 (1.82%); sustained peak memory MiB: 1560.13 → 1564.78 (0.30%) |
| vector-shapes | 55.99 | — | 33.55 | 1410.55 | 1457.91 | Full operator | CPU %: 32.50 → 33.55 (3.26%); memory MiB: 1382.80 → 1410.55 (2.01%); sustained peak memory MiB: 1439.97 → 1457.91 (1.25%) |
| model-player | 55.94 | — | 33.75 | 1455.03 | 1513.71 | Full operator | FPS: 56.04 → 55.94 (-0.18%); memory MiB: 1447.55 → 1455.03 (0.52%); sustained peak memory MiB: 1502.78 → 1513.71 (0.73%) |
| wireframe | 55.95 | — | 39.49 | 1398.42 | 1447.69 | Full operator | FPS: 55.96 → 55.95 (-0.02%); CPU %: 38.25 → 39.49 (3.25%); memory MiB: 1393.36 → 1398.42 (0.36%); sustained peak memory MiB: 1440.88 → 1447.69 (0.47%) |
| vector-transform | 55.95 | — | 25.80 | 1410.38 | 1477.30 | Full operator | FPS: 56.88 → 55.95 (-1.62%); memory MiB: 1406.88 → 1410.38 (0.25%); sustained peak memory MiB: 1438.44 → 1477.30 (2.70%) |
| trim-paths | 55.95 | — | 27.69 | 1421.58 | 1476.88 | Full operator | FPS: 56.81 → 55.95 (-1.50%); CPU %: 26.73 → 27.69 (3.60%); memory MiB: 1419.63 → 1421.58 (0.14%) |
| vector-image | 55.89 | — | 88.22 | 1729.64 | 1765.13 | Full operator | FPS: 56.86 → 55.89 (-1.72%); memory MiB: 1708.33 → 1729.64 (1.25%); sustained peak memory MiB: 1733.60 → 1765.13 (1.82%) |
| laser-output | 56.00 | — | 29.75 | 1446.41 | 1605.49 | GPU preview; Helios unavailable | FPS: 56.02 → 56.00 (-0.04%); CPU %: 28.70 → 29.75 (3.67%); memory MiB: 1423.25 → 1446.41 (1.63%); sustained peak memory MiB: 1575.66 → 1605.49 (1.89%) |
| speech-to-text | 54.91 | — | 90.97 | 2174.71 | 2186.69 | Full operator | FPS: 54.95 → 54.91 (-0.08%); CPU %: 88.30 → 90.97 (3.03%); memory MiB: 2139.91 → 2174.71 (1.63%); sustained peak memory MiB: 2151.32 → 2186.69 (1.64%) |
| prompt-shaper | 56.00 | — | 15.36 | 1130.71 | 1331.14 | Full operator | FPS: 56.82 → 56.00 (-1.44%); memory MiB: 1090.57 → 1130.71 (3.68%); sustained peak memory MiB: 1314.67 → 1331.14 (1.25%) |
| stream-diffusion | 56.90 | — | 37.07 | 5453.13 | 5474.68 | Full operator | No measured decrease |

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
