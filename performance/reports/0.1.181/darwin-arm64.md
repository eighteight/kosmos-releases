# Kosmos 0.1.181: darwin/arm64 performance

Source commit: 35937a1a3d572cf25281b90d5c7d0a842831c914

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.179. Performance decreases: 91 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.179 across 42 matched operators: FPS +1.41%, CPU +7.25%, memory +5.34%, peak memory +4.80%, camera capture FPS +0.57%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.181/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.01 | — | 77.01 | 1335.50 | 1409.31 | Full operator | fps: 58.95 → 58.01 (-1.59%); cpu: 73.57 → 77.01 (4.67%) |
| media:picture | 57.95 | — | 10.60 | 987.58 | 1096.33 | Full operator | fps: 57.98 → 57.95 (-0.05%); cpu: 7.71 → 10.60 (37.55%); memoryBytes: 900463736.00 → 1035549792.00 (15.00%); peakMemoryBytes: 1119419584.00 → 1149582456.00 (2.69%) |
| media:audio | 58.92 | — | 102.78 | 1196.94 | 1282.17 | Full operator | fps: 58.95 → 58.92 (-0.04%); cpu: 97.34 → 102.78 (5.59%) |
| shader | 59.03 | — | 108.13 | 1538.77 | 1586.97 | Full operator | cpu: 52.72 → 108.13 (105.11%); memoryBytes: 1198473560.00 → 1613513096.00 (34.63%) |
| granular | 58.07 | — | 33.89 | 1593.61 | 1670.48 | Full operator | fps: 58.89 → 58.07 (-1.40%); memoryBytes: 1363493232.00 → 1671021008.00 (22.55%); peakMemoryBytes: 1372914032.00 → 1751630312.00 (27.58%) |
| motion-blur | 59.03 | — | 104.21 | 1571.16 | 1628.98 | Full operator | cpu: 49.46 → 104.21 (110.70%); memoryBytes: 1277460896.00 → 1647477248.00 (28.96%); peakMemoryBytes: 1289781664.00 → 1708114432.00 (32.43%) |
| gaussian-blur | 58.93 | — | 29.11 | 1408.14 | 1492.64 | Full operator | fps: 58.95 → 58.93 (-0.03%); memoryBytes: 1234895288.00 → 1476543000.00 (19.57%); peakMemoryBytes: 1262207416.00 → 1565147672.00 (24.00%) |
| slit-scan | 59.88 | — | 93.52 | 1494.20 | 1555.19 | Full operator | cpu: 43.82 → 93.52 (113.43%); memoryBytes: 1235960272.00 → 1566786096.00 (26.77%); peakMemoryBytes: 1261453776.00 → 1630732848.00 (29.27%) |
| feedback | 58.98 | — | 94.58 | 1564.02 | 1640.39 | Full operator | cpu: 49.17 → 94.58 (92.37%); memoryBytes: 1268187624.00 → 1639989880.00 (29.32%); peakMemoryBytes: 1281343976.00 → 1720074872.00 (34.24%) |
| levels | 58.93 | — | 32.08 | 1449.97 | 1512.09 | Full operator | memoryBytes: 1356513768.00 → 1520403064.00 (12.08%); peakMemoryBytes: 1380123112.00 → 1585545848.00 (14.88%) |
| curves | 58.91 | — | 29.06 | 1431.84 | 1475.09 | Full operator | memoryBytes: 1230225944.00 → 1501397648.00 (22.04%); peakMemoryBytes: 1255571992.00 → 1546748560.00 (23.19%) |
| hue-saturation | 58.93 | — | 27.77 | 1383.38 | 1475.84 | Full operator | memoryBytes: 1231766040.00 → 1450574528.00 (17.76%); peakMemoryBytes: 1252065816.00 → 1547535040.00 (23.60%) |
| slow-motion | 58.96 | — | 32.08 | 1927.52 | 1978.11 | Full operator | memoryBytes: 1935475296.00 → 2021147376.00 (4.43%); peakMemoryBytes: 1993458272.00 → 2074198768.00 (4.05%) |
| video-input | 57.86 | 29.96 | 35.84 | 1495.99 | 1572.47 | Full operator | fps: 58.88 → 57.86 (-1.74%); memoryBytes: 1536230440.00 → 1568654448.00 (2.11%); peakMemoryBytes: 1648493560.00 → 1648854104.00 (0.02%) |
| audio-input | 56.02 | — | 43.54 | 1376.39 | 1387.36 | Full operator | fps: 57.98 → 56.02 (-3.37%); cpu: 41.50 → 43.54 (4.92%); memoryBytes: 1433027648.00 → 1443251312.00 (0.71%) |
| audio-output | 56.92 | — | 61.50 | 1440.16 | 1473.02 | Full operator | fps: 58.98 → 56.92 (-3.49%); cpu: 60.22 → 61.50 (2.12%); memoryBytes: 1483424952.00 → 1510114536.00 (1.80%); peakMemoryBytes: 1503610040.00 → 1544570088.00 (2.72%) |
| display | 58.94 | — | 54.28 | 1574.30 | 1657.55 | Full operator | fps: 59.00 → 58.94 (-0.11%); memoryBytes: 1631929840.00 → 1650771512.00 (1.15%) |
| texture-share | 58.91 | — | 23.13 | 1536.86 | 1587.83 | Full operator | memoryBytes: 1510442528.00 → 1611515448.00 (6.69%); peakMemoryBytes: 1597638176.00 → 1664960056.00 (4.21%) |
| key-trigger | 57.94 | — | 14.47 | 955.49 | 1123.66 | Full operator | fps: 57.97 → 57.94 (-0.06%); cpu: 14.37 → 14.47 (0.67%); memoryBytes: 970376712.00 → 1001899624.00 (3.25%); peakMemoryBytes: 1097221688.00 → 1178240664.00 (7.38%) |
| osc-in | 57.96 | — | 81.88 | 1158.42 | 1253.60 | Full operator | peakMemoryBytes: 1250985504.00 → 1314489984.00 (5.08%) |
| osc-out | 57.92 | — | 9.59 | 967.72 | 1068.52 | Full operator | fps: 57.94 → 57.92 (-0.04%); cpu: 8.61 → 9.59 (11.35%); memoryBytes: 1004078648.00 → 1014728344.00 (1.06%); peakMemoryBytes: 1102579280.00 → 1120421552.00 (1.62%) |
| table | 57.95 | — | 12.56 | 954.45 | 969.03 | Full operator | fps: 58.04 → 57.95 (-0.17%); cpu: 12.38 → 12.56 (1.52%); peakMemoryBytes: 1013990992.00 → 1016104648.00 (0.21%) |
| text | 58.01 | — | 29.05 | 1395.85 | 1421.20 | Full operator | cpu: 28.49 → 29.05 (1.96%); memoryBytes: 1457604272.00 → 1463650064.00 (0.41%) |
| value | 57.92 | — | 12.47 | 980.28 | 1054.42 | Full operator | fps: 58.01 → 57.92 (-0.15%) |
| value-curve | 57.95 | — | 14.38 | 1026.86 | 1104.28 | Full operator | fps: 58.00 → 57.95 (-0.08%); cpu: 14.37 → 14.38 (0.06%) |
| number-text | 57.92 | — | 14.51 | 995.91 | 1020.24 | Full operator | fps: 57.95 → 57.92 (-0.05%) |
| comparator | 57.96 | — | 14.49 | 1006.77 | 1033.60 | Full operator | fps: 57.98 → 57.96 (-0.03%); cpu: 14.37 → 14.49 (0.83%) |
| remap | 57.94 | — | 13.59 | 1019.77 | 1038.27 | Full operator | fps: 57.99 → 57.94 (-0.08%); memoryBytes: 1059915560.00 → 1069303712.00 (0.89%) |
| switch | 57.99 | — | 14.47 | 1033.80 | 1127.60 | Full operator | memoryBytes: 1075578712.00 → 1084016568.00 (0.78%); peakMemoryBytes: 1161791320.00 → 1182369720.00 (1.77%) |
| waveform | 58.93 | — | 111.16 | 1552.61 | 1583.86 | Full operator | cpu: 101.49 → 111.16 (9.52%) |
| audio-analysis | 57.96 | — | 98.30 | 1273.38 | 1285.28 | Full operator | cpu: 92.64 → 98.30 (6.11%) |
| video-laser | 58.94 | — | 37.80 | 1447.50 | 1635.13 | Full operator | cpu: 37.47 → 37.80 (0.88%); peakMemoryBytes: 1682458720.00 → 1714555048.00 (1.91%) |
| contours | 58.89 | — | 30.86 | 1527.80 | 1595.19 | Full operator | cpu: 30.36 → 30.86 (1.63%) |
| vector-shapes | 58.90 | — | 28.02 | 1403.85 | 1465.17 | Full operator | No decreases |
| model-player | 57.97 | — | 30.77 | 1465.72 | 1517.83 | Full operator | cpu: 28.59 → 30.77 (7.62%) |
| wireframe | 57.96 | — | 34.95 | 1415.46 | 1470.27 | Full operator | memoryBytes: 1455212856.00 → 1484212512.00 (1.99%); peakMemoryBytes: 1539066168.00 → 1541687584.00 (0.17%) |
| vector-transform | 57.97 | — | 22.14 | 1427.35 | 1502.92 | Full operator | cpu: 20.96 → 22.14 (5.61%); peakMemoryBytes: 1541228904.00 → 1575930192.00 (2.25%) |
| vector-image | 57.98 | — | 26.07 | 1464.83 | 1575.50 | Full operator | cpu: 21.88 → 26.07 (19.12%); peakMemoryBytes: 1605716376.00 → 1652033896.00 (2.88%) |
| laser-output | 57.96 | — | 22.12 | 1450.08 | 1530.07 | GPU preview; Helios unavailable | cpu: 18.11 → 22.12 (22.14%); memoryBytes: 1502071696.00 → 1520520032.00 (1.23%); peakMemoryBytes: 1592413552.00 → 1604389728.00 (0.75%) |
| speech-to-text | 57.98 | — | 91.71 | 2146.38 | 2175.89 | Full operator | cpu: 85.75 → 91.71 (6.95%); peakMemoryBytes: 2281312008.00 → 2281590440.00 (0.01%) |
| prompt-shaper | 57.95 | — | 14.46 | 1119.85 | 1245.25 | Full operator | No decreases |
| stream-diffusion | 58.96 | — | 38.08 | 5442.91 | 5513.05 | Full operator | cpu: 35.93 → 38.08 (5.98%); memoryBytes: 5700096616.00 → 5707305480.00 (0.13%); peakMemoryBytes: 5757653584.00 → 5780853256.00 (0.40%) |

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
