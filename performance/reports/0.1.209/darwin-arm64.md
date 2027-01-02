# Kosmos 0.1.209: darwin/arm64 performance

Source commit: 024b328ad492a5ddeeae43a118ade3e98798111b

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.207.

Overall medians across 48 operators: FPS 57.97, CPU 36.26%, memory 1182.56 MiB, sustained peak 1215.31 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.209/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 57.97 | — | 102.58 | 999.06 | 1013.05 | Full operator | FPS: 58.00 → 57.97 (-0.05%); CPU %: 72.34 → 102.58 (41.79%) |
| media:picture | 58.92 | — | 20.40 | 608.55 | 772.86 | Full operator | CPU %: 17.28 → 20.40 (18.03%) |
| media:audio | 57.93 | — | 71.03 | 658.27 | 666.05 | Full operator | FPS: 57.97 → 57.93 (-0.07%) |
| shader | 58.93 | — | 75.84 | 978.23 | 1016.08 | Full operator | FPS: 58.98 → 58.93 (-0.08%) |
| granular | 58.93 | — | 66.42 | 1167.37 | 1176.89 | Full operator | CPU %: 39.63 → 66.42 (67.60%) |
| motion-blur | 58.94 | — | 69.23 | 1070.09 | 1108.64 | Full operator | FPS: 58.99 → 58.94 (-0.08%) |
| gaussian-blur | 58.97 | — | 63.35 | 1021.12 | 1029.70 | Full operator | CPU %: 35.74 → 63.35 (77.26%) |
| crop | 58.97 | — | 61.38 | 1003.16 | 1020.22 | Full operator | CPU %: 34.92 → 61.38 (75.76%) |
| slit-scan | 58.93 | — | 61.45 | 1018.20 | 1037.11 | Full operator | FPS: 58.97 → 58.93 (-0.06%) |
| feedback | 58.96 | — | 62.71 | 1051.22 | 1071.37 | Full operator | FPS: 58.96 → 58.96 (-0.00%) |
| levels | 58.94 | — | 56.46 | 1133.22 | 1156.55 | Full operator | FPS: 58.97 → 58.94 (-0.05%); CPU %: 35.84 → 56.46 (57.55%) |
| curves | 58.95 | — | 67.90 | 1024.22 | 1033.45 | Full operator | FPS: 58.99 → 58.95 (-0.06%); CPU %: 36.59 → 67.90 (85.57%) |
| hue-saturation | 58.89 | — | 51.08 | 1028.73 | 1040.84 | Full operator | FPS: 58.94 → 58.89 (-0.08%); CPU %: 34.75 → 51.08 (47.01%) |
| slow-motion | 59.00 | — | 55.62 | 1543.84 | 1568.73 | Full operator | CPU %: 36.02 → 55.62 (54.42%) |
| video-input | 59.00 | 29.95 | 41.86 | 1181.28 | 1195.13 | Full operator | CPU %: 40.85 → 41.86 (2.45%) |
| audio-input | 58.01 | — | 67.65 | 1212.86 | 1243.03 | Full operator | CPU %: 42.73 → 67.65 (58.31%) |
| audio-output | 57.98 | — | 89.93 | 1246.52 | 1310.33 | Full operator | CPU %: 57.78 → 89.93 (55.66%) |
| display | 58.96 | — | 56.37 | 1475.81 | 1507.88 | Full operator | No measured decrease |
| texture-share | 58.88 | — | 32.70 | 1400.67 | 1455.70 | Full operator | CPU %: 30.79 → 32.70 (6.21%) |
| key-trigger | 57.95 | — | 21.11 | 870.14 | 904.88 | Full operator | No measured decrease |
| osc-in | 57.95 | — | 79.74 | 1133.33 | 1140.49 | Full operator | No measured decrease |
| osc-out | 58.09 | — | 14.42 | 909.06 | 1014.16 | Full operator | CPU %: 14.40 → 14.42 (0.13%) |
| table | 57.96 | — | 18.37 | 888.16 | 953.33 | Full operator | CPU %: 18.24 → 18.37 (0.69%) |
| text | 57.97 | — | 29.79 | 1336.30 | 1380.55 | Full operator | No measured decrease |
| value | 57.96 | — | 20.20 | 923.61 | 975.77 | Full operator | CPU %: 18.48 → 20.20 (9.33%) |
| value-curve | 58.01 | — | 21.23 | 1063.49 | 1116.38 | Full operator | CPU %: 20.26 → 21.23 (4.79%); memory MiB: 1028.22 → 1063.49 (3.43%); sustained peak memory MiB: 1103.19 → 1116.38 (1.20%) |
| number-text | 58.00 | — | 20.25 | 953.78 | 1001.77 | Full operator | CPU %: 19.21 → 20.25 (5.43%) |
| comparator | 57.99 | — | 19.49 | 972.35 | 1022.22 | Full operator | No measured decrease |
| remap | 58.01 | — | 20.18 | 974.33 | 1020.45 | Full operator | No measured decrease |
| switch | 57.97 | — | 20.18 | 991.47 | 1040.05 | Full operator | CPU %: 20.15 → 20.18 (0.16%) |
| waveform | 58.01 | — | 104.37 | 1608.22 | 1631.05 | Full operator | CPU %: 102.65 → 104.37 (1.67%); sustained peak memory MiB: 1631.02 → 1631.05 (0.00%) |
| audio-analysis | 54.93 | — | 89.53 | 1311.77 | 1321.55 | Full operator | No measured decrease |
| video-laser | 55.98 | — | 38.84 | 1553.19 | 1592.24 | Full operator | FPS: 55.99 → 55.98 (-0.01%); memory MiB: 1456.81 → 1553.19 (6.62%) |
| contours | 56.89 | — | 32.53 | 1562.21 | 1621.00 | Full operator | FPS: 56.90 → 56.89 (-0.02%); memory MiB: 1526.31 → 1562.21 (2.35%); sustained peak memory MiB: 1571.72 → 1621.00 (3.14%) |
| ocean | 56.00 | — | 37.70 | 2033.33 | 2068.50 | Full operator | CPU %: 35.03 → 37.70 (7.63%); memory MiB: 1973.02 → 2033.33 (3.06%); sustained peak memory MiB: 2067.11 → 2068.50 (0.07%) |
| location | 55.90 | — | 7.78 | 1183.83 | 1403.33 | Full operator | FPS: 55.97 → 55.90 (-0.14%); sustained peak memory MiB: 1342.33 → 1403.33 (4.54%) |
| date | 55.91 | — | 8.65 | 1191.92 | 1235.49 | Full operator | FPS: 56.93 → 55.91 (-1.80%) |
| clouds | 55.98 | — | 26.92 | 1641.53 | 1674.92 | Full operator | FPS: 56.91 → 55.98 (-1.64%) |
| vector-shapes | 56.81 | — | 28.45 | 1579.52 | 1648.42 | Full operator | FPS: 56.88 → 56.81 (-0.12%) |
| model-player | 55.90 | — | 31.09 | 1650.69 | 1684.47 | Full operator | FPS: 56.90 → 55.90 (-1.76%) |
| wireframe | 55.91 | — | 34.82 | 1599.19 | 1678.30 | Full operator | FPS: 55.97 → 55.91 (-0.12%) |
| vector-transform | 55.93 | — | 26.22 | 1628.91 | 1691.28 | Full operator | FPS: 56.82 → 55.93 (-1.55%); sustained peak memory MiB: 1689.35 → 1691.28 (0.11%) |
| trim-paths | 55.92 | — | 25.92 | 1629.92 | 1670.89 | Full operator | FPS: 56.94 → 55.92 (-1.80%) |
| vector-image | 56.90 | — | 93.18 | 2079.30 | 2112.47 | Full operator | CPU %: 89.69 → 93.18 (3.89%); memory MiB: 1992.80 → 2079.30 (4.34%); sustained peak memory MiB: 2032.56 → 2112.47 (3.93%) |
| laser-output | 55.97 | — | 27.00 | 1724.42 | 1769.30 | GPU preview; Helios unavailable | FPS: 56.85 → 55.97 (-1.55%); memory MiB: 1719.86 → 1724.42 (0.27%) |
| speech-to-text | 54.94 | — | 88.70 | 2452.25 | 2470.78 | Full operator | memory MiB: 2439.64 → 2452.25 (0.52%); sustained peak memory MiB: 2451.71 → 2470.78 (0.78%) |
| prompt-shaper | 55.96 | — | 19.29 | 1294.36 | 1578.74 | Full operator | FPS: 56.92 → 55.96 (-1.69%) |
| stream-diffusion | 56.89 | — | 33.26 | 5675.97 | 5721.54 | Full operator | No measured decrease |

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
