# Kosmos 0.1.114: darwin/arm64 performance

Source commit: 1495c10da002e7b22658e6d66402c635f4cfd3f0

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.110.

Overall medians across 28 operators: FPS 57.86, CPU 58.32%, memory 1279.49 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.114/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.98 | — | 68.79 | 1488.03 | — | Full operator | FPS: 56.00 → 55.98 (-0.03%); memory MiB: 1294.89 → 1488.03 (14.92%) |
| media:picture | 58.95 | — | 38.74 | 1254.61 | — | Full operator | FPS: 58.95 → 58.95 (-0.01%); CPU %: 38.53 → 38.74 (0.54%); memory MiB: 1073.14 → 1254.61 (16.91%) |
| media:audio | 57.94 | — | 69.77 | 998.66 | — | Full operator | FPS: 58.92 → 57.94 (-1.67%); CPU %: 65.60 → 69.77 (6.36%) |
| shader | 27.97 | — | 166.34 | 1616.17 | — | Full operator | FPS: 28.99 → 27.97 (-3.50%); memory MiB: 1499.23 → 1616.17 (7.80%) |
| granular | 49.96 | — | 84.80 | 1664.33 | — | Full operator | memory MiB: 1624.39 → 1664.33 (2.46%) |
| motion-blur | 49.95 | — | 85.10 | 1539.47 | — | Full operator | FPS: 49.95 → 49.95 (-0.01%); CPU %: 84.56 → 85.10 (0.65%); memory MiB: 1539.36 → 1539.47 (0.01%) |
| slow-motion | 49.93 | — | 93.08 | 2005.69 | — | Full operator | FPS: 49.97 → 49.93 (-0.09%); CPU %: 85.45 → 93.08 (8.93%) |
| video-input | 58.30 | 16.51 | 172.20 | 1630.56 | — | Full operator | FPS: 58.49 → 58.30 (-0.31%); memory MiB: 1600.34 → 1630.56 (1.89%) |
| audio-input | 57.80 | — | 41.90 | 1530.86 | — | Full operator | FPS: 58.92 → 57.80 (-1.91%); CPU %: 37.85 → 41.90 (10.70%); memory MiB: 1438.08 → 1530.86 (6.45%) |
| audio-output | 55.98 | — | 57.32 | 1464.27 | — | Full operator | FPS: 58.88 → 55.98 (-4.93%); memory MiB: 1266.17 → 1464.27 (15.65%) |
| display | 53.95 | — | 59.33 | 1632.64 | — | Full operator | FPS: 56.99 → 53.95 (-5.33%); memory MiB: 1377.41 → 1632.64 (18.53%) |
| key-trigger | 55.93 | — | 13.42 | 1113.09 | — | Full operator | FPS: 57.97 → 55.93 (-3.51%); CPU %: 7.65 → 13.42 (75.53%); memory MiB: 726.27 → 1113.09 (53.26%) |
| osc-in | 57.92 | — | 10.65 | 810.86 | — | Full operator | FPS: 57.96 → 57.92 (-0.07%); CPU %: 5.78 → 10.65 (84.39%); memory MiB: 708.95 → 810.86 (14.37%) |
| osc-out | 57.94 | — | 7.70 | 791.44 | — | Full operator | FPS: 57.98 → 57.94 (-0.07%); memory MiB: 717.97 → 791.44 (10.23%) |
| table | 58.01 | — | 5.71 | 797.11 | — | Full operator | memory MiB: 707.75 → 797.11 (12.63%) |
| text | 50.96 | — | 116.44 | 1179.64 | — | Full operator | FPS: 52.94 → 50.96 (-3.73%); CPU %: 113.43 → 116.44 (2.65%); memory MiB: 1128.70 → 1179.64 (4.51%) |
| value | 57.96 | — | 5.73 | 834.72 | — | Full operator | FPS: 57.98 → 57.96 (-0.02%); memory MiB: 787.22 → 834.72 (6.03%) |
| value-curve | 57.99 | — | 6.68 | 970.19 | — | Full operator | CPU %: 5.79 → 6.68 (15.27%); memory MiB: 903.41 → 970.19 (7.39%) |
| number-text | 57.99 | — | 5.73 | 851.58 | — | Full operator | CPU %: 4.82 → 5.73 (18.87%); memory MiB: 771.91 → 851.58 (10.32%) |
| comparator | 57.94 | — | 5.72 | 856.66 | — | Full operator | FPS: 57.97 → 57.94 (-0.06%); CPU %: 4.82 → 5.72 (18.76%); memory MiB: 772.52 → 856.66 (10.89%) |
| waveform | 57.94 | — | 75.23 | 1217.89 | — | Full operator | FPS: 57.94 → 57.94 (-0.02%); CPU %: 73.59 → 75.23 (2.23%); memory MiB: 1127.94 → 1217.89 (7.97%) |
| video-laser | 48.96 | — | 174.24 | 1463.73 | — | Full operator | CPU %: 162.23 → 174.24 (7.40%); memory MiB: 1355.13 → 1463.73 (8.01%) |
| contours | 47.01 | — | 152.96 | 1418.91 | — | Full operator | FPS: 48.95 → 47.01 (-3.97%); CPU %: 147.72 → 152.96 (3.54%); memory MiB: 1356.58 → 1418.91 (4.59%) |
| laser-output | 56.33 | — | 88.73 | 1304.38 | — | GPU preview; Helios unavailable | CPU %: 83.37 → 88.73 (6.43%); memory MiB: 1277.69 → 1304.38 (2.09%) |
| text-in | 57.97 | — | 5.73 | 869.52 | — | Full operator | CPU %: 4.82 → 5.73 (19.02%); memory MiB: 822.72 → 869.52 (5.69%) |
| speech-to-text | 57.96 | — | 11.43 | 1338.88 | — | Full operator | CPU %: 8.67 → 11.43 (31.76%); memory MiB: 1292.39 → 1338.88 (3.60%) |
| prompt-shaper | 57.96 | — | 5.75 | 887.80 | — | Full operator | FPS: 57.96 → 57.96 (-0.01%); memory MiB: 848.11 → 887.80 (4.68%) |
| stream-diffusion | 53.92 | — | 174.53 | 5571.35 | — | Full operator | CPU %: 160.94 → 174.53 (8.44%); memory MiB: 5490.83 → 5571.35 (1.47%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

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
