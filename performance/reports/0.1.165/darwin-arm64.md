# Kosmos 0.1.165: darwin/arm64 performance

Source commit: 9d8ec7bb18092ee96592c14804f5b47e21340935

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.162. Performance decreases: 37 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.162 across 40 matched operators: FPS +4.02%, CPU -21.98%, memory -7.12%, peak memory -7.70%, camera capture FPS -0.04%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.165/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 57.97 | — | 72.42 | 1341.55 | 1409.39 | Full operator | fps: 58.01 → 57.97 (-0.07%); cpu: 69.85 → 72.42 (3.68%); memoryBytes: 1388527528.00 → 1406713720.00 (1.31%) |
| media:picture | 57.97 | — | 8.57 | 834.98 | 1241.25 | Full operator | peakMemoryBytes: 1244970152.00 → 1301544128.00 (4.54%) |
| media:audio | 58.98 | — | 94.77 | 1143.30 | 1218.69 | Full operator | cpu: 70.60 → 94.77 (34.23%); memoryBytes: 1071218720.00 → 1198833720.00 (11.91%); peakMemoryBytes: 1107722272.00 → 1277886520.00 (15.36%) |
| shader | 59.92 | — | 100.31 | 1523.52 | 1599.00 | Full operator | cpu: 66.08 → 100.31 (51.81%); memoryBytes: 1427095968.00 → 1597522264.00 (11.94%); peakMemoryBytes: 1547698568.00 → 1676673464.00 (8.33%) |
| granular | 58.86 | — | 35.54 | 1587.73 | 1653.86 | Full operator | memoryBytes: 1588101488.00 → 1664860624.00 (4.83%); peakMemoryBytes: 1664696688.00 → 1734197640.00 (4.17%) |
| motion-blur | 59.90 | — | 99.45 | 1580.53 | 1642.95 | Full operator | memoryBytes: 1603518904.00 → 1657307648.00 (3.35%); peakMemoryBytes: 1674265016.00 → 1722761728.00 (2.90%) |
| gaussian-blur | 58.95 | — | 32.36 | 1396.63 | 1476.36 | Full operator | No decreases |
| slit-scan | 59.93 | — | 90.73 | 1479.80 | 1542.97 | Full operator | cpu: 60.36 → 90.73 (50.32%); memoryBytes: 1422311960.00 → 1551680000.00 (9.10%); peakMemoryBytes: 1518322200.00 → 1617920512.00 (6.56%) |
| feedback | 58.94 | — | 86.15 | 1575.58 | 1665.42 | Full operator | cpu: 61.89 → 86.15 (39.21%); memoryBytes: 1459716704.00 → 1652114016.00 (13.18%); peakMemoryBytes: 1534870112.00 → 1746322016.00 (13.78%) |
| levels | 58.92 | — | 29.96 | 1395.16 | 1482.31 | Full operator | memoryBytes: 1445167712.00 → 1462927968.00 (1.23%); peakMemoryBytes: 1537393248.00 → 1554317920.00 (1.10%) |
| curves | 58.94 | — | 29.55 | 1415.89 | 1462.70 | Full operator | memoryBytes: 1460453984.00 → 1484669560.00 (1.66%) |
| hue-saturation | 58.01 | — | 29.49 | 1380.42 | 1442.05 | Full operator | memoryBytes: 1382433400.00 → 1447477976.00 (4.71%); peakMemoryBytes: 1467794040.00 → 1512096472.00 (3.02%) |
| slow-motion | 58.94 | — | 33.48 | 1908.24 | 1998.14 | Full operator | memoryBytes: 1979859720.00 → 2000929568.00 (1.06%); peakMemoryBytes: 2054177544.00 → 2095203104.00 (2.00%) |
| video-input | 58.93 | 29.76 | 36.38 | 1444.86 | 1583.63 | Full operator | captureFps: 29.77 → 29.76 (-0.04%) |
| audio-input | 58.07 | — | 41.58 | 1352.81 | 1376.72 | Full operator | cpu: 41.47 → 41.58 (0.27%) |
| audio-output | 58.99 | — | 58.27 | 1412.55 | 1438.58 | Full operator | cpu: 58.17 → 58.27 (0.18%) |
| display | 58.94 | — | 57.75 | 1573.85 | 1620.31 | Full operator | cpu: 31.75 → 57.75 (81.87%); memoryBytes: 1598080232.00 → 1650296352.00 (3.27%); peakMemoryBytes: 1660372200.00 → 1699022368.00 (2.33%) |
| texture-share | 58.03 | — | 27.61 | 1476.95 | 1518.10 | Full operator | memoryBytes: 1447609648.00 → 1548699216.00 (6.98%); peakMemoryBytes: 1581729072.00 → 1591838288.00 (0.64%) |
| key-trigger | 57.99 | — | 7.62 | 776.61 | 894.67 | Full operator | No decreases |
| osc-in | 57.95 | — | 7.60 | 793.63 | 813.10 | Full operator | No decreases |
| osc-out | 57.94 | — | 9.51 | 799.66 | 808.63 | Full operator | cpu: 9.50 → 9.51 (0.10%) |
| table | 58.78 | — | 6.66 | 781.39 | 828.61 | Full operator | No decreases |
| text | 57.99 | — | 27.71 | 1124.25 | 1185.49 | Full operator | No decreases |
| value | 57.98 | — | 5.75 | 816.03 | 854.89 | Full operator | No decreases |
| value-curve | 57.95 | — | 8.56 | 953.22 | 979.06 | Full operator | No decreases |
| number-text | 57.95 | — | 6.65 | 835.55 | 851.42 | Full operator | No decreases |
| comparator | 57.96 | — | 5.73 | 842.11 | 868.39 | Full operator | No decreases |
| waveform | 57.99 | — | 51.86 | 1165.67 | 1175.16 | Full operator | No decreases |
| audio-analysis | 57.95 | — | 26.63 | 898.00 | 919.49 | Full operator | No decreases |
| video-laser | 57.99 | — | 45.25 | 1241.92 | 1252.75 | Full operator | cpu: 44.24 → 45.25 (2.28%) |
| contours | 58.89 | — | 39.99 | 1251.53 | 1272.66 | Full operator | No decreases |
| vector-shapes | 58.93 | — | 26.73 | 1222.77 | 1244.58 | Full operator | No decreases |
| model-player | 57.95 | — | 25.21 | 1210.47 | 1228.21 | Full operator | No decreases |
| wireframe | 57.94 | — | 37.48 | 1135.97 | 1144.28 | Full operator | No decreases |
| vector-transform | 57.97 | — | 17.18 | 1136.61 | 1161.63 | Full operator | No decreases |
| vector-image | 58.03 | — | 32.72 | 1171.10 | 1183.96 | Full operator | No decreases |
| laser-output | 57.98 | — | 21.90 | 1179.60 | 1192.27 | GPU preview; Helios unavailable | No decreases |
| speech-to-text | 58.93 | — | 18.15 | 1597.71 | 1629.13 | Full operator | No decreases |
| prompt-shaper | 57.98 | — | 6.66 | 828.02 | 923.86 | Full operator | No decreases |
| stream-diffusion | 58.96 | — | 47.54 | 5133.85 | 5167.08 | Full operator | No decreases |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 9 | 9 | GPU runtime |
| numbers-and-tables | passed | 2 | 2 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
