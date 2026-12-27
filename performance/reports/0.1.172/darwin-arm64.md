# Kosmos 0.1.172: darwin/arm64 performance

Source commit: b2caabd0ef0170f0f5acc407488ea6a42bc0926e

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.170. Performance decreases: 74 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.170 across 40 matched operators: FPS +2.10%, CPU -4.02%, memory +0.91%, peak memory +1.08%, camera capture FPS +82.87%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.172/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.00 | — | 71.64 | 1348.58 | 1420.56 | Full operator | fps: 58.80 → 58.00 (-1.37%); memoryBytes: 1401438312.00 → 1414086472.00 (0.90%) |
| media:picture | 58.02 | — | 9.48 | 884.09 | 1267.25 | Full operator | cpu: 7.60 → 9.48 (24.81%); memoryBytes: 873185024.00 → 927038536.00 (6.17%); peakMemoryBytes: 1299987888.00 → 1328807056.00 (2.22%) |
| media:audio | 58.95 | — | 90.81 | 1263.63 | 1318.09 | Full operator | memoryBytes: 1247756824.00 → 1325007048.00 (6.19%); peakMemoryBytes: 1357496856.00 → 1382121672.00 (1.81%) |
| shader | 59.92 | — | 104.15 | 1590.33 | 1661.23 | Full operator | fps: 59.95 → 59.92 (-0.05%); memoryBytes: 1645970064.00 → 1667580296.00 (1.31%); peakMemoryBytes: 1700365016.00 → 1741930912.00 (2.44%) |
| granular | 58.91 | — | 35.23 | 1644.66 | 1737.72 | Full operator | memoryBytes: 1691534064.00 → 1724547536.00 (1.95%); peakMemoryBytes: 1755529968.00 → 1822130640.00 (3.79%) |
| motion-blur | 59.91 | — | 100.07 | 1615.16 | 1673.75 | Full operator | fps: 59.92 → 59.91 (-0.02%); memoryBytes: 1680524016.00 → 1693614688.00 (0.78%); peakMemoryBytes: 1732772592.00 → 1755054688.00 (1.29%) |
| gaussian-blur | 58.03 | — | 31.40 | 1428.80 | 1485.88 | Full operator | fps: 58.94 → 58.03 (-1.54%) |
| slit-scan | 59.98 | — | 84.97 | 1559.38 | 1617.22 | Full operator | memoryBytes: 1618297608.00 → 1635123856.00 (1.04%); peakMemoryBytes: 1671086856.00 → 1695777424.00 (1.48%) |
| feedback | 58.96 | — | 88.00 | 1611.78 | 1669.00 | Full operator | fps: 58.97 → 58.96 (-0.02%); memoryBytes: 1662714680.00 → 1690075792.00 (1.65%); peakMemoryBytes: 1723138872.00 → 1750074000.00 (1.56%) |
| levels | 58.96 | — | 32.37 | 1475.56 | 1538.28 | Full operator | memoryBytes: 1527972688.00 → 1547240104.00 (1.26%) |
| curves | 58.94 | — | 31.69 | 1456.02 | 1497.34 | Full operator | fps: 58.96 → 58.94 (-0.03%); memoryBytes: 1520862104.00 → 1526743792.00 (0.39%) |
| hue-saturation | 58.00 | — | 28.73 | 1424.75 | 1482.38 | Full operator | fps: 58.98 → 58.00 (-1.66%); memoryBytes: 1466155928.00 → 1493959408.00 (1.90%); peakMemoryBytes: 1547207576.00 → 1554383600.00 (0.46%) |
| slow-motion | 58.90 | — | 33.32 | 1959.55 | 2028.63 | Full operator | fps: 58.91 → 58.90 (-0.02%); memoryBytes: 2029405128.00 → 2054734600.00 (1.25%); peakMemoryBytes: 2082849736.00 → 2127168264.00 (2.13%) |
| video-input | 58.95 | 29.73 | 39.28 | 1468.14 | 1638.70 | Full operator | cpu: 34.32 → 39.28 (14.45%); peakMemoryBytes: 1692894536.00 → 1718305856.00 (1.50%) |
| audio-input | 58.84 | — | 44.04 | 1365.45 | 1385.94 | Full operator | memoryBytes: 1409222008.00 → 1431782512.00 (1.60%); peakMemoryBytes: 1427801464.00 → 1453261936.00 (1.78%) |
| audio-output | 59.01 | — | 60.03 | 1412.28 | 1429.70 | Full operator | No decreases |
| display | 58.95 | — | 56.69 | 1541.11 | 1615.33 | Full operator | memoryBytes: 1601406712.00 → 1615971848.00 (0.91%); peakMemoryBytes: 1658865400.00 → 1693795848.00 (2.11%) |
| texture-share | 57.97 | — | 24.73 | 1479.99 | 1520.44 | Full operator | No decreases |
| key-trigger | 57.96 | — | 15.41 | 950.77 | 1083.81 | Full operator | memoryBytes: 990070568.00 → 996951560.00 (0.70%); peakMemoryBytes: 1121355560.00 → 1136461320.00 (1.35%) |
| osc-in | 58.89 | — | 79.58 | 1177.47 | 1253.42 | Full operator | peakMemoryBytes: 1256064832.00 → 1314309664.00 (4.64%) |
| osc-out | 57.94 | — | 8.58 | 972.72 | 1060.70 | Full operator | memoryBytes: 1015400280.00 → 1019971128.00 (0.45%); peakMemoryBytes: 1102448472.00 → 1112229432.00 (0.89%) |
| table | 58.81 | — | 13.36 | 981.00 | 998.88 | Full operator | memoryBytes: 1015433120.00 → 1028654672.00 (1.30%); peakMemoryBytes: 1038698400.00 → 1047397968.00 (0.84%) |
| text | 57.95 | — | 27.64 | 1422.81 | 1447.86 | Full operator | memoryBytes: 1466812392.00 → 1491928728.00 (1.71%); peakMemoryBytes: 1513981928.00 → 1518192280.00 (0.28%) |
| value | 58.92 | — | 13.38 | 1016.31 | 1078.28 | Full operator | memoryBytes: 1033046016.00 → 1065682632.00 (3.16%); peakMemoryBytes: 1081722880.00 → 1130661576.00 (4.52%) |
| value-curve | 58.03 | — | 15.42 | 1064.10 | 1147.19 | Full operator | memoryBytes: 1078265904.00 → 1115784928.00 (3.48%); peakMemoryBytes: 1192642608.00 → 1202915040.00 (0.86%) |
| number-text | 57.95 | — | 16.21 | 1029.13 | 1057.19 | Full operator | memoryBytes: 1052444744.00 → 1079117560.00 (2.53%); peakMemoryBytes: 1078036552.00 → 1108543224.00 (2.83%) |
| comparator | 57.99 | — | 16.24 | 1040.77 | 1068.19 | Full operator | cpu: 16.20 → 16.24 (0.26%); memoryBytes: 1060948064.00 → 1091323664.00 (2.86%); peakMemoryBytes: 1085818976.00 → 1120077584.00 (3.16%) |
| remap | 57.97 | — | 15.22 | 1056.81 | 1068.47 | Full operator | New — no baseline |
| switch | 58.00 | — | 16.18 | 1065.77 | 1083.80 | Full operator | New — no baseline |
| waveform | 59.00 | — | 103.46 | 1542.61 | 1573.69 | Full operator | memoryBytes: 1582401656.00 → 1617545072.00 (2.22%); peakMemoryBytes: 1601964152.00 → 1650132848.00 (3.01%) |
| audio-analysis | 57.96 | — | 93.48 | 1286.10 | 1314.11 | Full operator | memoryBytes: 1293863080.00 → 1348568992.00 (4.23%) |
| video-laser | 58.93 | — | 38.55 | 1479.58 | 1614.64 | Full operator | memoryBytes: 1527073032.00 → 1551452208.00 (1.60%); peakMemoryBytes: 1588021488.00 → 1693075528.00 (6.62%) |
| contours | 58.97 | — | 31.50 | 1538.99 | 1615.88 | Full operator | memoryBytes: 1605323064.00 → 1613744224.00 (0.52%); peakMemoryBytes: 1679821112.00 → 1694369888.00 (0.87%) |
| vector-shapes | 58.92 | — | 27.75 | 1403.85 | 1480.86 | Full operator | peakMemoryBytes: 1530005912.00 → 1552795864.00 (1.49%) |
| model-player | 57.99 | — | 31.68 | 1460.69 | 1493.86 | Full operator | cpu: 31.35 → 31.68 (1.05%) |
| wireframe | 58.01 | — | 36.39 | 1410.63 | 1460.27 | Full operator | cpu: 33.52 → 36.39 (8.55%) |
| vector-transform | 57.99 | — | 21.11 | 1422.24 | 1500.17 | Full operator | peakMemoryBytes: 1548093968.00 → 1573046560.00 (1.61%) |
| vector-image | 58.92 | — | 25.62 | 1463.85 | 1560.17 | Full operator | cpu: 25.55 → 25.62 (0.28%); peakMemoryBytes: 1633470992.00 → 1635961144.00 (0.15%) |
| laser-output | 57.98 | — | 21.89 | 1425.41 | 1509.88 | GPU preview; Helios unavailable | No decreases |
| speech-to-text | 55.93 | — | 90.76 | 2162.57 | 2179.19 | Full operator | cpu: 87.69 → 90.76 (3.49%); memoryBytes: 2255638328.00 → 2267614864.00 (0.53%) |
| prompt-shaper | 55.00 | — | 17.20 | 1129.83 | 1328.91 | Full operator | fps: 55.89 → 55.00 (-1.58%); peakMemoryBytes: 1381501552.00 → 1393461656.00 (0.87%) |
| stream-diffusion | 56.89 | — | 36.87 | 5449.39 | 5491.99 | Full operator | fps: 58.97 → 56.89 (-3.53%); memoryBytes: 5703012992.00 → 5714104720.00 (0.19%); peakMemoryBytes: 5752853120.00 → 5758767504.00 (0.10%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 9 | 9 | GPU runtime |
| numbers-and-tables | passed | 3 | 3 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
