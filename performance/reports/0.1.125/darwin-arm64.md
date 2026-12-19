# Kosmos 0.1.125: darwin/arm64 performance

Source commit: ce725d32c3294562ceb436567b0727da71731406

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.123. Performance decreases: 71 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.125/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 53.99 | — | 72.81 | 1496.75 | 1546.33 | Full operator | fps: 56.43 → 53.99 (-4.32%); cpu: 68.69 → 72.81 (6.00%) |
| media:picture | 55.91 | — | 38.65 | 1254.34 | 1360.59 | Full operator | fps: 57.99 → 55.91 (-3.59%); cpu: 36.80 → 38.65 (5.03%); memoryBytes: 1305049632.00 → 1315273152.00 (0.78%); peakMemoryBytes: 1424194080.00 → 1426684232.00 (0.17%) |
| media:audio | 55.88 | — | 73.51 | 1123.98 | 1240.00 | Full operator | fps: 57.98 → 55.88 (-3.63%); cpu: 72.73 → 73.51 (1.08%) |
| shader | 18.97 | — | 202.68 | 1586.73 | 1792.45 | Full operator | fps: 20.09 → 18.97 (-5.58%); cpu: 195.64 → 202.68 (3.60%); memoryBytes: 1650900592.00 → 1663811160.00 (0.78%); peakMemoryBytes: 1782660864.00 → 1879523672.00 (5.43%) |
| granular | 47.97 | — | 88.83 | 1651.75 | 1693.61 | Full operator | fps: 49.56 → 47.97 (-3.22%); cpu: 88.55 → 88.83 (0.32%) |
| motion-blur | 47.91 | — | 86.31 | 1520.28 | 1557.28 | Full operator | fps: 48.95 → 47.91 (-2.12%) |
| slow-motion | 43.90 | — | 99.77 | 2009.81 | 2122.84 | Full operator | fps: 48.93 → 43.90 (-10.27%); cpu: 92.11 → 99.77 (8.31%) |
| video-input | 52.03 | 16.45 | 195.01 | 1597.87 | 1636.64 | Full operator | fps: 53.96 → 52.03 (-3.58%); captureFps: 29.99 → 16.45 (-45.15%) |
| audio-input | 55.96 | — | 40.47 | 1491.59 | 1515.47 | Full operator | fps: 58.91 → 55.96 (-5.00%) |
| audio-output | 55.99 | — | 50.51 | 1481.95 | 1513.55 | Full operator | fps: 58.91 → 55.99 (-4.95%); memoryBytes: 1549172720.00 → 1553940200.00 (0.31%); peakMemoryBytes: 1585692656.00 → 1587068648.00 (0.09%) |
| display | 53.94 | — | 56.16 | 1619.00 | 1653.12 | Full operator | fps: 56.94 → 53.94 (-5.27%); memoryBytes: 1694187480.00 → 1697644384.00 (0.20%); peakMemoryBytes: 1719648264.00 → 1733427040.00 (0.80%) |
| texture-share | 53.97 | — | 49.67 | 1543.72 | 1582.42 | Full operator | fps: 56.02 → 53.97 (-3.65%); cpu: 47.47 → 49.67 (4.65%); memoryBytes: 1615872056.00 → 1618706272.00 (0.18%); peakMemoryBytes: 1647247416.00 → 1659289488.00 (0.73%) |
| key-trigger | 55.99 | — | 14.33 | 936.27 | 1335.25 | Full operator | fps: 58.93 → 55.99 (-4.98%); cpu: 14.30 → 14.33 (0.22%) |
| osc-in | 55.96 | — | 13.42 | 930.69 | 968.48 | Full operator | fps: 57.88 → 55.96 (-3.31%); cpu: 13.36 → 13.42 (0.46%) |
| osc-out | 55.94 | — | 8.56 | 918.48 | 934.89 | Full operator | cpu: 7.61 → 8.56 (12.42%) |
| table | 55.89 | — | 11.54 | 930.73 | 938.97 | Full operator | fps: 55.94 → 55.89 (-0.09%); cpu: 11.51 → 11.54 (0.31%) |
| text | 54.92 | — | 52.31 | 1418.83 | 1465.11 | Full operator | fps: 54.99 → 54.92 (-0.14%); cpu: 50.46 → 52.31 (3.67%) |
| value | 56.77 | — | 11.45 | 945.20 | 1215.09 | Full operator | No decreases |
| value-curve | 55.98 | — | 13.38 | 987.53 | 1005.30 | Full operator | fps: 56.00 → 55.98 (-0.02%) |
| number-text | 55.93 | — | 13.38 | 968.66 | 1056.16 | Full operator | fps: 55.97 → 55.93 (-0.07%); cpu: 13.37 → 13.38 (0.11%); peakMemoryBytes: 1074692008.00 → 1107459816.00 (3.05%) |
| comparator | 55.99 | — | 12.45 | 964.97 | 1042.55 | Full operator | No decreases |
| waveform | 54.87 | — | 136.32 | 1662.73 | 1738.45 | Full operator | fps: 55.99 → 54.87 (-2.00%); cpu: 47.50 → 136.32 (186.98%); memoryBytes: 1393868760.00 → 1743503200.00 (25.08%); peakMemoryBytes: 1426800600.00 → 1822900136.00 (27.76%) |
| video-laser | 35.95 | — | 139.85 | 1687.36 | 1733.78 | Full operator | fps: 44.18 → 35.95 (-18.64%); cpu: 106.18 → 139.85 (31.71%); memoryBytes: 1702789272.00 → 1769324672.00 (3.91%); peakMemoryBytes: 1728299160.00 → 1818001560.00 (5.19%) |
| contours | 40.95 | — | 96.52 | 1626.31 | 1687.81 | Full operator | fps: 40.98 → 40.95 (-0.05%); memoryBytes: 1397637296.00 → 1705312432.00 (22.01%); peakMemoryBytes: 1483309256.00 → 1769799904.00 (19.31%) |
| laser-output | 55.91 | — | 41.53 | 1548.98 | 1589.00 | GPU preview; Helios unavailable | memoryBytes: 1441235552.00 → 1624228472.00 (12.70%); peakMemoryBytes: 1458078304.00 → 1666187920.00 (14.27%) |
| text-in | 55.99 | — | 13.40 | 993.95 | 1319.67 | Full operator | fps: 58.93 → 55.99 (-4.99%); cpu: 6.72 → 13.40 (99.37%); memoryBytes: 897908888.00 → 1042235448.00 (16.07%); peakMemoryBytes: 1129152664.00 → 1383776432.00 (22.55%) |
| speech-to-text | 55.95 | — | 16.29 | 1472.42 | 1556.33 | Full operator | fps: 57.98 → 55.95 (-3.50%); cpu: 10.52 → 16.29 (54.79%); memoryBytes: 1385612520.00 → 1543947520.00 (11.43%); peakMemoryBytes: 1400472808.00 → 1631929600.00 (16.53%) |
| prompt-shaper | 55.96 | — | 12.56 | 1006.81 | 1082.17 | Full operator | fps: 57.97 → 55.96 (-3.46%); cpu: 5.75 → 12.56 (118.59%); memoryBytes: 917897272.00 → 1055719480.00 (15.01%); peakMemoryBytes: 934002768.00 → 1134739512.00 (21.49%) |
| stream-diffusion | 33.97 | — | 158.75 | 5659.97 | 5724.52 | Full operator | fps: 37.85 → 33.97 (-10.23%); memoryBytes: 5736122608.00 → 5934909704.00 (3.47%); peakMemoryBytes: 5763926304.00 → 6002592056.00 (4.14%) |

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
