# Kosmos 0.1.110: darwin/arm64 performance

Source commit: f5d2f1913e748a0bb18d2534748d10dd716c2ed1

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.105.

Overall medians across 28 operators: FPS 57.95, CPU 69.59%, memory 1221.79 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.110/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.00 | — | 75.62 | 1294.89 | — | Full operator | CPU %: 72.08 → 75.62 (4.92%); memory MiB: 1285.92 → 1294.89 (0.70%) |
| media:picture | 58.95 | — | 38.53 | 1073.14 | — | Full operator | memory MiB: 1053.40 → 1073.14 (1.87%) |
| media:audio | 58.92 | — | 65.60 | 1177.41 | — | Full operator | memory MiB: 1010.87 → 1177.41 (16.47%) |
| shader | 28.99 | — | 182.33 | 1499.23 | — | Full operator | FPS: 30.03 → 28.99 (-3.47%); CPU %: 162.59 → 182.33 (12.14%); memory MiB: 1491.11 → 1499.23 (0.54%) |
| granular | 49.96 | — | 88.47 | 1624.39 | — | Full operator | CPU %: 80.87 → 88.47 (9.40%); memory MiB: 1524.52 → 1624.39 (6.55%) |
| motion-blur | 49.95 | — | 84.56 | 1539.36 | — | Full operator | CPU %: 81.64 → 84.56 (3.58%); memory MiB: 1440.58 → 1539.36 (6.86%) |
| slow-motion | 49.97 | — | 85.45 | 2033.55 | — | Full operator | CPU %: 83.83 → 85.45 (1.93%); memory MiB: 1928.30 → 2033.55 (5.46%) |
| video-input | 58.49 | 30.08 | 206.42 | 1600.34 | — | Full operator | FPS: 58.87 → 58.49 (-0.65%); memory MiB: 1509.67 → 1600.34 (6.01%) |
| audio-input | 58.92 | — | 37.85 | 1438.08 | — | Full operator | FPS: 58.92 → 58.92 (-0.01%); CPU %: 33.85 → 37.85 (11.81%); memory MiB: 1407.98 → 1438.08 (2.14%) |
| audio-output | 58.88 | — | 74.72 | 1266.17 | — | Full operator | CPU %: 49.62 → 74.72 (50.60%) |
| display | 56.99 | — | 124.67 | 1377.41 | — | Full operator | CPU %: 55.49 → 124.67 (124.67%) |
| key-trigger | 57.97 | — | 7.65 | 726.27 | — | Full operator | FPS: 58.85 → 57.97 (-1.49%) |
| osc-in | 57.96 | — | 5.78 | 708.95 | — | Full operator | FPS: 57.97 → 57.96 (-0.02%) |
| osc-out | 57.98 | — | 7.70 | 717.97 | — | Full operator | FPS: 58.07 → 57.98 (-0.15%) |
| table | 57.95 | — | 5.75 | 707.75 | — | Full operator | FPS: 58.84 → 57.95 (-1.52%) |
| text | 52.94 | — | 113.43 | 1128.70 | — | Full operator | FPS: 55.94 → 52.94 (-5.37%); CPU %: 51.54 → 113.43 (120.09%) |
| value | 57.98 | — | 5.75 | 787.22 | — | Full operator | FPS: 58.01 → 57.98 (-0.06%) |
| value-curve | 57.97 | — | 5.79 | 903.41 | — | Full operator | FPS: 58.81 → 57.97 (-1.43%) |
| number-text | 57.95 | — | 4.82 | 771.91 | — | Full operator | FPS: 57.99 → 57.95 (-0.06%) |
| comparator | 57.97 | — | 4.82 | 772.52 | — | Full operator | FPS: 58.83 → 57.97 (-1.45%) |
| waveform | 57.94 | — | 73.59 | 1127.94 | — | Full operator | FPS: 58.98 → 57.94 (-1.75%); CPU %: 49.53 → 73.59 (48.57%) |
| video-laser | 47.98 | — | 162.23 | 1355.13 | — | Full operator | FPS: 50.98 → 47.98 (-5.90%); CPU %: 90.68 → 162.23 (78.91%) |
| contours | 48.95 | — | 147.72 | 1356.58 | — | Full operator | CPU %: 74.02 → 147.72 (99.57%) |
| laser-output | 55.96 | — | 83.37 | 1277.69 | — | GPU preview; Helios unavailable | FPS: 55.99 → 55.96 (-0.06%); CPU %: 41.73 → 83.37 (99.79%) |
| text-in | 57.96 | — | 4.82 | 822.72 | — | Full operator | No measured decrease |
| speech-to-text | 57.95 | — | 8.67 | 1292.39 | — | Full operator | FPS: 57.99 → 57.95 (-0.06%) |
| prompt-shaper | 57.96 | — | 5.77 | 848.11 | — | Full operator | FPS: 57.99 → 57.96 (-0.05%) |
| stream-diffusion | 51.92 | — | 160.94 | 5490.83 | — | Full operator | FPS: 54.81 → 51.92 (-5.26%); CPU %: 90.66 → 160.94 (77.53%) |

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
