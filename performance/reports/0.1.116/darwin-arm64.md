# Kosmos 0.1.116: darwin/arm64 performance

Source commit: 0833b36a639348e715a745a7ac5a40934aafae33

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.114.

Overall medians across 28 operators: FPS 57.94, CPU 68.63%, memory 1177.02 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.116/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.67 | — | 71.70 | 1498.84 | — | Full operator | CPU %: 68.79 → 71.70 (4.22%); memory MiB: 1488.03 → 1498.84 (0.73%) |
| media:picture | 57.94 | — | 47.27 | 935.98 | — | Full operator | FPS: 58.95 → 57.94 (-1.71%); CPU %: 38.74 → 47.27 (22.03%) |
| media:audio | 57.93 | — | 53.18 | 910.83 | — | Full operator | FPS: 57.94 → 57.93 (-0.01%) |
| shader | 10.55 | — | 214.84 | 1246.17 | — | Full operator | FPS: 27.97 → 10.55 (-62.28%); CPU %: 166.34 → 214.84 (29.16%) |
| granular | 41.95 | — | 123.07 | 1290.16 | — | Full operator | FPS: 49.96 → 41.95 (-16.03%); CPU %: 84.80 → 123.07 (45.13%) |
| motion-blur | 40.99 | — | 124.45 | 1174.86 | — | Full operator | FPS: 49.95 → 40.99 (-17.94%); CPU %: 85.10 → 124.45 (46.23%) |
| slow-motion | 41.95 | — | 124.82 | 1638.48 | — | Full operator | FPS: 49.93 → 41.95 (-15.97%); CPU %: 93.08 → 124.82 (34.10%) |
| video-input | 53.92 | 29.83 | 231.42 | 1212.27 | — | Full operator | FPS: 58.30 → 53.92 (-7.52%); CPU %: 172.20 → 231.42 (34.39%) |
| audio-input | 57.96 | — | 69.70 | 1317.27 | — | Full operator | CPU %: 41.90 → 69.70 (66.37%) |
| audio-output | 58.97 | — | 74.77 | 1285.44 | — | Full operator | CPU %: 57.32 → 74.77 (30.44%) |
| display | 52.96 | — | 96.15 | 1394.48 | — | Full operator | FPS: 53.95 → 52.96 (-1.85%); CPU %: 59.33 → 96.15 (62.07%) |
| key-trigger | 57.99 | — | 6.73 | 754.25 | — | Full operator | No measured decrease |
| osc-in | 57.95 | — | 4.80 | 752.64 | — | Full operator | No measured decrease |
| osc-out | 57.95 | — | 6.70 | 756.89 | — | Full operator | No measured decrease |
| table | 57.95 | — | 4.79 | 766.89 | — | Full operator | FPS: 58.01 → 57.95 (-0.10%) |
| text | 52.93 | — | 87.58 | 1179.19 | — | Full operator | No measured decrease |
| value | 57.96 | — | 4.81 | 835.41 | — | Full operator | FPS: 57.96 → 57.96 (-0.01%); memory MiB: 834.72 → 835.41 (0.08%) |
| value-curve | 58.00 | — | 5.77 | 932.31 | — | Full operator | No measured decrease |
| number-text | 57.97 | — | 4.80 | 808.03 | — | Full operator | FPS: 57.99 → 57.97 (-0.03%) |
| comparator | 57.94 | — | 4.82 | 809.36 | — | Full operator | No measured decrease |
| waveform | 57.95 | — | 67.56 | 1172.58 | — | Full operator | No measured decrease |
| video-laser | 43.97 | — | 143.28 | 1363.92 | — | Full operator | FPS: 48.96 → 43.97 (-10.19%) |
| contours | 42.96 | — | 133.73 | 1327.23 | — | Full operator | FPS: 47.01 → 42.96 (-8.62%) |
| laser-output | 56.94 | — | 76.27 | 1311.91 | — | GPU preview; Helios unavailable | memory MiB: 1304.38 → 1311.91 (0.58%) |
| text-in | 57.99 | — | 4.80 | 858.75 | — | Full operator | No measured decrease |
| speech-to-text | 57.97 | — | 8.66 | 1328.53 | — | Full operator | No measured decrease |
| prompt-shaper | 57.97 | — | 4.80 | 881.17 | — | Full operator | No measured decrease |
| stream-diffusion | 46.95 | — | 140.49 | 5485.42 | — | Full operator | FPS: 53.92 → 46.95 (-12.92%) |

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
