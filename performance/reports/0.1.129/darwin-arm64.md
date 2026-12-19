# Kosmos 0.1.129: darwin/arm64 performance

Source commit: eb942875badc1b7aaf28ba72b4d5bf74665407c8

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.127. Performance decreases: 98 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.129/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.97 | — | 69.97 | 1492.06 | 1561.95 | Full operator | fps: 56.00 → 55.97 (-0.07%); memoryBytes: 1547713584.00 → 1564539880.00 (1.09%) |
| media:picture | 58.93 | — | 37.55 | 1260.59 | 1419.70 | Full operator | memoryBytes: 1306655240.00 → 1321826800.00 (1.16%); peakMemoryBytes: 1413560888.00 → 1488665096.00 (5.31%) |
| media:audio | 55.92 | — | 74.77 | 1124.17 | 1245.52 | Full operator | fps: 57.92 → 55.92 (-3.46%); cpu: 45.05 → 74.77 (65.97%); memoryBytes: 943488384.00 → 1178779032.00 (24.94%); peakMemoryBytes: 1059290496.00 → 1306017176.00 (23.29%) |
| shader | 27.83 | — | 167.48 | 1595.92 | 1787.89 | Full operator | fps: 28.55 → 27.83 (-2.54%); cpu: 166.80 → 167.48 (0.41%); memoryBytes: 1546124744.00 → 1673444976.00 (8.23%); peakMemoryBytes: 1692384976.00 → 1874739328.00 (10.77%) |
| granular | 48.26 | — | 76.31 | 1660.39 | 1697.56 | Full operator | fps: 49.95 → 48.26 (-3.39%); memoryBytes: 1672363464.00 → 1741045336.00 (4.11%); peakMemoryBytes: 1718402600.00 → 1780022992.00 (3.59%) |
| motion-blur | 48.28 | — | 78.69 | 1593.62 | 1633.95 | Full operator | fps: 49.91 → 48.28 (-3.26%); memoryBytes: 1580547480.00 → 1671036456.00 (5.73%); peakMemoryBytes: 1631239720.00 → 1713323656.00 (5.03%) |
| slit-scan | 47.98 | — | 81.66 | 1531.34 | 1579.22 | Full operator | fps: 49.99 → 47.98 (-4.02%); cpu: 81.16 → 81.66 (0.61%); memoryBytes: 1589853760.00 → 1605729856.00 (1.00%); peakMemoryBytes: 1654931032.00 → 1655930480.00 (0.06%) |
| feedback | 47.93 | — | 83.27 | 1523.59 | 1565.78 | Full operator | fps: 49.97 → 47.93 (-4.09%); cpu: 79.33 → 83.27 (4.97%); memoryBytes: 1573928416.00 → 1597603368.00 (1.50%); peakMemoryBytes: 1618624064.00 → 1641840216.00 (1.43%) |
| slow-motion | 47.94 | — | 84.82 | 1984.33 | 2033.61 | Full operator | fps: 50.92 → 47.94 (-5.86%); cpu: 83.53 → 84.82 (1.55%); peakMemoryBytes: 2130050624.00 → 2132393584.00 (0.11%) |
| video-input | 55.98 | 16.51 | 173.05 | 1616.25 | 1666.66 | Full operator | fps: 57.97 → 55.98 (-3.44%); memoryBytes: 1681964944.00 → 1694760800.00 (0.76%); peakMemoryBytes: 1744404416.00 → 1747615632.00 (0.18%); captureFps: 30.01 → 16.51 (-44.99%) |
| audio-input | 56.90 | — | 41.63 | 1525.87 | 1575.28 | Full operator | fps: 57.99 → 56.90 (-1.89%); cpu: 38.63 → 41.63 (7.77%); memoryBytes: 1592033312.00 → 1599995696.00 (0.50%); peakMemoryBytes: 1633419296.00 → 1651801904.00 (1.13%) |
| audio-output | 55.96 | — | 50.41 | 1497.89 | 1551.95 | Full operator | fps: 57.98 → 55.96 (-3.48%); memoryBytes: 1499906080.00 → 1570651952.00 (4.72%); peakMemoryBytes: 1558495264.00 → 1627340592.00 (4.42%) |
| display | 54.93 | — | 59.35 | 1575.61 | 1613.66 | Full operator | fps: 56.94 → 54.93 (-3.53%) |
| texture-share | 53.96 | — | 54.18 | 1513.67 | 1536.78 | Full operator | fps: 56.26 → 53.96 (-4.07%); cpu: 53.36 → 54.18 (1.55%); memoryBytes: 1563312160.00 → 1587200032.00 (1.53%); peakMemoryBytes: 1603862584.00 → 1611431968.00 (0.47%) |
| key-trigger | 55.96 | — | 15.30 | 967.55 | 1293.25 | Full operator | fps: 57.96 → 55.96 (-3.46%); memoryBytes: 976306088.00 → 1014546296.00 (3.92%) |
| osc-in | 55.94 | — | 14.41 | 964.08 | 980.92 | Full operator | fps: 57.95 → 55.94 (-3.46%); memoryBytes: 996130728.00 → 1010909024.00 (1.48%); peakMemoryBytes: 1003765672.00 → 1028571000.00 (2.47%) |
| osc-out | 55.92 | — | 7.66 | 947.89 | 986.86 | Full operator | fps: 57.95 → 55.92 (-3.50%); memoryBytes: 973127568.00 → 993935200.00 (2.14%) |
| table | 56.05 | — | 11.51 | 945.70 | 973.09 | Full operator | fps: 57.95 → 56.05 (-3.28%); cpu: 6.67 → 11.51 (72.43%); memoryBytes: 800309112.00 → 991641440.00 (23.91%); peakMemoryBytes: 826376056.00 → 1020362592.00 (23.47%) |
| text | 55.01 | — | 50.50 | 1430.70 | 1468.89 | Full operator | memoryBytes: 1241972672.00 → 1500200920.00 (20.79%); peakMemoryBytes: 1333739456.00 → 1540243416.00 (15.48%) |
| value | 55.99 | — | 11.52 | 958.67 | 1251.53 | Full operator | fps: 57.94 → 55.99 (-3.37%); cpu: 6.67 → 11.52 (72.75%); memoryBytes: 877412240.00 → 1005240208.00 (14.57%); peakMemoryBytes: 1126776792.00 → 1312325592.00 (16.47%) |
| value-curve | 56.00 | — | 14.29 | 1000.77 | 1111.02 | Full operator | fps: 57.94 → 56.00 (-3.35%); cpu: 8.58 → 14.29 (66.57%); memoryBytes: 1008189328.00 → 1049378656.00 (4.09%); peakMemoryBytes: 1025900432.00 → 1164984184.00 (13.56%) |
| number-text | 55.89 | — | 13.46 | 973.23 | 998.62 | Full operator | fps: 57.97 → 55.89 (-3.59%); cpu: 6.70 → 13.46 (100.87%); memoryBytes: 877608848.00 → 1020510048.00 (16.28%); peakMemoryBytes: 890191760.00 → 1047134048.00 (17.63%) |
| comparator | 55.89 | — | 13.40 | 983.72 | 1012.58 | Full operator | fps: 57.94 → 55.89 (-3.54%); cpu: 7.69 → 13.40 (74.19%); memoryBytes: 891486096.00 → 1031503712.00 (15.71%) |
| waveform | 55.90 | — | 106.80 | 1574.22 | 1614.02 | Full operator | fps: 57.98 → 55.90 (-3.59%); memoryBytes: 1536655320.00 → 1650688032.00 (7.42%); peakMemoryBytes: 1589805040.00 → 1692418080.00 (6.45%) |
| video-laser | 47.97 | — | 95.31 | 1689.98 | 1722.56 | Full operator | fps: 49.00 → 47.97 (-2.10%); memoryBytes: 1656504520.00 → 1772077232.00 (6.98%); peakMemoryBytes: 1714946320.00 → 1806237896.00 (5.32%) |
| contours | 47.96 | — | 77.56 | 1662.56 | 1692.89 | Full operator | fps: 50.91 → 47.96 (-5.80%); memoryBytes: 1646280928.00 → 1743323408.00 (5.89%); peakMemoryBytes: 1680933160.00 → 1775124752.00 (5.60%) |
| laser-output | 55.88 | — | 39.55 | 1553.69 | 1601.39 | GPU preview; Helios unavailable | fps: 57.95 → 55.88 (-3.57%); memoryBytes: 1558446856.00 → 1629160152.00 (4.54%); peakMemoryBytes: 1614381832.00 → 1679180504.00 (4.01%) |
| text-in | 55.96 | — | 13.37 | 1063.14 | 1196.03 | Full operator | fps: 58.00 → 55.96 (-3.51%); cpu: 11.56 → 13.37 (15.68%); memoryBytes: 1064976584.00 → 1114783824.00 (4.68%) |
| speech-to-text | 55.92 | — | 19.12 | 1475.64 | 1536.74 | Full operator | fps: 57.95 → 55.92 (-3.50%); cpu: 13.31 → 19.12 (43.70%); memoryBytes: 1368687992.00 → 1547322624.00 (13.05%); peakMemoryBytes: 1596540280.00 → 1611384064.00 (0.93%) |
| prompt-shaper | 55.96 | — | 14.34 | 1094.64 | 1132.67 | Full operator | fps: 57.95 → 55.96 (-3.43%); cpu: 6.67 → 14.34 (115.02%); memoryBytes: 876609688.00 → 1147813920.00 (30.94%); peakMemoryBytes: 900645016.00 → 1187692576.00 (31.87%) |
| stream-diffusion | 53.99 | — | 91.09 | 5627.42 | 5671.33 | Full operator | memoryBytes: 5758847312.00 → 5900781784.00 (2.46%); peakMemoryBytes: 5848582576.00 → 5946820872.00 (1.68%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 5 | 5 | GPU runtime |
| numbers-and-tables | passed | 2 | 2 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 2 | 2 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
