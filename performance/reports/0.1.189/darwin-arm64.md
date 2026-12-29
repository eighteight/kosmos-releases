# Kosmos 0.1.189: darwin/arm64 performance

Source commit: 2a6eba4d8d6bf99af4c30155a996099c4fa26cf7

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.186.

Overall medians across 43 operators: FPS 58.00, CPU 34.72%, memory 1451.33 MiB, sustained peak 1499.50 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.189/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.16 | — | 75.86 | 1259.25 | 1288.31 | Full operator | FPS: 58.75 → 58.16 (-0.99%); CPU %: 70.88 → 75.86 (7.03%) |
| media:picture | 57.95 | — | 8.70 | 867.26 | 953.87 | Full operator | FPS: 57.99 → 57.95 (-0.06%) |
| media:audio | 58.95 | — | 91.60 | 1183.81 | 1247.34 | Full operator | No measured decrease |
| shader | 59.91 | — | 102.99 | 1586.36 | 1641.91 | Full operator | FPS: 59.93 → 59.91 (-0.05%); CPU %: 94.65 → 102.99 (8.81%) |
| granular | 58.86 | — | 37.59 | 1673.56 | 1737.02 | Full operator | FPS: 58.92 → 58.86 (-0.09%); CPU %: 36.97 → 37.59 (1.67%); memory MiB: 1653.39 → 1673.56 (1.22%); sustained peak memory MiB: 1721.92 → 1737.02 (0.88%) |
| motion-blur | 59.90 | — | 98.25 | 1601.52 | 1639.03 | Full operator | FPS: 59.92 → 59.90 (-0.02%); CPU %: 98.11 → 98.25 (0.15%) |
| gaussian-blur | 58.83 | — | 33.55 | 1461.58 | 1511.72 | Full operator | FPS: 58.96 → 58.83 (-0.22%); CPU %: 31.62 → 33.55 (6.11%); memory MiB: 1433.34 → 1461.58 (1.97%); sustained peak memory MiB: 1479.59 → 1511.72 (2.17%) |
| slit-scan | 59.94 | — | 86.63 | 1563.11 | 1592.91 | Full operator | memory MiB: 1555.11 → 1563.11 (0.51%); sustained peak memory MiB: 1590.38 → 1592.91 (0.16%) |
| feedback | 58.94 | — | 87.64 | 1621.55 | 1654.09 | Full operator | CPU %: 87.54 → 87.64 (0.11%); memory MiB: 1609.81 → 1621.55 (0.73%) |
| levels | 58.94 | — | 35.46 | 1496.97 | 1533.45 | Full operator | CPU %: 29.96 → 35.46 (18.38%); memory MiB: 1444.58 → 1496.97 (3.63%); sustained peak memory MiB: 1491.34 → 1533.45 (2.82%) |
| curves | 58.95 | — | 34.48 | 1452.97 | 1499.50 | Full operator | CPU %: 29.07 → 34.48 (18.62%); memory MiB: 1444.72 → 1452.97 (0.57%); sustained peak memory MiB: 1496.00 → 1499.50 (0.23%) |
| hue-saturation | 58.02 | — | 31.00 | 1428.50 | 1491.36 | Full operator | CPU %: 26.91 → 31.00 (15.19%); memory MiB: 1417.19 → 1428.50 (0.80%); sustained peak memory MiB: 1477.74 → 1491.36 (0.92%) |
| slow-motion | 58.85 | — | 36.46 | 1971.44 | 2019.03 | Full operator | CPU %: 30.82 → 36.46 (18.33%); memory MiB: 1951.49 → 1971.44 (1.02%); sustained peak memory MiB: 2000.78 → 2019.03 (0.91%) |
| video-input | 57.97 | 30.05 | 36.08 | 1497.99 | 1576.97 | Full operator | memory MiB: 1342.69 → 1497.99 (11.57%); sustained peak memory MiB: 1519.03 → 1576.97 (3.81%) |
| audio-input | 58.93 | — | 45.62 | 1407.91 | 1420.28 | Full operator | CPU %: 41.64 → 45.62 (9.57%); memory MiB: 1311.74 → 1407.91 (7.33%); sustained peak memory MiB: 1326.41 → 1420.28 (7.08%) |
| audio-output | 58.94 | — | 63.55 | 1451.33 | 1470.47 | Full operator | CPU %: 58.68 → 63.55 (8.29%); memory MiB: 1406.05 → 1451.33 (3.22%); sustained peak memory MiB: 1427.42 → 1470.47 (3.02%) |
| display | 58.95 | — | 50.28 | 1584.77 | 1654.33 | Full operator | memory MiB: 1522.50 → 1584.77 (4.09%); sustained peak memory MiB: 1564.33 → 1654.33 (5.75%) |
| texture-share | 58.90 | — | 28.78 | 1484.38 | 1524.78 | Full operator | CPU %: 25.91 → 28.78 (11.06%); memory MiB: 1403.92 → 1484.38 (5.73%); sustained peak memory MiB: 1481.67 → 1524.78 (2.91%) |
| key-trigger | 57.92 | — | 16.31 | 960.89 | 1091.78 | Full operator | CPU %: 16.28 → 16.31 (0.17%); memory MiB: 916.41 → 960.89 (4.85%); sustained peak memory MiB: 958.75 → 1091.78 (13.88%) |
| osc-in | 57.99 | — | 74.92 | 1203.36 | 1279.14 | Full operator | memory MiB: 1170.86 → 1203.36 (2.78%); sustained peak memory MiB: 1182.53 → 1279.14 (8.17%) |
| osc-out | 57.94 | — | 11.51 | 984.72 | 1076.55 | Full operator | CPU %: 9.59 → 11.51 (20.01%); memory MiB: 947.66 → 984.72 (3.91%); sustained peak memory MiB: 1046.13 → 1076.55 (2.91%) |
| table | 57.96 | — | 14.41 | 988.28 | 1018.36 | Full operator | CPU %: 13.53 → 14.41 (6.47%); memory MiB: 962.28 → 988.28 (2.70%); sustained peak memory MiB: 971.05 → 1018.36 (4.87%) |
| text | 57.96 | — | 32.67 | 1411.47 | 1497.03 | Full operator | CPU %: 30.86 → 32.67 (5.86%); memory MiB: 1394.74 → 1411.47 (1.20%); sustained peak memory MiB: 1415.97 → 1497.03 (5.72%) |
| value | 57.96 | — | 15.33 | 1015.24 | 1090.61 | Full operator | CPU %: 13.50 → 15.33 (13.48%); memory MiB: 990.03 → 1015.24 (2.55%); sustained peak memory MiB: 1064.28 → 1090.61 (2.47%) |
| value-curve | 57.98 | — | 16.31 | 1064.05 | 1082.63 | Full operator | memory MiB: 1036.49 → 1064.05 (2.66%) |
| number-text | 57.89 | — | 16.38 | 1031.89 | 1050.10 | Full operator | CPU %: 16.30 → 16.38 (0.51%); memory MiB: 1005.97 → 1031.89 (2.58%); sustained peak memory MiB: 1031.85 → 1050.10 (1.77%) |
| comparator | 57.94 | — | 16.30 | 1042.99 | 1063.49 | Full operator | CPU %: 16.29 → 16.30 (0.06%); memory MiB: 1009.45 → 1042.99 (3.32%); sustained peak memory MiB: 1032.06 → 1063.49 (3.04%) |
| remap | 57.91 | — | 15.38 | 1030.63 | 1107.05 | Full operator | CPU %: 15.37 → 15.38 (0.11%); sustained peak memory MiB: 1050.50 → 1107.05 (5.38%) |
| switch | 57.97 | — | 17.24 | 1037.33 | 1061.72 | Full operator | CPU %: 16.37 → 17.24 (5.33%) |
| waveform | 58.96 | — | 100.40 | 1569.02 | 1602.89 | Full operator | sustained peak memory MiB: 1602.41 → 1602.89 (0.03%) |
| audio-analysis | 57.96 | — | 88.60 | 1320.55 | 1360.41 | Full operator | CPU %: 88.58 → 88.60 (0.02%); sustained peak memory MiB: 1333.44 → 1360.41 (2.02%) |
| video-laser | 58.92 | — | 38.74 | 1482.02 | 1631.56 | Full operator | sustained peak memory MiB: 1589.50 → 1631.56 (2.65%) |
| contours | 58.93 | — | 29.86 | 1557.14 | 1594.92 | Full operator | CPU %: 28.85 → 29.86 (3.52%) |
| vector-shapes | 57.98 | — | 30.77 | 1457.31 | 1505.99 | Full operator | CPU %: 27.82 → 30.77 (10.62%); memory MiB: 1413.44 → 1457.31 (3.10%) |
| model-player | 57.94 | — | 34.72 | 1498.99 | 1545.86 | Full operator | CPU %: 29.96 → 34.72 (15.86%); memory MiB: 1382.24 → 1498.99 (8.45%); sustained peak memory MiB: 1514.66 → 1545.86 (2.06%) |
| wireframe | 57.99 | — | 35.60 | 1441.46 | 1493.03 | Full operator | memory MiB: 1357.89 → 1441.46 (6.15%); sustained peak memory MiB: 1395.21 → 1493.03 (7.01%) |
| vector-transform | 58.06 | — | 22.03 | 1447.41 | 1518.03 | Full operator | memory MiB: 1387.25 → 1447.41 (4.34%); sustained peak memory MiB: 1402.05 → 1518.03 (8.27%) |
| trim-paths | 58.00 | — | 27.01 | 1449.64 | 1490.80 | Full operator | CPU %: 22.24 → 27.01 (21.44%); memory MiB: 1409.56 → 1449.64 (2.84%); sustained peak memory MiB: 1435.52 → 1490.80 (3.85%) |
| vector-image | 57.88 | — | 86.64 | 1765.03 | 1793.28 | Full operator | CPU %: 82.81 → 86.64 (4.63%); memory MiB: 1651.47 → 1765.03 (6.88%); sustained peak memory MiB: 1733.30 → 1793.28 (3.46%) |
| laser-output | 58.00 | — | 24.21 | 1460.52 | 1626.33 | GPU preview; Helios unavailable | CPU %: 22.20 → 24.21 (9.08%); memory MiB: 1413.02 → 1460.52 (3.36%); sustained peak memory MiB: 1543.10 → 1626.33 (5.39%) |
| speech-to-text | 57.93 | — | 88.49 | 2134.89 | 2179.83 | Full operator | memory MiB: 2127.00 → 2134.89 (0.37%); sustained peak memory MiB: 2160.16 → 2179.83 (0.91%) |
| prompt-shaper | 57.96 | — | 16.34 | 1148.11 | 1403.21 | Full operator | CPU %: 16.31 → 16.34 (0.15%); memory MiB: 1143.41 → 1148.11 (0.41%); sustained peak memory MiB: 1333.46 → 1403.21 (5.23%) |
| stream-diffusion | 58.97 | — | 37.03 | 5463.69 | 5537.80 | Full operator | CPU %: 32.26 → 37.03 (14.80%) |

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
