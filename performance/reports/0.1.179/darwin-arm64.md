# Kosmos 0.1.179: darwin/arm64 performance

Source commit: e783911aece3e118d77365604f3e2bf8f6a719fb

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.177.

Overall medians across 42 operators: FPS 57.98, CPU 36.70%, memory 1297.00 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.179/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.95 | — | 73.57 | 1354.91 | — | Full operator | memory MiB: 1269.88 → 1354.91 (6.70%) |
| media:picture | 57.98 | — | 7.71 | 858.75 | — | Full operator | memory MiB: 659.08 → 858.75 (30.30%) |
| media:audio | 58.95 | — | 97.34 | 1238.11 | — | Full operator | CPU %: 57.06 → 97.34 (70.59%); memory MiB: 696.89 → 1238.11 (77.66%) |
| shader | 58.94 | — | 52.72 | 1142.95 | — | Full operator | CPU %: 41.84 → 52.72 (26.00%); memory MiB: 1035.09 → 1142.95 (10.42%) |
| granular | 58.89 | — | 48.81 | 1300.33 | — | Full operator | FPS: 58.95 → 58.89 (-0.10%); CPU %: 38.40 → 48.81 (27.12%); memory MiB: 1197.09 → 1300.33 (8.62%) |
| motion-blur | 58.87 | — | 49.46 | 1218.28 | — | Full operator | CPU %: 37.05 → 49.46 (33.50%); memory MiB: 1138.83 → 1218.28 (6.98%) |
| gaussian-blur | 58.95 | — | 41.17 | 1177.69 | — | Full operator | CPU %: 40.52 → 41.17 (1.60%); memory MiB: 1098.02 → 1177.69 (7.26%) |
| slit-scan | 58.93 | — | 43.82 | 1178.70 | — | Full operator | CPU %: 38.03 → 43.82 (15.23%); memory MiB: 1083.78 → 1178.70 (8.76%) |
| feedback | 58.80 | — | 49.17 | 1209.44 | — | Full operator | CPU %: 36.28 → 49.17 (35.53%); memory MiB: 1091.16 → 1209.44 (10.84%) |
| levels | 57.99 | — | 53.77 | 1293.67 | — | Full operator | FPS: 58.84 → 57.99 (-1.44%); CPU %: 49.96 → 53.77 (7.64%); memory MiB: 1179.55 → 1293.67 (9.68%) |
| curves | 58.05 | — | 54.05 | 1173.23 | — | Full operator | FPS: 58.89 → 58.05 (-1.42%); CPU %: 40.25 → 54.05 (34.26%); memory MiB: 1065.69 → 1173.23 (10.09%) |
| hue-saturation | 58.02 | — | 47.81 | 1174.70 | — | Full operator | CPU %: 35.49 → 47.81 (34.73%); memory MiB: 1074.11 → 1174.70 (9.37%) |
| slow-motion | 58.03 | — | 34.55 | 1845.81 | — | Full operator | FPS: 58.88 → 58.03 (-1.44%); memory MiB: 1593.17 → 1845.81 (15.86%) |
| video-input | 58.88 | 29.79 | 38.19 | 1465.06 | — | Full operator | memory MiB: 1236.14 → 1465.06 (18.52%) |
| audio-input | 57.98 | — | 41.50 | 1366.64 | — | Full operator | FPS: 58.95 → 57.98 (-1.65%); memory MiB: 1263.28 → 1366.64 (8.18%) |
| audio-output | 58.98 | — | 60.22 | 1414.70 | — | Full operator | memory MiB: 1263.33 → 1414.70 (11.98%) |
| display | 59.00 | — | 57.66 | 1556.33 | — | Full operator | memory MiB: 1325.41 → 1556.33 (17.42%) |
| texture-share | 57.99 | — | 25.68 | 1440.47 | — | Full operator | FPS: 58.92 → 57.99 (-1.59%); memory MiB: 1180.92 → 1440.47 (21.98%) |
| key-trigger | 57.97 | — | 14.37 | 925.42 | — | Full operator | CPU %: 8.57 → 14.37 (67.71%); memory MiB: 752.03 → 925.42 (23.06%) |
| osc-in | 57.96 | — | 86.82 | 1179.20 | — | Full operator | CPU %: 7.67 → 86.82 (1031.44%); memory MiB: 756.25 → 1179.20 (55.93%) |
| osc-out | 57.94 | — | 8.61 | 957.56 | — | Full operator | memory MiB: 774.53 → 957.56 (23.63%) |
| table | 58.04 | — | 12.38 | 958.70 | — | Full operator | CPU %: 5.70 → 12.38 (117.15%); memory MiB: 771.03 → 958.70 (24.34%) |
| text | 58.00 | — | 28.49 | 1390.08 | — | Full operator | FPS: 58.83 → 58.00 (-1.40%); memory MiB: 1154.89 → 1390.08 (20.36%) |
| value | 58.01 | — | 13.31 | 997.39 | — | Full operator | memory MiB: 979.33 → 997.39 (1.84%) |
| value-curve | 58.00 | — | 14.37 | 1047.60 | — | Full operator | CPU %: 8.70 → 14.37 (65.19%); memory MiB: 927.45 → 1047.60 (12.95%) |
| number-text | 57.95 | — | 15.24 | 1033.36 | — | Full operator | CPU %: 6.68 → 15.24 (128.08%); memory MiB: 801.95 → 1033.36 (28.86%) |
| comparator | 57.98 | — | 14.37 | 1031.45 | — | Full operator | CPU %: 6.68 → 14.37 (115.13%); memory MiB: 806.06 → 1031.45 (27.96%) |
| remap | 57.99 | — | 14.36 | 1010.81 | — | Full operator | CPU %: 6.65 → 14.36 (116.01%); memory MiB: 810.33 → 1010.81 (24.74%) |
| switch | 55.92 | — | 15.23 | 1025.75 | — | Full operator | FPS: 57.94 → 55.92 (-3.48%); CPU %: 6.66 → 15.23 (128.76%); memory MiB: 820.11 → 1025.75 (25.07%) |
| waveform | 55.93 | — | 101.49 | 1569.97 | — | Full operator | FPS: 58.04 → 55.93 (-3.64%); CPU %: 47.31 → 101.49 (114.52%); memory MiB: 1143.77 → 1569.97 (37.26%) |
| audio-analysis | 54.92 | — | 92.64 | 1306.80 | — | Full operator | FPS: 57.99 → 54.92 (-5.29%); CPU %: 29.43 → 92.64 (214.77%); memory MiB: 862.20 → 1306.80 (51.56%) |
| video-laser | 55.95 | — | 37.47 | 1506.31 | — | Full operator | FPS: 58.86 → 55.95 (-4.93%); memory MiB: 1202.03 → 1506.31 (25.31%) |
| contours | 56.00 | — | 30.36 | 1558.39 | — | Full operator | FPS: 58.87 → 56.00 (-4.87%); memory MiB: 1218.45 → 1558.39 (27.90%) |
| vector-shapes | 55.97 | — | 31.53 | 1407.25 | — | Full operator | FPS: 58.92 → 55.97 (-5.01%); CPU %: 26.66 → 31.53 (18.27%); memory MiB: 1201.06 → 1407.25 (17.17%) |
| model-player | 55.90 | — | 28.59 | 1476.69 | — | Full operator | FPS: 57.98 → 55.90 (-3.59%); CPU %: 24.76 → 28.59 (15.46%); memory MiB: 1208.14 → 1476.69 (22.23%) |
| wireframe | 55.90 | — | 37.53 | 1387.80 | — | Full operator | FPS: 58.01 → 55.90 (-3.65%); memory MiB: 1207.11 → 1387.80 (14.97%) |
| vector-transform | 55.92 | — | 20.96 | 1433.47 | — | Full operator | FPS: 57.96 → 55.92 (-3.52%); CPU %: 20.92 → 20.96 (0.20%); memory MiB: 1207.60 → 1433.47 (18.70%) |
| vector-image | 55.95 | — | 21.88 | 1492.33 | — | Full operator | FPS: 58.09 → 55.95 (-3.68%); memory MiB: 1246.88 → 1492.33 (19.69%) |
| laser-output | 56.88 | — | 18.11 | 1432.49 | — | GPU preview; Helios unavailable | FPS: 57.96 → 56.88 (-1.87%); memory MiB: 1226.17 → 1432.49 (16.83%) |
| speech-to-text | 54.95 | — | 85.75 | 2158.83 | — | Full operator | FPS: 58.84 → 54.95 (-6.61%); CPU %: 26.57 → 85.75 (222.72%); memory MiB: 1565.30 → 2158.83 (37.92%) |
| prompt-shaper | 55.95 | — | 16.26 | 1131.02 | — | Full operator | FPS: 57.93 → 55.95 (-3.41%); CPU %: 7.63 → 16.26 (113.13%); memory MiB: 830.55 → 1131.02 (36.18%) |
| stream-diffusion | 56.00 | — | 35.93 | 5436.04 | — | Full operator | FPS: 58.99 → 56.00 (-5.08%); memory MiB: 5147.58 → 5436.04 (5.60%) |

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
