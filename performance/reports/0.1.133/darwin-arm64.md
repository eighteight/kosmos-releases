# Kosmos 0.1.133: darwin/arm64 performance

Source commit: 4c248ee4917ee7e0ca0768c089cb82788ae12f89

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.131. Performance decreases: 79 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.133/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.03 | — | 70.17 | 1513.31 | 1597.52 | Full operator | fps: 56.91 → 56.03 (-1.55%); cpu: 68.97 → 70.17 (1.74%); memoryBytes: 1565850840.00 → 1586823032.00 (1.34%); peakMemoryBytes: 1659862232.00 → 1675116432.00 (0.92%) |
| media:picture | 58.93 | — | 36.63 | 1244.41 | 1270.26 | Full operator | memoryBytes: 1292925496.00 → 1304853744.00 (0.92%) |
| media:audio | 58.00 | — | 71.47 | 1083.52 | 1247.97 | Full operator | cpu: 70.75 → 71.47 (1.01%) |
| shader | 27.95 | — | 172.47 | 1605.16 | 1807.33 | Full operator | fps: 29.00 → 27.95 (-3.60%); cpu: 166.43 → 172.47 (3.63%); memoryBytes: 1587625608.00 → 1683129048.00 (6.02%); peakMemoryBytes: 1755955136.00 → 1895121456.00 (7.93%) |
| granular | 49.96 | — | 86.23 | 1635.69 | 1692.67 | Full operator | fps: 49.96 → 49.96 (-0.00%); cpu: 81.69 → 86.23 (5.55%) |
| motion-blur | 49.95 | — | 81.71 | 1556.94 | 1587.59 | Full operator | fps: 50.88 → 49.95 (-1.83%); cpu: 79.77 → 81.71 (2.43%) |
| slit-scan | 49.96 | — | 87.07 | 1495.88 | 1552.78 | Full operator | fps: 49.98 → 49.96 (-0.04%) |
| feedback | 49.93 | — | 83.28 | 1550.00 | 1642.23 | Full operator | fps: 49.99 → 49.93 (-0.13%); cpu: 82.59 → 83.28 (0.84%); memoryBytes: 1588330120.00 → 1625293312.00 (2.33%); peakMemoryBytes: 1657126608.00 → 1722008160.00 (3.92%) |
| slow-motion | 49.91 | — | 87.16 | 1994.45 | 2081.02 | Full operator | fps: 50.09 → 49.91 (-0.35%); memoryBytes: 2051276448.00 → 2091336096.00 (1.95%); peakMemoryBytes: 2131934880.00 → 2182103576.00 (2.35%) |
| video-input | 57.99 | 16.63 | 173.26 | 1618.49 | 1649.88 | Full operator | fps: 57.99 → 57.99 (-0.01%); captureFps: 30.08 → 16.63 (-44.71%) |
| audio-input | 58.00 | — | 42.65 | 1535.61 | 1596.13 | Full operator | fps: 58.93 → 58.00 (-1.58%); memoryBytes: 1587315104.00 → 1610203912.00 (1.44%); peakMemoryBytes: 1664827424.00 → 1673659144.00 (0.53%) |
| audio-output | 56.93 | — | 57.66 | 1480.66 | 1518.31 | Full operator | fps: 57.97 → 56.93 (-1.80%); cpu: 56.24 → 57.66 (2.52%); memoryBytes: 1515044920.00 → 1552581360.00 (2.48%); peakMemoryBytes: 1585905720.00 → 1592066800.00 (0.39%) |
| display | 54.91 | — | 59.70 | 1586.91 | 1625.11 | Full operator | fps: 57.93 → 54.91 (-5.21%); cpu: 58.82 → 59.70 (1.50%); memoryBytes: 1648705568.00 → 1663992656.00 (0.93%); peakMemoryBytes: 1693319200.00 → 1704051536.00 (0.63%) |
| texture-share | 54.31 | — | 51.81 | 1550.52 | 1586.67 | Full operator | fps: 54.84 → 54.31 (-0.97%); cpu: 50.23 → 51.81 (3.15%); memoryBytes: 1620951072.00 → 1625834320.00 (0.30%); peakMemoryBytes: 1654390864.00 → 1663746896.00 (0.57%) |
| key-trigger | 56.91 | — | 14.63 | 1005.89 | 1341.75 | Full operator | memoryBytes: 1006403544.00 → 1054753520.00 (4.80%) |
| osc-in | 56.85 | — | 13.51 | 971.83 | 990.83 | Full operator | cpu: 13.39 → 13.51 (0.89%); memoryBytes: 1008713688.00 → 1019036376.00 (1.02%) |
| osc-out | 55.97 | — | 8.71 | 960.66 | 993.17 | Full operator | cpu: 7.67 → 8.71 (13.63%); memoryBytes: 997605312.00 → 1007321816.00 (0.97%) |
| table | 56.80 | — | 11.62 | 957.66 | 967.30 | Full operator | cpu: 11.61 → 11.62 (0.11%); memoryBytes: 999669696.00 → 1004176088.00 (0.45%); peakMemoryBytes: 1012056000.00 → 1014285016.00 (0.22%) |
| text | 54.88 | — | 54.65 | 1438.75 | 1472.38 | Full operator | fps: 55.53 → 54.88 (-1.16%); cpu: 52.40 → 54.65 (4.30%); peakMemoryBytes: 1538785288.00 → 1543897888.00 (0.33%) |
| value | 55.98 | — | 11.62 | 972.61 | 1246.13 | Full operator | memoryBytes: 1012924328.00 → 1019855528.00 (0.68%); peakMemoryBytes: 1298202584.00 → 1306657520.00 (0.65%) |
| value-curve | 56.80 | — | 13.57 | 1022.77 | 1097.81 | Full operator | fps: 58.03 → 56.80 (-2.12%); memoryBytes: 1064714152.00 → 1072448168.00 (0.73%); peakMemoryBytes: 1076461480.00 → 1151140520.00 (6.94%) |
| number-text | 55.93 | — | 15.43 | 992.19 | 1015.89 | Full operator | fps: 58.00 → 55.93 (-3.58%); cpu: 14.27 → 15.43 (8.12%); memoryBytes: 1025261480.00 → 1040384680.00 (1.48%) |
| comparator | 55.96 | — | 13.54 | 997.74 | 1013.16 | Full operator | fps: 57.95 → 55.96 (-3.43%); cpu: 13.35 → 13.54 (1.46%); memoryBytes: 1041006504.00 → 1046201000.00 (0.50%) |
| waveform | 55.90 | — | 110.50 | 1544.13 | 1572.94 | Full operator | fps: 57.93 → 55.90 (-3.50%); cpu: 108.69 → 110.50 (1.67%) |
| video-laser | 47.27 | — | 97.67 | 1636.36 | 1715.97 | Full operator | fps: 49.99 → 47.27 (-5.45%); cpu: 97.12 → 97.67 (0.57%); peakMemoryBytes: 1786118464.00 → 1799324688.00 (0.74%) |
| contours | 48.00 | — | 80.36 | 1625.17 | 1690.33 | Full operator | fps: 49.99 → 48.00 (-3.99%); cpu: 79.21 → 80.36 (1.45%) |
| laser-output | 55.90 | — | 39.89 | 1537.50 | 1680.86 | GPU preview; Helios unavailable | fps: 57.95 → 55.90 (-3.54%); cpu: 38.62 → 39.89 (3.27%); peakMemoryBytes: 1709589376.00 → 1762510392.00 (3.10%) |
| text-in | 56.83 | — | 13.52 | 970.95 | 1280.36 | Full operator | fps: 57.97 → 56.83 (-1.97%); cpu: 12.46 → 13.52 (8.51%); peakMemoryBytes: 1242808592.00 → 1342555128.00 (8.03%) |
| speech-to-text | 56.07 | — | 17.36 | 1464.80 | 1547.19 | Full operator | fps: 57.99 → 56.07 (-3.31%) |
| prompt-shaper | 56.85 | — | 13.59 | 1094.28 | 1116.47 | Full operator | fps: 57.97 → 56.85 (-1.93%); cpu: 13.50 → 13.59 (0.65%) |
| stream-diffusion | 53.92 | — | 94.29 | 5591.58 | 5653.14 | Full operator | fps: 55.00 → 53.92 (-1.97%); cpu: 92.89 → 94.29 (1.50%) |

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
