# Kosmos 0.1.177: darwin/arm64 performance

Source commit: 3cdb08d69e6bbbcbf4cf18412708081ff1ae1218

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.175.

Overall medians across 42 operators: FPS 57.99, CPU 35.39%, memory 1141.30 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.177/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 57.95 | — | 83.47 | 1269.88 | — | Full operator | FPS: 58.96 → 57.95 (-1.71%); CPU %: 72.55 → 83.47 (15.06%) |
| media:picture | 57.95 | — | 10.52 | 659.08 | — | Full operator | No measured decrease |
| media:audio | 57.96 | — | 57.06 | 696.89 | — | Full operator | FPS: 57.99 → 57.96 (-0.05%) |
| shader | 57.99 | — | 41.84 | 1035.09 | — | Full operator | FPS: 58.00 → 57.99 (-0.01%); CPU %: 41.67 → 41.84 (0.40%) |
| granular | 58.95 | — | 38.40 | 1197.09 | — | Full operator | No measured decrease |
| motion-blur | 58.05 | — | 37.05 | 1138.83 | — | Full operator | FPS: 58.93 → 58.05 (-1.49%); CPU %: 34.62 → 37.05 (7.03%) |
| gaussian-blur | 58.90 | — | 40.52 | 1098.02 | — | Full operator | No measured decrease |
| slit-scan | 58.92 | — | 38.03 | 1083.78 | — | Full operator | No measured decrease |
| feedback | 57.95 | — | 36.28 | 1091.16 | — | Full operator | FPS: 58.87 → 57.95 (-1.56%) |
| levels | 58.84 | — | 49.96 | 1179.55 | — | Full operator | No measured decrease |
| curves | 58.89 | — | 40.25 | 1065.69 | — | Full operator | No measured decrease |
| hue-saturation | 57.97 | — | 35.49 | 1074.11 | — | Full operator | FPS: 58.00 → 57.97 (-0.05%) |
| slow-motion | 58.88 | — | 40.90 | 1593.17 | — | Full operator | FPS: 58.89 → 58.88 (-0.01%) |
| video-input | 57.99 | 24.87 | 45.03 | 1236.14 | — | Full operator | FPS: 58.01 → 57.99 (-0.04%) |
| audio-input | 58.95 | — | 51.36 | 1263.28 | — | Full operator | No measured decrease |
| audio-output | 56.98 | — | 79.53 | 1263.33 | — | Full operator | No measured decrease |
| display | 57.98 | — | 67.98 | 1325.41 | — | Full operator | CPU %: 61.19 → 67.98 (11.11%); memory MiB: 1319.03 → 1325.41 (0.48%) |
| texture-share | 58.92 | — | 30.75 | 1180.92 | — | Full operator | memory MiB: 1177.89 → 1180.92 (0.26%) |
| key-trigger | 57.95 | — | 8.57 | 752.03 | — | Full operator | CPU %: 7.63 → 8.57 (12.37%) |
| osc-in | 57.93 | — | 7.67 | 756.25 | — | Full operator | FPS: 57.97 → 57.93 (-0.07%); CPU %: 7.62 → 7.67 (0.76%) |
| osc-out | 57.92 | — | 10.51 | 774.53 | — | Full operator | CPU %: 9.51 → 10.51 (10.53%) |
| table | 57.95 | — | 5.70 | 771.03 | — | Full operator | FPS: 58.00 → 57.95 (-0.08%); CPU %: 5.69 → 5.70 (0.13%) |
| text | 58.83 | — | 35.28 | 1154.89 | — | Full operator | No measured decrease |
| value | 57.97 | — | 16.15 | 979.33 | — | Full operator | FPS: 58.03 → 57.97 (-0.11%); CPU %: 5.73 → 16.15 (181.75%); memory MiB: 814.61 → 979.33 (20.22%) |
| value-curve | 57.97 | — | 8.70 | 927.45 | — | Full operator | CPU %: 8.54 → 8.70 (1.89%) |
| number-text | 57.92 | — | 6.68 | 801.95 | — | Full operator | FPS: 57.95 → 57.92 (-0.05%) |
| comparator | 57.93 | — | 6.68 | 806.06 | — | Full operator | FPS: 57.96 → 57.93 (-0.05%) |
| remap | 57.93 | — | 6.65 | 810.33 | — | Full operator | FPS: 57.95 → 57.93 (-0.04%); CPU %: 5.69 → 6.65 (16.88%) |
| switch | 57.94 | — | 6.66 | 820.11 | — | Full operator | FPS: 57.96 → 57.94 (-0.02%); CPU %: 5.76 → 6.66 (15.66%) |
| waveform | 58.04 | — | 47.31 | 1143.77 | — | Full operator | No measured decrease |
| audio-analysis | 57.99 | — | 29.43 | 862.20 | — | Full operator | No measured decrease |
| video-laser | 58.86 | — | 52.95 | 1202.03 | — | Full operator | FPS: 58.92 → 58.86 (-0.11%) |
| contours | 58.87 | — | 38.24 | 1218.45 | — | Full operator | FPS: 58.91 → 58.87 (-0.07%) |
| vector-shapes | 58.92 | — | 26.66 | 1201.06 | — | Full operator | memory MiB: 1150.92 → 1201.06 (4.36%) |
| model-player | 57.98 | — | 24.76 | 1208.14 | — | Full operator | FPS: 57.99 → 57.98 (-0.02%); memory MiB: 1179.36 → 1208.14 (2.44%) |
| wireframe | 58.01 | — | 38.34 | 1207.11 | — | Full operator | FPS: 58.84 → 58.01 (-1.40%); memory MiB: 1177.16 → 1207.11 (2.54%) |
| vector-transform | 57.96 | — | 20.92 | 1207.60 | — | Full operator | FPS: 57.99 → 57.96 (-0.06%); CPU %: 15.18 → 20.92 (37.78%) |
| vector-image | 58.09 | — | 28.01 | 1246.88 | — | Full operator | memory MiB: 1235.42 → 1246.88 (0.93%) |
| laser-output | 57.96 | — | 21.92 | 1226.17 | — | GPU preview; Helios unavailable | FPS: 57.97 → 57.96 (-0.01%); CPU %: 21.81 → 21.92 (0.52%); memory MiB: 1218.22 → 1226.17 (0.65%) |
| speech-to-text | 58.84 | — | 26.57 | 1565.30 | — | Full operator | CPU %: 21.90 → 26.57 (21.31%) |
| prompt-shaper | 57.93 | — | 7.63 | 830.55 | — | Full operator | FPS: 57.95 → 57.93 (-0.04%); CPU %: 6.65 → 7.63 (14.69%) |
| stream-diffusion | 58.99 | — | 48.37 | 5147.58 | — | Full operator | No measured decrease |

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
