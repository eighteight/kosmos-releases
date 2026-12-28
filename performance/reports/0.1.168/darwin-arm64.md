# Kosmos 0.1.168: darwin/arm64 performance

Source commit: ddd58aed08b83d9b418e8c65a0ae17222d05ba8c

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.166.

Overall medians across 40 operators: FPS 58.81, CPU 32.55%, memory 1428.43 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.168/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.07 | — | 72.69 | 1358.25 | — | Full operator | CPU %: 70.66 → 72.69 (2.87%) |
| media:picture | 57.98 | — | 9.55 | 855.76 | — | Full operator | No measured decrease |
| media:audio | 58.96 | — | 88.12 | 1198.09 | — | Full operator | FPS: 58.97 → 58.96 (-0.02%); memory MiB: 1171.63 → 1198.09 (2.26%) |
| shader | 59.93 | — | 102.24 | 1537.45 | — | Full operator | CPU %: 98.48 → 102.24 (3.82%) |
| granular | 58.88 | — | 38.21 | 1612.27 | — | Full operator | CPU %: 35.02 → 38.21 (9.14%) |
| motion-blur | 59.95 | — | 96.82 | 1581.61 | — | Full operator | memory MiB: 1575.09 → 1581.61 (0.41%) |
| gaussian-blur | 58.88 | — | 31.65 | 1430.84 | — | Full operator | CPU %: 27.52 → 31.65 (15.01%) |
| slit-scan | 59.94 | — | 83.95 | 1523.92 | — | Full operator | No measured decrease |
| feedback | 58.93 | — | 86.87 | 1578.47 | — | Full operator | CPU %: 85.07 → 86.87 (2.11%) |
| levels | 58.90 | — | 34.31 | 1444.84 | — | Full operator | CPU %: 28.58 → 34.31 (20.05%) |
| curves | 58.93 | — | 30.48 | 1427.73 | — | Full operator | CPU %: 29.11 → 30.48 (4.72%); memory MiB: 1371.45 → 1427.73 (4.10%) |
| hue-saturation | 57.98 | — | 26.99 | 1397.30 | — | Full operator | memory MiB: 1365.38 → 1397.30 (2.34%) |
| slow-motion | 58.88 | — | 34.55 | 1924.59 | — | Full operator | memory MiB: 1902.16 → 1924.59 (1.18%) |
| video-input | 58.03 | 29.79 | 37.26 | 1533.11 | — | Full operator | memory MiB: 1521.94 → 1533.11 (0.73%) |
| audio-input | 58.93 | — | 43.36 | 1363.64 | — | Full operator | No measured decrease |
| audio-output | 58.98 | — | 59.25 | 1427.88 | — | Full operator | CPU %: 59.16 → 59.25 (0.15%) |
| display | 58.96 | — | 53.03 | 1523.89 | — | Full operator | No measured decrease |
| texture-share | 57.99 | — | 24.05 | 1474.53 | — | Full operator | No measured decrease |
| key-trigger | 57.96 | — | 16.24 | 930.75 | — | Full operator | CPU %: 15.20 → 16.24 (6.84%) |
| osc-in | 58.01 | — | 75.26 | 1145.85 | — | Full operator | No measured decrease |
| osc-out | 57.94 | — | 9.54 | 944.33 | — | Full operator | CPU %: 9.51 → 9.54 (0.28%) |
| table | 57.99 | — | 15.28 | 954.50 | — | Full operator | CPU %: 13.26 → 15.28 (15.20%) |
| text | 57.99 | — | 31.45 | 1355.47 | — | Full operator | CPU %: 29.54 → 31.45 (6.46%) |
| value | 58.93 | — | 15.26 | 970.56 | — | Full operator | CPU %: 13.30 → 15.26 (14.75%) |
| value-curve | 58.01 | — | 16.28 | 1021.88 | — | Full operator | CPU %: 16.14 → 16.28 (0.87%) |
| number-text | 57.97 | — | 16.20 | 995.42 | — | Full operator | CPU %: 16.16 → 16.20 (0.20%) |
| comparator | 57.95 | — | 16.30 | 1003.83 | — | Full operator | CPU %: 15.31 → 16.30 (6.46%) |
| waveform | 58.95 | — | 105.37 | 1486.22 | — | Full operator | No measured decrease |
| audio-analysis | 55.90 | — | 93.76 | 1222.66 | — | Full operator | No measured decrease |
| video-laser | 56.90 | — | 46.26 | 1477.20 | — | Full operator | CPU %: 36.47 → 46.26 (26.82%) |
| contours | 58.94 | — | 30.98 | 1520.94 | — | Full operator | CPU %: 25.97 → 30.98 (19.30%) |
| vector-shapes | 58.97 | — | 29.68 | 1406.31 | — | Full operator | CPU %: 26.65 → 29.68 (11.34%) |
| model-player | 58.01 | — | 30.54 | 1467.47 | — | Full operator | CPU %: 29.46 → 30.54 (3.65%) |
| wireframe | 57.99 | — | 33.45 | 1415.71 | — | Full operator | No measured decrease |
| vector-transform | 58.74 | — | 24.74 | 1428.99 | — | Full operator | CPU %: 21.16 → 24.74 (16.91%); memory MiB: 1397.67 → 1428.99 (2.24%) |
| vector-image | 58.96 | — | 23.04 | 1485.46 | — | Full operator | memory MiB: 1453.31 → 1485.46 (2.21%) |
| laser-output | 58.88 | — | 22.06 | 1442.10 | — | GPU preview; Helios unavailable | memory MiB: 1397.82 → 1442.10 (3.17%) |
| speech-to-text | 57.94 | — | 84.13 | 2157.83 | — | Full operator | CPU %: 83.58 → 84.13 (0.65%); memory MiB: 2120.07 → 2157.83 (1.78%) |
| prompt-shaper | 57.88 | — | 17.11 | 1132.16 | — | Full operator | No measured decrease |
| stream-diffusion | 58.97 | — | 39.76 | 5440.91 | — | Full operator | CPU %: 35.91 → 39.76 (10.73%) |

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
