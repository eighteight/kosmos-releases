# Kosmos 0.1.110: darwin/arm64 performance

Source commit: f5d2f1913e748a0bb18d2534748d10dd716c2ed1

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.105. Performance decreases: 50 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.110/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.00 | — | 75.62 | 1294.89 | 1331.58 | Full operator | cpu: 72.08 → 75.62 (4.92%); memoryBytes: 1348385648.00 → 1357790328.00 (0.70%); peakMemoryBytes: 1375566728.00 → 1396259912.00 (1.50%) |
| media:picture | 58.95 | — | 38.53 | 1073.14 | 1186.08 | Full operator | memoryBytes: 1104574792.00 → 1125268072.00 (1.87%); peakMemoryBytes: 1189984584.00 → 1243691552.00 (4.51%) |
| media:audio | 58.92 | — | 65.60 | 1177.41 | 1255.03 | Full operator | memoryBytes: 1059978600.00 → 1234599488.00 (16.47%) |
| shader | 28.99 | — | 182.33 | 1499.23 | 1625.64 | Full operator | fps: 30.03 → 28.99 (-3.47%); cpu: 162.59 → 182.33 (12.14%); memoryBytes: 1563541008.00 → 1572060928.00 (0.54%) |
| granular | 49.96 | — | 88.47 | 1624.39 | 1656.97 | Full operator | cpu: 80.87 → 88.47 (9.40%); memoryBytes: 1598569904.00 → 1703296744.00 (6.55%); peakMemoryBytes: 1666104872.00 → 1737457432.00 (4.28%) |
| motion-blur | 49.95 | — | 84.56 | 1539.36 | 1601.09 | Full operator | cpu: 81.64 → 84.56 (3.58%); memoryBytes: 1510555152.00 → 1614134968.00 (6.86%); peakMemoryBytes: 1561198072.00 → 1678868392.00 (7.54%) |
| slow-motion | 49.97 | — | 85.45 | 2033.55 | 2057.48 | Full operator | cpu: 83.83 → 85.45 (1.93%); memoryBytes: 2021965256.00 → 2132328144.00 (5.46%); peakMemoryBytes: 2097020456.00 → 2157428432.00 (2.88%) |
| video-input | 58.49 | 30.08 | 206.42 | 1600.34 | 1655.98 | Full operator | fps: 58.87 → 58.49 (-0.65%); memoryBytes: 1583005536.00 → 1678082152.00 (6.01%); peakMemoryBytes: 1617887072.00 → 1736425624.00 (7.33%); captureFps: 30.16 → 30.08 (-0.24%) |
| audio-input | 58.92 | — | 37.85 | 1438.08 | 1532.84 | Full operator | fps: 58.92 → 58.92 (-0.01%); cpu: 33.85 → 37.85 (11.81%); memoryBytes: 1476378440.00 → 1507934264.00 (2.14%); peakMemoryBytes: 1542635312.00 → 1607303224.00 (4.19%) |
| audio-output | 58.88 | — | 74.72 | 1266.17 | 1306.55 | Full operator | cpu: 49.62 → 74.72 (50.60%) |
| display | 56.99 | — | 124.67 | 1377.41 | 1394.52 | Full operator | cpu: 55.49 → 124.67 (124.67%) |
| key-trigger | 57.97 | — | 7.65 | 726.27 | 956.19 | Full operator | fps: 58.85 → 57.97 (-1.49%) |
| osc-in | 57.96 | — | 5.78 | 708.95 | 722.19 | Full operator | fps: 57.97 → 57.96 (-0.02%) |
| osc-out | 57.98 | — | 7.70 | 717.97 | 732.52 | Full operator | fps: 58.07 → 57.98 (-0.15%) |
| table | 57.95 | — | 5.75 | 707.75 | 726.53 | Full operator | fps: 58.84 → 57.95 (-1.52%) |
| text | 52.94 | — | 113.43 | 1128.70 | 1221.84 | Full operator | fps: 55.94 → 52.94 (-5.37%); cpu: 51.54 → 113.43 (120.09%) |
| value | 57.98 | — | 5.75 | 787.22 | 988.27 | Full operator | fps: 58.01 → 57.98 (-0.06%) |
| value-curve | 57.97 | — | 5.79 | 903.41 | 918.64 | Full operator | fps: 58.81 → 57.97 (-1.43%) |
| number-text | 57.95 | — | 4.82 | 771.91 | 786.56 | Full operator | fps: 57.99 → 57.95 (-0.06%) |
| comparator | 57.97 | — | 4.82 | 772.52 | 789.19 | Full operator | fps: 58.83 → 57.97 (-1.45%) |
| waveform | 57.94 | — | 73.59 | 1127.94 | 1225.11 | Full operator | fps: 58.98 → 57.94 (-1.75%); cpu: 49.53 → 73.59 (48.57%) |
| video-laser | 47.98 | — | 162.23 | 1355.13 | 1411.09 | Full operator | fps: 50.98 → 47.98 (-5.90%); cpu: 90.68 → 162.23 (78.91%) |
| contours | 48.95 | — | 147.72 | 1356.58 | 1433.56 | Full operator | cpu: 74.02 → 147.72 (99.57%) |
| laser-output | 55.96 | — | 83.37 | 1277.69 | 1366.06 | GPU preview; Helios unavailable | fps: 55.99 → 55.96 (-0.06%); cpu: 41.73 → 83.37 (99.79%) |
| text-in | 57.96 | — | 4.82 | 822.72 | 1022.70 | Full operator | peakMemoryBytes: 1027981320.00 → 1072382248.00 (4.32%) |
| speech-to-text | 57.95 | — | 8.67 | 1292.39 | 1305.91 | Full operator | fps: 57.99 → 57.95 (-0.06%) |
| prompt-shaper | 57.96 | — | 5.77 | 848.11 | 863.80 | Full operator | fps: 57.99 → 57.96 (-0.05%) |
| stream-diffusion | 51.92 | — | 160.94 | 5490.83 | 5507.61 | Full operator | fps: 54.81 → 51.92 (-5.26%); cpu: 90.66 → 160.94 (77.53%) |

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
