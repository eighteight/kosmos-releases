# Kosmos 0.1.143: darwin/arm64 performance

Source commit: e61abff5cb63a915fd4c10972e6cfd7992dc5d59

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.142. Performance decreases: 58 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.143/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.98 | — | 76.16 | 1485.00 | 1558.77 | Full operator | cpu: 71.95 → 76.16 (5.84%) |
| media:picture | 58.95 | — | 37.86 | 1265.87 | 1397.64 | Full operator | fps: 58.96 → 58.95 (-0.03%); memoryBytes: 1315339408.00 → 1327365192.00 (0.91%); peakMemoryBytes: 1365818560.00 → 1465531416.00 (7.30%) |
| media:audio | 57.99 | — | 72.42 | 1006.09 | 1266.27 | Full operator | fps: 57.99 → 57.99 (-0.00%); cpu: 71.78 → 72.42 (0.89%) |
| shader | 27.97 | — | 166.87 | 1572.80 | 1718.48 | Full operator | No decreases |
| granular | 49.31 | — | 88.08 | 1641.83 | 1701.44 | Full operator | fps: 49.97 → 49.31 (-1.32%); cpu: 81.97 → 88.08 (7.45%) |
| motion-blur | 49.94 | — | 88.76 | 1550.25 | 1600.70 | Full operator | fps: 49.97 → 49.94 (-0.06%); cpu: 81.10 → 88.76 (9.45%) |
| gaussian-blur | 49.09 | — | 162.74 | 1623.63 | 1668.03 | Full operator | fps: 49.38 → 49.09 (-0.58%); cpu: 149.21 → 162.74 (9.06%) |
| slit-scan | 49.95 | — | 87.77 | 1503.36 | 1561.03 | Full operator | fps: 49.98 → 49.95 (-0.06%); cpu: 86.84 → 87.77 (1.07%) |
| feedback | 49.17 | — | 92.71 | 1486.19 | 1538.83 | Full operator | fps: 49.93 → 49.17 (-1.53%); cpu: 83.88 → 92.71 (10.53%) |
| levels | 50.00 | — | 86.80 | 1488.16 | 1531.16 | Full operator | No decreases |
| curves | 49.94 | — | 90.86 | 1495.78 | 1522.86 | Full operator | cpu: 88.79 → 90.86 (2.33%); memoryBytes: 1562247440.00 → 1568440448.00 (0.40%) |
| hue-saturation | 49.92 | — | 91.63 | 1444.83 | 1479.69 | Full operator | fps: 49.94 → 49.92 (-0.04%); cpu: 85.60 → 91.63 (7.05%) |
| slow-motion | 49.67 | — | 92.73 | 1951.25 | 1995.14 | Full operator | fps: 50.00 → 49.67 (-0.66%); cpu: 89.19 → 92.73 (3.98%) |
| video-input | 57.00 | 25.15 | 260.25 | 1781.25 | 1808.89 | Full operator | fps: 57.92 → 57.00 (-1.59%); captureFps: 30.16 → 25.15 (-16.60%) |
| audio-input | 58.93 | — | 41.73 | 1583.67 | 1644.67 | Full operator | fps: 58.95 → 58.93 (-0.04%); cpu: 39.00 → 41.73 (6.98%) |
| audio-output | 58.96 | — | 67.35 | 1610.05 | 1661.25 | Full operator | fps: 58.97 → 58.96 (-0.00%); cpu: 66.40 → 67.35 (1.43%) |
| display | 53.99 | — | 63.40 | 1616.63 | 1696.14 | Full operator | fps: 56.91 → 53.99 (-5.13%); cpu: 62.35 → 63.40 (1.69%); peakMemoryBytes: 1740243840.00 → 1778533104.00 (2.20%) |
| texture-share | 53.94 | — | 56.43 | 1543.27 | 1580.67 | Full operator | fps: 55.61 → 53.94 (-3.00%); cpu: 50.72 → 56.43 (11.24%) |
| key-trigger | 55.99 | — | 17.36 | 1152.27 | 1325.99 | Full operator | fps: 58.00 → 55.99 (-3.46%); memoryBytes: 1076347560.00 → 1208238808.00 (12.25%) |
| osc-in | 55.93 | — | 14.35 | 1000.78 | 1007.55 | Full operator | fps: 57.97 → 55.93 (-3.52%); memoryBytes: 1047724688.00 → 1049395904.00 (0.16%) |
| osc-out | 55.92 | — | 8.62 | 984.95 | 1003.55 | Full operator | fps: 57.94 → 55.92 (-3.48%) |
| table | 55.98 | — | 12.47 | 987.36 | 999.00 | Full operator | fps: 57.98 → 55.98 (-3.45%); cpu: 12.44 → 12.47 (0.19%) |
| text | 53.98 | — | 56.34 | 1498.99 | 1551.36 | Full operator | fps: 56.93 → 53.98 (-5.19%); cpu: 54.06 → 56.34 (4.22%); memoryBytes: 1564705544.00 → 1571799792.00 (0.45%); peakMemoryBytes: 1614725992.00 → 1626719008.00 (0.74%) |
| value | 56.93 | — | 14.41 | 1059.56 | 1252.91 | Full operator | fps: 57.99 → 56.93 (-1.83%) |
| value-curve | 57.98 | — | 13.45 | 1057.27 | 1065.00 | Full operator | fps: 58.01 → 57.98 (-0.05%) |
| number-text | 57.96 | — | 13.51 | 1029.34 | 1037.49 | Full operator | fps: 57.99 → 57.96 (-0.04%) |
| comparator | 57.97 | — | 14.34 | 1025.25 | 1043.44 | Full operator | cpu: 13.38 → 14.34 (7.16%) |
| waveform | 58.94 | — | 51.61 | 1412.45 | 1467.63 | Full operator | fps: 58.99 → 58.94 (-0.08%); cpu: 51.59 → 51.61 (0.03%); peakMemoryBytes: 1525318384.00 → 1538917128.00 (0.89%) |
| video-laser | 49.94 | — | 101.97 | 1633.91 | 1690.94 | Full operator | No decreases |
| contours | 49.95 | — | 84.95 | 1588.67 | 1658.22 | Full operator | fps: 49.97 → 49.95 (-0.04%) |
| laser-output | 57.95 | — | 43.36 | 1536.69 | 1571.69 | GPU preview; Helios unavailable | fps: 57.97 → 57.95 (-0.03%) |
| text-in | 57.97 | — | 13.46 | 1158.31 | 1320.25 | Full operator | fps: 57.99 → 57.97 (-0.03%); cpu: 12.53 → 13.46 (7.41%); peakMemoryBytes: 1349305264.00 → 1384383480.00 (2.60%) |
| speech-to-text | 57.95 | — | 28.77 | 1744.27 | 1760.69 | Full operator | cpu: 28.77 → 28.77 (0.02%) |
| prompt-shaper | 57.99 | — | 14.44 | 1013.50 | 1160.67 | Full operator | No decreases |
| stream-diffusion | 54.01 | — | 91.35 | 5555.41 | 5629.13 | Full operator | fps: 54.91 → 54.01 (-1.64%) |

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
