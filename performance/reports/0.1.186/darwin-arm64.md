# Kosmos 0.1.186: darwin/arm64 performance

Source commit: 69cb56686898da03f4f6d3557203c140d955133a

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.185.

Overall medians across 43 operators: FPS 55.95, CPU 30.82%, memory 1403.92 MiB, sustained peak 1477.74 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.186/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.75 | — | 70.88 | 1349.56 | 1379.94 | Full operator | memory MiB: 1341.53 → 1349.56 (0.60%) |
| media:picture | 57.99 | — | 13.41 | 1005.48 | 1105.94 | Full operator | CPU %: 12.48 → 13.41 (7.51%); memory MiB: 780.09 → 1005.48 (28.89%); sustained peak memory MiB: 829.51 → 1105.94 (33.32%) |
| media:audio | 58.93 | — | 95.30 | 1220.53 | 1283.78 | Full operator | CPU %: 57.77 → 95.30 (64.97%); memory MiB: 700.55 → 1220.53 (74.23%); sustained peak memory MiB: 709.19 → 1283.78 (81.02%) |
| shader | 59.93 | — | 94.65 | 1592.80 | 1661.50 | Full operator | CPU %: 49.89 → 94.65 (89.71%); memory MiB: 1042.97 → 1592.80 (52.72%); sustained peak memory MiB: 1062.20 → 1661.50 (56.42%) |
| granular | 58.92 | — | 36.97 | 1653.39 | 1721.92 | Full operator | FPS: 58.96 → 58.92 (-0.08%); memory MiB: 1224.66 → 1653.39 (35.01%); sustained peak memory MiB: 1231.02 → 1721.92 (39.88%) |
| motion-blur | 59.92 | — | 98.11 | 1608.58 | 1652.17 | Full operator | CPU %: 46.38 → 98.11 (111.53%); memory MiB: 1142.45 → 1608.58 (40.80%); sustained peak memory MiB: 1153.81 → 1652.17 (43.19%) |
| gaussian-blur | 58.96 | — | 31.62 | 1433.34 | 1479.59 | Full operator | memory MiB: 1093.97 → 1433.34 (31.02%); sustained peak memory MiB: 1103.88 → 1479.59 (34.04%) |
| slit-scan | 59.00 | — | 86.80 | 1555.11 | 1590.38 | Full operator | CPU %: 42.64 → 86.80 (103.58%); memory MiB: 1087.44 → 1555.11 (43.01%); sustained peak memory MiB: 1098.28 → 1590.38 (44.81%) |
| feedback | 56.94 | — | 87.54 | 1609.81 | 1660.92 | Full operator | FPS: 58.92 → 56.94 (-3.36%); CPU %: 42.76 → 87.54 (104.71%); memory MiB: 1115.91 → 1609.81 (44.26%); sustained peak memory MiB: 1126.91 → 1660.92 (47.39%) |
| levels | 55.95 | — | 29.96 | 1444.58 | 1491.34 | Full operator | FPS: 58.04 → 55.95 (-3.60%); memory MiB: 1187.30 → 1444.58 (21.67%); sustained peak memory MiB: 1205.34 → 1491.34 (23.73%) |
| curves | 56.04 | — | 29.07 | 1444.72 | 1496.00 | Full operator | FPS: 58.96 → 56.04 (-4.95%); memory MiB: 1063.06 → 1444.72 (35.90%); sustained peak memory MiB: 1084.84 → 1496.00 (37.90%) |
| hue-saturation | 55.91 | — | 26.91 | 1417.19 | 1477.74 | Full operator | FPS: 58.87 → 55.91 (-5.02%); memory MiB: 1070.70 → 1417.19 (32.36%); sustained peak memory MiB: 1089.83 → 1477.74 (35.59%) |
| slow-motion | 55.93 | — | 30.82 | 1951.49 | 2000.78 | Full operator | FPS: 58.93 → 55.93 (-5.10%); memory MiB: 1581.59 → 1951.49 (23.39%); sustained peak memory MiB: 1593.20 → 2000.78 (25.58%) |
| video-input | 55.89 | 24.99 | 38.52 | 1342.69 | 1519.03 | Full operator | FPS: 57.98 → 55.89 (-3.61%); CPU %: 32.91 → 38.52 (17.05%); memory MiB: 1197.47 → 1342.69 (12.13%); sustained peak memory MiB: 1396.94 → 1519.03 (8.74%) |
| audio-input | 55.98 | — | 41.64 | 1311.74 | 1326.41 | Full operator | FPS: 58.96 → 55.98 (-5.06%); memory MiB: 1236.28 → 1311.74 (6.10%); sustained peak memory MiB: 1254.27 → 1326.41 (5.75%) |
| audio-output | 56.98 | — | 58.68 | 1406.05 | 1427.42 | Full operator | FPS: 57.94 → 56.98 (-1.65%); memory MiB: 1237.88 → 1406.05 (13.59%); sustained peak memory MiB: 1249.69 → 1427.42 (14.22%) |
| display | 56.00 | — | 58.03 | 1522.50 | 1564.33 | Full operator | FPS: 58.96 → 56.00 (-5.02%); CPU %: 51.51 → 58.03 (12.67%); memory MiB: 1282.58 → 1522.50 (18.71%); sustained peak memory MiB: 1305.78 → 1564.33 (19.80%) |
| texture-share | 55.90 | — | 25.91 | 1403.92 | 1481.67 | Full operator | FPS: 58.93 → 55.90 (-5.13%); memory MiB: 1136.38 → 1403.92 (23.54%); sustained peak memory MiB: 1148.00 → 1481.67 (29.07%) |
| key-trigger | 55.88 | — | 16.28 | 916.41 | 958.75 | Full operator | FPS: 57.98 → 55.88 (-3.62%); CPU %: 6.73 → 16.28 (141.79%); memory MiB: 708.25 → 916.41 (29.39%); sustained peak memory MiB: 791.63 → 958.75 (21.11%) |
| osc-in | 55.92 | — | 88.04 | 1170.86 | 1182.53 | Full operator | FPS: 57.97 → 55.92 (-3.53%); CPU %: 5.80 → 88.04 (1417.43%); memory MiB: 714.16 → 1170.86 (63.95%); sustained peak memory MiB: 724.97 → 1182.53 (63.11%) |
| osc-out | 55.06 | — | 9.59 | 947.66 | 1046.13 | Full operator | FPS: 57.93 → 55.06 (-4.95%); CPU %: 7.73 → 9.59 (24.07%); memory MiB: 721.28 → 947.66 (31.39%); sustained peak memory MiB: 730.59 → 1046.13 (43.19%) |
| table | 55.94 | — | 13.53 | 962.28 | 971.05 | Full operator | FPS: 58.88 → 55.94 (-4.99%); CPU %: 4.83 → 13.53 (180.35%); memory MiB: 714.91 → 962.28 (34.60%); sustained peak memory MiB: 745.94 → 971.05 (30.18%) |
| text | 55.93 | — | 30.86 | 1394.74 | 1415.97 | Full operator | FPS: 57.96 → 55.93 (-3.50%); memory MiB: 1107.34 → 1394.74 (25.95%); sustained peak memory MiB: 1123.02 → 1415.97 (26.09%) |
| value | 55.96 | — | 13.50 | 990.03 | 1064.28 | Full operator | FPS: 58.03 → 55.96 (-3.57%); CPU %: 6.77 → 13.50 (99.61%); memory MiB: 755.06 → 990.03 (31.12%); sustained peak memory MiB: 848.06 → 1064.28 (25.50%) |
| value-curve | 55.95 | — | 16.41 | 1036.49 | 1131.83 | Full operator | FPS: 58.00 → 55.95 (-3.53%); CPU %: 6.81 → 16.41 (140.77%); memory MiB: 899.44 → 1036.49 (15.24%); sustained peak memory MiB: 924.38 → 1131.83 (22.44%) |
| number-text | 55.92 | — | 16.30 | 1005.97 | 1031.85 | Full operator | FPS: 57.95 → 55.92 (-3.50%); CPU %: 5.78 → 16.30 (182.04%); memory MiB: 772.61 → 1005.97 (30.20%); sustained peak memory MiB: 796.70 → 1031.85 (29.51%) |
| comparator | 55.95 | — | 16.29 | 1009.45 | 1032.06 | Full operator | FPS: 57.98 → 55.95 (-3.50%); CPU %: 4.85 → 16.29 (235.70%); memory MiB: 785.97 → 1009.45 (28.43%); sustained peak memory MiB: 809.91 → 1032.06 (27.43%) |
| remap | 55.89 | — | 15.37 | 1031.05 | 1050.50 | Full operator | FPS: 57.96 → 55.89 (-3.57%); CPU %: 5.81 → 15.37 (164.51%); memory MiB: 787.64 → 1031.05 (30.90%); sustained peak memory MiB: 812.72 → 1050.50 (29.26%) |
| switch | 55.88 | — | 16.37 | 1039.58 | 1111.49 | Full operator | FPS: 57.97 → 55.88 (-3.60%); CPU %: 5.80 → 16.37 (181.97%); memory MiB: 796.78 → 1039.58 (30.47%); sustained peak memory MiB: 824.74 → 1111.49 (34.77%) |
| waveform | 55.93 | — | 106.98 | 1585.88 | 1602.41 | Full operator | FPS: 58.01 → 55.93 (-3.59%); CPU %: 63.20 → 106.98 (69.26%); memory MiB: 1121.44 → 1585.88 (41.41%); sustained peak memory MiB: 1126.59 → 1602.41 (42.23%) |
| audio-analysis | 54.95 | — | 88.58 | 1322.21 | 1333.44 | Full operator | FPS: 57.96 → 54.95 (-5.20%); CPU %: 33.05 → 88.58 (168.04%); memory MiB: 840.41 → 1322.21 (57.33%); sustained peak memory MiB: 848.02 → 1333.44 (57.24%) |
| video-laser | 55.97 | — | 48.55 | 1517.63 | 1589.50 | Full operator | FPS: 58.00 → 55.97 (-3.50%); memory MiB: 1183.95 → 1517.63 (28.18%); sustained peak memory MiB: 1200.22 → 1589.50 (32.43%) |
| contours | 55.98 | — | 28.85 | 1579.77 | 1619.32 | Full operator | FPS: 58.94 → 55.98 (-5.04%); memory MiB: 1203.99 → 1579.77 (31.21%); sustained peak memory MiB: 1222.20 → 1619.32 (32.49%) |
| vector-shapes | 55.98 | — | 27.82 | 1413.44 | 1529.81 | Full operator | FPS: 58.93 → 55.98 (-5.00%); memory MiB: 1183.85 → 1413.44 (19.39%); sustained peak memory MiB: 1194.38 → 1529.81 (28.08%) |
| model-player | 55.95 | — | 29.96 | 1382.24 | 1514.66 | Full operator | FPS: 57.96 → 55.95 (-3.47%); memory MiB: 1195.10 → 1382.24 (15.66%); sustained peak memory MiB: 1201.11 → 1514.66 (26.10%) |
| wireframe | 55.96 | — | 35.94 | 1357.89 | 1395.21 | Full operator | FPS: 58.81 → 55.96 (-4.84%); memory MiB: 1213.19 → 1357.89 (11.93%); sustained peak memory MiB: 1224.31 → 1395.21 (13.96%) |
| vector-transform | 55.90 | — | 22.15 | 1387.25 | 1402.05 | Full operator | FPS: 58.75 → 55.90 (-4.85%); CPU %: 20.28 → 22.15 (9.22%); memory MiB: 1230.41 → 1387.25 (12.75%); sustained peak memory MiB: 1248.67 → 1402.05 (12.28%) |
| trim-paths | 55.98 | — | 22.24 | 1409.56 | 1435.52 | Full operator | FPS: 58.87 → 55.98 (-4.91%); CPU %: 18.36 → 22.24 (21.17%); memory MiB: 1234.25 → 1409.56 (14.20%); sustained peak memory MiB: 1248.19 → 1435.52 (15.01%) |
| vector-image | 54.89 | — | 82.81 | 1651.47 | 1733.30 | Full operator | FPS: 58.91 → 54.89 (-6.83%); CPU %: 30.94 → 82.81 (167.66%); memory MiB: 1270.64 → 1651.47 (29.97%); sustained peak memory MiB: 1297.94 → 1733.30 (33.54%) |
| laser-output | 55.87 | — | 22.20 | 1413.02 | 1543.10 | GPU preview; Helios unavailable | FPS: 58.04 → 55.87 (-3.75%); CPU %: 14.53 → 22.20 (52.81%); memory MiB: 1244.61 → 1413.02 (13.53%); sustained peak memory MiB: 1262.03 → 1543.10 (22.27%) |
| speech-to-text | 54.95 | — | 90.34 | 2127.00 | 2160.16 | Full operator | FPS: 58.00 → 54.95 (-5.25%); CPU %: 17.33 → 90.34 (421.31%); memory MiB: 1660.24 → 2127.00 (28.11%); sustained peak memory MiB: 1670.10 → 2160.16 (29.34%) |
| prompt-shaper | 55.90 | — | 16.31 | 1143.41 | 1333.46 | Full operator | FPS: 57.97 → 55.90 (-3.57%); CPU %: 5.82 → 16.31 (180.19%); memory MiB: 852.19 → 1143.41 (34.17%); sustained peak memory MiB: 868.25 → 1333.46 (53.58%) |
| stream-diffusion | 56.87 | — | 32.26 | 5506.08 | 5557.33 | Full operator | FPS: 59.01 → 56.87 (-3.63%); memory MiB: 5164.11 → 5506.08 (6.62%); sustained peak memory MiB: 5182.91 → 5557.33 (7.22%) |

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
