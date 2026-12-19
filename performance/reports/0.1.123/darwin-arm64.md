# Kosmos 0.1.123: darwin/arm64 performance

Source commit: d987cb46a6880831eac0f3b41277539c7651cb01

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.118. Performance decreases: 72 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.123/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.43 | — | 68.69 | 1498.16 | 1578.92 | Full operator | memoryBytes: 1569438888.00 → 1570929688.00 (0.09%); peakMemoryBytes: 1618410592.00 → 1655618632.00 (2.30%) |
| media:picture | 57.99 | — | 36.80 | 1244.59 | 1358.22 | Full operator | fps: 58.91 → 57.99 (-1.56%); cpu: 36.29 → 36.80 (1.41%); peakMemoryBytes: 1416280608.00 → 1424194080.00 (0.56%) |
| media:audio | 57.98 | — | 72.73 | 1138.73 | 1275.16 | Full operator | cpu: 68.04 → 72.73 (6.89%); memoryBytes: 1170521472.00 → 1194048992.00 (2.01%); peakMemoryBytes: 1327578496.00 → 1337097696.00 (0.72%) |
| shader | 20.09 | — | 195.64 | 1574.42 | 1700.08 | Full operator | fps: 26.99 → 20.09 (-25.55%); cpu: 175.92 → 195.64 (11.21%); memoryBytes: 1631469096.00 → 1650900592.00 (1.19%); peakMemoryBytes: 1727299400.00 → 1782660864.00 (3.21%) |
| granular | 49.56 | — | 88.55 | 1657.83 | 1720.19 | Full operator | fps: 49.93 → 49.56 (-0.74%); cpu: 87.50 → 88.55 (1.20%); memoryBytes: 1725136376.00 → 1738358360.00 (0.77%); peakMemoryBytes: 1765146128.00 → 1803746976.00 (2.19%) |
| motion-blur | 48.95 | — | 90.17 | 1555.95 | 1644.72 | Full operator | fps: 49.06 → 48.95 (-0.23%); cpu: 86.89 → 90.17 (3.78%); memoryBytes: 1627209208.00 → 1631534704.00 (0.27%); peakMemoryBytes: 1688141400.00 → 1724612352.00 (2.16%) |
| slow-motion | 48.93 | — | 92.11 | 2027.25 | 2136.27 | Full operator | fps: 49.02 → 48.93 (-0.20%); cpu: 88.80 → 92.11 (3.73%); memoryBytes: 2095218216.00 → 2125725296.00 (1.46%); peakMemoryBytes: 2145287792.00 → 2240036560.00 (4.42%) |
| video-input | 53.96 | 29.99 | 228.02 | 1604.86 | 1654.34 | Full operator | fps: 57.36 → 53.96 (-5.94%); cpu: 205.19 → 228.02 (11.12%); peakMemoryBytes: 1713340376.00 → 1734705088.00 (1.25%); captureFps: 30.08 → 29.99 (-0.31%) |
| audio-input | 58.91 | — | 41.46 | 1524.86 | 1585.58 | Full operator | fps: 58.98 → 58.91 (-0.12%); cpu: 33.54 → 41.46 (23.60%); peakMemoryBytes: 1638596640.00 → 1662599104.00 (1.46%) |
| audio-output | 58.91 | — | 57.20 | 1477.41 | 1512.23 | Full operator | cpu: 53.23 → 57.20 (7.45%) |
| display | 56.94 | — | 57.40 | 1615.70 | 1639.98 | Full operator | memoryBytes: 1674674280.00 → 1694187480.00 (1.17%); peakMemoryBytes: 1719500904.00 → 1719648264.00 (0.01%) |
| texture-share | 56.02 | — | 47.47 | 1541.02 | 1570.94 | Full operator | fps: 56.95 → 56.02 (-1.64%); memoryBytes: 1582612608.00 → 1615872056.00 (2.10%); peakMemoryBytes: 1612611712.00 → 1647247416.00 (2.15%) |
| key-trigger | 58.93 | — | 14.30 | 969.14 | 1430.11 | Full operator | cpu: 12.46 → 14.30 (14.82%); peakMemoryBytes: 1380286616.00 → 1499578448.00 (8.64%) |
| osc-in | 57.88 | — | 13.36 | 969.50 | 985.72 | Full operator | fps: 57.99 → 57.88 (-0.19%); cpu: 12.47 → 13.36 (7.12%) |
| osc-out | 55.93 | — | 7.61 | 948.81 | 988.83 | Full operator | fps: 58.00 → 55.93 (-3.56%); memoryBytes: 838565848.00 → 994901904.00 (18.64%); peakMemoryBytes: 847626200.00 → 1036861328.00 (22.33%) |
| table | 55.94 | — | 11.51 | 960.19 | 979.87 | Full operator | fps: 57.92 → 55.94 (-3.42%); cpu: 5.72 → 11.51 (101.27%); memoryBytes: 839450584.00 → 1006829456.00 (19.94%); peakMemoryBytes: 853753816.00 → 1027473296.00 (20.35%) |
| text | 54.99 | — | 50.46 | 1473.67 | 1503.36 | Full operator | memoryBytes: 1281245192.00 → 1545256944.00 (20.61%); peakMemoryBytes: 1399324680.00 → 1576386568.00 (12.65%) |
| value | 55.96 | — | 11.48 | 976.45 | 1238.09 | Full operator | fps: 58.08 → 55.96 (-3.66%) |
| value-curve | 56.00 | — | 13.42 | 1027.00 | 1111.09 | Full operator | fps: 57.96 → 56.00 (-3.39%) |
| number-text | 55.97 | — | 13.37 | 990.37 | 1024.91 | Full operator | fps: 57.97 → 55.97 (-3.45%) |
| comparator | 55.93 | — | 12.48 | 989.61 | 1064.58 | Full operator | fps: 57.98 → 55.93 (-3.54%); cpu: 11.63 → 12.48 (7.37%) |
| waveform | 55.99 | — | 47.50 | 1329.30 | 1360.70 | Full operator | fps: 57.92 → 55.99 (-3.34%); memoryBytes: 1268989864.00 → 1393868760.00 (9.84%); peakMemoryBytes: 1365032872.00 → 1426800600.00 (4.52%) |
| video-laser | 44.18 | — | 106.18 | 1623.91 | 1648.23 | Full operator | fps: 48.96 → 44.18 (-9.77%); memoryBytes: 1549598968.00 → 1702789272.00 (9.89%); peakMemoryBytes: 1573912752.00 → 1728299160.00 (9.81%) |
| contours | 40.98 | — | 136.11 | 1332.89 | 1414.59 | Full operator | fps: 47.53 → 40.98 (-13.79%) |
| laser-output | 55.90 | — | 78.36 | 1374.47 | 1390.53 | GPU preview; Helios unavailable | No decreases |
| text-in | 58.93 | — | 6.72 | 856.31 | 1076.84 | Full operator | cpu: 4.79 → 6.72 (40.39%); memoryBytes: 877314008.00 → 897908888.00 (2.35%) |
| speech-to-text | 57.98 | — | 10.52 | 1321.42 | 1335.59 | Full operator | cpu: 9.58 → 10.52 (9.83%); memoryBytes: 1370080416.00 → 1385612520.00 (1.13%); peakMemoryBytes: 1384547488.00 → 1400472808.00 (1.15%) |
| prompt-shaper | 57.97 | — | 5.75 | 875.38 | 890.73 | Full operator | cpu: 5.73 → 5.75 (0.33%); memoryBytes: 900693952.00 → 917897272.00 (1.91%); peakMemoryBytes: 929873856.00 → 934002768.00 (0.44%) |
| stream-diffusion | 37.85 | — | 197.21 | 5470.39 | 5496.91 | Full operator | fps: 51.97 → 37.85 (-27.18%); cpu: 166.65 → 197.21 (18.34%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 3 | 3 | GPU runtime |
| numbers-and-tables | passed | 2 | 2 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 2 | 2 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
