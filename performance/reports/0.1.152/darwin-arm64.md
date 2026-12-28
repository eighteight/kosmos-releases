# Kosmos 0.1.152: darwin/arm64 performance

Source commit: 2a4ee64d802ce8d1ca3358977e3138e8d50e5cb6

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.150.

Overall medians across 40 operators: FPS 58.03, CPU 43.50%, memory 1202.38 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.152/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.94 | — | 71.19 | 1319.97 | — | Full operator | CPU %: 71.06 → 71.19 (0.19%) |
| media:picture | 57.99 | — | 8.62 | 959.09 | — | Full operator | FPS: 57.99 → 57.99 (-0.00%) |
| media:audio | 57.99 | — | 72.96 | 966.27 | — | Full operator | CPU %: 68.85 → 72.96 (5.97%); memory MiB: 712.61 → 966.27 (35.60%) |
| shader | 58.96 | — | 65.53 | 1364.31 | — | Full operator | CPU %: 39.23 → 65.53 (67.05%); memory MiB: 1013.33 → 1364.31 (34.64%) |
| granular | 58.94 | — | 60.68 | 1522.78 | — | Full operator | FPS: 58.96 → 58.94 (-0.02%); CPU %: 39.23 → 60.68 (54.68%); memory MiB: 1166.72 → 1522.78 (30.52%) |
| motion-blur | 59.97 | — | 116.25 | 1540.39 | — | Full operator | CPU %: 35.04 → 116.25 (231.80%); memory MiB: 1106.89 → 1540.39 (39.16%) |
| gaussian-blur | 58.92 | — | 61.73 | 1378.89 | — | Full operator | CPU %: 33.51 → 61.73 (84.20%); memory MiB: 1064.52 → 1378.89 (29.53%) |
| slit-scan | 58.93 | — | 57.67 | 1267.66 | — | Full operator | CPU %: 35.35 → 57.67 (63.12%); memory MiB: 1064.91 → 1267.66 (19.04%) |
| feedback | 58.89 | — | 48.26 | 1122.23 | — | Full operator | CPU %: 36.48 → 48.26 (32.30%); memory MiB: 1089.48 → 1122.23 (3.01%) |
| levels | 58.95 | — | 63.44 | 1312.81 | — | Full operator | CPU %: 46.45 → 63.44 (36.57%); memory MiB: 1177.59 → 1312.81 (11.48%) |
| curves | 58.96 | — | 49.66 | 1322.69 | — | Full operator | CPU %: 35.37 → 49.66 (40.38%); memory MiB: 1036.16 → 1322.69 (27.65%) |
| hue-saturation | 57.99 | — | 43.01 | 1102.48 | — | Full operator | CPU %: 32.58 → 43.01 (32.00%); memory MiB: 1035.22 → 1102.48 (6.50%) |
| slow-motion | 58.86 | — | 43.98 | 1621.13 | — | Full operator | CPU %: 39.77 → 43.98 (10.60%); memory MiB: 1545.05 → 1621.13 (4.92%) |
| video-input | 58.02 | 16.33 | 48.87 | 1247.25 | — | Full operator | FPS: 58.07 → 58.02 (-0.07%); CPU %: 38.37 → 48.87 (27.39%); memory MiB: 1169.27 → 1247.25 (6.67%) |
| audio-input | 58.92 | — | 60.72 | 1302.77 | — | Full operator | FPS: 58.92 → 58.92 (-0.01%); CPU %: 46.44 → 60.72 (30.74%); memory MiB: 1206.17 → 1302.77 (8.01%) |
| audio-output | 56.97 | — | 86.46 | 1274.03 | — | Full operator | CPU %: 75.06 → 86.46 (15.19%); memory MiB: 1205.58 → 1274.03 (5.68%) |
| display | 57.96 | — | 58.90 | 1354.50 | — | Full operator | FPS: 58.92 → 57.96 (-1.64%); memory MiB: 1258.66 → 1354.50 (7.61%) |
| texture-share | 58.89 | — | 34.60 | 1170.53 | — | Full operator | CPU %: 28.80 → 34.60 (20.16%); memory MiB: 1123.83 → 1170.53 (4.16%) |
| key-trigger | 57.99 | — | 7.68 | 744.86 | — | Full operator | FPS: 57.99 → 57.99 (-0.00%); CPU %: 6.70 → 7.68 (14.71%); memory MiB: 701.36 → 744.86 (6.20%) |
| osc-in | 57.96 | — | 6.71 | 759.55 | — | Full operator | memory MiB: 714.63 → 759.55 (6.29%) |
| osc-out | 57.95 | — | 8.62 | 766.16 | — | Full operator | FPS: 57.97 → 57.95 (-0.03%); memory MiB: 748.30 → 766.16 (2.39%) |
| table | 58.90 | — | 4.80 | 768.77 | — | Full operator | memory MiB: 693.38 → 768.77 (10.87%) |
| text | 58.01 | — | 31.44 | 1143.19 | — | Full operator | CPU %: 27.20 → 31.44 (15.60%); memory MiB: 1060.99 → 1143.19 (7.75%) |
| value | 58.84 | — | 4.80 | 805.03 | — | Full operator | FPS: 58.88 → 58.84 (-0.07%); CPU %: 4.79 → 4.80 (0.03%); memory MiB: 742.69 → 805.03 (8.39%) |
| value-curve | 58.03 | — | 7.66 | 944.16 | — | Full operator | memory MiB: 878.20 → 944.16 (7.51%) |
| number-text | 57.97 | — | 5.75 | 827.33 | — | Full operator | memory MiB: 754.63 → 827.33 (9.63%) |
| comparator | 58.78 | — | 5.75 | 830.27 | — | Full operator | FPS: 58.84 → 58.78 (-0.09%); memory MiB: 761.19 → 830.27 (9.08%) |
| waveform | 58.90 | — | 71.46 | 1155.20 | — | Full operator | FPS: 58.93 → 58.90 (-0.05%); CPU %: 41.59 → 71.46 (71.81%) |
| audio-analysis | 58.91 | — | 37.41 | 899.14 | — | Full operator | CPU %: 31.80 → 37.41 (17.66%); memory MiB: 826.75 → 899.14 (8.76%) |
| video-laser | 58.01 | — | 63.63 | 1230.99 | — | Full operator | FPS: 58.97 → 58.01 (-1.62%); CPU %: 57.12 → 63.63 (11.40%); memory MiB: 1161.02 → 1230.99 (6.03%) |
| contours | 58.90 | — | 60.28 | 1248.36 | — | Full operator | FPS: 58.91 → 58.90 (-0.02%); CPU %: 35.42 → 60.28 (70.15%); memory MiB: 1173.31 → 1248.36 (6.40%) |
| vector-shapes | 58.96 | — | 31.99 | 1212.16 | — | Full operator | CPU %: 26.81 → 31.99 (19.30%); memory MiB: 1145.25 → 1212.16 (5.84%) |
| model-player | 57.94 | — | 32.75 | 1243.88 | — | Full operator | FPS: 57.98 → 57.94 (-0.06%); CPU %: 19.16 → 32.75 (70.92%); memory MiB: 1113.67 → 1243.88 (11.69%) |
| wireframe | 55.93 | — | 45.35 | 1224.42 | — | Full operator | FPS: 58.96 → 55.93 (-5.13%); CPU %: 36.43 → 45.35 (24.50%); memory MiB: 1151.31 → 1224.42 (6.35%) |
| vector-transform | 55.92 | — | 16.28 | 1155.72 | — | Full operator | FPS: 57.95 → 55.92 (-3.52%) |
| vector-image | 55.93 | — | 29.65 | 1192.60 | — | Full operator | FPS: 58.01 → 55.93 (-3.58%); CPU %: 26.85 → 29.65 (10.44%) |
| laser-output | 55.93 | — | 15.46 | 1190.42 | — | GPU preview; Helios unavailable | FPS: 57.98 → 55.93 (-3.53%) |
| speech-to-text | 56.88 | — | 20.20 | 1530.02 | — | Full operator | FPS: 58.95 → 56.88 (-3.51%) |
| prompt-shaper | 55.96 | — | 5.75 | 841.36 | — | Full operator | FPS: 57.97 → 55.96 (-3.47%) |
| stream-diffusion | 56.88 | — | 58.36 | 5172.24 | — | Full operator | FPS: 58.96 → 56.88 (-3.54%); CPU %: 40.88 → 58.36 (42.78%); memory MiB: 5165.91 → 5172.24 (0.12%) |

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
