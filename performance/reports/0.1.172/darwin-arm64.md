# Kosmos 0.1.172: darwin/arm64 performance

Source commit: b2caabd0ef0170f0f5acc407488ea6a42bc0926e

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.170.

Overall medians across 42 operators: FPS 58.42, CPU 31.68%, memory 1423.78 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.172/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.00 | — | 71.64 | 1348.58 | — | Full operator | FPS: 58.80 → 58.00 (-1.37%); memory MiB: 1336.52 → 1348.58 (0.90%) |
| media:picture | 58.02 | — | 9.48 | 884.09 | — | Full operator | CPU %: 7.60 → 9.48 (24.81%); memory MiB: 832.73 → 884.09 (6.17%) |
| media:audio | 58.95 | — | 90.81 | 1263.63 | — | Full operator | memory MiB: 1189.95 → 1263.63 (6.19%) |
| shader | 59.92 | — | 104.15 | 1590.33 | — | Full operator | FPS: 59.95 → 59.92 (-0.05%); memory MiB: 1569.72 → 1590.33 (1.31%) |
| granular | 58.91 | — | 35.23 | 1644.66 | — | Full operator | memory MiB: 1613.17 → 1644.66 (1.95%) |
| motion-blur | 59.91 | — | 100.07 | 1615.16 | — | Full operator | FPS: 59.92 → 59.91 (-0.02%); memory MiB: 1602.67 → 1615.16 (0.78%) |
| gaussian-blur | 58.03 | — | 31.40 | 1428.80 | — | Full operator | FPS: 58.94 → 58.03 (-1.54%) |
| slit-scan | 59.98 | — | 84.97 | 1559.38 | — | Full operator | memory MiB: 1543.33 → 1559.38 (1.04%) |
| feedback | 58.96 | — | 88.00 | 1611.78 | — | Full operator | FPS: 58.97 → 58.96 (-0.02%); memory MiB: 1585.69 → 1611.78 (1.65%) |
| levels | 58.96 | — | 32.37 | 1475.56 | — | Full operator | memory MiB: 1457.19 → 1475.56 (1.26%) |
| curves | 58.94 | — | 31.69 | 1456.02 | — | Full operator | FPS: 58.96 → 58.94 (-0.03%); memory MiB: 1450.41 → 1456.02 (0.39%) |
| hue-saturation | 58.00 | — | 28.73 | 1424.75 | — | Full operator | FPS: 58.98 → 58.00 (-1.66%); memory MiB: 1398.24 → 1424.75 (1.90%) |
| slow-motion | 58.90 | — | 33.32 | 1959.55 | — | Full operator | FPS: 58.91 → 58.90 (-0.02%); memory MiB: 1935.39 → 1959.55 (1.25%) |
| video-input | 58.95 | 29.73 | 39.28 | 1468.14 | — | Full operator | CPU %: 34.32 → 39.28 (14.45%) |
| audio-input | 58.84 | — | 44.04 | 1365.45 | — | Full operator | memory MiB: 1343.94 → 1365.45 (1.60%) |
| audio-output | 59.01 | — | 60.03 | 1412.28 | — | Full operator | No measured decrease |
| display | 58.95 | — | 56.69 | 1541.11 | — | Full operator | memory MiB: 1527.22 → 1541.11 (0.91%) |
| texture-share | 57.97 | — | 24.73 | 1479.99 | — | Full operator | No measured decrease |
| key-trigger | 57.96 | — | 15.41 | 950.77 | — | Full operator | memory MiB: 944.20 → 950.77 (0.70%) |
| osc-in | 58.89 | — | 79.58 | 1177.47 | — | Full operator | No measured decrease |
| osc-out | 57.94 | — | 8.58 | 972.72 | — | Full operator | memory MiB: 968.36 → 972.72 (0.45%) |
| table | 58.81 | — | 13.36 | 981.00 | — | Full operator | memory MiB: 968.39 → 981.00 (1.30%) |
| text | 57.95 | — | 27.64 | 1422.81 | — | Full operator | memory MiB: 1398.86 → 1422.81 (1.71%) |
| value | 58.92 | — | 13.38 | 1016.31 | — | Full operator | memory MiB: 985.19 → 1016.31 (3.16%) |
| value-curve | 58.03 | — | 15.42 | 1064.10 | — | Full operator | memory MiB: 1028.31 → 1064.10 (3.48%) |
| number-text | 57.95 | — | 16.21 | 1029.13 | — | Full operator | memory MiB: 1003.69 → 1029.13 (2.53%) |
| comparator | 57.99 | — | 16.24 | 1040.77 | — | Full operator | CPU %: 16.20 → 16.24 (0.26%); memory MiB: 1011.80 → 1040.77 (2.86%) |
| remap | 57.97 | — | 15.22 | 1056.81 | — | Full operator | New — no baseline |
| switch | 58.00 | — | 16.18 | 1065.77 | — | Full operator | New — no baseline |
| waveform | 59.00 | — | 103.46 | 1542.61 | — | Full operator | memory MiB: 1509.10 → 1542.61 (2.22%) |
| audio-analysis | 57.96 | — | 93.48 | 1286.10 | — | Full operator | memory MiB: 1233.92 → 1286.10 (4.23%) |
| video-laser | 58.93 | — | 38.55 | 1479.58 | — | Full operator | memory MiB: 1456.33 → 1479.58 (1.60%) |
| contours | 58.97 | — | 31.50 | 1538.99 | — | Full operator | memory MiB: 1530.96 → 1538.99 (0.52%) |
| vector-shapes | 58.92 | — | 27.75 | 1403.85 | — | Full operator | No measured decrease |
| model-player | 57.99 | — | 31.68 | 1460.69 | — | Full operator | CPU %: 31.35 → 31.68 (1.05%) |
| wireframe | 58.01 | — | 36.39 | 1410.63 | — | Full operator | CPU %: 33.52 → 36.39 (8.55%) |
| vector-transform | 57.99 | — | 21.11 | 1422.24 | — | Full operator | No measured decrease |
| vector-image | 58.92 | — | 25.62 | 1463.85 | — | Full operator | CPU %: 25.55 → 25.62 (0.28%) |
| laser-output | 57.98 | — | 21.89 | 1425.41 | — | GPU preview; Helios unavailable | No measured decrease |
| speech-to-text | 55.93 | — | 90.76 | 2162.57 | — | Full operator | CPU %: 87.69 → 90.76 (3.49%); memory MiB: 2151.14 → 2162.57 (0.53%) |
| prompt-shaper | 55.00 | — | 17.20 | 1129.83 | — | Full operator | FPS: 55.89 → 55.00 (-1.58%) |
| stream-diffusion | 56.89 | — | 36.87 | 5449.39 | — | Full operator | FPS: 58.97 → 56.89 (-3.53%); memory MiB: 5438.82 → 5449.39 (0.19%) |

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
