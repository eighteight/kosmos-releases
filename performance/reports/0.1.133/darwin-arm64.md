# Kosmos 0.1.133: darwin/arm64 performance

Source commit: 4c248ee4917ee7e0ca0768c089cb82788ae12f89

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.131.

Overall medians across 31 operators: FPS 55.96, CPU 54.65%, memory 1495.88 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.133/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.03 | — | 70.17 | 1513.31 | — | Full operator | FPS: 56.91 → 56.03 (-1.55%); CPU %: 68.97 → 70.17 (1.74%); memory MiB: 1493.31 → 1513.31 (1.34%) |
| media:picture | 58.93 | — | 36.63 | 1244.41 | — | Full operator | memory MiB: 1233.03 → 1244.41 (0.92%) |
| media:audio | 58.00 | — | 71.47 | 1083.52 | — | Full operator | CPU %: 70.75 → 71.47 (1.01%) |
| shader | 27.95 | — | 172.47 | 1605.16 | — | Full operator | FPS: 29.00 → 27.95 (-3.60%); CPU %: 166.43 → 172.47 (3.63%); memory MiB: 1514.08 → 1605.16 (6.02%) |
| granular | 49.96 | — | 86.23 | 1635.69 | — | Full operator | FPS: 49.96 → 49.96 (-0.00%); CPU %: 81.69 → 86.23 (5.55%) |
| motion-blur | 49.95 | — | 81.71 | 1556.94 | — | Full operator | FPS: 50.88 → 49.95 (-1.83%); CPU %: 79.77 → 81.71 (2.43%) |
| slit-scan | 49.96 | — | 87.07 | 1495.88 | — | Full operator | FPS: 49.98 → 49.96 (-0.04%) |
| feedback | 49.93 | — | 83.28 | 1550.00 | — | Full operator | FPS: 49.99 → 49.93 (-0.13%); CPU %: 82.59 → 83.28 (0.84%); memory MiB: 1514.75 → 1550.00 (2.33%) |
| slow-motion | 49.91 | — | 87.16 | 1994.45 | — | Full operator | FPS: 50.09 → 49.91 (-0.35%); memory MiB: 1956.25 → 1994.45 (1.95%) |
| video-input | 57.99 | 16.63 | 173.26 | 1618.49 | — | Full operator | FPS: 57.99 → 57.99 (-0.01%) |
| audio-input | 58.00 | — | 42.65 | 1535.61 | — | Full operator | FPS: 58.93 → 58.00 (-1.58%); memory MiB: 1513.78 → 1535.61 (1.44%) |
| audio-output | 56.93 | — | 57.66 | 1480.66 | — | Full operator | FPS: 57.97 → 56.93 (-1.80%); CPU %: 56.24 → 57.66 (2.52%); memory MiB: 1444.86 → 1480.66 (2.48%) |
| display | 54.91 | — | 59.70 | 1586.91 | — | Full operator | FPS: 57.93 → 54.91 (-5.21%); CPU %: 58.82 → 59.70 (1.50%); memory MiB: 1572.33 → 1586.91 (0.93%) |
| texture-share | 54.31 | — | 51.81 | 1550.52 | — | Full operator | FPS: 54.84 → 54.31 (-0.97%); CPU %: 50.23 → 51.81 (3.15%); memory MiB: 1545.86 → 1550.52 (0.30%) |
| key-trigger | 56.91 | — | 14.63 | 1005.89 | — | Full operator | memory MiB: 959.78 → 1005.89 (4.80%) |
| osc-in | 56.85 | — | 13.51 | 971.83 | — | Full operator | CPU %: 13.39 → 13.51 (0.89%); memory MiB: 961.98 → 971.83 (1.02%) |
| osc-out | 55.97 | — | 8.71 | 960.66 | — | Full operator | CPU %: 7.67 → 8.71 (13.63%); memory MiB: 951.39 → 960.66 (0.97%) |
| table | 56.80 | — | 11.62 | 957.66 | — | Full operator | CPU %: 11.61 → 11.62 (0.11%); memory MiB: 953.36 → 957.66 (0.45%) |
| text | 54.88 | — | 54.65 | 1438.75 | — | Full operator | FPS: 55.53 → 54.88 (-1.16%); CPU %: 52.40 → 54.65 (4.30%) |
| value | 55.98 | — | 11.62 | 972.61 | — | Full operator | memory MiB: 966.00 → 972.61 (0.68%) |
| value-curve | 56.80 | — | 13.57 | 1022.77 | — | Full operator | FPS: 58.03 → 56.80 (-2.12%); memory MiB: 1015.39 → 1022.77 (0.73%) |
| number-text | 55.93 | — | 15.43 | 992.19 | — | Full operator | FPS: 58.00 → 55.93 (-3.58%); CPU %: 14.27 → 15.43 (8.12%); memory MiB: 977.77 → 992.19 (1.48%) |
| comparator | 55.96 | — | 13.54 | 997.74 | — | Full operator | FPS: 57.95 → 55.96 (-3.43%); CPU %: 13.35 → 13.54 (1.46%); memory MiB: 992.78 → 997.74 (0.50%) |
| waveform | 55.90 | — | 110.50 | 1544.13 | — | Full operator | FPS: 57.93 → 55.90 (-3.50%); CPU %: 108.69 → 110.50 (1.67%) |
| video-laser | 47.27 | — | 97.67 | 1636.36 | — | Full operator | FPS: 49.99 → 47.27 (-5.45%); CPU %: 97.12 → 97.67 (0.57%) |
| contours | 48.00 | — | 80.36 | 1625.17 | — | Full operator | FPS: 49.99 → 48.00 (-3.99%); CPU %: 79.21 → 80.36 (1.45%) |
| laser-output | 55.90 | — | 39.89 | 1537.50 | — | GPU preview; Helios unavailable | FPS: 57.95 → 55.90 (-3.54%); CPU %: 38.62 → 39.89 (3.27%) |
| text-in | 56.83 | — | 13.52 | 970.95 | — | Full operator | FPS: 57.97 → 56.83 (-1.97%); CPU %: 12.46 → 13.52 (8.51%) |
| speech-to-text | 56.07 | — | 17.36 | 1464.80 | — | Full operator | FPS: 57.99 → 56.07 (-3.31%) |
| prompt-shaper | 56.85 | — | 13.59 | 1094.28 | — | Full operator | FPS: 57.97 → 56.85 (-1.93%); CPU %: 13.50 → 13.59 (0.65%) |
| stream-diffusion | 53.92 | — | 94.29 | 5591.58 | — | Full operator | FPS: 55.00 → 53.92 (-1.97%); CPU %: 92.89 → 94.29 (1.50%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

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
