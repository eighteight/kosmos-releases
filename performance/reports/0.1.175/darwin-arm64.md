# Kosmos 0.1.175: darwin/arm64 performance

Source commit: 3d1b7c5f069a6859cf0b7b2dfb0bfd1eb9cab477

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.172.

Overall medians across 42 operators: FPS 58.00, CPU 39.02%, memory 1153.99 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.175/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.96 | — | 72.55 | 1287.12 | — | Full operator | CPU %: 71.64 → 72.55 (1.26%) |
| media:picture | 57.95 | — | 10.60 | 959.64 | — | Full operator | FPS: 58.02 → 57.95 (-0.12%); CPU %: 9.48 → 10.60 (11.87%); memory MiB: 884.09 → 959.64 (8.55%) |
| media:audio | 57.99 | — | 66.73 | 1050.00 | — | Full operator | FPS: 58.95 → 57.99 (-1.62%) |
| shader | 58.00 | — | 41.67 | 1069.16 | — | Full operator | FPS: 59.92 → 58.00 (-3.21%) |
| granular | 58.94 | — | 41.43 | 1230.20 | — | Full operator | CPU %: 35.23 → 41.43 (17.60%) |
| motion-blur | 58.93 | — | 34.62 | 1167.58 | — | Full operator | FPS: 59.91 → 58.93 (-1.64%) |
| gaussian-blur | 58.11 | — | 51.87 | 1117.67 | — | Full operator | CPU %: 31.40 → 51.87 (65.20%) |
| slit-scan | 58.87 | — | 49.64 | 1117.34 | — | Full operator | FPS: 59.98 → 58.87 (-1.85%) |
| feedback | 58.87 | — | 50.56 | 1137.66 | — | Full operator | FPS: 58.96 → 58.87 (-0.16%) |
| levels | 57.96 | — | 53.73 | 1238.70 | — | Full operator | FPS: 58.96 → 57.96 (-1.69%); CPU %: 32.37 → 53.73 (66.00%) |
| curves | 58.00 | — | 57.97 | 1106.59 | — | Full operator | FPS: 58.94 → 58.00 (-1.60%); CPU %: 31.69 → 57.97 (82.92%) |
| hue-saturation | 58.00 | — | 50.73 | 1088.59 | — | Full operator | FPS: 58.00 → 58.00 (-0.00%); CPU %: 28.73 → 50.73 (76.61%) |
| slow-motion | 58.89 | — | 60.69 | 1602.23 | — | Full operator | FPS: 58.90 → 58.89 (-0.01%); CPU %: 33.32 → 60.69 (82.17%) |
| video-input | 58.01 | 29.86 | 51.61 | 1247.83 | — | Full operator | FPS: 58.95 → 58.01 (-1.59%); CPU %: 39.28 → 51.61 (31.37%) |
| audio-input | 58.03 | — | 66.10 | 1265.45 | — | Full operator | FPS: 58.84 → 58.03 (-1.37%); CPU %: 44.04 → 66.10 (50.10%) |
| audio-output | 56.97 | — | 94.02 | 1279.05 | — | Full operator | FPS: 59.01 → 56.97 (-3.46%); CPU %: 60.03 → 94.02 (56.60%) |
| display | 57.98 | — | 61.19 | 1319.03 | — | Full operator | FPS: 58.95 → 57.98 (-1.65%); CPU %: 56.69 → 61.19 (7.94%) |
| texture-share | 58.01 | — | 39.01 | 1177.89 | — | Full operator | CPU %: 24.73 → 39.01 (57.72%) |
| key-trigger | 57.94 | — | 7.63 | 755.31 | — | Full operator | FPS: 57.96 → 57.94 (-0.04%) |
| osc-in | 57.97 | — | 7.62 | 760.20 | — | Full operator | FPS: 58.89 → 57.97 (-1.55%) |
| osc-out | 57.92 | — | 9.51 | 775.64 | — | Full operator | FPS: 57.94 → 57.92 (-0.04%); CPU %: 8.58 → 9.51 (10.92%) |
| table | 58.00 | — | 5.69 | 773.14 | — | Full operator | FPS: 58.81 → 58.00 (-1.38%) |
| text | 58.00 | — | 39.04 | 1157.06 | — | Full operator | CPU %: 27.64 → 39.04 (41.26%) |
| value | 58.03 | — | 5.73 | 814.61 | — | Full operator | FPS: 58.92 → 58.03 (-1.51%) |
| value-curve | 57.95 | — | 8.54 | 951.44 | — | Full operator | FPS: 58.03 → 57.95 (-0.13%) |
| number-text | 57.95 | — | 6.69 | 833.55 | — | Full operator | No measured decrease |
| comparator | 57.96 | — | 7.58 | 841.84 | — | Full operator | FPS: 57.99 → 57.96 (-0.05%) |
| remap | 57.95 | — | 5.69 | 824.84 | — | Full operator | FPS: 57.97 → 57.95 (-0.04%) |
| switch | 57.96 | — | 5.76 | 839.31 | — | Full operator | FPS: 58.00 → 57.96 (-0.07%) |
| waveform | 58.02 | — | 62.86 | 1158.41 | — | Full operator | FPS: 59.00 → 58.02 (-1.65%) |
| audio-analysis | 57.97 | — | 32.50 | 908.99 | — | Full operator | No measured decrease |
| video-laser | 58.92 | — | 54.70 | 1255.41 | — | Full operator | FPS: 58.93 → 58.92 (-0.02%); CPU %: 38.55 → 54.70 (41.88%) |
| contours | 58.91 | — | 44.97 | 1281.86 | — | Full operator | FPS: 58.97 → 58.91 (-0.09%); CPU %: 31.50 → 44.97 (42.76%) |
| vector-shapes | 58.00 | — | 35.36 | 1150.92 | — | Full operator | FPS: 58.92 → 58.00 (-1.56%); CPU %: 27.75 → 35.36 (27.40%) |
| model-player | 57.99 | — | 35.31 | 1179.36 | — | Full operator | CPU %: 31.68 → 35.31 (11.46%) |
| wireframe | 58.84 | — | 47.96 | 1177.16 | — | Full operator | CPU %: 36.39 → 47.96 (31.79%) |
| vector-transform | 57.99 | — | 15.18 | 1209.00 | — | Full operator | No measured decrease |
| vector-image | 58.02 | — | 35.24 | 1235.42 | — | Full operator | FPS: 58.92 → 58.02 (-1.52%); CPU %: 25.62 → 35.24 (37.52%) |
| laser-output | 57.97 | — | 21.81 | 1218.22 | — | GPU preview; Helios unavailable | FPS: 57.98 → 57.97 (-0.01%) |
| speech-to-text | 57.93 | — | 21.90 | 1593.47 | — | Full operator | No measured decrease |
| prompt-shaper | 57.95 | — | 6.65 | 878.16 | — | Full operator | No measured decrease |
| stream-diffusion | 58.95 | — | 56.96 | 5221.53 | — | Full operator | CPU %: 36.87 → 56.96 (54.48%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 9 | 9 | GPU runtime |
| numbers-and-tables | passed | 3 | 3 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
