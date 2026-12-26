# Kosmos 0.1.166: darwin/arm64 performance

Source commit: b62d96d50db607a55c6c005e78a314512fd4d57a

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.165. Performance decreases: 132 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.165 across 40 matched operators: FPS -3.73%, CPU +61.51%, memory +15.34%, peak memory +16.03%, camera capture FPS -16.63%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.166/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.02 | — | 70.66 | 1364.59 | 1437.44 | Full operator | memoryBytes: 1406713720.00 → 1430880192.00 (1.72%); peakMemoryBytes: 1477853024.00 → 1507262808.00 (1.99%) |
| media:picture | 57.93 | — | 10.55 | 925.28 | 1105.56 | Full operator | fps: 57.97 → 57.93 (-0.06%); cpu: 8.57 → 10.55 (23.18%); memoryBytes: 875543624.00 → 970226832.00 (10.81%) |
| media:audio | 58.97 | — | 89.74 | 1171.63 | 1291.81 | Full operator | fps: 58.98 → 58.97 (-0.02%); memoryBytes: 1198833720.00 → 1228538128.00 (2.48%); peakMemoryBytes: 1277886520.00 → 1354563856.00 (6.00%) |
| shader | 59.00 | — | 98.48 | 1561.78 | 1625.48 | Full operator | fps: 59.92 → 59.00 (-1.54%); memoryBytes: 1597522264.00 → 1637646824.00 (2.51%); peakMemoryBytes: 1676673464.00 → 1704444368.00 (1.66%) |
| granular | 56.87 | — | 35.02 | 1626.58 | 1669.73 | Full operator | fps: 58.86 → 56.87 (-3.37%); memoryBytes: 1664860624.00 → 1705591368.00 (2.45%); peakMemoryBytes: 1734197640.00 → 1750844024.00 (0.96%) |
| motion-blur | 56.92 | — | 97.21 | 1575.09 | 1630.66 | Full operator | fps: 59.90 → 56.92 (-4.98%) |
| gaussian-blur | 55.96 | — | 27.52 | 1453.16 | 1506.05 | Full operator | fps: 58.95 → 55.96 (-5.07%); memoryBytes: 1464467968.00 → 1523745328.00 (4.05%); peakMemoryBytes: 1548075976.00 → 1579205168.00 (2.01%) |
| slit-scan | 56.93 | — | 86.14 | 1547.22 | 1596.97 | Full operator | fps: 59.93 → 56.93 (-4.99%); memoryBytes: 1551680000.00 → 1622377080.00 (4.56%); peakMemoryBytes: 1617920512.00 → 1674543736.00 (3.50%) |
| feedback | 55.96 | — | 85.07 | 1611.22 | 1665.53 | Full operator | fps: 58.94 → 55.96 (-5.06%); memoryBytes: 1652114016.00 → 1689485992.00 (2.26%); peakMemoryBytes: 1746322016.00 → 1746436776.00 (0.01%) |
| levels | 55.94 | — | 28.58 | 1453.55 | 1514.45 | Full operator | fps: 58.92 → 55.94 (-5.05%); memoryBytes: 1462927968.00 → 1524155096.00 (4.19%); peakMemoryBytes: 1554317920.00 → 1588019952.00 (2.17%) |
| curves | 55.93 | — | 29.11 | 1371.45 | 1432.92 | Full operator | fps: 58.94 → 55.93 (-5.10%) |
| hue-saturation | 56.00 | — | 31.48 | 1365.38 | 1398.25 | Full operator | fps: 58.01 → 56.00 (-3.47%); cpu: 29.49 → 31.48 (6.75%) |
| slow-motion | 56.01 | — | 34.70 | 1902.16 | 1938.83 | Full operator | fps: 58.94 → 56.01 (-4.97%); cpu: 33.48 → 34.70 (3.64%) |
| video-input | 55.93 | 24.81 | 40.00 | 1521.94 | 1602.66 | Full operator | fps: 58.93 → 55.93 (-5.08%); cpu: 36.38 → 40.00 (9.96%); memoryBytes: 1515046000.00 → 1595868416.00 (5.33%); peakMemoryBytes: 1660552328.00 → 1680508112.00 (1.20%); captureFps: 29.76 → 24.81 (-16.63%) |
| audio-input | 55.96 | — | 45.89 | 1382.91 | 1398.83 | Full operator | fps: 58.07 → 55.96 (-3.62%); cpu: 41.58 → 45.89 (10.36%); memoryBytes: 1418527856.00 → 1450083584.00 (2.22%); peakMemoryBytes: 1443595376.00 → 1466778880.00 (1.61%) |
| audio-output | 56.99 | — | 59.16 | 1435.25 | 1476.00 | Full operator | fps: 58.99 → 56.99 (-3.39%); cpu: 58.27 → 59.16 (1.52%); memoryBytes: 1481164032.00 → 1504970104.00 (1.61%); peakMemoryBytes: 1508459824.00 → 1547699576.00 (2.60%) |
| display | 55.97 | — | 54.04 | 1564.81 | 1627.55 | Full operator | fps: 58.94 → 55.97 (-5.05%); peakMemoryBytes: 1699022368.00 → 1706608256.00 (0.45%) |
| texture-share | 56.01 | — | 26.54 | 1495.67 | 1575.49 | Full operator | fps: 58.03 → 56.01 (-3.48%); memoryBytes: 1548699216.00 → 1568327320.00 (1.27%); peakMemoryBytes: 1591838288.00 → 1652016792.00 (3.78%) |
| key-trigger | 55.91 | — | 15.20 | 969.03 | 1080.99 | Full operator | fps: 57.99 → 55.91 (-3.58%); cpu: 7.62 → 15.20 (99.38%); memoryBytes: 814335496.00 → 1016104648.00 (24.78%); peakMemoryBytes: 938133024.00 → 1133496008.00 (20.82%) |
| osc-in | 55.91 | — | 77.02 | 1179.11 | 1267.30 | Full operator | fps: 57.95 → 55.91 (-3.52%); cpu: 7.60 → 77.02 (912.85%); memoryBytes: 832177696.00 → 1236387576.00 (48.57%); peakMemoryBytes: 852592160.00 → 1328858872.00 (55.86%) |
| osc-out | 55.88 | — | 9.51 | 983.13 | 1074.28 | Full operator | fps: 57.94 → 55.88 (-3.55%); cpu: 9.51 → 9.51 (0.03%); memoryBytes: 838501968.00 → 1030883064.00 (22.94%); peakMemoryBytes: 847906384.00 → 1126467320.00 (32.85%) |
| table | 55.90 | — | 13.26 | 989.33 | 1082.77 | Full operator | fps: 58.78 → 55.90 (-4.89%); cpu: 6.66 → 13.26 (99.29%); memoryBytes: 819349096.00 → 1037387536.00 (26.61%); peakMemoryBytes: 868861544.00 → 1135363856.00 (30.67%) |
| text | 55.90 | — | 29.54 | 1409.42 | 1487.78 | Full operator | fps: 57.99 → 55.90 (-3.59%); cpu: 27.71 → 29.54 (6.61%); memoryBytes: 1178863280.00 → 1477887832.00 (25.37%); peakMemoryBytes: 1243072176.00 → 1560053592.00 (25.50%) |
| value | 55.89 | — | 13.30 | 1012.44 | 1090.63 | Full operator | fps: 57.98 → 55.89 (-3.60%); cpu: 5.75 → 13.30 (131.39%); memoryBytes: 855672520.00 → 1061619592.00 (24.07%); peakMemoryBytes: 896419528.00 → 1143605128.00 (27.57%) |
| value-curve | 55.97 | — | 16.14 | 1073.83 | 1168.36 | Full operator | fps: 57.95 → 55.97 (-3.43%); cpu: 8.56 → 16.14 (88.58%); memoryBytes: 999524064.00 → 1125992352.00 (12.65%); peakMemoryBytes: 1026623200.00 → 1225115552.00 (19.33%) |
| number-text | 55.94 | — | 16.16 | 1045.86 | 1126.80 | Full operator | fps: 57.95 → 55.94 (-3.46%); cpu: 6.65 → 16.16 (142.94%); memoryBytes: 876136184.00 → 1096665016.00 (25.17%); peakMemoryBytes: 892782328.00 → 1181534136.00 (32.34%) |
| comparator | 55.90 | — | 15.31 | 1043.91 | 1069.11 | Full operator | fps: 57.96 → 55.90 (-3.56%); cpu: 5.73 → 15.31 (167.23%); memoryBytes: 883017992.00 → 1094617040.00 (23.96%); peakMemoryBytes: 910575400.00 → 1121044432.00 (23.11%) |
| waveform | 55.94 | — | 106.09 | 1542.16 | 1561.21 | Full operator | fps: 57.99 → 55.94 (-3.54%); cpu: 51.86 → 106.09 (104.56%); memoryBytes: 1222297408.00 → 1617070080.00 (32.30%); peakMemoryBytes: 1232242496.00 → 1637042176.00 (32.85%) |
| audio-analysis | 54.92 | — | 94.39 | 1267.19 | 1280.22 | Full operator | fps: 57.95 → 54.92 (-5.24%); cpu: 26.63 → 94.39 (254.38%); memoryBytes: 941623152.00 → 1328744472.00 (41.11%); peakMemoryBytes: 964151152.00 → 1342408728.00 (39.23%) |
| video-laser | 55.99 | — | 36.47 | 1508.35 | 1554.85 | Full operator | fps: 57.99 → 55.99 (-3.46%); memoryBytes: 1302251472.00 → 1581615248.00 (21.45%); peakMemoryBytes: 1313605584.00 → 1630374032.00 (24.11%) |
| contours | 56.03 | — | 25.97 | 1580.52 | 1633.86 | Full operator | fps: 58.89 → 56.03 (-4.86%); memoryBytes: 1312327656.00 → 1657292968.00 (26.29%); peakMemoryBytes: 1334478824.00 → 1713227944.00 (28.38%) |
| vector-shapes | 56.01 | — | 26.65 | 1451.42 | 1487.66 | Full operator | fps: 58.93 → 56.01 (-4.95%); memoryBytes: 1282164736.00 → 1521928528.00 (18.70%); peakMemoryBytes: 1305036800.00 → 1559923024.00 (19.53%) |
| model-player | 55.89 | — | 29.46 | 1528.80 | 1581.05 | Full operator | fps: 57.95 → 55.89 (-3.55%); cpu: 25.21 → 29.46 (16.84%); memoryBytes: 1269270552.00 → 1603062120.00 (26.30%); peakMemoryBytes: 1287866392.00 → 1657850216.00 (28.73%) |
| wireframe | 55.95 | — | 33.66 | 1457.63 | 1519.96 | Full operator | fps: 57.94 → 55.95 (-3.44%); memoryBytes: 1191151640.00 → 1528433000.00 (28.32%); peakMemoryBytes: 1199867928.00 → 1593788776.00 (32.83%) |
| vector-transform | 55.95 | — | 21.16 | 1397.67 | 1430.81 | Full operator | fps: 57.97 → 55.95 (-3.48%); cpu: 17.18 → 21.16 (23.15%); memoryBytes: 1191823384.00 → 1465567616.00 (22.97%); peakMemoryBytes: 1218054192.00 → 1500318080.00 (23.17%) |
| vector-image | 55.95 | — | 24.64 | 1453.31 | 1509.55 | Full operator | fps: 58.03 → 55.95 (-3.58%); memoryBytes: 1227982896.00 → 1523911088.00 (24.10%); peakMemoryBytes: 1241466928.00 → 1582877104.00 (27.50%) |
| laser-output | 55.91 | — | 22.84 | 1397.82 | 1472.94 | GPU preview; Helios unavailable | fps: 57.98 → 55.91 (-3.57%); cpu: 21.90 → 22.84 (4.32%); memoryBytes: 1236896296.00 → 1465715576.00 (18.50%); peakMemoryBytes: 1250183720.00 → 1544489872.00 (23.54%) |
| speech-to-text | 55.92 | — | 83.58 | 2120.07 | 2153.13 | Full operator | fps: 58.93 → 55.92 (-5.10%); cpu: 18.15 → 83.58 (360.55%); memoryBytes: 1675316544.00 → 2223050456.00 (32.69%); peakMemoryBytes: 1708264768.00 → 2257719000.00 (32.16%) |
| prompt-shaper | 55.92 | — | 17.18 | 1161.86 | 1351.83 | Full operator | fps: 57.98 → 55.92 (-3.56%); cpu: 6.66 → 17.18 (157.92%); memoryBytes: 868239504.00 → 1218300432.00 (40.32%); peakMemoryBytes: 968738960.00 → 1417497104.00 (46.32%) |
| stream-diffusion | 56.92 | — | 35.91 | 5471.52 | 5504.93 | Full operator | fps: 58.96 → 56.92 (-3.45%); memoryBytes: 5383229528.00 → 5737304656.00 (6.58%); peakMemoryBytes: 5418078296.00 → 5772333648.00 (6.54%) |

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
