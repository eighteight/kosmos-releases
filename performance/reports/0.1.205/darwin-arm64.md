# Kosmos 0.1.205: darwin/arm64 performance

Source commit: e423297e53f02406d7172220c8570b647b60ea3b

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.204.

Overall medians across 48 operators: FPS 58.77, CPU 42.50%, memory 1159.94 MiB, sustained peak 1228.34 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.205/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 57.94 | — | 121.50 | 1109.67 | 1253.22 | Full operator | FPS: 58.95 → 57.94 (-1.72%); CPU %: 72.06 → 121.50 (68.61%) |
| media:picture | 58.82 | — | 16.28 | 668.53 | 878.56 | Full operator | CPU %: 12.43 → 16.28 (30.98%) |
| media:audio | 57.92 | — | 64.84 | 715.63 | 937.44 | Full operator | FPS: 57.97 → 57.92 (-0.09%) |
| shader | 58.04 | — | 54.04 | 1072.77 | 1096.98 | Full operator | FPS: 58.96 → 58.04 (-1.56%) |
| granular | 58.01 | — | 53.75 | 1227.80 | 1242.42 | Full operator | FPS: 58.92 → 58.01 (-1.54%); CPU %: 35.38 → 53.75 (51.92%) |
| motion-blur | 58.79 | — | 52.37 | 1133.58 | 1152.13 | Full operator | FPS: 58.96 → 58.79 (-0.29%) |
| gaussian-blur | 58.93 | — | 56.36 | 1095.81 | 1120.94 | Full operator | CPU %: 31.51 → 56.36 (78.87%) |
| crop | 58.02 | — | 51.53 | 1079.22 | 1084.52 | Full operator | FPS: 58.96 → 58.02 (-1.60%); CPU %: 31.61 → 51.53 (63.02%) |
| slit-scan | 58.89 | — | 56.57 | 1081.69 | 1097.61 | Full operator | FPS: 58.98 → 58.89 (-0.14%) |
| feedback | 58.86 | — | 50.54 | 1103.88 | 1113.28 | Full operator | FPS: 58.97 → 58.86 (-0.18%) |
| levels | 58.86 | — | 62.66 | 1202.59 | 1214.27 | Full operator | FPS: 58.95 → 58.86 (-0.15%); CPU %: 36.57 → 62.66 (71.36%) |
| curves | 58.89 | — | 51.66 | 1079.44 | 1093.14 | Full operator | FPS: 58.93 → 58.89 (-0.07%); CPU %: 32.51 → 51.66 (58.92%) |
| hue-saturation | 58.75 | — | 58.14 | 1089.74 | 1094.69 | Full operator | FPS: 58.92 → 58.75 (-0.29%); CPU %: 32.41 → 58.14 (79.41%) |
| slow-motion | 58.85 | — | 53.65 | 1608.77 | 1636.13 | Full operator | CPU %: 31.48 → 53.65 (70.42%) |
| video-input | 58.94 | 29.77 | 54.64 | 1257.94 | 1277.94 | Full operator | CPU %: 31.92 → 54.64 (71.19%) |
| audio-input | 58.92 | — | 64.73 | 1285.13 | 1311.30 | Full operator | CPU %: 39.97 → 64.73 (61.92%) |
| audio-output | 55.98 | — | 93.36 | 1322.03 | 1328.24 | Full operator | FPS: 56.98 → 55.98 (-1.75%); CPU %: 62.36 → 93.36 (49.71%) |
| display | 57.94 | — | 72.73 | 1386.08 | 1396.34 | Full operator | CPU %: 54.61 → 72.73 (33.18%) |
| texture-share | 58.02 | — | 39.15 | 1244.58 | 1261.75 | Full operator | CPU %: 25.19 → 39.15 (55.39%) |
| key-trigger | 58.02 | — | 12.43 | 822.42 | 912.30 | Full operator | No measured decrease |
| osc-in | 57.98 | — | 11.43 | 818.61 | 877.81 | Full operator | No measured decrease |
| osc-out | 57.99 | — | 13.37 | 843.88 | 866.99 | Full operator | CPU %: 12.37 → 13.37 (8.12%) |
| table | 58.92 | — | 9.55 | 840.64 | 877.53 | Full operator | No measured decrease |
| text | 57.99 | — | 40.97 | 1223.78 | 1243.44 | Full operator | CPU %: 35.19 → 40.97 (16.43%) |
| value | 58.90 | — | 9.55 | 884.41 | 985.69 | Full operator | No measured decrease |
| value-curve | 58.87 | — | 11.47 | 1021.52 | 1059.49 | Full operator | No measured decrease |
| number-text | 58.78 | — | 10.51 | 902.63 | 942.11 | Full operator | No measured decrease |
| comparator | 58.94 | — | 9.55 | 906.66 | 940.52 | Full operator | No measured decrease |
| remap | 58.94 | — | 9.56 | 928.83 | 957.97 | Full operator | No measured decrease |
| switch | 58.97 | — | 9.55 | 928.36 | 970.86 | Full operator | No measured decrease |
| waveform | 58.93 | — | 64.78 | 1255.17 | 1261.67 | Full operator | No measured decrease |
| audio-analysis | 57.95 | — | 41.07 | 970.52 | 981.11 | Full operator | No measured decrease |
| video-laser | 57.96 | — | 57.94 | 1294.77 | 1322.13 | Full operator | CPU %: 49.26 → 57.94 (17.61%) |
| contours | 58.87 | — | 58.18 | 1312.25 | 1331.20 | Full operator | CPU %: 33.51 → 58.18 (73.64%) |
| ocean | 58.00 | — | 50.94 | 1837.75 | 1852.17 | Full operator | CPU %: 35.59 → 50.94 (43.10%) |
| location | 58.83 | — | 10.72 | 1118.61 | 1170.47 | Full operator | CPU %: 8.59 → 10.72 (24.73%) |
| date | 58.88 | — | 9.55 | 1128.36 | 1163.58 | Full operator | CPU %: 8.60 → 9.55 (11.10%) |
| clouds | 57.95 | — | 38.28 | 1542.53 | 1556.89 | Full operator | CPU %: 18.28 → 38.28 (109.37%) |
| vector-shapes | 58.00 | — | 31.56 | 1507.88 | 1520.89 | Full operator | CPU %: 24.19 → 31.56 (30.47%) |
| model-player | 58.91 | — | 29.61 | 1524.72 | 1542.64 | Full operator | CPU %: 27.96 → 29.61 (5.92%) |
| wireframe | 57.98 | — | 54.52 | 1514.96 | 1529.39 | Full operator | CPU %: 34.84 → 54.52 (56.49%) |
| vector-transform | 57.99 | — | 23.08 | 1531.97 | 1540.13 | Full operator | No measured decrease |
| trim-paths | 57.95 | — | 20.99 | 1549.52 | 1561.49 | Full operator | No measured decrease |
| vector-image | 57.99 | — | 43.93 | 1595.49 | 1615.24 | Full operator | No measured decrease |
| laser-output | 57.99 | — | 22.90 | 1591.67 | 1604.67 | GPU preview; Helios unavailable | No measured decrease |
| speech-to-text | 57.97 | — | 21.04 | 1980.82 | 2007.68 | Full operator | No measured decrease |
| prompt-shaper | 58.94 | — | 10.55 | 1186.30 | 1296.02 | Full operator | No measured decrease |
| stream-diffusion | 58.93 | — | 44.92 | 5528.47 | 5561.36 | Full operator | CPU %: 29.16 → 44.92 (54.05%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 10 | 10 | GPU runtime |
| numbers-and-tables | passed | 3 | 3 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| event-horizon | passed | 1 | 0 | GPU preview; Helios unavailable |
| open-sea | passed | 4 | 4 | GPU runtime |
| above-the-clouds | passed | 3 | 3 | GPU runtime |
| bouncing-ball | passed | 2 | 2 | GPU runtime |
| game-of-life | passed | 1 | 0 | GPU runtime |
| smoke-and-clouds | passed | 2 | 2 | GPU runtime |
| drop-the-ball | passed | 2 | 2 | GPU runtime |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
