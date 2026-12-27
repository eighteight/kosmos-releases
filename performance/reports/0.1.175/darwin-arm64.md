# Kosmos 0.1.175: darwin/arm64 performance

Source commit: 3d1b7c5f069a6859cf0b7b2dfb0bfd1eb9cab477

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.172. Performance decreases: 52 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.172 across 42 matched operators: FPS -0.32%, CPU -3.30%, memory -18.86%, peak memory -20.42%, camera capture FPS +0.45%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.175/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.96 | — | 72.55 | 1287.12 | 1323.42 | Full operator | cpu: 71.64 → 72.55 (1.26%) |
| media:picture | 57.95 | — | 10.60 | 959.64 | 1138.67 | Full operator | fps: 58.02 → 57.95 (-0.12%); cpu: 9.48 → 10.60 (11.87%); memoryBytes: 927038536.00 → 1006255248.00 (8.55%) |
| media:audio | 57.99 | — | 66.73 | 1050.00 | 1206.88 | Full operator | fps: 58.95 → 57.99 (-1.62%) |
| shader | 58.00 | — | 41.67 | 1069.16 | 1096.31 | Full operator | fps: 59.92 → 58.00 (-3.21%) |
| granular | 58.94 | — | 41.43 | 1230.20 | 1266.20 | Full operator | cpu: 35.23 → 41.43 (17.60%) |
| motion-blur | 58.93 | — | 34.62 | 1167.58 | 1174.30 | Full operator | fps: 59.91 → 58.93 (-1.64%) |
| gaussian-blur | 58.11 | — | 51.87 | 1117.67 | 1129.00 | Full operator | cpu: 31.40 → 51.87 (65.20%) |
| slit-scan | 58.87 | — | 49.64 | 1117.34 | 1133.81 | Full operator | fps: 59.98 → 58.87 (-1.85%) |
| feedback | 58.87 | — | 50.56 | 1137.66 | 1159.17 | Full operator | fps: 58.96 → 58.87 (-0.16%) |
| levels | 57.96 | — | 53.73 | 1238.70 | 1255.52 | Full operator | fps: 58.96 → 57.96 (-1.69%); cpu: 32.37 → 53.73 (66.00%) |
| curves | 58.00 | — | 57.97 | 1106.59 | 1142.44 | Full operator | fps: 58.94 → 58.00 (-1.60%); cpu: 31.69 → 57.97 (82.92%) |
| hue-saturation | 58.00 | — | 50.73 | 1088.59 | 1113.83 | Full operator | fps: 58.00 → 58.00 (-0.00%); cpu: 28.73 → 50.73 (76.61%) |
| slow-motion | 58.89 | — | 60.69 | 1602.23 | 1626.88 | Full operator | fps: 58.90 → 58.89 (-0.01%); cpu: 33.32 → 60.69 (82.17%) |
| video-input | 58.01 | 29.86 | 51.61 | 1247.83 | 1257.42 | Full operator | fps: 58.95 → 58.01 (-1.59%); cpu: 39.28 → 51.61 (31.37%) |
| audio-input | 58.03 | — | 66.10 | 1265.45 | 1299.20 | Full operator | fps: 58.84 → 58.03 (-1.37%); cpu: 44.04 → 66.10 (50.10%) |
| audio-output | 56.97 | — | 94.02 | 1279.05 | 1309.49 | Full operator | fps: 59.01 → 56.97 (-3.46%); cpu: 60.03 → 94.02 (56.60%) |
| display | 57.98 | — | 61.19 | 1319.03 | 1335.70 | Full operator | fps: 58.95 → 57.98 (-1.65%); cpu: 56.69 → 61.19 (7.94%) |
| texture-share | 58.01 | — | 39.01 | 1177.89 | 1194.47 | Full operator | cpu: 24.73 → 39.01 (57.72%) |
| key-trigger | 57.94 | — | 7.63 | 755.31 | 847.92 | Full operator | fps: 57.96 → 57.94 (-0.04%) |
| osc-in | 57.97 | — | 7.62 | 760.20 | 788.41 | Full operator | fps: 58.89 → 57.97 (-1.55%) |
| osc-out | 57.92 | — | 9.51 | 775.64 | 783.34 | Full operator | fps: 57.94 → 57.92 (-0.04%); cpu: 8.58 → 9.51 (10.92%) |
| table | 58.00 | — | 5.69 | 773.14 | 801.45 | Full operator | fps: 58.81 → 58.00 (-1.38%) |
| text | 58.00 | — | 39.04 | 1157.06 | 1175.74 | Full operator | cpu: 27.64 → 39.04 (41.26%) |
| value | 58.03 | — | 5.73 | 814.61 | 898.28 | Full operator | fps: 58.92 → 58.03 (-1.51%) |
| value-curve | 57.95 | — | 8.54 | 951.44 | 984.06 | Full operator | fps: 58.03 → 57.95 (-0.13%) |
| number-text | 57.95 | — | 6.69 | 833.55 | 867.88 | Full operator | No decreases |
| comparator | 57.96 | — | 7.58 | 841.84 | 877.20 | Full operator | fps: 57.99 → 57.96 (-0.05%) |
| remap | 57.95 | — | 5.69 | 824.84 | 876.33 | Full operator | fps: 57.97 → 57.95 (-0.04%) |
| switch | 57.96 | — | 5.76 | 839.31 | 861.11 | Full operator | fps: 58.00 → 57.96 (-0.07%) |
| waveform | 58.02 | — | 62.86 | 1158.41 | 1184.25 | Full operator | fps: 59.00 → 58.02 (-1.65%) |
| audio-analysis | 57.97 | — | 32.50 | 908.99 | 930.42 | Full operator | No decreases |
| video-laser | 58.92 | — | 54.70 | 1255.41 | 1279.10 | Full operator | fps: 58.93 → 58.92 (-0.02%); cpu: 38.55 → 54.70 (41.88%) |
| contours | 58.91 | — | 44.97 | 1281.86 | 1299.64 | Full operator | fps: 58.97 → 58.91 (-0.09%); cpu: 31.50 → 44.97 (42.76%) |
| vector-shapes | 58.00 | — | 35.36 | 1150.92 | 1163.77 | Full operator | fps: 58.92 → 58.00 (-1.56%); cpu: 27.75 → 35.36 (27.40%) |
| model-player | 57.99 | — | 35.31 | 1179.36 | 1187.64 | Full operator | cpu: 31.68 → 35.31 (11.46%) |
| wireframe | 58.84 | — | 47.96 | 1177.16 | 1188.20 | Full operator | cpu: 36.39 → 47.96 (31.79%) |
| vector-transform | 57.99 | — | 15.18 | 1209.00 | 1230.25 | Full operator | No decreases |
| vector-image | 58.02 | — | 35.24 | 1235.42 | 1251.06 | Full operator | fps: 58.92 → 58.02 (-1.52%); cpu: 25.62 → 35.24 (37.52%) |
| laser-output | 57.97 | — | 21.81 | 1218.22 | 1247.06 | GPU preview; Helios unavailable | fps: 57.98 → 57.97 (-0.01%) |
| speech-to-text | 57.93 | — | 21.90 | 1593.47 | 1674.44 | Full operator | No decreases |
| prompt-shaper | 57.95 | — | 6.65 | 878.16 | 972.74 | Full operator | No decreases |
| stream-diffusion | 58.95 | — | 56.96 | 5221.53 | 5238.07 | Full operator | cpu: 36.87 → 56.96 (54.48%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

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
