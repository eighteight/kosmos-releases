# Kosmos 0.1.168: darwin/arm64 performance

Source commit: ddd58aed08b83d9b418e8c65a0ae17222d05ba8c

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.166. Performance decreases: 51 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.166 across 40 matched operators: FPS +3.88%, CPU +3.28%, memory -1.58%, peak memory -0.91%, camera capture FPS +20.07%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.168/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.07 | — | 72.69 | 1358.25 | 1403.91 | Full operator | cpu: 70.66 → 72.69 (2.87%) |
| media:picture | 57.98 | — | 9.55 | 855.76 | 1191.53 | Full operator | peakMemoryBytes: 1159265496.00 → 1249410720.00 (7.78%) |
| media:audio | 58.96 | — | 88.12 | 1198.09 | 1268.73 | Full operator | fps: 58.97 → 58.96 (-0.02%); memoryBytes: 1228538128.00 → 1256292480.00 (2.26%) |
| shader | 59.93 | — | 102.24 | 1537.45 | 1628.09 | Full operator | cpu: 98.48 → 102.24 (3.82%); peakMemoryBytes: 1704444368.00 → 1707180424.00 (0.16%) |
| granular | 58.88 | — | 38.21 | 1612.27 | 1674.31 | Full operator | cpu: 35.02 → 38.21 (9.14%); peakMemoryBytes: 1750844024.00 → 1755644344.00 (0.27%) |
| motion-blur | 59.95 | — | 96.82 | 1581.61 | 1633.47 | Full operator | memoryBytes: 1651606136.00 → 1658438072.00 (0.41%); peakMemoryBytes: 1709867640.00 → 1712816568.00 (0.17%) |
| gaussian-blur | 58.88 | — | 31.65 | 1430.84 | 1507.48 | Full operator | cpu: 27.52 → 31.65 (15.01%); peakMemoryBytes: 1579205168.00 → 1580712376.00 (0.10%) |
| slit-scan | 59.94 | — | 83.95 | 1523.92 | 1576.86 | Full operator | No decreases |
| feedback | 58.93 | — | 86.87 | 1578.47 | 1628.59 | Full operator | cpu: 85.07 → 86.87 (2.11%) |
| levels | 58.90 | — | 34.31 | 1444.84 | 1525.56 | Full operator | cpu: 28.58 → 34.31 (20.05%); peakMemoryBytes: 1588019952.00 → 1599668760.00 (0.73%) |
| curves | 58.93 | — | 30.48 | 1427.73 | 1479.91 | Full operator | cpu: 29.11 → 30.48 (4.72%); memoryBytes: 1438073632.00 → 1497088560.00 (4.10%); peakMemoryBytes: 1502528288.00 → 1551794736.00 (3.28%) |
| hue-saturation | 57.98 | — | 26.99 | 1397.30 | 1484.03 | Full operator | memoryBytes: 1431700304.00 → 1465172552.00 (2.34%); peakMemoryBytes: 1466172216.00 → 1556120136.00 (6.13%) |
| slow-motion | 58.88 | — | 34.55 | 1924.59 | 1984.99 | Full operator | memoryBytes: 1994556288.00 → 2018083520.00 (1.18%); peakMemoryBytes: 2033009536.00 → 2081407680.00 (2.38%) |
| video-input | 58.03 | 29.79 | 37.26 | 1533.11 | 1586.28 | Full operator | memoryBytes: 1595868416.00 → 1607582688.00 (0.73%) |
| audio-input | 58.93 | — | 43.36 | 1363.64 | 1381.59 | Full operator | No decreases |
| audio-output | 58.98 | — | 59.25 | 1427.88 | 1440.44 | Full operator | cpu: 59.16 → 59.25 (0.15%) |
| display | 58.96 | — | 53.03 | 1523.89 | 1621.20 | Full operator | No decreases |
| texture-share | 57.99 | — | 24.05 | 1474.53 | 1557.13 | Full operator | No decreases |
| key-trigger | 57.96 | — | 16.24 | 930.75 | 965.35 | Full operator | cpu: 15.20 → 16.24 (6.84%) |
| osc-in | 58.01 | — | 75.26 | 1145.85 | 1165.81 | Full operator | No decreases |
| osc-out | 57.94 | — | 9.54 | 944.33 | 1040.69 | Full operator | cpu: 9.51 → 9.54 (0.28%) |
| table | 57.99 | — | 15.28 | 954.50 | 1027.41 | Full operator | cpu: 13.26 → 15.28 (15.20%) |
| text | 57.99 | — | 31.45 | 1355.47 | 1443.83 | Full operator | cpu: 29.54 → 31.45 (6.46%) |
| value | 58.93 | — | 15.26 | 970.56 | 1125.36 | Full operator | cpu: 13.30 → 15.26 (14.75%); peakMemoryBytes: 1143605128.00 → 1180026496.00 (3.18%) |
| value-curve | 58.01 | — | 16.28 | 1021.88 | 1098.44 | Full operator | cpu: 16.14 → 16.28 (0.87%) |
| number-text | 57.97 | — | 16.20 | 995.42 | 1077.49 | Full operator | cpu: 16.16 → 16.20 (0.20%) |
| comparator | 57.95 | — | 16.30 | 1003.83 | 1077.95 | Full operator | cpu: 15.31 → 16.30 (6.46%); peakMemoryBytes: 1121044432.00 → 1130317512.00 (0.83%) |
| waveform | 58.95 | — | 105.37 | 1486.22 | 1496.56 | Full operator | No decreases |
| audio-analysis | 55.90 | — | 93.76 | 1222.66 | 1239.24 | Full operator | No decreases |
| video-laser | 56.90 | — | 46.26 | 1477.20 | 1559.38 | Full operator | cpu: 36.47 → 46.26 (26.82%); peakMemoryBytes: 1630374032.00 → 1635125152.00 (0.29%) |
| contours | 58.94 | — | 30.98 | 1520.94 | 1570.58 | Full operator | cpu: 25.97 → 30.98 (19.30%) |
| vector-shapes | 58.97 | — | 29.68 | 1406.31 | 1460.21 | Full operator | cpu: 26.65 → 29.68 (11.34%) |
| model-player | 58.01 | — | 30.54 | 1467.47 | 1512.46 | Full operator | cpu: 29.46 → 30.54 (3.65%) |
| wireframe | 57.99 | — | 33.45 | 1415.71 | 1469.02 | Full operator | No decreases |
| vector-transform | 58.74 | — | 24.74 | 1428.99 | 1499.44 | Full operator | cpu: 21.16 → 24.74 (16.91%); memoryBytes: 1465567616.00 → 1498400912.00 (2.24%); peakMemoryBytes: 1500318080.00 → 1572276368.00 (4.80%) |
| vector-image | 58.96 | — | 23.04 | 1485.46 | 1560.17 | Full operator | memoryBytes: 1523911088.00 → 1557612712.00 (2.21%); peakMemoryBytes: 1582877104.00 → 1635961000.00 (3.35%) |
| laser-output | 58.88 | — | 22.06 | 1442.10 | 1502.27 | GPU preview; Helios unavailable | memoryBytes: 1465715576.00 → 1512147592.00 (3.17%); peakMemoryBytes: 1544489872.00 → 1575242376.00 (1.99%) |
| speech-to-text | 57.94 | — | 84.13 | 2157.83 | 2172.99 | Full operator | cpu: 83.58 → 84.13 (0.65%); memoryBytes: 2223050456.00 → 2262650320.00 (1.78%); peakMemoryBytes: 2257719000.00 → 2278542800.00 (0.92%) |
| prompt-shaper | 57.88 | — | 17.11 | 1132.16 | 1388.22 | Full operator | peakMemoryBytes: 1417497104.00 → 1455655224.00 (2.69%) |
| stream-diffusion | 58.97 | — | 39.76 | 5440.91 | 5473.39 | Full operator | cpu: 35.91 → 39.76 (10.73%) |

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
