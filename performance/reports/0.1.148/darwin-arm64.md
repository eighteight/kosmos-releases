# Kosmos 0.1.148: darwin/arm64 performance

Source commit: c9cf6756425891bcaa4c1cfb5420bb2d923a511f

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.145. Performance decreases: 114 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.148/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 54.03 | — | 71.59 | 1507.30 | 1578.53 | Full operator | fps: 56.90 → 54.03 (-5.05%); cpu: 68.31 → 71.59 (4.80%); memoryBytes: 1573585336.00 → 1580515480.00 (0.44%) |
| media:picture | 56.89 | — | 34.67 | 1277.70 | 1353.44 | Full operator | fps: 58.43 → 56.89 (-2.64%) |
| media:audio | 55.95 | — | 74.41 | 1060.75 | 1259.34 | Full operator | fps: 57.97 → 55.95 (-3.48%); cpu: 71.29 → 74.41 (4.38%); memoryBytes: 1083916392.00 → 1112277360.00 (2.62%) |
| shader | 26.96 | — | 176.87 | 1659.77 | 1746.41 | Full operator | fps: 28.97 → 26.96 (-6.96%); cpu: 169.00 → 176.87 (4.66%); memoryBytes: 1652883776.00 → 1740391008.00 (5.29%); peakMemoryBytes: 1747649000.00 → 1831240288.00 (4.78%) |
| granular | 47.92 | — | 83.59 | 1733.75 | 1820.50 | Full operator | fps: 49.99 → 47.92 (-4.13%); memoryBytes: 1706410328.00 → 1817969152.00 (6.54%); peakMemoryBytes: 1779368328.00 → 1908933288.00 (7.28%) |
| motion-blur | 47.90 | — | 84.46 | 1633.49 | 1685.91 | Full operator | fps: 49.92 → 47.90 (-4.04%); memoryBytes: 1617690896.00 → 1712833216.00 (5.88%); peakMemoryBytes: 1677476184.00 → 1767801584.00 (5.38%) |
| gaussian-blur | 47.94 | — | 156.76 | 1734.61 | 1783.97 | Full operator | fps: 49.02 → 47.94 (-2.21%); cpu: 153.15 → 156.76 (2.36%); memoryBytes: 1726316912.00 → 1818870416.00 (5.36%); peakMemoryBytes: 1771471312.00 → 1870627544.00 (5.60%) |
| slit-scan | 47.99 | — | 90.25 | 1516.06 | 1609.78 | Full operator | fps: 49.96 → 47.99 (-3.95%); cpu: 85.66 → 90.25 (5.37%); peakMemoryBytes: 1663697336.00 → 1687978784.00 (1.46%) |
| feedback | 47.99 | — | 87.80 | 1557.91 | 1602.84 | Full operator | fps: 49.94 → 47.99 (-3.89%); memoryBytes: 1580188040.00 → 1633583904.00 (3.38%); peakMemoryBytes: 1643004368.00 → 1680704288.00 (2.29%) |
| levels | 48.00 | — | 91.66 | 1537.86 | 1615.61 | Full operator | fps: 49.93 → 48.00 (-3.86%); memoryBytes: 1583513992.00 → 1612563112.00 (1.83%); peakMemoryBytes: 1642873248.00 → 1694090088.00 (3.12%) |
| curves | 47.90 | — | 90.56 | 1619.42 | 1667.81 | Full operator | fps: 49.96 → 47.90 (-4.12%); cpu: 89.68 → 90.56 (0.97%); memoryBytes: 1574961568.00 → 1698087760.00 (7.82%); peakMemoryBytes: 1617691088.00 → 1748828936.00 (8.11%) |
| hue-saturation | 47.87 | — | 89.32 | 1512.66 | 1567.88 | Full operator | fps: 49.90 → 47.87 (-4.06%); cpu: 86.73 → 89.32 (2.99%); memoryBytes: 1509753176.00 → 1586135864.00 (5.06%); peakMemoryBytes: 1574978000.00 → 1644036968.00 (4.38%) |
| slow-motion | 47.93 | — | 93.15 | 2046.24 | 2116.02 | Full operator | fps: 50.00 → 47.93 (-4.14%); cpu: 91.95 → 93.15 (1.31%); memoryBytes: 2081292680.00 → 2145633104.00 (3.09%); peakMemoryBytes: 2147762664.00 → 2218804168.00 (3.31%) |
| video-input | 54.87 | 16.50 | 251.16 | 1830.74 | 1852.70 | Full operator | fps: 57.98 → 54.87 (-5.37%); memoryBytes: 1878704880.00 → 1919665384.00 (2.18%); peakMemoryBytes: 1930150640.00 → 1942701312.00 (0.65%); captureFps: 30.14 → 16.50 (-45.26%) |
| audio-input | 56.03 | — | 43.65 | 1593.56 | 1634.83 | Full operator | fps: 58.02 → 56.03 (-3.43%); memoryBytes: 1640170272.00 → 1670972600.00 (1.88%); peakMemoryBytes: 1667613472.00 → 1714242744.00 (2.80%) |
| audio-output | 56.88 | — | 67.90 | 1578.20 | 1614.17 | Full operator | fps: 58.94 → 56.88 (-3.49%); memoryBytes: 1618379552.00 → 1654867224.00 (2.25%); peakMemoryBytes: 1674756920.00 → 1692583216.00 (1.06%) |
| display | 53.98 | — | 64.18 | 1682.02 | 1732.81 | Full operator | fps: 57.94 → 53.98 (-6.84%); cpu: 60.33 → 64.18 (6.38%); memoryBytes: 1719419872.00 → 1763722664.00 (2.58%); peakMemoryBytes: 1797833696.00 → 1816987096.00 (1.07%) |
| texture-share | 55.97 | — | 47.63 | 1635.06 | 1687.47 | Full operator | memoryBytes: 1370293120.00 → 1714488816.00 (25.12%); peakMemoryBytes: 1692943376.00 → 1769440800.00 (4.52%) |
| key-trigger | 56.02 | — | 13.51 | 1004.00 | 1463.85 | Full operator | fps: 58.00 → 56.02 (-3.40%); cpu: 9.53 → 13.51 (41.68%); memoryBytes: 1024131968.00 → 1052771728.00 (2.80%); peakMemoryBytes: 1087718272.00 → 1534952992.00 (41.12%) |
| osc-in | 55.96 | — | 12.58 | 1020.41 | 1101.99 | Full operator | fps: 57.95 → 55.96 (-3.43%); cpu: 6.72 → 12.58 (87.13%); memoryBytes: 861569848.00 → 1069974952.00 (24.19%); peakMemoryBytes: 874283832.00 → 1155515816.00 (32.17%) |
| osc-out | 55.93 | — | 8.68 | 1002.89 | 1030.05 | Full operator | fps: 57.95 → 55.93 (-3.49%); memoryBytes: 869581648.00 → 1051608536.00 (20.93%); peakMemoryBytes: 882934608.00 → 1080083928.00 (22.33%) |
| table | 56.92 | — | 10.60 | 1015.58 | 1034.02 | Full operator | fps: 57.98 → 56.92 (-1.83%); cpu: 5.72 → 10.60 (85.17%); memoryBytes: 868729680.00 → 1064912368.00 (22.58%); peakMemoryBytes: 879362896.00 → 1084245488.00 (23.30%) |
| text | 54.87 | — | 51.45 | 1495.70 | 1536.38 | Full operator | memoryBytes: 1310049104.00 → 1568359992.00 (19.72%); peakMemoryBytes: 1331807032.00 → 1611007592.00 (20.96%) |
| value | 56.86 | — | 10.60 | 977.99 | 1296.52 | Full operator | fps: 57.95 → 56.86 (-1.88%); cpu: 5.76 → 10.60 (84.05%); memoryBytes: 856916792.00 → 1025492560.00 (19.67%); peakMemoryBytes: 1075889000.00 → 1359496832.00 (26.36%) |
| value-curve | 56.00 | — | 12.52 | 1026.19 | 1038.63 | Full operator | fps: 57.98 → 56.00 (-3.41%); cpu: 7.69 → 12.52 (62.91%); memoryBytes: 1014481720.00 → 1076037224.00 (6.07%); peakMemoryBytes: 1030554472.00 → 1089078888.00 (5.68%) |
| number-text | 55.95 | — | 12.50 | 1004.42 | 1023.08 | Full operator | fps: 57.98 → 55.95 (-3.49%); cpu: 4.80 → 12.50 (160.53%); memoryBytes: 863863632.00 → 1053214336.00 (21.92%); peakMemoryBytes: 893436752.00 → 1072776832.00 (20.07%) |
| comparator | 56.84 | — | 11.61 | 1006.10 | 1022.30 | Full operator | fps: 57.96 → 56.84 (-1.94%); cpu: 5.73 → 11.61 (102.49%); memoryBytes: 870171448.00 → 1054967448.00 (21.24%); peakMemoryBytes: 884097848.00 → 1071957656.00 (21.25%) |
| waveform | 55.94 | — | 48.53 | 1422.41 | 1492.86 | Full operator | fps: 56.96 → 55.94 (-1.79%); memoryBytes: 1358054248.00 → 1491502816.00 (9.83%); peakMemoryBytes: 1369424744.00 → 1565378272.00 (14.31%) |
| audio-analysis | 55.97 | — | 26.08 | 1176.60 | 1194.95 | Full operator | New — no baseline |
| video-laser | 46.97 | — | 84.48 | 1598.88 | 1644.75 | Full operator | memoryBytes: 1418068960.00 → 1676543928.00 (18.23%); peakMemoryBytes: 1503806504.00 → 1724647400.00 (14.69%) |
| contours | 48.07 | — | 85.46 | 1634.14 | 1684.78 | Full operator | memoryBytes: 1396245592.00 → 1713522736.00 (22.72%); peakMemoryBytes: 1419101272.00 → 1766623280.00 (24.49%) |
| vector-shapes | 56.94 | — | 39.79 | 1545.38 | 1599.64 | Full operator | New — no baseline |
| model-player | 56.84 | — | 45.47 | 1564.31 | 1608.17 | Full operator | New — no baseline |
| wireframe | 55.95 | — | 44.66 | 1534.74 | 1595.27 | Full operator | New — no baseline |
| vector-transform | 55.68 | — | 38.82 | 1550.99 | 1623.50 | Full operator | New — no baseline |
| vector-image | 54.91 | — | 53.38 | 1592.46 | 1635.22 | Full operator | New — no baseline |
| laser-output | 55.02 | — | 39.74 | 1572.91 | 1621.24 | GPU preview; Helios unavailable | fps: 55.87 → 55.02 (-1.52%); memoryBytes: 1428932008.00 → 1649314488.00 (15.42%); peakMemoryBytes: 1444595112.00 → 1699990200.00 (17.68%) |
| text-in | 55.95 | — | 11.57 | 1010.00 | 1415.28 | Full operator | fps: 57.96 → 55.95 (-3.46%); cpu: 6.69 → 11.57 (72.88%); memoryBytes: 885408640.00 → 1059063976.00 (19.61%); peakMemoryBytes: 1110164472.00 → 1484032264.00 (33.68%) |
| speech-to-text | 55.93 | — | 30.86 | 1745.19 | 1763.86 | Full operator | fps: 57.92 → 55.93 (-3.43%); memoryBytes: 1555597504.00 → 1829965288.00 (17.64%); peakMemoryBytes: 1647069376.00 → 1849544168.00 (12.29%) |
| prompt-shaper | 55.96 | — | 12.53 | 1073.66 | 1128.24 | Full operator | fps: 57.99 → 55.96 (-3.49%); cpu: 5.77 → 12.53 (117.16%); memoryBytes: 869598080.00 → 1125812416.00 (29.46%); peakMemoryBytes: 981058456.00 → 1183041752.00 (20.59%) |
| stream-diffusion | 52.93 | — | 93.52 | 5628.97 | 5712.35 | Full operator | memoryBytes: 5525687208.00 → 5902405936.00 (6.82%); peakMemoryBytes: 5557505008.00 → 5989830960.00 (7.78%) |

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
