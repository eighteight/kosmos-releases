# Kosmos 0.1.145: darwin/arm64 performance

Source commit: 5855010877ad9f6037cf5858097a28a6af8376f6

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.143. Performance decreases: 57 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.145/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.90 | — | 68.31 | 1500.69 | 1607.58 | Full operator | memoryBytes: 1557135176.00 → 1573585336.00 (1.06%); peakMemoryBytes: 1634483992.00 → 1685667848.00 (3.13%) |
| media:picture | 58.43 | — | 36.86 | 1280.95 | 1379.66 | Full operator | fps: 58.95 → 58.43 (-0.87%); memoryBytes: 1327365192.00 → 1343175944.00 (1.19%) |
| media:audio | 57.97 | — | 71.29 | 1033.70 | 1273.63 | Full operator | fps: 57.99 → 57.97 (-0.03%); memoryBytes: 1054965744.00 → 1083916392.00 (2.74%); peakMemoryBytes: 1327775776.00 → 1335492760.00 (0.58%) |
| shader | 28.97 | — | 169.00 | 1576.31 | 1666.69 | Full operator | cpu: 166.87 → 169.00 (1.27%); memoryBytes: 1649197352.00 → 1652883776.00 (0.22%) |
| granular | 49.99 | — | 85.94 | 1627.36 | 1696.94 | Full operator | No decreases |
| motion-blur | 49.92 | — | 85.79 | 1542.75 | 1599.77 | Full operator | fps: 49.94 → 49.92 (-0.04%) |
| gaussian-blur | 49.02 | — | 153.15 | 1646.34 | 1689.41 | Full operator | fps: 49.09 → 49.02 (-0.15%); memoryBytes: 1702494312.00 → 1726316912.00 (1.40%); peakMemoryBytes: 1749057736.00 → 1771471312.00 (1.28%) |
| slit-scan | 49.96 | — | 85.66 | 1540.16 | 1586.63 | Full operator | memoryBytes: 1576386664.00 → 1614971272.00 (2.45%); peakMemoryBytes: 1636860056.00 → 1663697336.00 (1.64%) |
| feedback | 49.94 | — | 90.58 | 1506.98 | 1566.89 | Full operator | memoryBytes: 1558380672.00 → 1580188040.00 (1.40%); peakMemoryBytes: 1613578464.00 → 1643004368.00 (1.82%) |
| levels | 49.93 | — | 92.58 | 1510.16 | 1566.77 | Full operator | fps: 50.00 → 49.93 (-0.14%); cpu: 86.80 → 92.58 (6.66%); memoryBytes: 1560445464.00 → 1583513992.00 (1.48%); peakMemoryBytes: 1605533848.00 → 1642873248.00 (2.33%) |
| curves | 49.96 | — | 89.68 | 1502.00 | 1542.75 | Full operator | memoryBytes: 1568440448.00 → 1574961568.00 (0.42%); peakMemoryBytes: 1596833920.00 → 1617691088.00 (1.31%) |
| hue-saturation | 49.90 | — | 86.73 | 1439.81 | 1502.02 | Full operator | fps: 49.92 → 49.90 (-0.05%); peakMemoryBytes: 1551564952.00 → 1574978000.00 (1.51%) |
| slow-motion | 50.00 | — | 91.95 | 1984.88 | 2048.27 | Full operator | memoryBytes: 2046034000.00 → 2081292680.00 (1.72%); peakMemoryBytes: 2092056776.00 → 2147762664.00 (2.66%) |
| video-input | 57.98 | 30.14 | 269.62 | 1791.67 | 1840.74 | Full operator | cpu: 260.25 → 269.62 (3.60%); memoryBytes: 1867776416.00 → 1878704880.00 (0.59%); peakMemoryBytes: 1896759736.00 → 1930150640.00 (1.76%) |
| audio-input | 58.02 | — | 45.71 | 1564.19 | 1590.36 | Full operator | fps: 58.93 → 58.02 (-1.54%); cpu: 41.73 → 45.71 (9.54%) |
| audio-output | 58.94 | — | 69.07 | 1543.41 | 1597.17 | Full operator | fps: 58.96 → 58.94 (-0.05%); cpu: 67.35 → 69.07 (2.55%) |
| display | 57.94 | — | 60.33 | 1639.77 | 1714.55 | Full operator | memoryBytes: 1695154928.00 → 1719419872.00 (1.43%); peakMemoryBytes: 1778533104.00 → 1797833696.00 (1.09%) |
| texture-share | 50.94 | — | 97.32 | 1306.81 | 1614.52 | Full operator | fps: 53.94 → 50.94 (-5.57%); cpu: 56.43 → 97.32 (72.48%); peakMemoryBytes: 1657455368.00 → 1692943376.00 (2.14%) |
| key-trigger | 58.00 | — | 9.53 | 976.69 | 1037.33 | Full operator | No decreases |
| osc-in | 57.95 | — | 6.72 | 821.66 | 833.78 | Full operator | No decreases |
| osc-out | 57.95 | — | 9.54 | 829.30 | 842.03 | Full operator | cpu: 8.62 → 9.54 (10.68%) |
| table | 57.98 | — | 5.72 | 828.49 | 838.63 | Full operator | No decreases |
| text | 50.91 | — | 94.66 | 1249.36 | 1270.11 | Full operator | fps: 53.98 → 50.91 (-5.69%); cpu: 56.34 → 94.66 (68.01%) |
| value | 57.95 | — | 5.76 | 817.22 | 1026.05 | Full operator | No decreases |
| value-curve | 57.98 | — | 7.69 | 967.49 | 982.81 | Full operator | fps: 57.98 → 57.98 (-0.00%) |
| number-text | 57.98 | — | 4.80 | 823.84 | 852.05 | Full operator | No decreases |
| comparator | 57.96 | — | 5.73 | 829.86 | 843.14 | Full operator | fps: 57.97 → 57.96 (-0.01%) |
| waveform | 56.96 | — | 86.09 | 1295.14 | 1305.99 | Full operator | fps: 58.94 → 56.96 (-3.37%); cpu: 51.61 → 86.09 (66.81%) |
| video-laser | 43.96 | — | 137.85 | 1352.38 | 1434.14 | Full operator | fps: 49.94 → 43.96 (-11.96%); cpu: 101.97 → 137.85 (35.18%) |
| contours | 41.98 | — | 129.73 | 1331.56 | 1353.36 | Full operator | fps: 49.95 → 41.98 (-15.96%); cpu: 84.95 → 129.73 (52.72%) |
| laser-output | 55.87 | — | 86.26 | 1362.74 | 1377.67 | GPU preview; Helios unavailable | fps: 57.95 → 55.87 (-3.59%); cpu: 43.36 → 86.26 (98.92%) |
| text-in | 57.96 | — | 6.69 | 844.39 | 1058.74 | Full operator | fps: 57.97 → 57.96 (-0.03%) |
| speech-to-text | 57.92 | — | 43.85 | 1483.53 | 1570.77 | Full operator | fps: 57.95 → 57.92 (-0.06%); cpu: 28.77 → 43.85 (52.41%) |
| prompt-shaper | 57.99 | — | 5.77 | 829.31 | 935.61 | Full operator | No decreases |
| stream-diffusion | 47.96 | — | 134.09 | 5269.71 | 5300.05 | Full operator | fps: 54.01 → 47.96 (-11.21%); cpu: 91.35 → 134.09 (46.79%) |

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
| lines-and-lasers | passed | 2 | 2 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
