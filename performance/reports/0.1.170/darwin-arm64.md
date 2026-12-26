# Kosmos 0.1.170: darwin/arm64 performance

Source commit: 81deefbb07efd23d43278ae75517e35dabfde552

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.168. Performance decreases: 118 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.168 across 40 matched operators: FPS -2.13%, CPU +3.28%, memory +0.65%, peak memory +0.39%, camera capture FPS -45.43%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.170/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.80 | — | 74.56 | 1336.52 | 1429.89 | Full operator | cpu: 72.69 → 74.56 (2.58%); peakMemoryBytes: 1472102288.00 → 1499349168.00 (1.85%) |
| media:picture | 57.96 | — | 7.60 | 832.73 | 1239.77 | Full operator | fps: 57.98 → 57.96 (-0.04%); peakMemoryBytes: 1249410720.00 → 1299987888.00 (4.05%) |
| media:audio | 58.94 | — | 95.69 | 1189.95 | 1294.61 | Full operator | fps: 58.96 → 58.94 (-0.03%); cpu: 88.12 → 95.69 (8.59%); peakMemoryBytes: 1330364520.00 → 1357496856.00 (2.04%) |
| shader | 59.95 | — | 107.09 | 1569.72 | 1621.59 | Full operator | cpu: 102.24 → 107.09 (4.74%); memoryBytes: 1612136720.00 → 1645970064.00 (2.10%) |
| granular | 58.05 | — | 38.02 | 1613.17 | 1674.20 | Full operator | fps: 58.88 → 58.05 (-1.40%); memoryBytes: 1690583480.00 → 1691534064.00 (0.06%) |
| motion-blur | 59.92 | — | 100.16 | 1602.67 | 1652.50 | Full operator | fps: 59.95 → 59.92 (-0.04%); cpu: 96.82 → 100.16 (3.45%); memoryBytes: 1658438072.00 → 1680524016.00 (1.33%); peakMemoryBytes: 1712816568.00 → 1732772592.00 (1.17%) |
| gaussian-blur | 58.94 | — | 33.45 | 1456.00 | 1527.63 | Full operator | cpu: 31.65 → 33.45 (5.69%); memoryBytes: 1500348856.00 → 1526727432.00 (1.76%); peakMemoryBytes: 1580712376.00 → 1601831688.00 (1.34%) |
| slit-scan | 59.94 | — | 88.70 | 1543.33 | 1593.67 | Full operator | fps: 59.94 → 59.94 (-0.01%); cpu: 83.95 → 88.70 (5.66%); memoryBytes: 1597948392.00 → 1618297608.00 (1.27%); peakMemoryBytes: 1653457384.00 → 1671086856.00 (1.07%) |
| feedback | 58.97 | — | 89.86 | 1585.69 | 1643.31 | Full operator | cpu: 86.87 → 89.86 (3.45%); memoryBytes: 1655145008.00 → 1662714680.00 (0.46%); peakMemoryBytes: 1707704880.00 → 1723138872.00 (0.90%) |
| levels | 58.92 | — | 35.25 | 1457.19 | 1546.00 | Full operator | cpu: 34.31 → 35.25 (2.73%); memoryBytes: 1515029016.00 → 1527972688.00 (0.85%); peakMemoryBytes: 1599668760.00 → 1621099344.00 (1.34%) |
| curves | 58.96 | — | 32.39 | 1450.41 | 1528.49 | Full operator | cpu: 30.48 → 32.39 (6.26%); memoryBytes: 1497088560.00 → 1520862104.00 (1.59%); peakMemoryBytes: 1551794736.00 → 1602732952.00 (3.28%) |
| hue-saturation | 58.98 | — | 30.37 | 1398.24 | 1475.53 | Full operator | cpu: 26.99 → 30.37 (12.54%); memoryBytes: 1465172552.00 → 1466155928.00 (0.07%) |
| slow-motion | 58.91 | — | 34.25 | 1935.39 | 1986.36 | Full operator | memoryBytes: 2018083520.00 → 2029405128.00 (0.56%); peakMemoryBytes: 2081407680.00 → 2082849736.00 (0.07%) |
| video-input | 58.00 | 16.26 | 34.32 | 1539.42 | 1614.47 | Full operator | fps: 58.03 → 58.00 (-0.04%); memoryBytes: 1607582688.00 → 1614202184.00 (0.41%); peakMemoryBytes: 1663337488.00 → 1692894536.00 (1.78%); captureFps: 29.79 → 16.26 (-45.43%) |
| audio-input | 56.94 | — | 45.00 | 1343.94 | 1361.66 | Full operator | fps: 58.93 → 56.94 (-3.39%); cpu: 43.36 → 45.00 (3.77%) |
| audio-output | 56.95 | — | 60.11 | 1413.20 | 1449.50 | Full operator | fps: 58.98 → 56.95 (-3.44%); cpu: 59.25 → 60.11 (1.46%); peakMemoryBytes: 1510409448.00 → 1519912384.00 (0.63%) |
| display | 56.02 | — | 60.65 | 1527.22 | 1582.02 | Full operator | fps: 58.96 → 56.02 (-4.99%); cpu: 53.03 → 60.65 (14.37%); memoryBytes: 1597916584.00 → 1601406712.00 (0.22%) |
| texture-share | 56.79 | — | 27.49 | 1507.00 | 1559.50 | Full operator | fps: 57.99 → 56.79 (-2.07%); cpu: 24.05 → 27.49 (14.30%); memoryBytes: 1546159552.00 → 1580205840.00 (2.20%); peakMemoryBytes: 1632765376.00 → 1635256080.00 (0.15%) |
| key-trigger | 55.90 | — | 17.06 | 944.20 | 1069.41 | Full operator | fps: 57.96 → 55.90 (-3.55%); cpu: 16.24 → 17.06 (5.09%); memoryBytes: 975963608.00 → 990070568.00 (1.45%); peakMemoryBytes: 1012237784.00 → 1121355560.00 (10.78%) |
| osc-in | 56.00 | — | 84.82 | 1180.61 | 1197.88 | Full operator | fps: 58.01 → 56.00 (-3.48%); cpu: 75.26 → 84.82 (12.69%); memoryBytes: 1201505776.00 → 1237960512.00 (3.03%); peakMemoryBytes: 1222444528.00 → 1256064832.00 (2.75%) |
| osc-out | 54.99 | — | 10.45 | 968.36 | 1051.38 | Full operator | fps: 57.94 → 54.99 (-5.09%); cpu: 9.54 → 10.45 (9.52%); memoryBytes: 990201352.00 → 1015400280.00 (2.54%); peakMemoryBytes: 1091241480.00 → 1102448472.00 (1.03%) |
| table | 55.91 | — | 14.33 | 968.39 | 990.58 | Full operator | fps: 57.99 → 55.91 (-3.58%); memoryBytes: 1000867360.00 → 1015433120.00 (1.46%) |
| text | 56.77 | — | 31.31 | 1398.86 | 1443.85 | Full operator | fps: 57.99 → 56.77 (-2.09%); memoryBytes: 1421313640.00 → 1466812392.00 (3.20%); peakMemoryBytes: 1513965160.00 → 1513981928.00 (0.00%) |
| value | 55.94 | — | 14.33 | 985.19 | 1031.61 | Full operator | fps: 58.93 → 55.94 (-5.08%); memoryBytes: 1017710208.00 → 1033046016.00 (1.51%) |
| value-curve | 55.94 | — | 17.12 | 1028.31 | 1137.39 | Full operator | fps: 58.01 → 55.94 (-3.57%); cpu: 16.28 → 17.12 (5.13%); memoryBytes: 1071515288.00 → 1078265904.00 (0.63%); peakMemoryBytes: 1151796888.00 → 1192642608.00 (3.55%) |
| number-text | 55.89 | — | 17.11 | 1003.69 | 1028.10 | Full operator | fps: 57.97 → 55.89 (-3.60%); cpu: 16.20 → 17.11 (5.63%); memoryBytes: 1043777200.00 → 1052444744.00 (0.83%) |
| comparator | 55.92 | — | 16.20 | 1011.80 | 1035.52 | Full operator | fps: 57.95 → 55.92 (-3.51%); memoryBytes: 1052591840.00 → 1060948064.00 (0.79%) |
| waveform | 56.93 | — | 108.12 | 1509.10 | 1527.75 | Full operator | fps: 58.95 → 56.93 (-3.44%); cpu: 105.37 → 108.12 (2.61%); memoryBytes: 1558415096.00 → 1582401656.00 (1.54%); peakMemoryBytes: 1569261304.00 → 1601964152.00 (2.08%) |
| audio-analysis | 55.95 | — | 96.49 | 1233.92 | 1321.53 | Full operator | cpu: 93.76 → 96.49 (2.91%); memoryBytes: 1282049832.00 → 1293863080.00 (0.92%); peakMemoryBytes: 1299433256.00 → 1385728168.00 (6.64%) |
| video-laser | 56.85 | — | 39.18 | 1456.33 | 1514.46 | Full operator | fps: 56.90 → 56.85 (-0.09%) |
| contours | 56.89 | — | 33.01 | 1530.96 | 1602.00 | Full operator | fps: 58.94 → 56.89 (-3.49%); cpu: 30.98 → 33.01 (6.56%); memoryBytes: 1594820560.00 → 1605323064.00 (0.66%); peakMemoryBytes: 1646872528.00 → 1679821112.00 (2.00%) |
| vector-shapes | 56.80 | — | 33.20 | 1416.91 | 1459.13 | Full operator | fps: 58.97 → 56.80 (-3.68%); cpu: 29.68 → 33.20 (11.86%); memoryBytes: 1474627656.00 → 1485736368.00 (0.75%) |
| model-player | 55.91 | — | 31.35 | 1472.91 | 1515.25 | Full operator | fps: 58.01 → 55.91 (-3.61%); cpu: 30.54 → 31.35 (2.66%); memoryBytes: 1538754656.00 → 1544456672.00 (0.37%); peakMemoryBytes: 1585924192.00 → 1588857312.00 (0.18%) |
| wireframe | 55.99 | — | 33.52 | 1434.13 | 1478.80 | Full operator | fps: 57.99 → 55.99 (-3.45%); cpu: 33.45 → 33.52 (0.22%); memoryBytes: 1484474464.00 → 1503791584.00 (1.30%); peakMemoryBytes: 1540376672.00 → 1550633440.00 (0.67%) |
| vector-transform | 55.97 | — | 24.63 | 1436.49 | 1476.38 | Full operator | fps: 58.74 → 55.97 (-4.71%); memoryBytes: 1498400912.00 → 1506265616.00 (0.52%) |
| vector-image | 55.91 | — | 25.55 | 1493.33 | 1557.80 | Full operator | fps: 58.96 → 55.91 (-5.17%); cpu: 23.04 → 25.55 (10.88%); memoryBytes: 1557612712.00 → 1565870608.00 (0.53%) |
| laser-output | 55.97 | — | 23.69 | 1445.35 | 1515.77 | GPU preview; Helios unavailable | fps: 58.88 → 55.97 (-4.95%); cpu: 22.06 → 23.69 (7.38%); memoryBytes: 1512147592.00 → 1515555824.00 (0.23%); peakMemoryBytes: 1575242376.00 → 1589398512.00 (0.90%) |
| speech-to-text | 55.90 | — | 87.69 | 2151.14 | 2180.28 | Full operator | fps: 57.94 → 55.90 (-3.54%); cpu: 84.13 → 87.69 (4.24%); peakMemoryBytes: 2278542800.00 → 2286194488.00 (0.34%) |
| prompt-shaper | 55.89 | — | 18.17 | 1131.78 | 1317.50 | Full operator | fps: 57.88 → 55.89 (-3.44%); cpu: 17.11 → 18.17 (6.18%) |
| stream-diffusion | 58.97 | — | 42.55 | 5438.82 | 5486.35 | Full operator | cpu: 39.76 → 42.55 (7.01%); peakMemoryBytes: 5739270448.00 → 5752853120.00 (0.24%) |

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
