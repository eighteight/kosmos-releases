# Kosmos 0.1.118: darwin/arm64 performance

Source commit: 94f2456fe2e1fbf497043c1e95a8adbdd81d3d7f

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.116. Performance decreases: 74 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.118/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.03 | — | 73.97 | 1496.73 | 1543.44 | Full operator | fps: 56.67 → 56.03 (-1.14%); cpu: 71.70 → 73.97 (3.17%) |
| media:picture | 58.91 | — | 36.29 | 1249.08 | 1350.67 | Full operator | memoryBytes: 981449128.00 → 1309751744.00 (33.45%); peakMemoryBytes: 1342355856.00 → 1416280608.00 (5.51%) |
| media:audio | 57.96 | — | 68.04 | 1116.30 | 1266.08 | Full operator | cpu: 53.18 → 68.04 (27.94%); memoryBytes: 955071800.00 → 1170521472.00 (22.56%); peakMemoryBytes: 1050131768.00 → 1327578496.00 (26.42%) |
| shader | 26.99 | — | 175.92 | 1555.89 | 1647.28 | Full operator | memoryBytes: 1306705304.00 → 1631469096.00 (24.85%); peakMemoryBytes: 1342520800.00 → 1727299400.00 (28.66%) |
| granular | 49.93 | — | 87.50 | 1645.22 | 1683.37 | Full operator | memoryBytes: 1352826240.00 → 1725136376.00 (27.52%); peakMemoryBytes: 1443839408.00 → 1765146128.00 (22.25%) |
| motion-blur | 49.06 | — | 86.89 | 1551.83 | 1609.94 | Full operator | memoryBytes: 1231928752.00 → 1627209208.00 (32.09%); peakMemoryBytes: 1296858568.00 → 1688141400.00 (30.17%) |
| slow-motion | 49.02 | — | 88.80 | 1998.16 | 2045.91 | Full operator | memoryBytes: 1718074752.00 → 2095218216.00 (21.95%); peakMemoryBytes: 1746664832.00 → 2145287792.00 (22.82%) |
| video-input | 57.36 | 30.08 | 205.19 | 1616.75 | 1633.97 | Full operator | memoryBytes: 1271152240.00 → 1695285256.00 (33.37%); peakMemoryBytes: 1398242976.00 → 1713340376.00 (22.54%) |
| audio-input | 58.98 | — | 33.54 | 1530.75 | 1562.69 | Full operator | memoryBytes: 1381252720.00 → 1605107744.00 (16.21%); peakMemoryBytes: 1392131696.00 → 1638596640.00 (17.70%) |
| audio-output | 57.96 | — | 53.23 | 1507.22 | 1556.34 | Full operator | fps: 58.97 → 57.96 (-1.71%); memoryBytes: 1347878512.00 → 1580433440.00 (17.25%); peakMemoryBytes: 1360510576.00 → 1631944736.00 (19.95%) |
| display | 55.96 | — | 68.91 | 1597.09 | 1639.84 | Full operator | memoryBytes: 1462222520.00 → 1674674280.00 (14.53%); peakMemoryBytes: 1492614864.00 → 1719500904.00 (15.20%) |
| texture-share | 56.95 | — | 56.16 | 1509.30 | 1537.91 | Full operator | New — no baseline |
| key-trigger | 58.00 | — | 12.46 | 972.83 | 1316.34 | Full operator | cpu: 6.73 → 12.46 (85.22%); memoryBytes: 790888072.00 → 1020084208.00 (28.98%); peakMemoryBytes: 1019690728.00 → 1380286616.00 (35.36%) |
| osc-in | 57.99 | — | 12.47 | 975.36 | 1026.42 | Full operator | cpu: 4.80 → 12.47 (159.67%); memoryBytes: 789200520.00 → 1022738416.00 (29.59%); peakMemoryBytes: 800964232.00 → 1076281304.00 (34.37%) |
| osc-out | 58.00 | — | 7.64 | 799.72 | 808.36 | Full operator | cpu: 6.70 → 7.64 (14.01%); memoryBytes: 793656944.00 → 838565848.00 (5.66%); peakMemoryBytes: 807566960.00 → 847626200.00 (4.96%) |
| table | 57.92 | — | 5.72 | 800.56 | 814.20 | Full operator | fps: 57.95 → 57.92 (-0.05%); cpu: 4.79 → 5.72 (19.33%); memoryBytes: 804142704.00 → 839450584.00 (4.39%); peakMemoryBytes: 816594544.00 → 853753816.00 (4.55%) |
| text | 52.02 | — | 114.34 | 1221.89 | 1334.50 | Full operator | fps: 52.93 → 52.02 (-1.72%); cpu: 87.58 → 114.34 (30.56%); memoryBytes: 1236467408.00 → 1281245192.00 (3.62%); peakMemoryBytes: 1335672528.00 → 1399324680.00 (4.77%) |
| value | 58.08 | — | 12.37 | 1092.61 | 1362.45 | Full operator | cpu: 4.81 → 12.37 (157.04%); memoryBytes: 875986544.00 → 1145683952.00 (30.79%); peakMemoryBytes: 1130806992.00 → 1428635656.00 (26.34%) |
| value-curve | 57.96 | — | 14.29 | 1054.86 | 1170.50 | Full operator | fps: 58.00 → 57.96 (-0.06%); cpu: 5.77 → 14.29 (147.63%); memoryBytes: 977600112.00 → 1106100208.00 (13.14%); peakMemoryBytes: 988806768.00 → 1227358192.00 (24.13%) |
| number-text | 57.97 | — | 13.40 | 1026.17 | 1057.67 | Full operator | fps: 57.97 → 57.97 (-0.00%); cpu: 4.80 → 13.40 (179.16%); memoryBytes: 847281776.00 → 1076019184.00 (27.00%); peakMemoryBytes: 863551088.00 → 1109049328.00 (28.43%) |
| comparator | 57.98 | — | 11.63 | 1010.08 | 1129.25 | Full operator | cpu: 4.82 → 11.63 (140.98%); memoryBytes: 848674416.00 → 1059143568.00 (24.80%); peakMemoryBytes: 864157296.00 → 1184104432.00 (37.02%) |
| waveform | 57.92 | — | 64.70 | 1210.20 | 1301.80 | Full operator | fps: 57.95 → 57.92 (-0.05%); memoryBytes: 1229536976.00 → 1268989864.00 (3.21%); peakMemoryBytes: 1328037584.00 → 1365032872.00 (2.79%) |
| video-laser | 48.96 | — | 167.21 | 1477.81 | 1501.00 | Full operator | cpu: 143.28 → 167.21 (16.71%); memoryBytes: 1430175560.00 → 1549598968.00 (8.35%); peakMemoryBytes: 1489108808.00 → 1573912752.00 (5.69%) |
| contours | 47.53 | — | 154.76 | 1398.94 | 1482.23 | Full operator | cpu: 133.73 → 154.76 (15.73%); memoryBytes: 1391706000.00 → 1466892488.00 (5.40%); peakMemoryBytes: 1428651944.00 → 1554235592.00 (8.79%) |
| laser-output | 55.85 | — | 85.97 | 1380.03 | 1627.80 | GPU preview; Helios unavailable | fps: 56.94 → 55.85 (-1.91%); cpu: 76.27 → 85.97 (12.72%); memoryBytes: 1375633728.00 → 1447068112.00 (5.19%); peakMemoryBytes: 1460797760.00 → 1706869224.00 (16.85%) |
| text-in | 58.00 | — | 4.79 | 836.67 | 1078.64 | Full operator | No decreases |
| speech-to-text | 57.92 | — | 9.58 | 1306.61 | 1320.41 | Full operator | fps: 57.97 → 57.92 (-0.09%); cpu: 8.66 → 9.58 (10.62%) |
| prompt-shaper | 57.94 | — | 5.73 | 858.97 | 886.80 | Full operator | fps: 57.97 → 57.94 (-0.05%); cpu: 4.80 → 5.73 (19.21%) |
| stream-diffusion | 51.97 | — | 166.65 | 5500.39 | 5521.53 | Full operator | cpu: 140.49 → 166.65 (18.62%); memoryBytes: 5751883776.00 → 5767579960.00 (0.27%) |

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
