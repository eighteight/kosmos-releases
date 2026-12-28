# Kosmos 0.1.145: darwin/arm64 performance

Source commit: 5855010877ad9f6037cf5858097a28a6af8376f6

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.143.

Overall medians across 35 operators: FPS 56.96, CPU 85.66%, memory 1362.74 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.145/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.90 | — | 68.31 | 1500.69 | — | Full operator | memory MiB: 1485.00 → 1500.69 (1.06%) |
| media:picture | 58.43 | — | 36.86 | 1280.95 | — | Full operator | FPS: 58.95 → 58.43 (-0.87%); memory MiB: 1265.87 → 1280.95 (1.19%) |
| media:audio | 57.97 | — | 71.29 | 1033.70 | — | Full operator | FPS: 57.99 → 57.97 (-0.03%); memory MiB: 1006.09 → 1033.70 (2.74%) |
| shader | 28.97 | — | 169.00 | 1576.31 | — | Full operator | CPU %: 166.87 → 169.00 (1.27%); memory MiB: 1572.80 → 1576.31 (0.22%) |
| granular | 49.99 | — | 85.94 | 1627.36 | — | Full operator | No measured decrease |
| motion-blur | 49.92 | — | 85.79 | 1542.75 | — | Full operator | FPS: 49.94 → 49.92 (-0.04%) |
| gaussian-blur | 49.02 | — | 153.15 | 1646.34 | — | Full operator | FPS: 49.09 → 49.02 (-0.15%); memory MiB: 1623.63 → 1646.34 (1.40%) |
| slit-scan | 49.96 | — | 85.66 | 1540.16 | — | Full operator | memory MiB: 1503.36 → 1540.16 (2.45%) |
| feedback | 49.94 | — | 90.58 | 1506.98 | — | Full operator | memory MiB: 1486.19 → 1506.98 (1.40%) |
| levels | 49.93 | — | 92.58 | 1510.16 | — | Full operator | FPS: 50.00 → 49.93 (-0.14%); CPU %: 86.80 → 92.58 (6.66%); memory MiB: 1488.16 → 1510.16 (1.48%) |
| curves | 49.96 | — | 89.68 | 1502.00 | — | Full operator | memory MiB: 1495.78 → 1502.00 (0.42%) |
| hue-saturation | 49.90 | — | 86.73 | 1439.81 | — | Full operator | FPS: 49.92 → 49.90 (-0.05%) |
| slow-motion | 50.00 | — | 91.95 | 1984.88 | — | Full operator | memory MiB: 1951.25 → 1984.88 (1.72%) |
| video-input | 57.98 | 30.14 | 269.62 | 1791.67 | — | Full operator | CPU %: 260.25 → 269.62 (3.60%); memory MiB: 1781.25 → 1791.67 (0.59%) |
| audio-input | 58.02 | — | 45.71 | 1564.19 | — | Full operator | FPS: 58.93 → 58.02 (-1.54%); CPU %: 41.73 → 45.71 (9.54%) |
| audio-output | 58.94 | — | 69.07 | 1543.41 | — | Full operator | FPS: 58.96 → 58.94 (-0.05%); CPU %: 67.35 → 69.07 (2.55%) |
| display | 57.94 | — | 60.33 | 1639.77 | — | Full operator | memory MiB: 1616.63 → 1639.77 (1.43%) |
| texture-share | 50.94 | — | 97.32 | 1306.81 | — | Full operator | FPS: 53.94 → 50.94 (-5.57%); CPU %: 56.43 → 97.32 (72.48%) |
| key-trigger | 58.00 | — | 9.53 | 976.69 | — | Full operator | No measured decrease |
| osc-in | 57.95 | — | 6.72 | 821.66 | — | Full operator | No measured decrease |
| osc-out | 57.95 | — | 9.54 | 829.30 | — | Full operator | CPU %: 8.62 → 9.54 (10.68%) |
| table | 57.98 | — | 5.72 | 828.49 | — | Full operator | No measured decrease |
| text | 50.91 | — | 94.66 | 1249.36 | — | Full operator | FPS: 53.98 → 50.91 (-5.69%); CPU %: 56.34 → 94.66 (68.01%) |
| value | 57.95 | — | 5.76 | 817.22 | — | Full operator | No measured decrease |
| value-curve | 57.98 | — | 7.69 | 967.49 | — | Full operator | FPS: 57.98 → 57.98 (-0.00%) |
| number-text | 57.98 | — | 4.80 | 823.84 | — | Full operator | No measured decrease |
| comparator | 57.96 | — | 5.73 | 829.86 | — | Full operator | FPS: 57.97 → 57.96 (-0.01%) |
| waveform | 56.96 | — | 86.09 | 1295.14 | — | Full operator | FPS: 58.94 → 56.96 (-3.37%); CPU %: 51.61 → 86.09 (66.81%) |
| video-laser | 43.96 | — | 137.85 | 1352.38 | — | Full operator | FPS: 49.94 → 43.96 (-11.96%); CPU %: 101.97 → 137.85 (35.18%) |
| contours | 41.98 | — | 129.73 | 1331.56 | — | Full operator | FPS: 49.95 → 41.98 (-15.96%); CPU %: 84.95 → 129.73 (52.72%) |
| laser-output | 55.87 | — | 86.26 | 1362.74 | — | GPU preview; Helios unavailable | FPS: 57.95 → 55.87 (-3.59%); CPU %: 43.36 → 86.26 (98.92%) |
| text-in | 57.96 | — | 6.69 | 844.39 | — | Full operator | FPS: 57.97 → 57.96 (-0.03%) |
| speech-to-text | 57.92 | — | 43.85 | 1483.53 | — | Full operator | FPS: 57.95 → 57.92 (-0.06%); CPU %: 28.77 → 43.85 (52.41%) |
| prompt-shaper | 57.99 | — | 5.77 | 829.31 | — | Full operator | No measured decrease |
| stream-diffusion | 47.96 | — | 134.09 | 5269.71 | — | Full operator | FPS: 54.01 → 47.96 (-11.21%); CPU %: 91.35 → 134.09 (46.79%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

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
