# Kosmos 0.1.158: darwin/arm64 performance

Source commit: eb4a3bb76703d56ae8c6784e5db305649bd84006

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.155. Performance decreases: 59 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.158/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.93 | — | 68.05 | 1351.87 | 1404.14 | Full operator | memoryBytes: 1399078920.00 → 1417543592.00 (1.32%); peakMemoryBytes: 1472102432.00 → 1472348048.00 (0.02%) |
| media:picture | 58.00 | — | 17.20 | 1006.48 | 1173.06 | Full operator | cpu: 8.66 → 17.20 (98.58%); memoryBytes: 871251136.00 → 1055374528.00 (21.13%) |
| media:audio | 57.98 | — | 70.80 | 974.08 | 1055.42 | Full operator | fps: 58.01 → 57.98 (-0.06%); memoryBytes: 1014530296.00 → 1021395072.00 (0.68%); peakMemoryBytes: 1078411512.00 → 1106690176.00 (2.62%) |
| shader | 58.93 | — | 49.76 | 1201.69 | 1533.72 | Full operator | fps: 58.94 → 58.93 (-0.01%); peakMemoryBytes: 1574273656.00 → 1608221160.00 (2.16%) |
| granular | 58.95 | — | 62.43 | 1529.74 | 1615.98 | Full operator | peakMemoryBytes: 1684652544.00 → 1694483040.00 (0.58%) |
| motion-blur | 59.94 | — | 112.58 | 1529.84 | 1630.05 | Full operator | No decreases |
| gaussian-blur | 58.93 | — | 62.75 | 1396.99 | 1449.84 | Full operator | fps: 58.96 → 58.93 (-0.06%); memoryBytes: 1453474496.00 → 1464845064.00 (0.78%) |
| slit-scan | 58.93 | — | 61.17 | 1339.88 | 1387.69 | Full operator | fps: 58.97 → 58.93 (-0.07%); memoryBytes: 1395720920.00 → 1404961568.00 (0.66%) |
| feedback | 58.84 | — | 62.63 | 1394.45 | 1468.44 | Full operator | fps: 58.98 → 58.84 (-0.24%); memoryBytes: 1444512520.00 → 1462190928.00 (1.22%) |
| levels | 58.96 | — | 64.50 | 1350.97 | 1457.47 | Full operator | fps: 58.97 → 58.96 (-0.03%); peakMemoryBytes: 1489306400.00 → 1528267576.00 (2.62%) |
| curves | 58.95 | — | 62.29 | 1378.13 | 1477.91 | Full operator | fps: 58.96 → 58.95 (-0.03%); peakMemoryBytes: 1537311520.00 → 1549697872.00 (0.81%) |
| hue-saturation | 57.97 | — | 51.77 | 1340.99 | 1385.08 | Full operator | fps: 58.95 → 57.97 (-1.67%) |
| slow-motion | 58.96 | — | 52.67 | 1890.91 | 1994.11 | Full operator | fps: 58.97 → 58.96 (-0.01%); memoryBytes: 1955218280.00 → 1982759880.00 (1.41%); peakMemoryBytes: 2038072168.00 → 2090976200.00 (2.60%) |
| video-input | 58.96 | 17.31 | 57.98 | 1507.06 | 1592.05 | Full operator | memoryBytes: 1580188832.00 → 1580270848.00 (0.01%); peakMemoryBytes: 1655571616.00 → 1669383424.00 (0.83%); captureFps: 29.86 → 17.31 (-42.04%) |
| audio-input | 58.92 | — | 43.42 | 1356.66 | 1371.10 | Full operator | cpu: 43.29 → 43.42 (0.31%) |
| audio-output | 58.96 | — | 57.53 | 1447.33 | 1468.97 | Full operator | memoryBytes: 1516340528.00 → 1517634936.00 (0.09%) |
| display | 58.90 | — | 34.87 | 1499.78 | 1586.67 | Full operator | cpu: 31.74 → 34.87 (9.88%) |
| texture-share | 57.99 | — | 21.96 | 1411.02 | 1460.78 | Full operator | No decreases |
| key-trigger | 58.00 | — | 14.25 | 898.94 | 1036.06 | Full operator | No decreases |
| osc-in | 58.02 | — | 14.34 | 919.22 | 940.33 | Full operator | No decreases |
| osc-out | 57.92 | — | 8.59 | 912.83 | 928.38 | Full operator | No decreases |
| table | 57.98 | — | 12.42 | 914.11 | 926.99 | Full operator | memoryBytes: 954107496.00 → 958514768.00 (0.46%) |
| text | 58.01 | — | 57.47 | 1425.08 | 1510.99 | Full operator | peakMemoryBytes: 1563969200.00 → 1584383640.00 (1.31%) |
| value | 58.94 | — | 13.35 | 949.16 | 1009.83 | Full operator | cpu: 12.41 → 13.35 (7.58%); memoryBytes: 980633312.00 → 995264200.00 (1.49%) |
| value-curve | 57.99 | — | 14.33 | 1004.36 | 1080.14 | Full operator | memoryBytes: 1051494136.00 → 1053148920.00 (0.16%); peakMemoryBytes: 1132414712.00 → 1132611320.00 (0.02%) |
| number-text | 57.96 | — | 14.32 | 977.06 | 991.70 | Full operator | cpu: 13.46 → 14.32 (6.42%); memoryBytes: 1024050960.00 → 1024526096.00 (0.05%) |
| comparator | 57.99 | — | 14.31 | 976.64 | 1051.52 | Full operator | cpu: 13.41 → 14.31 (6.67%) |
| waveform | 58.93 | — | 54.30 | 1318.38 | 1347.74 | Full operator | memoryBytes: 1377306432.00 → 1382418312.00 (0.37%); peakMemoryBytes: 1407125336.00 → 1413203824.00 (0.43%) |
| audio-analysis | 57.97 | — | 30.52 | 1065.14 | 1078.03 | Full operator | No decreases |
| video-laser | 55.96 | — | 44.34 | 1451.41 | 1489.02 | Full operator | fps: 56.88 → 55.96 (-1.61%); memoryBytes: 1464322072.00 → 1521911928.00 (3.93%); peakMemoryBytes: 1498351640.00 → 1561348216.00 (4.20%) |
| contours | 55.94 | — | 55.09 | 1492.25 | 1551.60 | Full operator | fps: 56.92 → 55.94 (-1.73%); memoryBytes: 1533511728.00 → 1564739728.00 (2.04%); peakMemoryBytes: 1620903984.00 → 1626966160.00 (0.37%) |
| vector-shapes | 55.93 | — | 47.22 | 1387.85 | 1454.94 | Full operator | fps: 56.02 → 55.93 (-0.16%); memoryBytes: 1443776728.00 → 1455261984.00 (0.80%); peakMemoryBytes: 1517750488.00 → 1525614880.00 (0.52%) |
| model-player | 55.90 | — | 30.67 | 1336.38 | 1500.96 | Full operator | fps: 55.94 → 55.90 (-0.08%); cpu: 29.56 → 30.67 (3.74%); peakMemoryBytes: 1557612784.00 → 1573865784.00 (1.04%) |
| wireframe | 55.94 | — | 47.93 | 1343.41 | 1395.38 | Full operator | No decreases |
| vector-transform | 55.95 | — | 45.70 | 1338.11 | 1414.94 | Full operator | fps: 55.96 → 55.95 (-0.01%); cpu: 45.07 → 45.70 (1.38%) |
| vector-image | 57.96 | — | 60.64 | 1489.58 | 1549.92 | Full operator | cpu: 58.88 → 60.64 (2.99%) |
| laser-output | 57.95 | — | 40.13 | 1393.32 | 1460.69 | GPU preview; Helios unavailable | No decreases |
| speech-to-text | 58.94 | — | 23.01 | 1761.22 | 1769.99 | Full operator | cpu: 22.02 → 23.01 (4.51%) |
| prompt-shaper | 57.95 | — | 16.22 | 1115.60 | 1158.91 | Full operator | memoryBytes: 1099745712.00 → 1169787384.00 (6.37%) |
| stream-diffusion | 58.97 | — | 54.47 | 5411.61 | 5498.43 | Full operator | cpu: 52.56 → 54.47 (3.64%) |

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
