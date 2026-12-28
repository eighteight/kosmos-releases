# Kosmos 0.1.160: darwin/arm64 performance

Source commit: 516beaf28ef97b74c8ae1eee1f3b133e51eef677

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.158.

Overall medians across 40 operators: FPS 58.01, CPU 44.29%, memory 1377.17 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.160/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.81 | — | 69.93 | 1312.92 | — | Full operator | FPS: 58.93 → 58.81 (-0.21%); CPU %: 68.05 → 69.93 (2.76%) |
| media:picture | 57.97 | — | 7.62 | 837.78 | — | Full operator | FPS: 58.00 → 57.97 (-0.04%) |
| media:audio | 57.96 | — | 72.59 | 1015.25 | — | Full operator | FPS: 57.98 → 57.96 (-0.03%); CPU %: 70.80 → 72.59 (2.53%); memory MiB: 974.08 → 1015.25 (4.23%) |
| shader | 58.96 | — | 66.43 | 1346.83 | — | Full operator | CPU %: 49.76 → 66.43 (33.51%); memory MiB: 1201.69 → 1346.83 (12.08%) |
| granular | 58.94 | — | 63.43 | 1509.75 | — | Full operator | FPS: 58.95 → 58.94 (-0.02%); CPU %: 62.43 → 63.43 (1.60%) |
| motion-blur | 59.97 | — | 100.80 | 1511.31 | — | Full operator | No measured decrease |
| gaussian-blur | 58.92 | — | 63.52 | 1404.23 | — | Full operator | FPS: 58.93 → 58.92 (-0.02%); CPU %: 62.75 → 63.52 (1.23%); memory MiB: 1396.99 → 1404.23 (0.52%) |
| slit-scan | 58.95 | — | 62.32 | 1329.00 | — | Full operator | CPU %: 61.17 → 62.32 (1.89%) |
| feedback | 58.88 | — | 63.08 | 1390.14 | — | Full operator | CPU %: 62.63 → 63.08 (0.72%) |
| levels | 58.95 | — | 64.50 | 1331.48 | — | Full operator | FPS: 58.96 → 58.95 (-0.01%) |
| curves | 58.96 | — | 63.59 | 1373.88 | — | Full operator | CPU %: 62.29 → 63.59 (2.08%) |
| hue-saturation | 57.98 | — | 64.01 | 1358.99 | — | Full operator | CPU %: 51.77 → 64.01 (23.63%); memory MiB: 1340.99 → 1358.99 (1.34%) |
| slow-motion | 56.03 | — | 62.54 | 1876.86 | — | Full operator | FPS: 58.96 → 56.03 (-4.97%); CPU %: 52.67 → 62.54 (18.74%) |
| video-input | 57.00 | 29.85 | 61.43 | 1527.14 | — | Full operator | FPS: 58.96 → 57.00 (-3.33%); CPU %: 57.98 → 61.43 (5.95%); memory MiB: 1507.06 → 1527.14 (1.33%) |
| audio-input | 58.94 | — | 44.54 | 1385.58 | — | Full operator | CPU %: 43.42 → 44.54 (2.58%); memory MiB: 1356.66 → 1385.58 (2.13%) |
| audio-output | 58.97 | — | 57.49 | 1425.13 | — | Full operator | No measured decrease |
| display | 58.89 | — | 38.39 | 1515.64 | — | Full operator | FPS: 58.90 → 58.89 (-0.01%); CPU %: 34.87 → 38.39 (10.09%); memory MiB: 1499.78 → 1515.64 (1.06%) |
| texture-share | 57.99 | — | 22.91 | 1445.49 | — | Full operator | CPU %: 21.96 → 22.91 (4.31%); memory MiB: 1411.02 → 1445.49 (2.44%) |
| key-trigger | 57.96 | — | 13.43 | 894.13 | — | Full operator | FPS: 58.00 → 57.96 (-0.07%) |
| osc-in | 57.99 | — | 15.29 | 912.10 | — | Full operator | FPS: 58.02 → 57.99 (-0.06%); CPU %: 14.34 → 15.29 (6.59%) |
| osc-out | 57.93 | — | 8.59 | 907.41 | — | Full operator | No measured decrease |
| table | 58.90 | — | 11.48 | 906.22 | — | Full operator | No measured decrease |
| text | 58.01 | — | 61.61 | 1425.97 | — | Full operator | FPS: 58.01 → 58.01 (-0.01%); CPU %: 57.47 → 61.61 (7.20%); memory MiB: 1425.08 → 1425.97 (0.06%) |
| value | 58.79 | — | 13.36 | 945.19 | — | Full operator | FPS: 58.94 → 58.79 (-0.24%); CPU %: 13.35 → 13.36 (0.02%) |
| value-curve | 58.01 | — | 14.34 | 1002.78 | — | Full operator | CPU %: 14.33 → 14.34 (0.09%) |
| number-text | 57.96 | — | 14.33 | 974.33 | — | Full operator | CPU %: 14.32 → 14.33 (0.04%) |
| comparator | 58.01 | — | 13.37 | 976.92 | — | Full operator | memory MiB: 976.64 → 976.92 (0.03%) |
| waveform | 58.89 | — | 50.26 | 1332.69 | — | Full operator | FPS: 58.93 → 58.89 (-0.07%); memory MiB: 1318.38 → 1332.69 (1.09%) |
| audio-analysis | 57.97 | — | 26.89 | 1073.81 | — | Full operator | FPS: 57.97 → 57.97 (-0.00%); memory MiB: 1065.14 → 1073.81 (0.81%) |
| video-laser | 58.92 | — | 42.57 | 1448.66 | — | Full operator | No measured decrease |
| contours | 58.95 | — | 55.02 | 1478.55 | — | Full operator | No measured decrease |
| vector-shapes | 58.95 | — | 44.04 | 1380.46 | — | Full operator | No measured decrease |
| model-player | 58.00 | — | 28.82 | 1430.38 | — | Full operator | memory MiB: 1336.38 → 1430.38 (7.03%) |
| wireframe | 57.98 | — | 50.00 | 1372.30 | — | Full operator | CPU %: 47.93 → 50.00 (4.31%); memory MiB: 1343.41 → 1372.30 (2.15%) |
| vector-transform | 57.98 | — | 42.06 | 1429.94 | — | Full operator | memory MiB: 1338.11 → 1429.94 (6.86%) |
| vector-image | 57.99 | — | 61.15 | 1503.96 | — | Full operator | CPU %: 60.64 → 61.15 (0.84%); memory MiB: 1489.58 → 1503.96 (0.97%) |
| laser-output | 57.96 | — | 40.25 | 1432.19 | — | GPU preview; Helios unavailable | CPU %: 40.13 → 40.25 (0.32%); memory MiB: 1393.32 → 1432.19 (2.79%) |
| speech-to-text | 55.97 | — | 21.01 | 1779.39 | — | Full operator | FPS: 58.94 → 55.97 (-5.05%); memory MiB: 1761.22 → 1779.39 (1.03%) |
| prompt-shaper | 55.89 | — | 16.19 | 1055.55 | — | Full operator | FPS: 57.95 → 55.89 (-3.56%) |
| stream-diffusion | 58.96 | — | 42.80 | 5164.38 | — | Full operator | FPS: 58.97 → 58.96 (-0.02%) |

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
