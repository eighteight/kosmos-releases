# Kosmos 0.1.142: darwin/arm64 performance

Source commit: 85968cfd7685376252553604d9e5e77a71cd0f73

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.137. Performance decreases: 93 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.142/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.96 | — | 71.95 | 1498.14 | 1576.87 | Full operator | fps: 56.84 → 55.96 (-1.54%); cpu: 68.68 → 71.95 (4.77%); memoryBytes: 1565622112.00 → 1570914240.00 (0.34%) |
| media:picture | 58.96 | — | 38.79 | 1254.41 | 1302.55 | Full operator | cpu: 38.71 → 38.79 (0.19%) |
| media:audio | 57.99 | — | 71.78 | 1056.91 | 1267.30 | Full operator | cpu: 68.76 → 71.78 (4.40%); memoryBytes: 1052131384.00 → 1108246536.00 (5.33%); peakMemoryBytes: 1107918904.00 → 1328857120.00 (19.94%) |
| shader | 27.92 | — | 171.69 | 1603.06 | 1745.63 | Full operator | fps: 28.95 → 27.92 (-3.53%); cpu: 169.98 → 171.69 (1.01%); memoryBytes: 1660731736.00 → 1680933256.00 (1.22%) |
| granular | 49.97 | — | 81.97 | 1669.92 | 1724.88 | Full operator | fps: 49.99 → 49.97 (-0.03%); memoryBytes: 1737605488.00 → 1751040272.00 (0.77%); peakMemoryBytes: 1774469560.00 → 1808662848.00 (1.93%) |
| motion-blur | 49.97 | — | 81.10 | 1562.14 | 1625.77 | Full operator | fps: 50.95 → 49.97 (-1.92%); peakMemoryBytes: 1685242296.00 → 1704739160.00 (1.16%) |
| gaussian-blur | 49.38 | — | 149.21 | 1677.77 | 1771.69 | Full operator | fps: 49.97 → 49.38 (-1.19%); cpu: 83.05 → 149.21 (79.67%); memoryBytes: 1591329112.00 → 1759265040.00 (10.55%); peakMemoryBytes: 1691763104.00 → 1857749360.00 (9.81%) |
| slit-scan | 49.98 | — | 86.84 | 1559.58 | 1642.91 | Full operator | cpu: 81.16 → 86.84 (7.00%); memoryBytes: 1579106624.00 → 1635336416.00 (3.56%); peakMemoryBytes: 1651409240.00 → 1722712480.00 (4.32%) |
| feedback | 49.93 | — | 83.88 | 1506.78 | 1577.30 | Full operator | fps: 49.96 → 49.93 (-0.05%); cpu: 83.10 → 83.88 (0.94%) |
| levels | 49.99 | — | 90.71 | 1534.44 | 1602.61 | Full operator | fps: 50.93 → 49.99 (-1.84%); cpu: 81.19 → 90.71 (11.73%); memoryBytes: 1583153544.00 → 1608974608.00 (1.63%); peakMemoryBytes: 1636467152.00 → 1680458000.00 (2.69%) |
| curves | 49.91 | — | 88.79 | 1489.88 | 1548.64 | Full operator | fps: 50.02 → 49.91 (-0.21%); cpu: 80.72 → 88.79 (10.00%) |
| hue-saturation | 49.94 | — | 85.60 | 1498.67 | 1534.77 | Full operator | fps: 50.00 → 49.94 (-0.12%); cpu: 81.16 → 85.60 (5.48%); memoryBytes: 1547747672.00 → 1571471608.00 (1.53%); peakMemoryBytes: 1566867800.00 → 1609318672.00 (2.71%) |
| slow-motion | 50.00 | — | 89.19 | 2007.88 | 2061.13 | Full operator | cpu: 84.99 → 89.19 (4.94%); memoryBytes: 2091811184.00 → 2105409880.00 (0.65%); peakMemoryBytes: 2145321400.00 → 2161246576.00 (0.74%) |
| video-input | 57.92 | 30.16 | 267.76 | 1808.06 | 1841.08 | Full operator | fps: 57.93 → 57.92 (-0.03%); cpu: 197.39 → 267.76 (35.65%); memoryBytes: 1719009864.00 → 1895891600.00 (10.29%); peakMemoryBytes: 1764819576.00 → 1930511016.00 (9.39%); captureFps: 30.24 → 30.16 (-0.26%) |
| audio-input | 58.95 | — | 39.00 | 1596.88 | 1670.45 | Full operator | memoryBytes: 1605960312.00 → 1674445480.00 (4.26%); peakMemoryBytes: 1692795464.00 → 1751597736.00 (3.47%) |
| audio-output | 58.97 | — | 66.40 | 1611.34 | 1664.59 | Full operator | cpu: 57.60 → 66.40 (15.28%); memoryBytes: 1541358176.00 → 1689617208.00 (9.62%); peakMemoryBytes: 1589150304.00 → 1745453904.00 (9.84%) |
| display | 56.91 | — | 62.35 | 1617.70 | 1659.63 | Full operator | fps: 57.75 → 56.91 (-1.46%); cpu: 60.28 → 62.35 (3.44%) |
| texture-share | 55.61 | — | 50.72 | 1580.91 | 1607.84 | Full operator | fps: 56.92 → 55.61 (-2.30%); memoryBytes: 1638761272.00 → 1657701224.00 (1.16%); peakMemoryBytes: 1679688504.00 → 1685947264.00 (0.37%) |
| key-trigger | 58.00 | — | 17.38 | 1026.49 | 1440.02 | Full operator | fps: 58.02 → 58.00 (-0.04%); cpu: 15.51 → 17.38 (12.08%); memoryBytes: 1030685232.00 → 1076347560.00 (4.43%); peakMemoryBytes: 1352663816.00 → 1509966696.00 (11.63%) |
| osc-in | 57.97 | — | 15.28 | 999.19 | 1087.72 | Full operator | fps: 58.00 → 57.97 (-0.04%); cpu: 14.56 → 15.28 (4.92%); peakMemoryBytes: 1065042480.00 → 1140556432.00 (7.09%) |
| osc-out | 57.94 | — | 8.63 | 990.63 | 1015.74 | Full operator | fps: 57.98 → 57.94 (-0.06%); memoryBytes: 1021329968.00 → 1038746256.00 (1.71%) |
| table | 57.98 | — | 12.44 | 1001.41 | 1008.64 | Full operator | fps: 57.99 → 57.98 (-0.03%); memoryBytes: 1032307248.00 → 1050051216.00 (1.72%); peakMemoryBytes: 1043710512.00 → 1057637008.00 (1.33%) |
| text | 56.93 | — | 54.06 | 1492.22 | 1539.92 | Full operator | fps: 56.97 → 56.93 (-0.07%); cpu: 49.39 → 54.06 (9.44%); memoryBytes: 1549189800.00 → 1564705544.00 (1.00%); peakMemoryBytes: 1590575808.00 → 1614725992.00 (1.52%) |
| value | 57.99 | — | 17.20 | 1088.08 | 1284.86 | Full operator | cpu: 14.48 → 17.20 (18.78%); memoryBytes: 1060373040.00 → 1140933360.00 (7.60%) |
| value-curve | 58.01 | — | 21.05 | 1064.02 | 1148.28 | Full operator | cpu: 14.52 → 21.05 (44.95%); peakMemoryBytes: 1199292976.00 → 1204060840.00 (0.40%) |
| number-text | 57.99 | — | 18.20 | 1055.33 | 1167.44 | Full operator | cpu: 14.49 → 18.20 (25.58%); memoryBytes: 1084260936.00 → 1106592376.00 (2.06%); peakMemoryBytes: 1179304520.00 → 1224147576.00 (3.80%) |
| comparator | 57.96 | — | 13.38 | 1027.05 | 1044.27 | Full operator | fps: 57.99 → 57.96 (-0.05%); memoryBytes: 1069728328.00 → 1076937336.00 (0.67%) |
| waveform | 58.99 | — | 51.59 | 1425.52 | 1454.66 | Full operator | No decreases |
| video-laser | 48.97 | — | 103.03 | 1658.59 | 1707.59 | Full operator | fps: 49.98 → 48.97 (-2.03%); cpu: 95.81 → 103.03 (7.53%) |
| contours | 49.97 | — | 85.14 | 1614.75 | 1679.72 | Full operator | fps: 50.63 → 49.97 (-1.31%); cpu: 78.24 → 85.14 (8.81%) |
| laser-output | 57.97 | — | 43.74 | 1545.64 | 1736.88 | GPU preview; Helios unavailable | cpu: 38.96 → 43.74 (12.25%); peakMemoryBytes: 1748862400.00 → 1821246816.00 (4.14%) |
| text-in | 57.99 | — | 12.53 | 1198.41 | 1286.80 | Full operator | memoryBytes: 1077740344.00 → 1256620904.00 (16.60%); peakMemoryBytes: 1258161096.00 → 1349305264.00 (7.24%) |
| speech-to-text | 57.93 | — | 28.77 | 1774.13 | 1865.19 | Full operator | fps: 58.00 → 57.93 (-0.11%); cpu: 18.36 → 28.77 (56.67%); memoryBytes: 1595787264.00 → 1860306992.00 (16.58%); peakMemoryBytes: 1671809024.00 → 1955792968.00 (16.99%) |
| prompt-shaper | 57.96 | — | 15.32 | 1084.31 | 1198.16 | Full operator | cpu: 14.56 → 15.32 (5.19%); memoryBytes: 1109721912.00 → 1136984816.00 (2.46%); peakMemoryBytes: 1192739640.00 → 1256358640.00 (5.33%) |
| stream-diffusion | 54.91 | — | 92.71 | 5581.71 | 5643.16 | Full operator | cpu: 92.26 → 92.71 (0.48%) |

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
