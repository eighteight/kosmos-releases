# Kosmos 0.1.166: darwin/arm64 performance

Source commit: b62d96d50db607a55c6c005e78a314512fd4d57a

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.165.

Overall medians across 40 operators: FPS 55.96, CPU 30.51%, memory 1443.34 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.166/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.02 | — | 70.66 | 1364.59 | — | Full operator | memory MiB: 1341.55 → 1364.59 (1.72%) |
| media:picture | 57.93 | — | 10.55 | 925.28 | — | Full operator | FPS: 57.97 → 57.93 (-0.06%); CPU %: 8.57 → 10.55 (23.18%); memory MiB: 834.98 → 925.28 (10.81%) |
| media:audio | 58.97 | — | 89.74 | 1171.63 | — | Full operator | FPS: 58.98 → 58.97 (-0.02%); memory MiB: 1143.30 → 1171.63 (2.48%) |
| shader | 59.00 | — | 98.48 | 1561.78 | — | Full operator | FPS: 59.92 → 59.00 (-1.54%); memory MiB: 1523.52 → 1561.78 (2.51%) |
| granular | 56.87 | — | 35.02 | 1626.58 | — | Full operator | FPS: 58.86 → 56.87 (-3.37%); memory MiB: 1587.73 → 1626.58 (2.45%) |
| motion-blur | 56.92 | — | 97.21 | 1575.09 | — | Full operator | FPS: 59.90 → 56.92 (-4.98%) |
| gaussian-blur | 55.96 | — | 27.52 | 1453.16 | — | Full operator | FPS: 58.95 → 55.96 (-5.07%); memory MiB: 1396.63 → 1453.16 (4.05%) |
| slit-scan | 56.93 | — | 86.14 | 1547.22 | — | Full operator | FPS: 59.93 → 56.93 (-4.99%); memory MiB: 1479.80 → 1547.22 (4.56%) |
| feedback | 55.96 | — | 85.07 | 1611.22 | — | Full operator | FPS: 58.94 → 55.96 (-5.06%); memory MiB: 1575.58 → 1611.22 (2.26%) |
| levels | 55.94 | — | 28.58 | 1453.55 | — | Full operator | FPS: 58.92 → 55.94 (-5.05%); memory MiB: 1395.16 → 1453.55 (4.19%) |
| curves | 55.93 | — | 29.11 | 1371.45 | — | Full operator | FPS: 58.94 → 55.93 (-5.10%) |
| hue-saturation | 56.00 | — | 31.48 | 1365.38 | — | Full operator | FPS: 58.01 → 56.00 (-3.47%); CPU %: 29.49 → 31.48 (6.75%) |
| slow-motion | 56.01 | — | 34.70 | 1902.16 | — | Full operator | FPS: 58.94 → 56.01 (-4.97%); CPU %: 33.48 → 34.70 (3.64%) |
| video-input | 55.93 | 24.81 | 40.00 | 1521.94 | — | Full operator | FPS: 58.93 → 55.93 (-5.08%); CPU %: 36.38 → 40.00 (9.96%); memory MiB: 1444.86 → 1521.94 (5.33%) |
| audio-input | 55.96 | — | 45.89 | 1382.91 | — | Full operator | FPS: 58.07 → 55.96 (-3.62%); CPU %: 41.58 → 45.89 (10.36%); memory MiB: 1352.81 → 1382.91 (2.22%) |
| audio-output | 56.99 | — | 59.16 | 1435.25 | — | Full operator | FPS: 58.99 → 56.99 (-3.39%); CPU %: 58.27 → 59.16 (1.52%); memory MiB: 1412.55 → 1435.25 (1.61%) |
| display | 55.97 | — | 54.04 | 1564.81 | — | Full operator | FPS: 58.94 → 55.97 (-5.05%) |
| texture-share | 56.01 | — | 26.54 | 1495.67 | — | Full operator | FPS: 58.03 → 56.01 (-3.48%); memory MiB: 1476.95 → 1495.67 (1.27%) |
| key-trigger | 55.91 | — | 15.20 | 969.03 | — | Full operator | FPS: 57.99 → 55.91 (-3.58%); CPU %: 7.62 → 15.20 (99.38%); memory MiB: 776.61 → 969.03 (24.78%) |
| osc-in | 55.91 | — | 77.02 | 1179.11 | — | Full operator | FPS: 57.95 → 55.91 (-3.52%); CPU %: 7.60 → 77.02 (912.85%); memory MiB: 793.63 → 1179.11 (48.57%) |
| osc-out | 55.88 | — | 9.51 | 983.13 | — | Full operator | FPS: 57.94 → 55.88 (-3.55%); CPU %: 9.51 → 9.51 (0.03%); memory MiB: 799.66 → 983.13 (22.94%) |
| table | 55.90 | — | 13.26 | 989.33 | — | Full operator | FPS: 58.78 → 55.90 (-4.89%); CPU %: 6.66 → 13.26 (99.29%); memory MiB: 781.39 → 989.33 (26.61%) |
| text | 55.90 | — | 29.54 | 1409.42 | — | Full operator | FPS: 57.99 → 55.90 (-3.59%); CPU %: 27.71 → 29.54 (6.61%); memory MiB: 1124.25 → 1409.42 (25.37%) |
| value | 55.89 | — | 13.30 | 1012.44 | — | Full operator | FPS: 57.98 → 55.89 (-3.60%); CPU %: 5.75 → 13.30 (131.39%); memory MiB: 816.03 → 1012.44 (24.07%) |
| value-curve | 55.97 | — | 16.14 | 1073.83 | — | Full operator | FPS: 57.95 → 55.97 (-3.43%); CPU %: 8.56 → 16.14 (88.58%); memory MiB: 953.22 → 1073.83 (12.65%) |
| number-text | 55.94 | — | 16.16 | 1045.86 | — | Full operator | FPS: 57.95 → 55.94 (-3.46%); CPU %: 6.65 → 16.16 (142.94%); memory MiB: 835.55 → 1045.86 (25.17%) |
| comparator | 55.90 | — | 15.31 | 1043.91 | — | Full operator | FPS: 57.96 → 55.90 (-3.56%); CPU %: 5.73 → 15.31 (167.23%); memory MiB: 842.11 → 1043.91 (23.96%) |
| waveform | 55.94 | — | 106.09 | 1542.16 | — | Full operator | FPS: 57.99 → 55.94 (-3.54%); CPU %: 51.86 → 106.09 (104.56%); memory MiB: 1165.67 → 1542.16 (32.30%) |
| audio-analysis | 54.92 | — | 94.39 | 1267.19 | — | Full operator | FPS: 57.95 → 54.92 (-5.24%); CPU %: 26.63 → 94.39 (254.38%); memory MiB: 898.00 → 1267.19 (41.11%) |
| video-laser | 55.99 | — | 36.47 | 1508.35 | — | Full operator | FPS: 57.99 → 55.99 (-3.46%); memory MiB: 1241.92 → 1508.35 (21.45%) |
| contours | 56.03 | — | 25.97 | 1580.52 | — | Full operator | FPS: 58.89 → 56.03 (-4.86%); memory MiB: 1251.53 → 1580.52 (26.29%) |
| vector-shapes | 56.01 | — | 26.65 | 1451.42 | — | Full operator | FPS: 58.93 → 56.01 (-4.95%); memory MiB: 1222.77 → 1451.42 (18.70%) |
| model-player | 55.89 | — | 29.46 | 1528.80 | — | Full operator | FPS: 57.95 → 55.89 (-3.55%); CPU %: 25.21 → 29.46 (16.84%); memory MiB: 1210.47 → 1528.80 (26.30%) |
| wireframe | 55.95 | — | 33.66 | 1457.63 | — | Full operator | FPS: 57.94 → 55.95 (-3.44%); memory MiB: 1135.97 → 1457.63 (28.32%) |
| vector-transform | 55.95 | — | 21.16 | 1397.67 | — | Full operator | FPS: 57.97 → 55.95 (-3.48%); CPU %: 17.18 → 21.16 (23.15%); memory MiB: 1136.61 → 1397.67 (22.97%) |
| vector-image | 55.95 | — | 24.64 | 1453.31 | — | Full operator | FPS: 58.03 → 55.95 (-3.58%); memory MiB: 1171.10 → 1453.31 (24.10%) |
| laser-output | 55.91 | — | 22.84 | 1397.82 | — | GPU preview; Helios unavailable | FPS: 57.98 → 55.91 (-3.57%); CPU %: 21.90 → 22.84 (4.32%); memory MiB: 1179.60 → 1397.82 (18.50%) |
| speech-to-text | 55.92 | — | 83.58 | 2120.07 | — | Full operator | FPS: 58.93 → 55.92 (-5.10%); CPU %: 18.15 → 83.58 (360.55%); memory MiB: 1597.71 → 2120.07 (32.69%) |
| prompt-shaper | 55.92 | — | 17.18 | 1161.86 | — | Full operator | FPS: 57.98 → 55.92 (-3.56%); CPU %: 6.66 → 17.18 (157.92%); memory MiB: 828.02 → 1161.86 (40.32%) |
| stream-diffusion | 56.92 | — | 35.91 | 5471.52 | — | Full operator | FPS: 58.96 → 56.92 (-3.45%); memory MiB: 5133.85 → 5471.52 (6.58%) |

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
