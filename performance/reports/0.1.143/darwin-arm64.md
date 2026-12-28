# Kosmos 0.1.143: darwin/arm64 performance

Source commit: e61abff5cb63a915fd4c10972e6cfd7992dc5d59

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.142.

Overall medians across 35 operators: FPS 55.93, CPU 63.40%, memory 1495.78 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.143/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.98 | — | 76.16 | 1485.00 | — | Full operator | CPU %: 71.95 → 76.16 (5.84%) |
| media:picture | 58.95 | — | 37.86 | 1265.87 | — | Full operator | FPS: 58.96 → 58.95 (-0.03%); memory MiB: 1254.41 → 1265.87 (0.91%) |
| media:audio | 57.99 | — | 72.42 | 1006.09 | — | Full operator | FPS: 57.99 → 57.99 (-0.00%); CPU %: 71.78 → 72.42 (0.89%) |
| shader | 27.97 | — | 166.87 | 1572.80 | — | Full operator | No measured decrease |
| granular | 49.31 | — | 88.08 | 1641.83 | — | Full operator | FPS: 49.97 → 49.31 (-1.32%); CPU %: 81.97 → 88.08 (7.45%) |
| motion-blur | 49.94 | — | 88.76 | 1550.25 | — | Full operator | FPS: 49.97 → 49.94 (-0.06%); CPU %: 81.10 → 88.76 (9.45%) |
| gaussian-blur | 49.09 | — | 162.74 | 1623.63 | — | Full operator | FPS: 49.38 → 49.09 (-0.58%); CPU %: 149.21 → 162.74 (9.06%) |
| slit-scan | 49.95 | — | 87.77 | 1503.36 | — | Full operator | FPS: 49.98 → 49.95 (-0.06%); CPU %: 86.84 → 87.77 (1.07%) |
| feedback | 49.17 | — | 92.71 | 1486.19 | — | Full operator | FPS: 49.93 → 49.17 (-1.53%); CPU %: 83.88 → 92.71 (10.53%) |
| levels | 50.00 | — | 86.80 | 1488.16 | — | Full operator | No measured decrease |
| curves | 49.94 | — | 90.86 | 1495.78 | — | Full operator | CPU %: 88.79 → 90.86 (2.33%); memory MiB: 1489.88 → 1495.78 (0.40%) |
| hue-saturation | 49.92 | — | 91.63 | 1444.83 | — | Full operator | FPS: 49.94 → 49.92 (-0.04%); CPU %: 85.60 → 91.63 (7.05%) |
| slow-motion | 49.67 | — | 92.73 | 1951.25 | — | Full operator | FPS: 50.00 → 49.67 (-0.66%); CPU %: 89.19 → 92.73 (3.98%) |
| video-input | 57.00 | 25.15 | 260.25 | 1781.25 | — | Full operator | FPS: 57.92 → 57.00 (-1.59%) |
| audio-input | 58.93 | — | 41.73 | 1583.67 | — | Full operator | FPS: 58.95 → 58.93 (-0.04%); CPU %: 39.00 → 41.73 (6.98%) |
| audio-output | 58.96 | — | 67.35 | 1610.05 | — | Full operator | FPS: 58.97 → 58.96 (-0.00%); CPU %: 66.40 → 67.35 (1.43%) |
| display | 53.99 | — | 63.40 | 1616.63 | — | Full operator | FPS: 56.91 → 53.99 (-5.13%); CPU %: 62.35 → 63.40 (1.69%) |
| texture-share | 53.94 | — | 56.43 | 1543.27 | — | Full operator | FPS: 55.61 → 53.94 (-3.00%); CPU %: 50.72 → 56.43 (11.24%) |
| key-trigger | 55.99 | — | 17.36 | 1152.27 | — | Full operator | FPS: 58.00 → 55.99 (-3.46%); memory MiB: 1026.49 → 1152.27 (12.25%) |
| osc-in | 55.93 | — | 14.35 | 1000.78 | — | Full operator | FPS: 57.97 → 55.93 (-3.52%); memory MiB: 999.19 → 1000.78 (0.16%) |
| osc-out | 55.92 | — | 8.62 | 984.95 | — | Full operator | FPS: 57.94 → 55.92 (-3.48%) |
| table | 55.98 | — | 12.47 | 987.36 | — | Full operator | FPS: 57.98 → 55.98 (-3.45%); CPU %: 12.44 → 12.47 (0.19%) |
| text | 53.98 | — | 56.34 | 1498.99 | — | Full operator | FPS: 56.93 → 53.98 (-5.19%); CPU %: 54.06 → 56.34 (4.22%); memory MiB: 1492.22 → 1498.99 (0.45%) |
| value | 56.93 | — | 14.41 | 1059.56 | — | Full operator | FPS: 57.99 → 56.93 (-1.83%) |
| value-curve | 57.98 | — | 13.45 | 1057.27 | — | Full operator | FPS: 58.01 → 57.98 (-0.05%) |
| number-text | 57.96 | — | 13.51 | 1029.34 | — | Full operator | FPS: 57.99 → 57.96 (-0.04%) |
| comparator | 57.97 | — | 14.34 | 1025.25 | — | Full operator | CPU %: 13.38 → 14.34 (7.16%) |
| waveform | 58.94 | — | 51.61 | 1412.45 | — | Full operator | FPS: 58.99 → 58.94 (-0.08%); CPU %: 51.59 → 51.61 (0.03%) |
| video-laser | 49.94 | — | 101.97 | 1633.91 | — | Full operator | No measured decrease |
| contours | 49.95 | — | 84.95 | 1588.67 | — | Full operator | FPS: 49.97 → 49.95 (-0.04%) |
| laser-output | 57.95 | — | 43.36 | 1536.69 | — | GPU preview; Helios unavailable | FPS: 57.97 → 57.95 (-0.03%) |
| text-in | 57.97 | — | 13.46 | 1158.31 | — | Full operator | FPS: 57.99 → 57.97 (-0.03%); CPU %: 12.53 → 13.46 (7.41%) |
| speech-to-text | 57.95 | — | 28.77 | 1744.27 | — | Full operator | CPU %: 28.77 → 28.77 (0.02%) |
| prompt-shaper | 57.99 | — | 14.44 | 1013.50 | — | Full operator | No measured decrease |
| stream-diffusion | 54.01 | — | 91.35 | 5555.41 | — | Full operator | FPS: 54.91 → 54.01 (-1.64%) |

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
