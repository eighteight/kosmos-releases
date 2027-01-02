# Kosmos 0.1.207: darwin/arm64 performance

Source commit: 94c97f213d868a9522bf2d9ab904314e09fd4831

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.205.

Overall medians across 48 operators: FPS 56.89, CPU 35.78%, memory 1443.77 MiB, sustained peak 1516.26 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.207/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.00 | — | 72.34 | 1382.20 | 1435.92 | Full operator | memory MiB: 1109.67 → 1382.20 (24.56%); sustained peak memory MiB: 1253.22 → 1435.92 (14.58%) |
| media:picture | 57.99 | — | 17.28 | 1021.50 | 1225.41 | Full operator | FPS: 58.82 → 57.99 (-1.42%); CPU %: 16.28 → 17.28 (6.15%); memory MiB: 668.53 → 1021.50 (52.80%); sustained peak memory MiB: 878.56 → 1225.41 (39.48%) |
| media:audio | 57.97 | — | 94.43 | 1218.38 | 1281.34 | Full operator | CPU %: 64.84 → 94.43 (45.63%); memory MiB: 715.63 → 1218.38 (70.25%); sustained peak memory MiB: 937.44 → 1281.34 (36.69%) |
| shader | 58.98 | — | 95.37 | 1557.31 | 1635.22 | Full operator | CPU %: 54.04 → 95.37 (76.48%); memory MiB: 1072.77 → 1557.31 (45.17%); sustained peak memory MiB: 1096.98 → 1635.22 (49.06%) |
| granular | 58.92 | — | 39.63 | 1609.95 | 1669.27 | Full operator | memory MiB: 1227.80 → 1609.95 (31.13%); sustained peak memory MiB: 1242.42 → 1669.27 (34.36%) |
| motion-blur | 58.99 | — | 95.49 | 1611.77 | 1649.75 | Full operator | CPU %: 52.37 → 95.49 (82.33%); memory MiB: 1133.58 → 1611.77 (42.18%); sustained peak memory MiB: 1152.13 → 1649.75 (43.19%) |
| gaussian-blur | 58.95 | — | 35.74 | 1429.20 | 1493.78 | Full operator | memory MiB: 1095.81 → 1429.20 (30.42%); sustained peak memory MiB: 1120.94 → 1493.78 (33.26%) |
| crop | 58.90 | — | 34.92 | 1398.31 | 1469.52 | Full operator | memory MiB: 1079.22 → 1398.31 (29.57%); sustained peak memory MiB: 1084.52 → 1469.52 (35.50%) |
| slit-scan | 58.97 | — | 90.62 | 1509.88 | 1548.22 | Full operator | CPU %: 56.57 → 90.62 (60.20%); memory MiB: 1081.69 → 1509.88 (39.59%); sustained peak memory MiB: 1097.61 → 1548.22 (41.05%) |
| feedback | 58.96 | — | 85.93 | 1582.42 | 1620.42 | Full operator | CPU %: 50.54 → 85.93 (70.04%); memory MiB: 1103.88 → 1582.42 (43.35%); sustained peak memory MiB: 1113.28 → 1620.42 (45.55%) |
| levels | 58.97 | — | 35.84 | 1439.63 | 1520.45 | Full operator | memory MiB: 1202.59 → 1439.63 (19.71%); sustained peak memory MiB: 1214.27 → 1520.45 (25.22%) |
| curves | 58.99 | — | 36.59 | 1452.28 | 1505.84 | Full operator | memory MiB: 1079.44 → 1452.28 (34.54%); sustained peak memory MiB: 1093.14 → 1505.84 (37.75%) |
| hue-saturation | 58.94 | — | 34.75 | 1422.98 | 1468.09 | Full operator | memory MiB: 1089.74 → 1422.98 (30.58%); sustained peak memory MiB: 1094.69 → 1468.09 (34.11%) |
| slow-motion | 56.93 | — | 36.02 | 1954.20 | 2027.81 | Full operator | FPS: 58.85 → 56.93 (-3.25%); memory MiB: 1608.77 → 1954.20 (21.47%); sustained peak memory MiB: 1636.13 → 2027.81 (23.94%) |
| video-input | 56.86 | 30.01 | 40.85 | 1459.50 | 1610.92 | Full operator | FPS: 58.94 → 56.86 (-3.53%); memory MiB: 1257.94 → 1459.50 (16.02%); sustained peak memory MiB: 1277.94 → 1610.92 (26.06%) |
| audio-input | 55.93 | — | 42.73 | 1385.08 | 1402.61 | Full operator | FPS: 58.92 → 55.93 (-5.06%); memory MiB: 1285.13 → 1385.08 (7.78%); sustained peak memory MiB: 1311.30 → 1402.61 (6.96%) |
| audio-output | 56.95 | — | 57.78 | 1447.92 | 1491.49 | Full operator | memory MiB: 1322.03 → 1447.92 (9.52%); sustained peak memory MiB: 1328.24 → 1491.49 (12.29%) |
| display | 55.95 | — | 57.27 | 1522.80 | 1578.83 | Full operator | FPS: 57.94 → 55.95 (-3.44%); memory MiB: 1386.08 → 1522.80 (9.86%); sustained peak memory MiB: 1396.34 → 1578.83 (13.07%) |
| texture-share | 56.92 | — | 30.79 | 1438.64 | 1512.06 | Full operator | FPS: 58.02 → 56.92 (-1.90%); memory MiB: 1244.58 → 1438.64 (15.59%); sustained peak memory MiB: 1261.75 → 1512.06 (19.84%) |
| key-trigger | 56.89 | — | 24.93 | 998.28 | 1049.17 | Full operator | FPS: 58.02 → 56.89 (-1.96%); CPU %: 12.43 → 24.93 (100.53%); memory MiB: 822.42 → 998.28 (21.38%); sustained peak memory MiB: 912.30 → 1049.17 (15.00%) |
| osc-in | 54.92 | — | 79.81 | 1155.97 | 1237.72 | Full operator | FPS: 57.98 → 54.92 (-5.28%); CPU %: 11.43 → 79.81 (598.02%); memory MiB: 818.61 → 1155.97 (41.21%); sustained peak memory MiB: 877.81 → 1237.72 (41.00%) |
| osc-out | 56.87 | — | 14.40 | 939.31 | 1062.45 | Full operator | FPS: 57.99 → 56.87 (-1.94%); CPU %: 13.37 → 14.40 (7.65%); memory MiB: 843.88 → 939.31 (11.31%); sustained peak memory MiB: 866.99 → 1062.45 (22.55%) |
| table | 56.76 | — | 18.24 | 935.11 | 1021.67 | Full operator | FPS: 58.92 → 56.76 (-3.66%); CPU %: 9.55 → 18.24 (91.01%); memory MiB: 840.64 → 935.11 (11.24%); sustained peak memory MiB: 877.53 → 1021.67 (16.43%) |
| text | 56.04 | — | 37.81 | 1347.69 | 1419.36 | Full operator | FPS: 57.99 → 56.04 (-3.35%); memory MiB: 1223.78 → 1347.69 (10.12%); sustained peak memory MiB: 1243.44 → 1419.36 (14.15%) |
| value | 56.87 | — | 18.48 | 964.74 | 1055.47 | Full operator | FPS: 58.90 → 56.87 (-3.43%); CPU %: 9.55 → 18.48 (93.61%); memory MiB: 884.41 → 964.74 (9.08%); sustained peak memory MiB: 985.69 → 1055.47 (7.08%) |
| value-curve | 56.81 | — | 20.26 | 1028.22 | 1103.19 | Full operator | FPS: 58.87 → 56.81 (-3.51%); CPU %: 11.47 → 20.26 (76.59%); memory MiB: 1021.52 → 1028.22 (0.66%); sustained peak memory MiB: 1059.49 → 1103.19 (4.12%) |
| number-text | 56.85 | — | 19.21 | 1000.89 | 1077.64 | Full operator | FPS: 58.78 → 56.85 (-3.29%); CPU %: 10.51 → 19.21 (82.82%); memory MiB: 902.63 → 1000.89 (10.89%); sustained peak memory MiB: 942.11 → 1077.64 (14.39%) |
| comparator | 56.78 | — | 20.18 | 1007.53 | 1107.33 | Full operator | FPS: 58.94 → 56.78 (-3.65%); CPU %: 9.55 → 20.18 (111.39%); memory MiB: 906.66 → 1007.53 (11.13%); sustained peak memory MiB: 940.52 → 1107.33 (17.74%) |
| remap | 56.92 | — | 20.18 | 1011.20 | 1081.77 | Full operator | FPS: 58.94 → 56.92 (-3.42%); CPU %: 9.56 → 20.18 (110.97%); memory MiB: 928.83 → 1011.20 (8.87%); sustained peak memory MiB: 957.97 → 1081.77 (12.92%) |
| switch | 55.97 | — | 20.15 | 1024.02 | 1135.56 | Full operator | FPS: 58.97 → 55.97 (-5.09%); CPU %: 9.55 → 20.15 (110.93%); memory MiB: 928.36 → 1024.02 (10.30%); sustained peak memory MiB: 970.86 → 1135.56 (16.96%) |
| waveform | 55.92 | — | 102.65 | 1614.67 | 1631.02 | Full operator | FPS: 58.93 → 55.92 (-5.11%); CPU %: 64.78 → 102.65 (58.46%); memory MiB: 1255.17 → 1614.67 (28.64%); sustained peak memory MiB: 1261.67 → 1631.02 (29.27%) |
| audio-analysis | 54.90 | — | 92.43 | 1334.58 | 1346.69 | Full operator | FPS: 57.95 → 54.90 (-5.25%); CPU %: 41.07 → 92.43 (125.07%); memory MiB: 970.52 → 1334.58 (37.51%); sustained peak memory MiB: 981.11 → 1346.69 (37.26%) |
| video-laser | 55.99 | — | 44.68 | 1456.81 | 1650.39 | Full operator | FPS: 57.96 → 55.99 (-3.41%); memory MiB: 1294.77 → 1456.81 (12.52%); sustained peak memory MiB: 1322.13 → 1650.39 (24.83%) |
| contours | 56.90 | — | 34.66 | 1526.31 | 1571.72 | Full operator | FPS: 58.87 → 56.90 (-3.35%); memory MiB: 1312.25 → 1526.31 (16.31%); sustained peak memory MiB: 1331.20 → 1571.72 (18.07%) |
| ocean | 55.93 | — | 35.03 | 1973.02 | 2067.11 | Full operator | FPS: 58.00 → 55.93 (-3.57%); memory MiB: 1837.75 → 1973.02 (7.36%); sustained peak memory MiB: 1852.17 → 2067.11 (11.60%) |
| location | 55.97 | — | 11.51 | 1215.77 | 1342.33 | Full operator | FPS: 58.83 → 55.97 (-4.86%); CPU %: 10.72 → 11.51 (7.40%); memory MiB: 1118.61 → 1215.77 (8.69%); sustained peak memory MiB: 1170.47 → 1342.33 (14.68%) |
| date | 56.93 | — | 10.56 | 1228.63 | 1351.85 | Full operator | FPS: 58.88 → 56.93 (-3.31%); CPU %: 9.55 → 10.56 (10.56%); memory MiB: 1128.36 → 1228.63 (8.89%); sustained peak memory MiB: 1163.58 → 1351.85 (16.18%) |
| clouds | 56.91 | — | 29.79 | 1684.24 | 1707.89 | Full operator | FPS: 57.95 → 56.91 (-1.79%); memory MiB: 1542.53 → 1684.24 (9.19%); sustained peak memory MiB: 1556.89 → 1707.89 (9.70%) |
| vector-shapes | 56.88 | — | 31.98 | 1621.22 | 1669.50 | Full operator | FPS: 58.00 → 56.88 (-1.92%); CPU %: 31.56 → 31.98 (1.33%); memory MiB: 1507.88 → 1621.22 (7.52%); sustained peak memory MiB: 1520.89 → 1669.50 (9.77%) |
| model-player | 56.90 | — | 35.82 | 1662.42 | 1740.56 | Full operator | FPS: 58.91 → 56.90 (-3.41%); CPU %: 29.61 → 35.82 (20.95%); memory MiB: 1524.72 → 1662.42 (9.03%); sustained peak memory MiB: 1542.64 → 1740.56 (12.83%) |
| wireframe | 55.97 | — | 36.94 | 1631.94 | 1682.10 | Full operator | FPS: 57.98 → 55.97 (-3.47%); memory MiB: 1514.96 → 1631.94 (7.72%); sustained peak memory MiB: 1529.39 → 1682.10 (9.98%) |
| vector-transform | 56.82 | — | 27.23 | 1673.13 | 1689.35 | Full operator | FPS: 57.99 → 56.82 (-2.02%); CPU %: 23.08 → 27.23 (17.98%); memory MiB: 1531.97 → 1673.13 (9.21%); sustained peak memory MiB: 1540.13 → 1689.35 (9.69%) |
| trim-paths | 56.94 | — | 27.82 | 1674.00 | 1716.99 | Full operator | FPS: 57.95 → 56.94 (-1.74%); CPU %: 20.99 → 27.82 (32.55%); memory MiB: 1549.52 → 1674.00 (8.03%); sustained peak memory MiB: 1561.49 → 1716.99 (9.96%) |
| vector-image | 56.87 | — | 89.69 | 1992.80 | 2032.56 | Full operator | FPS: 57.99 → 56.87 (-1.92%); CPU %: 43.93 → 89.69 (104.16%); memory MiB: 1595.49 → 1992.80 (24.90%); sustained peak memory MiB: 1615.24 → 2032.56 (25.84%) |
| laser-output | 56.85 | — | 27.93 | 1719.86 | 1885.88 | GPU preview; Helios unavailable | FPS: 57.99 → 56.85 (-1.98%); CPU %: 22.90 → 27.93 (21.99%); memory MiB: 1591.67 → 1719.86 (8.05%); sustained peak memory MiB: 1604.67 → 1885.88 (17.52%) |
| speech-to-text | 54.92 | — | 91.57 | 2439.64 | 2451.71 | Full operator | FPS: 57.97 → 54.92 (-5.26%); CPU %: 21.04 → 91.57 (335.22%); memory MiB: 1980.82 → 2439.64 (23.16%); sustained peak memory MiB: 2007.68 → 2451.71 (22.12%) |
| prompt-shaper | 56.92 | — | 19.39 | 1380.19 | 1700.91 | Full operator | FPS: 58.94 → 56.92 (-3.42%); CPU %: 10.55 → 19.39 (83.89%); memory MiB: 1186.30 → 1380.19 (16.34%); sustained peak memory MiB: 1296.02 → 1700.91 (31.24%) |
| stream-diffusion | 56.86 | — | 36.28 | 5747.61 | 5781.43 | Full operator | FPS: 58.93 → 56.86 (-3.51%); memory MiB: 5528.47 → 5747.61 (3.96%); sustained peak memory MiB: 5561.36 → 5781.43 (3.96%) |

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
| smoke-and-clouds | passed | 2 | 2 | GPU runtime |
| drop-the-ball | passed | 2 | 2 | GPU runtime |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
