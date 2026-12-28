# Kosmos 0.1.165: darwin/arm64 performance

Source commit: 9d8ec7bb18092ee96592c14804f5b47e21340935

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.162.

Overall medians across 40 operators: FPS 58.03, CPU 29.75%, memory 1232.35 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.165/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 57.97 | — | 72.42 | 1341.55 | — | Full operator | FPS: 58.01 → 57.97 (-0.07%); CPU %: 69.85 → 72.42 (3.68%); memory MiB: 1324.20 → 1341.55 (1.31%) |
| media:picture | 57.97 | — | 8.57 | 834.98 | — | Full operator | No measured decrease |
| media:audio | 58.98 | — | 94.77 | 1143.30 | — | Full operator | CPU %: 70.60 → 94.77 (34.23%); memory MiB: 1021.59 → 1143.30 (11.91%) |
| shader | 59.92 | — | 100.31 | 1523.52 | — | Full operator | CPU %: 66.08 → 100.31 (51.81%); memory MiB: 1360.98 → 1523.52 (11.94%) |
| granular | 58.86 | — | 35.54 | 1587.73 | — | Full operator | memory MiB: 1514.53 → 1587.73 (4.83%) |
| motion-blur | 59.90 | — | 99.45 | 1580.53 | — | Full operator | memory MiB: 1529.23 → 1580.53 (3.35%) |
| gaussian-blur | 58.95 | — | 32.36 | 1396.63 | — | Full operator | No measured decrease |
| slit-scan | 59.93 | — | 90.73 | 1479.80 | — | Full operator | CPU %: 60.36 → 90.73 (50.32%); memory MiB: 1356.42 → 1479.80 (9.10%) |
| feedback | 58.94 | — | 86.15 | 1575.58 | — | Full operator | CPU %: 61.89 → 86.15 (39.21%); memory MiB: 1392.09 → 1575.58 (13.18%) |
| levels | 58.92 | — | 29.96 | 1395.16 | — | Full operator | memory MiB: 1378.22 → 1395.16 (1.23%) |
| curves | 58.94 | — | 29.55 | 1415.89 | — | Full operator | memory MiB: 1392.80 → 1415.89 (1.66%) |
| hue-saturation | 58.01 | — | 29.49 | 1380.42 | — | Full operator | memory MiB: 1318.39 → 1380.42 (4.71%) |
| slow-motion | 58.94 | — | 33.48 | 1908.24 | — | Full operator | memory MiB: 1888.14 → 1908.24 (1.06%) |
| video-input | 58.93 | 29.76 | 36.38 | 1444.86 | — | Full operator | No measured decrease |
| audio-input | 58.07 | — | 41.58 | 1352.81 | — | Full operator | CPU %: 41.47 → 41.58 (0.27%) |
| audio-output | 58.99 | — | 58.27 | 1412.55 | — | Full operator | CPU %: 58.17 → 58.27 (0.18%) |
| display | 58.94 | — | 57.75 | 1573.85 | — | Full operator | CPU %: 31.75 → 57.75 (81.87%); memory MiB: 1524.05 → 1573.85 (3.27%) |
| texture-share | 58.03 | — | 27.61 | 1476.95 | — | Full operator | memory MiB: 1380.55 → 1476.95 (6.98%) |
| key-trigger | 57.99 | — | 7.62 | 776.61 | — | Full operator | No measured decrease |
| osc-in | 57.95 | — | 7.60 | 793.63 | — | Full operator | No measured decrease |
| osc-out | 57.94 | — | 9.51 | 799.66 | — | Full operator | CPU %: 9.50 → 9.51 (0.10%) |
| table | 58.78 | — | 6.66 | 781.39 | — | Full operator | No measured decrease |
| text | 57.99 | — | 27.71 | 1124.25 | — | Full operator | No measured decrease |
| value | 57.98 | — | 5.75 | 816.03 | — | Full operator | No measured decrease |
| value-curve | 57.95 | — | 8.56 | 953.22 | — | Full operator | No measured decrease |
| number-text | 57.95 | — | 6.65 | 835.55 | — | Full operator | No measured decrease |
| comparator | 57.96 | — | 5.73 | 842.11 | — | Full operator | No measured decrease |
| waveform | 57.99 | — | 51.86 | 1165.67 | — | Full operator | No measured decrease |
| audio-analysis | 57.95 | — | 26.63 | 898.00 | — | Full operator | No measured decrease |
| video-laser | 57.99 | — | 45.25 | 1241.92 | — | Full operator | CPU %: 44.24 → 45.25 (2.28%) |
| contours | 58.89 | — | 39.99 | 1251.53 | — | Full operator | No measured decrease |
| vector-shapes | 58.93 | — | 26.73 | 1222.77 | — | Full operator | No measured decrease |
| model-player | 57.95 | — | 25.21 | 1210.47 | — | Full operator | No measured decrease |
| wireframe | 57.94 | — | 37.48 | 1135.97 | — | Full operator | No measured decrease |
| vector-transform | 57.97 | — | 17.18 | 1136.61 | — | Full operator | No measured decrease |
| vector-image | 58.03 | — | 32.72 | 1171.10 | — | Full operator | No measured decrease |
| laser-output | 57.98 | — | 21.90 | 1179.60 | — | GPU preview; Helios unavailable | No measured decrease |
| speech-to-text | 58.93 | — | 18.15 | 1597.71 | — | Full operator | No measured decrease |
| prompt-shaper | 57.98 | — | 6.66 | 828.02 | — | Full operator | No measured decrease |
| stream-diffusion | 58.96 | — | 47.54 | 5133.85 | — | Full operator | No measured decrease |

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
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
