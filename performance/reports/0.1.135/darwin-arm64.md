# Kosmos 0.1.135: darwin/arm64 performance

Source commit: 60feb74297d18db48a8d50a72f8bb91406def564

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.133. Performance decreases: 64 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.135/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.79 | — | 70.27 | 1477.16 | 1565.27 | Full operator | cpu: 70.17 → 70.27 (0.14%) |
| media:picture | 58.95 | — | 37.83 | 1255.08 | 1351.45 | Full operator | cpu: 36.63 → 37.83 (3.28%); memoryBytes: 1304853744.00 → 1316044064.00 (0.86%); peakMemoryBytes: 1331969192.00 → 1417100576.00 (6.39%) |
| media:audio | 57.95 | — | 72.44 | 1106.09 | 1264.06 | Full operator | fps: 58.00 → 57.95 (-0.09%); cpu: 71.47 → 72.44 (1.36%); memoryBytes: 1136148656.00 → 1159823560.00 (2.08%); peakMemoryBytes: 1308590256.00 → 1325465800.00 (1.29%) |
| shader | 27.97 | — | 165.59 | 1569.36 | 1720.92 | Full operator | No decreases |
| granular | 49.00 | — | 83.32 | 1650.20 | 1686.69 | Full operator | fps: 49.96 → 49.00 (-1.91%); memoryBytes: 1715143048.00 → 1730363712.00 (0.89%) |
| motion-blur | 49.92 | — | 83.89 | 1524.61 | 1554.23 | Full operator | fps: 49.95 → 49.92 (-0.06%); cpu: 81.71 → 83.89 (2.66%) |
| slit-scan | 49.14 | — | 84.36 | 1484.69 | 1547.33 | Full operator | fps: 49.96 → 49.14 (-1.65%) |
| feedback | 49.93 | — | 87.57 | 1498.70 | 1552.19 | Full operator | fps: 49.93 → 49.93 (-0.00%); cpu: 83.28 → 87.57 (5.15%) |
| slow-motion | 49.90 | — | 85.30 | 1999.14 | 2062.78 | Full operator | fps: 49.91 → 49.90 (-0.04%); memoryBytes: 2091336096.00 → 2096251248.00 (0.24%) |
| video-input | 57.96 | 30.36 | 197.44 | 1599.92 | 1668.17 | Full operator | fps: 57.99 → 57.96 (-0.05%); cpu: 173.26 → 197.44 (13.96%); peakMemoryBytes: 1730020032.00 → 1749205768.00 (1.11%) |
| audio-input | 58.93 | — | 44.87 | 1479.28 | 1579.61 | Full operator | cpu: 42.65 → 44.87 (5.20%) |
| audio-output | 57.97 | — | 57.68 | 1457.34 | 1492.49 | Full operator | cpu: 57.66 → 57.68 (0.04%) |
| display | 55.97 | — | 58.81 | 1580.42 | 1627.99 | Full operator | peakMemoryBytes: 1704051536.00 → 1707066192.00 (0.18%) |
| texture-share | 55.93 | — | 47.94 | 1548.36 | 1572.61 | Full operator | No decreases |
| key-trigger | 57.98 | — | 14.48 | 961.38 | 1340.02 | Full operator | No decreases |
| osc-in | 57.98 | — | 14.41 | 975.80 | 994.25 | Full operator | cpu: 13.51 → 14.41 (6.64%); memoryBytes: 1019036376.00 → 1023198128.00 (0.41%); peakMemoryBytes: 1038959320.00 → 1042547632.00 (0.35%) |
| osc-out | 57.97 | — | 8.67 | 973.27 | 1074.86 | Full operator | memoryBytes: 1007321816.00 → 1020543920.00 (1.31%); peakMemoryBytes: 1041416920.00 → 1127072688.00 (8.22%) |
| table | 57.98 | — | 12.49 | 979.50 | 1053.34 | Full operator | cpu: 11.62 → 12.49 (7.45%); memoryBytes: 1004176088.00 → 1027081136.00 (2.28%); peakMemoryBytes: 1014285016.00 → 1104511920.00 (8.90%) |
| text | 56.92 | — | 52.83 | 1451.95 | 1471.39 | Full operator | memoryBytes: 1508639472.00 → 1522484144.00 (0.92%) |
| value | 57.95 | — | 13.47 | 974.86 | 1239.06 | Full operator | cpu: 11.62 → 13.47 (15.95%); memoryBytes: 1019855528.00 → 1022215064.00 (0.23%) |
| value-curve | 55.93 | — | 14.43 | 1019.92 | 1098.58 | Full operator | fps: 56.80 → 55.93 (-1.53%); cpu: 13.57 → 14.43 (6.35%); peakMemoryBytes: 1151140520.00 → 1151943576.00 (0.07%) |
| number-text | 55.86 | — | 12.48 | 1001.34 | 1013.89 | Full operator | fps: 55.93 → 55.86 (-0.12%); memoryBytes: 1040384680.00 → 1049985872.00 (0.92%) |
| comparator | 55.94 | — | 14.39 | 1019.64 | 1031.61 | Full operator | fps: 55.96 → 55.94 (-0.04%); cpu: 13.54 → 14.39 (6.28%); memoryBytes: 1046201000.00 → 1069171656.00 (2.20%); peakMemoryBytes: 1062372008.00 → 1081721680.00 (1.82%) |
| waveform | 55.91 | — | 105.71 | 1586.92 | 1625.17 | Full operator | memoryBytes: 1619133216.00 → 1664009112.00 (2.77%); peakMemoryBytes: 1649345312.00 → 1704117144.00 (3.32%) |
| video-laser | 48.52 | — | 89.66 | 1697.25 | 1755.19 | Full operator | memoryBytes: 1715848184.00 → 1779696728.00 (3.72%); peakMemoryBytes: 1799324688.00 → 1840448672.00 (2.29%) |
| contours | 48.02 | — | 79.26 | 1692.24 | 1770.80 | Full operator | memoryBytes: 1704117288.00 → 1774437560.00 (4.13%); peakMemoryBytes: 1772438640.00 → 1856816408.00 (4.76%) |
| laser-output | 55.91 | — | 41.55 | 1592.38 | 1642.58 | GPU preview; Helios unavailable | cpu: 39.89 → 41.55 (4.19%); memoryBytes: 1612187096.00 → 1669727872.00 (3.57%) |
| text-in | 55.97 | — | 13.43 | 1013.66 | 1369.80 | Full operator | fps: 56.83 → 55.97 (-1.53%); memoryBytes: 1018119064.00 → 1062896728.00 (4.40%); peakMemoryBytes: 1342555128.00 → 1436337312.00 (6.99%) |
| speech-to-text | 55.92 | — | 19.29 | 1502.64 | 1569.85 | Full operator | fps: 56.07 → 55.92 (-0.27%); cpu: 17.36 → 19.29 (11.10%); memoryBytes: 1535953064.00 → 1575635232.00 (2.58%); peakMemoryBytes: 1622345896.00 → 1646102816.00 (1.46%) |
| prompt-shaper | 55.93 | — | 15.37 | 1115.00 | 1146.25 | Full operator | fps: 56.85 → 55.93 (-1.62%); cpu: 13.59 → 15.37 (13.11%); memoryBytes: 1147437952.00 → 1169163352.00 (1.89%); peakMemoryBytes: 1170703232.00 → 1201931352.00 (2.67%) |
| stream-diffusion | 53.98 | — | 89.97 | 5622.88 | 5694.49 | Full operator | memoryBytes: 5863197800.00 → 5896015144.00 (0.56%); peakMemoryBytes: 5927750856.00 → 5971103064.00 (0.73%) |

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
