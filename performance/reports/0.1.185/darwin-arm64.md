# Kosmos 0.1.185: darwin/arm64 performance

Source commit: 659b76c675cbc75d90371cd43f697cc2662be511

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.183.

Overall medians across 43 operators: FPS 58.04, CPU 32.91%, memory 1121.44 MiB, sustained peak 1126.91 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.185/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 57.95 | — | 79.13 | 1341.53 | 1401.03 | Full operator | memory MiB: 992.28 → 1341.53 (35.20%); sustained peak memory MiB: 1008.78 → 1401.03 (38.88%) |
| media:picture | 57.97 | — | 12.48 | 780.09 | 829.51 | Full operator | CPU %: 11.48 → 12.48 (8.68%); memory MiB: 760.92 → 780.09 (2.52%); sustained peak memory MiB: 774.39 → 829.51 (7.12%) |
| media:audio | 57.98 | — | 57.77 | 700.55 | 709.19 | Full operator | CPU %: 57.58 → 57.77 (0.32%); memory MiB: 647.81 → 700.55 (8.14%); sustained peak memory MiB: 658.08 → 709.19 (7.77%) |
| shader | 58.91 | — | 49.89 | 1042.97 | 1062.20 | Full operator | memory MiB: 962.03 → 1042.97 (8.41%); sustained peak memory MiB: 977.98 → 1062.20 (8.61%) |
| granular | 58.96 | — | 44.46 | 1224.66 | 1231.02 | Full operator | memory MiB: 1131.72 → 1224.66 (8.21%); sustained peak memory MiB: 1147.45 → 1231.02 (7.28%) |
| motion-blur | 58.94 | — | 46.38 | 1142.45 | 1153.81 | Full operator | memory MiB: 1054.56 → 1142.45 (8.33%); sustained peak memory MiB: 1072.38 → 1153.81 (7.59%) |
| gaussian-blur | 58.90 | — | 45.62 | 1093.97 | 1103.88 | Full operator | memory MiB: 1022.63 → 1093.97 (6.98%); sustained peak memory MiB: 1030.66 → 1103.88 (7.10%) |
| slit-scan | 58.89 | — | 42.64 | 1087.44 | 1098.28 | Full operator | memory MiB: 1013.81 → 1087.44 (7.26%); sustained peak memory MiB: 1032.28 → 1098.28 (6.39%) |
| feedback | 58.92 | — | 42.76 | 1115.91 | 1126.91 | Full operator | memory MiB: 1056.84 → 1115.91 (5.59%); sustained peak memory MiB: 1066.03 → 1126.91 (5.71%) |
| levels | 58.04 | — | 49.55 | 1187.30 | 1205.34 | Full operator | memory MiB: 1127.48 → 1187.30 (5.30%); sustained peak memory MiB: 1145.73 → 1205.34 (5.20%) |
| curves | 58.96 | — | 49.45 | 1063.06 | 1084.84 | Full operator | memory MiB: 1011.48 → 1063.06 (5.10%); sustained peak memory MiB: 1028.67 → 1084.84 (5.46%) |
| hue-saturation | 58.87 | — | 45.90 | 1070.70 | 1089.83 | Full operator | memory MiB: 1014.34 → 1070.70 (5.56%); sustained peak memory MiB: 1036.78 → 1089.83 (5.12%) |
| slow-motion | 58.93 | — | 54.25 | 1581.59 | 1593.20 | Full operator | CPU %: 49.85 → 54.25 (8.83%); memory MiB: 1530.23 → 1581.59 (3.36%); sustained peak memory MiB: 1537.28 → 1593.20 (3.64%) |
| video-input | 57.98 | 16.45 | 32.91 | 1197.47 | 1396.94 | Full operator | FPS: 58.01 → 57.98 (-0.04%); memory MiB: 1162.14 → 1197.47 (3.04%); sustained peak memory MiB: 1181.05 → 1396.94 (18.28%) |
| audio-input | 58.96 | — | 62.15 | 1236.28 | 1254.27 | Full operator | CPU %: 59.87 → 62.15 (3.80%); memory MiB: 1196.49 → 1236.28 (3.33%); sustained peak memory MiB: 1223.94 → 1254.27 (2.48%) |
| audio-output | 57.94 | — | 94.86 | 1237.88 | 1249.69 | Full operator | FPS: 58.93 → 57.94 (-1.67%); CPU %: 67.25 → 94.86 (41.05%) |
| display | 58.96 | — | 51.51 | 1282.58 | 1305.78 | Full operator | No measured decrease |
| texture-share | 58.93 | — | 30.97 | 1136.38 | 1148.00 | Full operator | CPU %: 27.80 → 30.97 (11.39%) |
| key-trigger | 57.98 | — | 6.73 | 708.25 | 791.63 | Full operator | No measured decrease |
| osc-in | 57.97 | — | 5.80 | 714.16 | 724.97 | Full operator | FPS: 57.98 → 57.97 (-0.02%) |
| osc-out | 57.93 | — | 7.73 | 721.28 | 730.59 | Full operator | FPS: 57.98 → 57.93 (-0.09%) |
| table | 58.88 | — | 4.83 | 714.91 | 745.94 | Full operator | No measured decrease |
| text | 57.96 | — | 30.96 | 1107.34 | 1123.02 | Full operator | FPS: 57.98 → 57.96 (-0.04%) |
| value | 58.03 | — | 6.77 | 755.06 | 848.06 | Full operator | CPU %: 5.75 → 6.77 (17.67%); sustained peak memory MiB: 843.56 → 848.06 (0.53%) |
| value-curve | 58.00 | — | 6.81 | 899.44 | 924.38 | Full operator | No measured decrease |
| number-text | 57.95 | — | 5.78 | 772.61 | 796.70 | Full operator | No measured decrease |
| comparator | 57.98 | — | 4.85 | 785.97 | 809.91 | Full operator | FPS: 57.98 → 57.98 (-0.01%) |
| remap | 57.96 | — | 5.81 | 787.64 | 812.72 | Full operator | CPU %: 5.75 → 5.81 (1.02%) |
| switch | 57.97 | — | 5.80 | 796.78 | 824.74 | Full operator | FPS: 57.98 → 57.97 (-0.02%) |
| waveform | 58.01 | — | 63.20 | 1121.44 | 1126.59 | Full operator | FPS: 58.03 → 58.01 (-0.04%) |
| audio-analysis | 57.96 | — | 33.05 | 840.41 | 848.02 | Full operator | FPS: 57.99 → 57.96 (-0.04%) |
| video-laser | 58.00 | — | 55.67 | 1183.95 | 1200.22 | Full operator | FPS: 58.93 → 58.00 (-1.58%) |
| contours | 58.94 | — | 51.34 | 1203.99 | 1222.20 | Full operator | memory MiB: 1202.91 → 1203.99 (0.09%); sustained peak memory MiB: 1219.83 → 1222.20 (0.19%) |
| vector-shapes | 58.93 | — | 28.08 | 1183.85 | 1194.38 | Full operator | CPU %: 27.89 → 28.08 (0.69%) |
| model-player | 57.96 | — | 32.02 | 1195.10 | 1201.11 | Full operator | CPU %: 31.70 → 32.02 (1.03%) |
| wireframe | 58.81 | — | 39.98 | 1213.19 | 1224.31 | Full operator | FPS: 58.86 → 58.81 (-0.09%); memory MiB: 1185.80 → 1213.19 (2.31%); sustained peak memory MiB: 1189.41 → 1224.31 (2.93%) |
| vector-transform | 58.75 | — | 20.28 | 1230.41 | 1248.67 | Full operator | memory MiB: 1125.33 → 1230.41 (9.34%); sustained peak memory MiB: 1135.47 → 1248.67 (9.97%) |
| trim-paths | 58.87 | — | 18.36 | 1234.25 | 1248.19 | Full operator | memory MiB: 1129.08 → 1234.25 (9.31%); sustained peak memory MiB: 1152.75 → 1248.19 (8.28%) |
| vector-image | 58.91 | — | 30.94 | 1270.64 | 1297.94 | Full operator | memory MiB: 1162.67 → 1270.64 (9.29%); sustained peak memory MiB: 1174.55 → 1297.94 (10.51%) |
| laser-output | 58.04 | — | 14.53 | 1244.61 | 1262.03 | GPU preview; Helios unavailable | memory MiB: 1170.11 → 1244.61 (6.37%); sustained peak memory MiB: 1181.56 → 1262.03 (6.81%) |
| speech-to-text | 58.00 | — | 17.33 | 1660.24 | 1670.10 | Full operator | FPS: 58.90 → 58.00 (-1.53%); memory MiB: 1532.33 → 1660.24 (8.35%); sustained peak memory MiB: 1606.03 → 1670.10 (3.99%) |
| prompt-shaper | 57.97 | — | 5.82 | 852.19 | 868.25 | Full operator | No measured decrease |
| stream-diffusion | 59.01 | — | 54.77 | 5164.11 | 5182.91 | Full operator | CPU %: 43.00 → 54.77 (27.37%) |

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
| event-horizon | passed | 1 | 0 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
