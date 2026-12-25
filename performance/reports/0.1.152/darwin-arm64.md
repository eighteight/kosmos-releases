# Kosmos 0.1.152: darwin/arm64 performance

Source commit: 2a4ee64d802ce8d1ca3358977e3138e8d50e5cb6

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.150. Performance decreases: 109 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.152/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.94 | — | 71.19 | 1319.97 | 1422.58 | Full operator | cpu: 71.06 → 71.19 (0.19%) |
| media:picture | 57.99 | — | 8.62 | 959.09 | 1319.36 | Full operator | fps: 57.99 → 57.99 (-0.00%) |
| media:audio | 57.99 | — | 72.96 | 966.27 | 1027.06 | Full operator | cpu: 68.85 → 72.96 (5.97%); memoryBytes: 747225264.00 → 1013202928.00 (35.60%) |
| shader | 58.96 | — | 65.53 | 1364.31 | 1460.48 | Full operator | cpu: 39.23 → 65.53 (67.05%); memoryBytes: 1062551656.00 → 1430585568.00 (34.64%); peakMemoryBytes: 1096696008.00 → 1531429088.00 (39.64%) |
| granular | 58.94 | — | 60.68 | 1522.78 | 1594.52 | Full operator | fps: 58.96 → 58.94 (-0.02%); cpu: 39.23 → 60.68 (54.68%); memoryBytes: 1223393432.00 → 1596752168.00 (30.52%); peakMemoryBytes: 1236877944.00 → 1671971064.00 (35.18%) |
| motion-blur | 59.97 | — | 116.25 | 1540.39 | 1583.16 | Full operator | cpu: 35.04 → 116.25 (231.80%); memoryBytes: 1160659168.00 → 1615217008.00 (39.16%); peakMemoryBytes: 1175879904.00 → 1660060016.00 (41.18%) |
| gaussian-blur | 58.92 | — | 61.73 | 1378.89 | 1472.03 | Full operator | cpu: 33.51 → 61.73 (84.20%); memoryBytes: 1116225760.00 → 1445871984.00 (29.53%); peakMemoryBytes: 1123467488.00 → 1543537008.00 (37.39%) |
| slit-scan | 58.93 | — | 57.67 | 1267.66 | 1439.25 | Full operator | cpu: 35.35 → 57.67 (63.12%); memoryBytes: 1116635360.00 → 1329234360.00 (19.04%); peakMemoryBytes: 1126154464.00 → 1509163400.00 (34.01%) |
| feedback | 58.89 | — | 48.26 | 1122.23 | 1445.34 | Full operator | cpu: 36.48 → 48.26 (32.30%); memoryBytes: 1142407464.00 → 1176748520.00 (3.01%); peakMemoryBytes: 1153433896.00 → 1515553256.00 (31.39%) |
| levels | 58.95 | — | 63.44 | 1312.81 | 1381.80 | Full operator | cpu: 46.45 → 63.44 (36.57%); memoryBytes: 1234796840.00 → 1376584168.00 (11.48%); peakMemoryBytes: 1252704552.00 → 1448919528.00 (15.66%) |
| curves | 58.96 | — | 49.66 | 1322.69 | 1413.34 | Full operator | cpu: 35.37 → 49.66 (40.38%); memoryBytes: 1086488920.00 → 1386938928.00 (27.65%); peakMemoryBytes: 1102807384.00 → 1481998896.00 (34.38%) |
| hue-saturation | 57.99 | — | 43.01 | 1102.48 | 1114.06 | Full operator | cpu: 32.58 → 43.01 (32.00%); memoryBytes: 1085505904.00 → 1156039240.00 (6.50%); peakMemoryBytes: 1104200048.00 → 1168179784.00 (5.79%) |
| slow-motion | 58.86 | — | 43.98 | 1621.13 | 1633.66 | Full operator | cpu: 39.77 → 43.98 (10.60%); memoryBytes: 1620099464.00 → 1699873376.00 (4.92%); peakMemoryBytes: 1641906568.00 → 1713013344.00 (4.33%) |
| video-input | 58.02 | 16.33 | 48.87 | 1247.25 | 1256.33 | Full operator | fps: 58.07 → 58.02 (-0.07%); cpu: 38.37 → 48.87 (27.39%); memoryBytes: 1226064576.00 → 1307837360.00 (6.67%); peakMemoryBytes: 1240941248.00 → 1317356464.00 (6.16%); captureFps: 16.41 → 16.33 (-0.48%) |
| audio-input | 58.92 | — | 60.72 | 1302.77 | 1312.49 | Full operator | fps: 58.92 → 58.92 (-0.01%); cpu: 46.44 → 60.72 (30.74%); memoryBytes: 1264763608.00 → 1366049688.00 (8.01%); peakMemoryBytes: 1304199896.00 → 1376240536.00 (5.52%) |
| audio-output | 56.97 | — | 86.46 | 1274.03 | 1309.47 | Full operator | cpu: 75.06 → 86.46 (15.19%); memoryBytes: 1264141040.00 → 1335919560.00 (5.68%); peakMemoryBytes: 1300202224.00 → 1373078472.00 (5.60%) |
| display | 57.96 | — | 58.90 | 1354.50 | 1373.59 | Full operator | fps: 58.92 → 57.96 (-1.64%); memoryBytes: 1319797584.00 → 1420297256.00 (7.61%); peakMemoryBytes: 1376977744.00 → 1440318504.00 (4.60%) |
| texture-share | 58.89 | — | 34.60 | 1170.53 | 1186.63 | Full operator | cpu: 28.80 → 34.60 (20.16%); memoryBytes: 1178420072.00 → 1227392064.00 (4.16%); peakMemoryBytes: 1186775912.00 → 1244267608.00 (4.84%) |
| key-trigger | 57.99 | — | 7.68 | 744.86 | 834.49 | Full operator | fps: 57.99 → 57.99 (-0.00%); cpu: 6.70 → 7.68 (14.71%); memoryBytes: 735429552.00 → 781042824.00 (6.20%); peakMemoryBytes: 857392048.00 → 875021448.00 (2.06%) |
| osc-in | 57.96 | — | 6.71 | 759.55 | 771.33 | Full operator | memoryBytes: 749339568.00 → 796444288.00 (6.29%); peakMemoryBytes: 759202736.00 → 808797344.00 (6.53%) |
| osc-out | 57.95 | — | 8.62 | 766.16 | 781.19 | Full operator | fps: 57.97 → 57.95 (-0.03%); memoryBytes: 784647112.00 → 803374264.00 (2.39%) |
| table | 58.90 | — | 4.80 | 768.77 | 781.05 | Full operator | memoryBytes: 727057376.00 → 806110416.00 (10.87%); peakMemoryBytes: 746210272.00 → 818988240.00 (9.75%) |
| text | 58.01 | — | 31.44 | 1143.19 | 1166.34 | Full operator | cpu: 27.20 → 31.44 (15.60%); memoryBytes: 1112523792.00 → 1198720280.00 (7.75%); peakMemoryBytes: 1125991440.00 → 1223001368.00 (8.62%) |
| value | 58.84 | — | 4.80 | 805.03 | 832.06 | Full operator | fps: 58.88 → 58.84 (-0.07%); cpu: 4.79 → 4.80 (0.03%); memoryBytes: 778765376.00 → 844137776.00 (8.39%); peakMemoryBytes: 839746624.00 → 872482096.00 (3.90%) |
| value-curve | 58.03 | — | 7.66 | 944.16 | 972.27 | Full operator | memoryBytes: 920863832.00 → 990020936.00 (7.51%); peakMemoryBytes: 932643928.00 → 1019495752.00 (9.31%) |
| number-text | 57.97 | — | 5.75 | 827.33 | 843.19 | Full operator | memoryBytes: 791282800.00 → 867517792.00 (9.63%); peakMemoryBytes: 806929520.00 → 884147552.00 (9.57%) |
| comparator | 58.78 | — | 5.75 | 830.27 | 854.30 | Full operator | fps: 58.84 → 58.78 (-0.09%); memoryBytes: 798164128.00 → 870598032.00 (9.08%) |
| waveform | 58.90 | — | 71.46 | 1155.20 | 1170.53 | Full operator | fps: 58.93 → 58.90 (-0.05%); cpu: 41.59 → 71.46 (71.81%) |
| audio-analysis | 58.91 | — | 37.41 | 899.14 | 907.10 | Full operator | cpu: 31.80 → 37.41 (17.66%); memoryBytes: 866911512.00 → 942818776.00 (8.76%); peakMemoryBytes: 903824664.00 → 951158232.00 (5.24%) |
| video-laser | 58.01 | — | 63.63 | 1230.99 | 1240.10 | Full operator | fps: 58.97 → 58.01 (-1.62%); cpu: 57.12 → 63.63 (11.40%); memoryBytes: 1217414472.00 → 1290782240.00 (6.03%); peakMemoryBytes: 1239844168.00 → 1300334112.00 (4.88%) |
| contours | 58.90 | — | 60.28 | 1248.36 | 1257.99 | Full operator | fps: 58.91 → 58.90 (-0.02%); cpu: 35.42 → 60.28 (70.15%); memoryBytes: 1230308704.00 → 1309001272.00 (6.40%); peakMemoryBytes: 1256113528.00 → 1319093816.00 (5.01%) |
| vector-shapes | 58.96 | — | 31.99 | 1212.16 | 1241.55 | Full operator | cpu: 26.81 → 31.99 (19.30%); memoryBytes: 1200883064.00 → 1271039616.00 (5.84%); peakMemoryBytes: 1212892536.00 → 1301857920.00 (7.33%) |
| model-player | 57.94 | — | 32.75 | 1243.88 | 1266.95 | Full operator | fps: 57.98 → 57.94 (-0.06%); cpu: 19.16 → 32.75 (70.92%); memoryBytes: 1167771048.00 → 1304299160.00 (11.69%); peakMemoryBytes: 1251050920.00 → 1328498328.00 (6.19%) |
| wireframe | 55.93 | — | 45.35 | 1224.42 | 1234.44 | Full operator | fps: 58.96 → 55.93 (-5.13%); cpu: 36.43 → 45.35 (24.50%); memoryBytes: 1207240104.00 → 1283901080.00 (6.35%); peakMemoryBytes: 1213089192.00 → 1294403224.00 (6.70%) |
| vector-transform | 55.92 | — | 16.28 | 1155.72 | 1169.72 | Full operator | fps: 57.95 → 55.92 (-3.52%) |
| vector-image | 55.93 | — | 29.65 | 1192.60 | 1212.35 | Full operator | fps: 58.01 → 55.93 (-3.58%); cpu: 26.85 → 29.65 (10.44%) |
| laser-output | 55.93 | — | 15.46 | 1190.42 | 1204.77 | GPU preview; Helios unavailable | fps: 57.98 → 55.93 (-3.53%) |
| speech-to-text | 56.88 | — | 20.20 | 1530.02 | 1612.33 | Full operator | fps: 58.95 → 56.88 (-3.51%) |
| prompt-shaper | 55.96 | — | 5.75 | 841.36 | 915.36 | Full operator | fps: 57.97 → 55.96 (-3.47%) |
| stream-diffusion | 56.88 | — | 58.36 | 5172.24 | 5185.10 | Full operator | fps: 58.96 → 56.88 (-3.54%); cpu: 40.88 → 58.36 (42.78%); memoryBytes: 5416849016.00 → 5423484656.00 (0.12%) |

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
