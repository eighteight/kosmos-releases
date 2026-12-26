# Kosmos 0.1.160: darwin/arm64 performance

Source commit: 516beaf28ef97b74c8ae1eee1f3b133e51eef677

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.158. Performance decreases: 78 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.160/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.81 | — | 69.93 | 1312.92 | 1397.28 | Full operator | fps: 58.93 → 58.81 (-0.21%); cpu: 68.05 → 69.93 (2.76%) |
| media:picture | 57.97 | — | 7.62 | 837.78 | 1308.51 | Full operator | fps: 58.00 → 57.97 (-0.04%); peakMemoryBytes: 1230044352.00 → 1372077296.00 (11.55%) |
| media:audio | 57.96 | — | 72.59 | 1015.25 | 1060.17 | Full operator | fps: 57.98 → 57.96 (-0.03%); cpu: 70.80 → 72.59 (2.53%); memoryBytes: 1021395072.00 → 1064567320.00 (4.23%); peakMemoryBytes: 1106690176.00 → 1111670888.00 (0.45%) |
| shader | 58.96 | — | 66.43 | 1346.83 | 1498.45 | Full operator | cpu: 49.76 → 66.43 (33.51%); memoryBytes: 1260061160.00 → 1412252136.00 (12.08%) |
| granular | 58.94 | — | 63.43 | 1509.75 | 1575.52 | Full operator | fps: 58.95 → 58.94 (-0.02%); cpu: 62.43 → 63.43 (1.60%) |
| motion-blur | 59.97 | — | 100.80 | 1511.31 | 1580.55 | Full operator | No decreases |
| gaussian-blur | 58.92 | — | 63.52 | 1404.23 | 1442.64 | Full operator | fps: 58.93 → 58.92 (-0.02%); cpu: 62.75 → 63.52 (1.23%); memoryBytes: 1464845064.00 → 1472447000.00 (0.52%) |
| slit-scan | 58.95 | — | 62.32 | 1329.00 | 1382.05 | Full operator | cpu: 61.17 → 62.32 (1.89%) |
| feedback | 58.88 | — | 63.08 | 1390.14 | 1458.23 | Full operator | cpu: 62.63 → 63.08 (0.72%) |
| levels | 58.95 | — | 64.50 | 1331.48 | 1419.00 | Full operator | fps: 58.96 → 58.95 (-0.01%) |
| curves | 58.96 | — | 63.59 | 1373.88 | 1411.67 | Full operator | cpu: 62.29 → 63.59 (2.08%) |
| hue-saturation | 57.98 | — | 64.01 | 1358.99 | 1431.13 | Full operator | cpu: 51.77 → 64.01 (23.63%); memoryBytes: 1406124928.00 → 1424999056.00 (1.34%); peakMemoryBytes: 1452360576.00 → 1500643984.00 (3.32%) |
| slow-motion | 56.03 | — | 62.54 | 1876.86 | 1968.42 | Full operator | fps: 58.96 → 56.03 (-4.97%); cpu: 52.67 → 62.54 (18.74%) |
| video-input | 57.00 | 29.85 | 61.43 | 1527.14 | 1603.03 | Full operator | fps: 58.96 → 57.00 (-3.33%); cpu: 57.98 → 61.43 (5.95%); memoryBytes: 1580270848.00 → 1601324048.00 (1.33%); peakMemoryBytes: 1669383424.00 → 1680901112.00 (0.69%) |
| audio-input | 58.94 | — | 44.54 | 1385.58 | 1391.58 | Full operator | cpu: 43.42 → 44.54 (2.58%); memoryBytes: 1422558512.00 → 1452885008.00 (2.13%); peakMemoryBytes: 1437697352.00 → 1459176464.00 (1.49%) |
| audio-output | 58.97 | — | 57.49 | 1425.13 | 1464.80 | Full operator | No decreases |
| display | 58.89 | — | 38.39 | 1515.64 | 1638.61 | Full operator | fps: 58.90 → 58.89 (-0.01%); cpu: 34.87 → 38.39 (10.09%); memoryBytes: 1572636120.00 → 1589265640.00 (1.06%); peakMemoryBytes: 1663747496.00 → 1718207744.00 (3.27%) |
| texture-share | 57.99 | — | 22.91 | 1445.49 | 1506.52 | Full operator | cpu: 21.96 → 22.91 (4.31%); memoryBytes: 1479558664.00 → 1515701528.00 (2.44%); peakMemoryBytes: 1531741704.00 → 1579697504.00 (3.13%) |
| key-trigger | 57.96 | — | 13.43 | 894.13 | 1038.42 | Full operator | fps: 58.00 → 57.96 (-0.07%); peakMemoryBytes: 1086391864.00 → 1088865656.00 (0.23%) |
| osc-in | 57.99 | — | 15.29 | 912.10 | 929.38 | Full operator | fps: 58.02 → 57.99 (-0.06%); cpu: 14.34 → 15.29 (6.59%) |
| osc-out | 57.93 | — | 8.59 | 907.41 | 925.02 | Full operator | No decreases |
| table | 58.90 | — | 11.48 | 906.22 | 926.05 | Full operator | No decreases |
| text | 58.01 | — | 61.61 | 1425.97 | 1501.45 | Full operator | fps: 58.01 → 58.01 (-0.01%); cpu: 57.47 → 61.61 (7.20%); memoryBytes: 1494304432.00 → 1495238152.00 (0.06%) |
| value | 58.79 | — | 13.36 | 945.19 | 1002.88 | Full operator | fps: 58.94 → 58.79 (-0.24%); cpu: 13.35 → 13.36 (0.02%) |
| value-curve | 58.01 | — | 14.34 | 1002.78 | 1083.00 | Full operator | cpu: 14.33 → 14.34 (0.09%); peakMemoryBytes: 1132611320.00 → 1135609424.00 (0.26%) |
| number-text | 57.96 | — | 14.33 | 974.33 | 984.38 | Full operator | cpu: 14.32 → 14.33 (0.04%) |
| comparator | 58.01 | — | 13.37 | 976.92 | 991.46 | Full operator | memoryBytes: 1024083752.00 → 1024378496.00 (0.03%) |
| waveform | 58.89 | — | 50.26 | 1332.69 | 1375.58 | Full operator | fps: 58.93 → 58.89 (-0.07%); memoryBytes: 1382418312.00 → 1397425840.00 (1.09%); peakMemoryBytes: 1413203824.00 → 1442399944.00 (2.07%) |
| audio-analysis | 57.97 | — | 26.89 | 1073.81 | 1092.20 | Full operator | fps: 57.97 → 57.97 (-0.00%); memoryBytes: 1116882896.00 → 1125975824.00 (0.81%); peakMemoryBytes: 1130399696.00 → 1145259792.00 (1.31%) |
| video-laser | 58.92 | — | 42.57 | 1448.66 | 1510.22 | Full operator | peakMemoryBytes: 1561348216.00 → 1583581136.00 (1.42%) |
| contours | 58.95 | — | 55.02 | 1478.55 | 1565.24 | Full operator | peakMemoryBytes: 1626966160.00 → 1641269200.00 (0.88%) |
| vector-shapes | 58.95 | — | 44.04 | 1380.46 | 1490.67 | Full operator | peakMemoryBytes: 1525614880.00 → 1563084872.00 (2.46%) |
| model-player | 58.00 | — | 28.82 | 1430.38 | 1470.92 | Full operator | memoryBytes: 1401293136.00 → 1499859088.00 (7.03%) |
| wireframe | 57.98 | — | 50.00 | 1372.30 | 1488.80 | Full operator | cpu: 47.93 → 50.00 (4.31%); memoryBytes: 1408665936.00 → 1438959784.00 (2.15%); peakMemoryBytes: 1463159120.00 → 1561118888.00 (6.70%) |
| vector-transform | 57.98 | — | 42.06 | 1429.94 | 1488.72 | Full operator | memoryBytes: 1403111784.00 → 1499400408.00 (6.86%); peakMemoryBytes: 1483671912.00 → 1561037016.00 (5.21%) |
| vector-image | 57.99 | — | 61.15 | 1503.96 | 1564.77 | Full operator | cpu: 60.64 → 61.15 (0.84%); memoryBytes: 1561938304.00 → 1577011440.00 (0.97%); peakMemoryBytes: 1625213312.00 → 1640777968.00 (0.96%) |
| laser-output | 57.96 | — | 40.25 | 1432.19 | 1499.97 | GPU preview; Helios unavailable | cpu: 40.13 → 40.25 (0.32%); memoryBytes: 1460996960.00 → 1501760208.00 (2.79%); peakMemoryBytes: 1531644768.00 → 1572834000.00 (2.69%) |
| speech-to-text | 55.97 | — | 21.01 | 1779.39 | 1785.58 | Full operator | fps: 58.94 → 55.97 (-5.05%); memoryBytes: 1846775560.00 → 1865829888.00 (1.03%); peakMemoryBytes: 1855967464.00 → 1872317952.00 (0.88%) |
| prompt-shaper | 55.89 | — | 16.19 | 1055.55 | 1185.78 | Full operator | fps: 57.95 → 55.89 (-3.56%); peakMemoryBytes: 1215203856.00 → 1243384096.00 (2.32%) |
| stream-diffusion | 58.96 | — | 42.80 | 5164.38 | 5258.15 | Full operator | fps: 58.97 → 58.96 (-0.02%) |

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
