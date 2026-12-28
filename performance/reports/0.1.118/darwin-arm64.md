# Kosmos 0.1.118: darwin/arm64 performance

Source commit: 94f2456fe2e1fbf497043c1e95a8adbdd81d3d7f

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.116.

Overall medians across 29 operators: FPS 57.92, CPU 56.16%, memory 1306.61 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.118/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.03 | — | 73.97 | 1496.73 | — | Full operator | FPS: 56.67 → 56.03 (-1.14%); CPU %: 71.70 → 73.97 (3.17%) |
| media:picture | 58.91 | — | 36.29 | 1249.08 | — | Full operator | memory MiB: 935.98 → 1249.08 (33.45%) |
| media:audio | 57.96 | — | 68.04 | 1116.30 | — | Full operator | CPU %: 53.18 → 68.04 (27.94%); memory MiB: 910.83 → 1116.30 (22.56%) |
| shader | 26.99 | — | 175.92 | 1555.89 | — | Full operator | memory MiB: 1246.17 → 1555.89 (24.85%) |
| granular | 49.93 | — | 87.50 | 1645.22 | — | Full operator | memory MiB: 1290.16 → 1645.22 (27.52%) |
| motion-blur | 49.06 | — | 86.89 | 1551.83 | — | Full operator | memory MiB: 1174.86 → 1551.83 (32.09%) |
| slow-motion | 49.02 | — | 88.80 | 1998.16 | — | Full operator | memory MiB: 1638.48 → 1998.16 (21.95%) |
| video-input | 57.36 | 30.08 | 205.19 | 1616.75 | — | Full operator | memory MiB: 1212.27 → 1616.75 (33.37%) |
| audio-input | 58.98 | — | 33.54 | 1530.75 | — | Full operator | memory MiB: 1317.27 → 1530.75 (16.21%) |
| audio-output | 57.96 | — | 53.23 | 1507.22 | — | Full operator | FPS: 58.97 → 57.96 (-1.71%); memory MiB: 1285.44 → 1507.22 (17.25%) |
| display | 55.96 | — | 68.91 | 1597.09 | — | Full operator | memory MiB: 1394.48 → 1597.09 (14.53%) |
| texture-share | 56.95 | — | 56.16 | 1509.30 | — | Full operator | New — no baseline |
| key-trigger | 58.00 | — | 12.46 | 972.83 | — | Full operator | CPU %: 6.73 → 12.46 (85.22%); memory MiB: 754.25 → 972.83 (28.98%) |
| osc-in | 57.99 | — | 12.47 | 975.36 | — | Full operator | CPU %: 4.80 → 12.47 (159.67%); memory MiB: 752.64 → 975.36 (29.59%) |
| osc-out | 58.00 | — | 7.64 | 799.72 | — | Full operator | CPU %: 6.70 → 7.64 (14.01%); memory MiB: 756.89 → 799.72 (5.66%) |
| table | 57.92 | — | 5.72 | 800.56 | — | Full operator | FPS: 57.95 → 57.92 (-0.05%); CPU %: 4.79 → 5.72 (19.33%); memory MiB: 766.89 → 800.56 (4.39%) |
| text | 52.02 | — | 114.34 | 1221.89 | — | Full operator | FPS: 52.93 → 52.02 (-1.72%); CPU %: 87.58 → 114.34 (30.56%); memory MiB: 1179.19 → 1221.89 (3.62%) |
| value | 58.08 | — | 12.37 | 1092.61 | — | Full operator | CPU %: 4.81 → 12.37 (157.04%); memory MiB: 835.41 → 1092.61 (30.79%) |
| value-curve | 57.96 | — | 14.29 | 1054.86 | — | Full operator | FPS: 58.00 → 57.96 (-0.06%); CPU %: 5.77 → 14.29 (147.63%); memory MiB: 932.31 → 1054.86 (13.14%) |
| number-text | 57.97 | — | 13.40 | 1026.17 | — | Full operator | FPS: 57.97 → 57.97 (-0.00%); CPU %: 4.80 → 13.40 (179.16%); memory MiB: 808.03 → 1026.17 (27.00%) |
| comparator | 57.98 | — | 11.63 | 1010.08 | — | Full operator | CPU %: 4.82 → 11.63 (140.98%); memory MiB: 809.36 → 1010.08 (24.80%) |
| waveform | 57.92 | — | 64.70 | 1210.20 | — | Full operator | FPS: 57.95 → 57.92 (-0.05%); memory MiB: 1172.58 → 1210.20 (3.21%) |
| video-laser | 48.96 | — | 167.21 | 1477.81 | — | Full operator | CPU %: 143.28 → 167.21 (16.71%); memory MiB: 1363.92 → 1477.81 (8.35%) |
| contours | 47.53 | — | 154.76 | 1398.94 | — | Full operator | CPU %: 133.73 → 154.76 (15.73%); memory MiB: 1327.23 → 1398.94 (5.40%) |
| laser-output | 55.85 | — | 85.97 | 1380.03 | — | GPU preview; Helios unavailable | FPS: 56.94 → 55.85 (-1.91%); CPU %: 76.27 → 85.97 (12.72%); memory MiB: 1311.91 → 1380.03 (5.19%) |
| text-in | 58.00 | — | 4.79 | 836.67 | — | Full operator | No measured decrease |
| speech-to-text | 57.92 | — | 9.58 | 1306.61 | — | Full operator | FPS: 57.97 → 57.92 (-0.09%); CPU %: 8.66 → 9.58 (10.62%) |
| prompt-shaper | 57.94 | — | 5.73 | 858.97 | — | Full operator | FPS: 57.97 → 57.94 (-0.05%); CPU %: 4.80 → 5.73 (19.21%) |
| stream-diffusion | 51.97 | — | 166.65 | 5500.39 | — | Full operator | CPU %: 140.49 → 166.65 (18.62%); memory MiB: 5485.42 → 5500.39 (0.27%) |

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
