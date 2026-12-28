# Kosmos 0.1.181: darwin/arm64 performance

Source commit: 35937a1a3d572cf25281b90d5c7d0a842831c914

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.179.

Overall medians across 42 operators: FPS 57.99, CPU 30.81%, memory 1421.40 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.181/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.01 | — | 77.01 | 1335.50 | — | Full operator | FPS: 58.95 → 58.01 (-1.59%); CPU %: 73.57 → 77.01 (4.67%) |
| media:picture | 57.95 | — | 10.60 | 987.58 | — | Full operator | FPS: 57.98 → 57.95 (-0.05%); CPU %: 7.71 → 10.60 (37.55%); memory MiB: 858.75 → 987.58 (15.00%) |
| media:audio | 58.92 | — | 102.78 | 1196.94 | — | Full operator | FPS: 58.95 → 58.92 (-0.04%); CPU %: 97.34 → 102.78 (5.59%) |
| shader | 59.03 | — | 108.13 | 1538.77 | — | Full operator | CPU %: 52.72 → 108.13 (105.11%); memory MiB: 1142.95 → 1538.77 (34.63%) |
| granular | 58.07 | — | 33.89 | 1593.61 | — | Full operator | FPS: 58.89 → 58.07 (-1.40%); memory MiB: 1300.33 → 1593.61 (22.55%) |
| motion-blur | 59.03 | — | 104.21 | 1571.16 | — | Full operator | CPU %: 49.46 → 104.21 (110.70%); memory MiB: 1218.28 → 1571.16 (28.96%) |
| gaussian-blur | 58.93 | — | 29.11 | 1408.14 | — | Full operator | FPS: 58.95 → 58.93 (-0.03%); memory MiB: 1177.69 → 1408.14 (19.57%) |
| slit-scan | 59.88 | — | 93.52 | 1494.20 | — | Full operator | CPU %: 43.82 → 93.52 (113.43%); memory MiB: 1178.70 → 1494.20 (26.77%) |
| feedback | 58.98 | — | 94.58 | 1564.02 | — | Full operator | CPU %: 49.17 → 94.58 (92.37%); memory MiB: 1209.44 → 1564.02 (29.32%) |
| levels | 58.93 | — | 32.08 | 1449.97 | — | Full operator | memory MiB: 1293.67 → 1449.97 (12.08%) |
| curves | 58.91 | — | 29.06 | 1431.84 | — | Full operator | memory MiB: 1173.23 → 1431.84 (22.04%) |
| hue-saturation | 58.93 | — | 27.77 | 1383.38 | — | Full operator | memory MiB: 1174.70 → 1383.38 (17.76%) |
| slow-motion | 58.96 | — | 32.08 | 1927.52 | — | Full operator | memory MiB: 1845.81 → 1927.52 (4.43%) |
| video-input | 57.86 | 29.96 | 35.84 | 1495.99 | — | Full operator | FPS: 58.88 → 57.86 (-1.74%); memory MiB: 1465.06 → 1495.99 (2.11%) |
| audio-input | 56.02 | — | 43.54 | 1376.39 | — | Full operator | FPS: 57.98 → 56.02 (-3.37%); CPU %: 41.50 → 43.54 (4.92%); memory MiB: 1366.64 → 1376.39 (0.71%) |
| audio-output | 56.92 | — | 61.50 | 1440.16 | — | Full operator | FPS: 58.98 → 56.92 (-3.49%); CPU %: 60.22 → 61.50 (2.12%); memory MiB: 1414.70 → 1440.16 (1.80%) |
| display | 58.94 | — | 54.28 | 1574.30 | — | Full operator | FPS: 59.00 → 58.94 (-0.11%); memory MiB: 1556.33 → 1574.30 (1.15%) |
| texture-share | 58.91 | — | 23.13 | 1536.86 | — | Full operator | memory MiB: 1440.47 → 1536.86 (6.69%) |
| key-trigger | 57.94 | — | 14.47 | 955.49 | — | Full operator | FPS: 57.97 → 57.94 (-0.06%); CPU %: 14.37 → 14.47 (0.67%); memory MiB: 925.42 → 955.49 (3.25%) |
| osc-in | 57.96 | — | 81.88 | 1158.42 | — | Full operator | No measured decrease |
| osc-out | 57.92 | — | 9.59 | 967.72 | — | Full operator | FPS: 57.94 → 57.92 (-0.04%); CPU %: 8.61 → 9.59 (11.35%); memory MiB: 957.56 → 967.72 (1.06%) |
| table | 57.95 | — | 12.56 | 954.45 | — | Full operator | FPS: 58.04 → 57.95 (-0.17%); CPU %: 12.38 → 12.56 (1.52%) |
| text | 58.01 | — | 29.05 | 1395.85 | — | Full operator | CPU %: 28.49 → 29.05 (1.96%); memory MiB: 1390.08 → 1395.85 (0.41%) |
| value | 57.92 | — | 12.47 | 980.28 | — | Full operator | FPS: 58.01 → 57.92 (-0.15%) |
| value-curve | 57.95 | — | 14.38 | 1026.86 | — | Full operator | FPS: 58.00 → 57.95 (-0.08%); CPU %: 14.37 → 14.38 (0.06%) |
| number-text | 57.92 | — | 14.51 | 995.91 | — | Full operator | FPS: 57.95 → 57.92 (-0.05%) |
| comparator | 57.96 | — | 14.49 | 1006.77 | — | Full operator | FPS: 57.98 → 57.96 (-0.03%); CPU %: 14.37 → 14.49 (0.83%) |
| remap | 57.94 | — | 13.59 | 1019.77 | — | Full operator | FPS: 57.99 → 57.94 (-0.08%); memory MiB: 1010.81 → 1019.77 (0.89%) |
| switch | 57.99 | — | 14.47 | 1033.80 | — | Full operator | memory MiB: 1025.75 → 1033.80 (0.78%) |
| waveform | 58.93 | — | 111.16 | 1552.61 | — | Full operator | CPU %: 101.49 → 111.16 (9.52%) |
| audio-analysis | 57.96 | — | 98.30 | 1273.38 | — | Full operator | CPU %: 92.64 → 98.30 (6.11%) |
| video-laser | 58.94 | — | 37.80 | 1447.50 | — | Full operator | CPU %: 37.47 → 37.80 (0.88%) |
| contours | 58.89 | — | 30.86 | 1527.80 | — | Full operator | CPU %: 30.36 → 30.86 (1.63%) |
| vector-shapes | 58.90 | — | 28.02 | 1403.85 | — | Full operator | No measured decrease |
| model-player | 57.97 | — | 30.77 | 1465.72 | — | Full operator | CPU %: 28.59 → 30.77 (7.62%) |
| wireframe | 57.96 | — | 34.95 | 1415.46 | — | Full operator | memory MiB: 1387.80 → 1415.46 (1.99%) |
| vector-transform | 57.97 | — | 22.14 | 1427.35 | — | Full operator | CPU %: 20.96 → 22.14 (5.61%) |
| vector-image | 57.98 | — | 26.07 | 1464.83 | — | Full operator | CPU %: 21.88 → 26.07 (19.12%) |
| laser-output | 57.96 | — | 22.12 | 1450.08 | — | GPU preview; Helios unavailable | CPU %: 18.11 → 22.12 (22.14%); memory MiB: 1432.49 → 1450.08 (1.23%) |
| speech-to-text | 57.98 | — | 91.71 | 2146.38 | — | Full operator | CPU %: 85.75 → 91.71 (6.95%) |
| prompt-shaper | 57.95 | — | 14.46 | 1119.85 | — | Full operator | No measured decrease |
| stream-diffusion | 58.96 | — | 38.08 | 5442.91 | — | Full operator | CPU %: 35.93 → 38.08 (5.98%); memory MiB: 5436.04 → 5442.91 (0.13%) |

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
