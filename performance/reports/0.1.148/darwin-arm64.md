# Kosmos 0.1.148: darwin/arm64 performance

Source commit: c9cf6756425891bcaa4c1cfb5420bb2d923a511f

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.145.

Overall medians across 41 operators: FPS 55.93, CPU 48.53%, memory 1545.38 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.148/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 54.03 | — | 71.59 | 1507.30 | — | Full operator | FPS: 56.90 → 54.03 (-5.05%); CPU %: 68.31 → 71.59 (4.80%); memory MiB: 1500.69 → 1507.30 (0.44%) |
| media:picture | 56.89 | — | 34.67 | 1277.70 | — | Full operator | FPS: 58.43 → 56.89 (-2.64%) |
| media:audio | 55.95 | — | 74.41 | 1060.75 | — | Full operator | FPS: 57.97 → 55.95 (-3.48%); CPU %: 71.29 → 74.41 (4.38%); memory MiB: 1033.70 → 1060.75 (2.62%) |
| shader | 26.96 | — | 176.87 | 1659.77 | — | Full operator | FPS: 28.97 → 26.96 (-6.96%); CPU %: 169.00 → 176.87 (4.66%); memory MiB: 1576.31 → 1659.77 (5.29%) |
| granular | 47.92 | — | 83.59 | 1733.75 | — | Full operator | FPS: 49.99 → 47.92 (-4.13%); memory MiB: 1627.36 → 1733.75 (6.54%) |
| motion-blur | 47.90 | — | 84.46 | 1633.49 | — | Full operator | FPS: 49.92 → 47.90 (-4.04%); memory MiB: 1542.75 → 1633.49 (5.88%) |
| gaussian-blur | 47.94 | — | 156.76 | 1734.61 | — | Full operator | FPS: 49.02 → 47.94 (-2.21%); CPU %: 153.15 → 156.76 (2.36%); memory MiB: 1646.34 → 1734.61 (5.36%) |
| slit-scan | 47.99 | — | 90.25 | 1516.06 | — | Full operator | FPS: 49.96 → 47.99 (-3.95%); CPU %: 85.66 → 90.25 (5.37%) |
| feedback | 47.99 | — | 87.80 | 1557.91 | — | Full operator | FPS: 49.94 → 47.99 (-3.89%); memory MiB: 1506.98 → 1557.91 (3.38%) |
| levels | 48.00 | — | 91.66 | 1537.86 | — | Full operator | FPS: 49.93 → 48.00 (-3.86%); memory MiB: 1510.16 → 1537.86 (1.83%) |
| curves | 47.90 | — | 90.56 | 1619.42 | — | Full operator | FPS: 49.96 → 47.90 (-4.12%); CPU %: 89.68 → 90.56 (0.97%); memory MiB: 1502.00 → 1619.42 (7.82%) |
| hue-saturation | 47.87 | — | 89.32 | 1512.66 | — | Full operator | FPS: 49.90 → 47.87 (-4.06%); CPU %: 86.73 → 89.32 (2.99%); memory MiB: 1439.81 → 1512.66 (5.06%) |
| slow-motion | 47.93 | — | 93.15 | 2046.24 | — | Full operator | FPS: 50.00 → 47.93 (-4.14%); CPU %: 91.95 → 93.15 (1.31%); memory MiB: 1984.88 → 2046.24 (3.09%) |
| video-input | 54.87 | 16.50 | 251.16 | 1830.74 | — | Full operator | FPS: 57.98 → 54.87 (-5.37%); memory MiB: 1791.67 → 1830.74 (2.18%) |
| audio-input | 56.03 | — | 43.65 | 1593.56 | — | Full operator | FPS: 58.02 → 56.03 (-3.43%); memory MiB: 1564.19 → 1593.56 (1.88%) |
| audio-output | 56.88 | — | 67.90 | 1578.20 | — | Full operator | FPS: 58.94 → 56.88 (-3.49%); memory MiB: 1543.41 → 1578.20 (2.25%) |
| display | 53.98 | — | 64.18 | 1682.02 | — | Full operator | FPS: 57.94 → 53.98 (-6.84%); CPU %: 60.33 → 64.18 (6.38%); memory MiB: 1639.77 → 1682.02 (2.58%) |
| texture-share | 55.97 | — | 47.63 | 1635.06 | — | Full operator | memory MiB: 1306.81 → 1635.06 (25.12%) |
| key-trigger | 56.02 | — | 13.51 | 1004.00 | — | Full operator | FPS: 58.00 → 56.02 (-3.40%); CPU %: 9.53 → 13.51 (41.68%); memory MiB: 976.69 → 1004.00 (2.80%) |
| osc-in | 55.96 | — | 12.58 | 1020.41 | — | Full operator | FPS: 57.95 → 55.96 (-3.43%); CPU %: 6.72 → 12.58 (87.13%); memory MiB: 821.66 → 1020.41 (24.19%) |
| osc-out | 55.93 | — | 8.68 | 1002.89 | — | Full operator | FPS: 57.95 → 55.93 (-3.49%); memory MiB: 829.30 → 1002.89 (20.93%) |
| table | 56.92 | — | 10.60 | 1015.58 | — | Full operator | FPS: 57.98 → 56.92 (-1.83%); CPU %: 5.72 → 10.60 (85.17%); memory MiB: 828.49 → 1015.58 (22.58%) |
| text | 54.87 | — | 51.45 | 1495.70 | — | Full operator | memory MiB: 1249.36 → 1495.70 (19.72%) |
| value | 56.86 | — | 10.60 | 977.99 | — | Full operator | FPS: 57.95 → 56.86 (-1.88%); CPU %: 5.76 → 10.60 (84.05%); memory MiB: 817.22 → 977.99 (19.67%) |
| value-curve | 56.00 | — | 12.52 | 1026.19 | — | Full operator | FPS: 57.98 → 56.00 (-3.41%); CPU %: 7.69 → 12.52 (62.91%); memory MiB: 967.49 → 1026.19 (6.07%) |
| number-text | 55.95 | — | 12.50 | 1004.42 | — | Full operator | FPS: 57.98 → 55.95 (-3.49%); CPU %: 4.80 → 12.50 (160.53%); memory MiB: 823.84 → 1004.42 (21.92%) |
| comparator | 56.84 | — | 11.61 | 1006.10 | — | Full operator | FPS: 57.96 → 56.84 (-1.94%); CPU %: 5.73 → 11.61 (102.49%); memory MiB: 829.86 → 1006.10 (21.24%) |
| waveform | 55.94 | — | 48.53 | 1422.41 | — | Full operator | FPS: 56.96 → 55.94 (-1.79%); memory MiB: 1295.14 → 1422.41 (9.83%) |
| audio-analysis | 55.97 | — | 26.08 | 1176.60 | — | Full operator | New — no baseline |
| video-laser | 46.97 | — | 84.48 | 1598.88 | — | Full operator | memory MiB: 1352.38 → 1598.88 (18.23%) |
| contours | 48.07 | — | 85.46 | 1634.14 | — | Full operator | memory MiB: 1331.56 → 1634.14 (22.72%) |
| vector-shapes | 56.94 | — | 39.79 | 1545.38 | — | Full operator | New — no baseline |
| model-player | 56.84 | — | 45.47 | 1564.31 | — | Full operator | New — no baseline |
| wireframe | 55.95 | — | 44.66 | 1534.74 | — | Full operator | New — no baseline |
| vector-transform | 55.68 | — | 38.82 | 1550.99 | — | Full operator | New — no baseline |
| vector-image | 54.91 | — | 53.38 | 1592.46 | — | Full operator | New — no baseline |
| laser-output | 55.02 | — | 39.74 | 1572.91 | — | GPU preview; Helios unavailable | FPS: 55.87 → 55.02 (-1.52%); memory MiB: 1362.74 → 1572.91 (15.42%) |
| text-in | 55.95 | — | 11.57 | 1010.00 | — | Full operator | FPS: 57.96 → 55.95 (-3.46%); CPU %: 6.69 → 11.57 (72.88%); memory MiB: 844.39 → 1010.00 (19.61%) |
| speech-to-text | 55.93 | — | 30.86 | 1745.19 | — | Full operator | FPS: 57.92 → 55.93 (-3.43%); memory MiB: 1483.53 → 1745.19 (17.64%) |
| prompt-shaper | 55.96 | — | 12.53 | 1073.66 | — | Full operator | FPS: 57.99 → 55.96 (-3.49%); CPU %: 5.77 → 12.53 (117.16%); memory MiB: 829.31 → 1073.66 (29.46%) |
| stream-diffusion | 52.93 | — | 93.52 | 5628.97 | — | Full operator | memory MiB: 5269.71 → 5628.97 (6.82%) |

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
