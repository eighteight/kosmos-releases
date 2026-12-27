# Kosmos 0.1.179: darwin/arm64 performance

Source commit: e783911aece3e118d77365604f3e2bf8f6a719fb

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.177. Performance decreases: 128 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.177 across 42 matched operators: FPS -1.24%, CPU +58.06%, memory +21.21%, peak memory +22.33%, camera capture FPS +19.80%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.179/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.95 | — | 73.57 | 1354.91 | 1410.30 | Full operator | memoryBytes: 1331560504.00 → 1420722088.00 (6.70%) |
| media:picture | 57.98 | — | 7.71 | 858.75 | 1067.56 | Full operator | memoryBytes: 691092600.00 → 900463736.00 (30.30%); peakMemoryBytes: 871021784.00 → 1119419584.00 (28.52%) |
| media:audio | 58.95 | — | 97.34 | 1238.11 | 1286.77 | Full operator | cpu: 57.06 → 97.34 (70.59%); memoryBytes: 730742888.00 → 1298252024.00 (77.66%); peakMemoryBytes: 960528488.00 → 1349271920.00 (40.47%) |
| shader | 58.94 | — | 52.72 | 1142.95 | 1642.09 | Full operator | cpu: 41.84 → 52.72 (26.00%); memoryBytes: 1085374664.00 → 1198473560.00 (10.42%); peakMemoryBytes: 1128317224.00 → 1721860584.00 (52.60%) |
| granular | 58.89 | — | 48.81 | 1300.33 | 1309.31 | Full operator | fps: 58.95 → 58.89 (-0.10%); cpu: 38.40 → 48.81 (27.12%); memoryBytes: 1255244024.00 → 1363493232.00 (8.62%); peakMemoryBytes: 1297039608.00 → 1372914032.00 (5.85%) |
| motion-blur | 58.87 | — | 49.46 | 1218.28 | 1230.03 | Full operator | cpu: 37.05 → 49.46 (33.50%); memoryBytes: 1194148112.00 → 1277460896.00 (6.98%); peakMemoryBytes: 1212055848.00 → 1289781664.00 (6.41%) |
| gaussian-blur | 58.95 | — | 41.17 | 1177.69 | 1203.73 | Full operator | cpu: 40.52 → 41.17 (1.60%); memoryBytes: 1151353128.00 → 1234895288.00 (7.26%); peakMemoryBytes: 1159708968.00 → 1262207416.00 (8.84%) |
| slit-scan | 58.93 | — | 43.82 | 1178.70 | 1203.02 | Full operator | cpu: 38.03 → 43.82 (15.23%); memoryBytes: 1136427328.00 → 1235960272.00 (8.76%); peakMemoryBytes: 1151156544.00 → 1261453776.00 (9.58%) |
| feedback | 58.80 | — | 49.17 | 1209.44 | 1221.98 | Full operator | cpu: 36.28 → 49.17 (35.53%); memoryBytes: 1144160600.00 → 1268187624.00 (10.84%); peakMemoryBytes: 1159135576.00 → 1281343976.00 (10.54%) |
| levels | 57.99 | — | 53.77 | 1293.67 | 1316.19 | Full operator | fps: 58.84 → 57.99 (-1.44%); cpu: 49.96 → 53.77 (7.64%); memoryBytes: 1236844936.00 → 1356513768.00 (9.68%); peakMemoryBytes: 1263681928.00 → 1380123112.00 (9.21%) |
| curves | 58.05 | — | 54.05 | 1173.23 | 1197.41 | Full operator | fps: 58.89 → 58.05 (-1.42%); cpu: 40.25 → 54.05 (34.26%); memoryBytes: 1117454752.00 → 1230225944.00 (10.09%); peakMemoryBytes: 1144193440.00 → 1255571992.00 (9.73%) |
| hue-saturation | 58.02 | — | 47.81 | 1174.70 | 1194.06 | Full operator | cpu: 35.49 → 47.81 (34.73%); memoryBytes: 1126285776.00 → 1231766040.00 (9.37%); peakMemoryBytes: 1147994576.00 → 1252065816.00 (9.07%) |
| slow-motion | 58.03 | — | 34.55 | 1845.81 | 1901.11 | Full operator | fps: 58.88 → 58.03 (-1.44%); memoryBytes: 1670562304.00 → 1935475296.00 (15.86%); peakMemoryBytes: 1691353600.00 → 1993458272.00 (17.86%) |
| video-input | 58.88 | 29.79 | 38.19 | 1465.06 | 1572.13 | Full operator | memoryBytes: 1296188216.00 → 1536230440.00 (18.52%); peakMemoryBytes: 1310229304.00 → 1648493560.00 (25.82%) |
| audio-input | 57.98 | — | 41.50 | 1366.64 | 1389.14 | Full operator | fps: 58.95 → 57.98 (-1.65%); memoryBytes: 1324647176.00 → 1433027648.00 (8.18%); peakMemoryBytes: 1352581896.00 → 1456620584.00 (7.69%) |
| audio-output | 58.98 | — | 60.22 | 1414.70 | 1433.95 | Full operator | memoryBytes: 1324696400.00 → 1483424952.00 (11.98%); peakMemoryBytes: 1340293968.00 → 1503610040.00 (12.19%) |
| display | 59.00 | — | 57.66 | 1556.33 | 1683.49 | Full operator | memoryBytes: 1389790104.00 → 1631929840.00 (17.42%); peakMemoryBytes: 1426375576.00 → 1765262832.00 (23.76%) |
| texture-share | 57.99 | — | 25.68 | 1440.47 | 1523.63 | Full operator | fps: 58.92 → 57.99 (-1.59%); memoryBytes: 1238287304.00 → 1510442528.00 (21.98%); peakMemoryBytes: 1269892040.00 → 1597638176.00 (25.81%) |
| key-trigger | 57.97 | — | 14.37 | 925.42 | 1046.39 | Full operator | cpu: 8.57 → 14.37 (67.71%); memoryBytes: 788562936.00 → 970376712.00 (23.06%); peakMemoryBytes: 909886456.00 → 1097221688.00 (20.59%) |
| osc-in | 57.96 | — | 86.82 | 1179.20 | 1193.03 | Full operator | cpu: 7.67 → 86.82 (1031.44%); memoryBytes: 792986640.00 → 1236485664.00 (55.93%); peakMemoryBytes: 822723600.00 → 1250985504.00 (52.05%) |
| osc-out | 57.94 | — | 8.61 | 957.56 | 1051.50 | Full operator | memoryBytes: 812155944.00 → 1004078648.00 (23.63%); peakMemoryBytes: 844497960.00 → 1102579280.00 (30.56%) |
| table | 58.04 | — | 12.38 | 958.70 | 967.02 | Full operator | cpu: 5.70 → 12.38 (117.15%); memoryBytes: 808485952.00 → 1005274704.00 (24.34%); peakMemoryBytes: 833750080.00 → 1013990992.00 (21.62%) |
| text | 58.00 | — | 28.49 | 1390.08 | 1427.31 | Full operator | fps: 58.83 → 58.00 (-1.40%); memoryBytes: 1210991704.00 → 1457604272.00 (20.36%); peakMemoryBytes: 1458783368.00 → 1496647368.00 (2.60%) |
| value | 58.01 | — | 13.31 | 997.39 | 1080.36 | Full operator | memoryBytes: 1026901176.00 → 1045841608.00 (1.84%) |
| value-curve | 58.00 | — | 14.37 | 1047.60 | 1125.17 | Full operator | cpu: 8.70 → 14.37 (65.19%); memoryBytes: 972506344.00 → 1098483544.00 (12.95%); peakMemoryBytes: 1018086632.00 → 1179829984.00 (15.89%) |
| number-text | 57.95 | — | 15.24 | 1033.36 | 1116.72 | Full operator | cpu: 6.68 → 15.24 (128.08%); memoryBytes: 840910080.00 → 1083557624.00 (28.86%); peakMemoryBytes: 865944832.00 → 1170966264.00 (35.22%) |
| comparator | 57.98 | — | 14.37 | 1031.45 | 1051.94 | Full operator | cpu: 6.68 → 14.37 (115.13%); memoryBytes: 845219096.00 → 1081558800.00 (27.96%); peakMemoryBytes: 876217624.00 → 1103038224.00 (25.89%) |
| remap | 57.99 | — | 14.36 | 1010.81 | 1087.69 | Full operator | cpu: 6.65 → 14.36 (116.01%); memoryBytes: 849691952.00 → 1059915560.00 (24.74%); peakMemoryBytes: 878150960.00 → 1140524840.00 (29.88%) |
| switch | 55.92 | — | 15.23 | 1025.75 | 1107.97 | Full operator | fps: 57.94 → 55.92 (-3.48%); cpu: 6.66 → 15.23 (128.76%); memoryBytes: 859948360.00 → 1075578712.00 (25.07%); peakMemoryBytes: 886015304.00 → 1161791320.00 (31.13%) |
| waveform | 55.93 | — | 101.49 | 1569.97 | 1592.31 | Full operator | fps: 58.04 → 55.93 (-3.64%); cpu: 47.31 → 101.49 (114.52%); memoryBytes: 1199326584.00 → 1646233528.00 (37.26%); peakMemoryBytes: 1211106680.00 → 1669662648.00 (37.86%) |
| audio-analysis | 54.92 | — | 92.64 | 1306.80 | 1322.25 | Full operator | fps: 57.99 → 54.92 (-5.29%); cpu: 29.43 → 92.64 (214.77%); memoryBytes: 904086976.00 → 1370277864.00 (51.56%); peakMemoryBytes: 933856704.00 → 1386481640.00 (48.47%) |
| video-laser | 55.95 | — | 37.47 | 1506.31 | 1604.52 | Full operator | fps: 58.86 → 55.95 (-4.93%); memoryBytes: 1260422760.00 → 1579485280.00 (25.31%); peakMemoryBytes: 1282999912.00 → 1682458720.00 (31.13%) |
| contours | 56.00 | — | 30.36 | 1558.39 | 1653.36 | Full operator | fps: 58.87 → 56.00 (-4.87%); memoryBytes: 1277642416.00 → 1634093224.00 (27.90%); peakMemoryBytes: 1292617392.00 → 1733675176.00 (34.12%) |
| vector-shapes | 55.97 | — | 31.53 | 1407.25 | 1483.33 | Full operator | fps: 58.92 → 55.97 (-5.01%); cpu: 26.66 → 31.53 (18.27%); memoryBytes: 1259407048.00 → 1475610912.00 (17.17%); peakMemoryBytes: 1265731272.00 → 1555384608.00 (22.88%) |
| model-player | 55.90 | — | 28.59 | 1476.69 | 1531.06 | Full operator | fps: 57.98 → 55.90 (-3.59%); cpu: 24.76 → 28.59 (15.46%); memoryBytes: 1266829024.00 → 1548421432.00 (22.23%); peakMemoryBytes: 1288537824.00 → 1605437752.00 (24.59%) |
| wireframe | 55.90 | — | 37.53 | 1387.80 | 1467.77 | Full operator | fps: 58.01 → 55.90 (-3.65%); memoryBytes: 1265747680.00 → 1455212856.00 (14.97%); peakMemoryBytes: 1277232864.00 → 1539066168.00 (20.50%) |
| vector-transform | 55.92 | — | 20.96 | 1433.47 | 1469.83 | Full operator | fps: 57.96 → 55.92 (-3.52%); cpu: 20.92 → 20.96 (0.20%); memoryBytes: 1266255608.00 → 1503103336.00 (18.70%); peakMemoryBytes: 1281099512.00 → 1541228904.00 (20.31%) |
| vector-image | 55.95 | — | 21.88 | 1492.33 | 1531.33 | Full operator | fps: 58.09 → 55.95 (-3.68%); memoryBytes: 1307445008.00 → 1564821912.00 (19.69%); peakMemoryBytes: 1334740752.00 → 1605716376.00 (20.30%) |
| laser-output | 56.88 | — | 18.11 | 1432.49 | 1518.64 | GPU preview; Helios unavailable | fps: 57.96 → 56.88 (-1.87%); memoryBytes: 1285736688.00 → 1502071696.00 (16.83%); peakMemoryBytes: 1301448944.00 → 1592413552.00 (22.36%) |
| speech-to-text | 54.95 | — | 85.75 | 2158.83 | 2175.63 | Full operator | fps: 58.84 → 54.95 (-6.61%); cpu: 26.57 → 85.75 (222.72%); memoryBytes: 1641335912.00 → 2263699184.00 (37.92%); peakMemoryBytes: 1724714088.00 → 2281312008.00 (32.27%) |
| prompt-shaper | 55.95 | — | 16.26 | 1131.02 | 1407.83 | Full operator | fps: 57.93 → 55.95 (-3.41%); cpu: 7.63 → 16.26 (113.13%); memoryBytes: 870893424.00 → 1185958440.00 (36.18%); peakMemoryBytes: 994117488.00 → 1476217432.00 (48.50%) |
| stream-diffusion | 56.00 | — | 35.93 | 5436.04 | 5490.93 | Full operator | fps: 58.99 → 56.00 (-5.08%); memoryBytes: 5397630776.00 → 5700096616.00 (5.60%); peakMemoryBytes: 5445046072.00 → 5757653584.00 (5.74%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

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
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
