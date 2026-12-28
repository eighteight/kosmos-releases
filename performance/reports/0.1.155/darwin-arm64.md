# Kosmos 0.1.155: darwin/arm64 performance

Source commit: fd26e6f33cc1862108257569e2354e36546f0e3e

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.153.

Overall medians across 40 operators: FPS 56.02, CPU 52.21%, memory 1380.03 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.155/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.76 | — | 71.07 | 1334.27 | — | Full operator | FPS: 58.94 → 58.76 (-0.30%); memory MiB: 1068.61 → 1334.27 (24.86%) |
| media:picture | 57.96 | — | 8.66 | 830.89 | — | Full operator | CPU %: 7.75 → 8.66 (11.74%); memory MiB: 816.94 → 830.89 (1.71%) |
| media:audio | 58.01 | — | 72.08 | 967.53 | — | Full operator | CPU %: 44.19 → 72.08 (63.10%); memory MiB: 699.34 → 967.53 (38.35%) |
| shader | 58.94 | — | 68.90 | 1382.47 | — | Full operator | CPU %: 46.11 → 68.90 (49.42%); memory MiB: 1035.80 → 1382.47 (33.47%) |
| granular | 58.94 | — | 66.29 | 1533.20 | — | Full operator | CPU %: 50.32 → 66.29 (31.74%); memory MiB: 1178.45 → 1533.20 (30.10%) |
| motion-blur | 59.93 | — | 119.36 | 1543.44 | — | Full operator | CPU %: 48.20 → 119.36 (147.63%); memory MiB: 1102.44 → 1543.44 (40.00%) |
| gaussian-blur | 58.96 | — | 63.91 | 1386.14 | — | Full operator | CPU %: 44.54 → 63.91 (43.49%); memory MiB: 1058.00 → 1386.14 (31.02%) |
| slit-scan | 58.97 | — | 63.52 | 1331.06 | — | Full operator | CPU %: 47.10 → 63.52 (34.86%); memory MiB: 1050.88 → 1331.06 (26.66%) |
| feedback | 58.98 | — | 64.30 | 1377.59 | — | Full operator | CPU %: 46.14 → 64.30 (39.34%); memory MiB: 1081.48 → 1377.59 (27.38%) |
| levels | 58.97 | — | 64.50 | 1374.52 | — | Full operator | CPU %: 56.26 → 64.50 (14.64%); memory MiB: 1176.95 → 1374.52 (16.79%) |
| curves | 58.96 | — | 65.38 | 1408.22 | — | Full operator | CPU %: 42.42 → 65.38 (54.13%); memory MiB: 1061.89 → 1408.22 (32.61%) |
| hue-saturation | 58.95 | — | 61.34 | 1352.75 | — | Full operator | CPU %: 43.10 → 61.34 (42.30%); memory MiB: 1062.47 → 1352.75 (27.32%) |
| slow-motion | 58.97 | — | 61.53 | 1864.64 | — | Full operator | CPU %: 47.42 → 61.53 (29.74%); memory MiB: 1566.98 → 1864.64 (19.00%) |
| video-input | 58.95 | 29.86 | 60.73 | 1506.99 | — | Full operator | CPU %: 54.16 → 60.73 (12.12%); memory MiB: 1222.31 → 1506.99 (23.29%) |
| audio-input | 56.93 | — | 43.29 | 1359.05 | — | Full operator | FPS: 58.95 → 56.93 (-3.44%); memory MiB: 1252.61 → 1359.05 (8.50%) |
| audio-output | 56.97 | — | 60.31 | 1446.10 | — | Full operator | memory MiB: 1238.27 → 1446.10 (16.78%) |
| display | 55.93 | — | 31.74 | 1558.58 | — | Full operator | FPS: 58.09 → 55.93 (-3.72%); memory MiB: 1302.91 → 1558.58 (19.62%) |
| texture-share | 55.93 | — | 23.91 | 1469.24 | — | Full operator | FPS: 58.87 → 55.93 (-4.99%); memory MiB: 1160.24 → 1469.24 (26.63%) |
| key-trigger | 55.89 | — | 16.19 | 947.05 | — | Full operator | FPS: 57.98 → 55.89 (-3.59%); CPU %: 7.70 → 16.19 (110.36%); memory MiB: 722.63 → 947.05 (31.06%) |
| osc-in | 55.85 | — | 16.18 | 952.10 | — | Full operator | FPS: 57.93 → 55.85 (-3.59%); CPU %: 6.74 → 16.18 (139.92%); memory MiB: 730.80 → 952.10 (30.28%) |
| osc-out | 55.01 | — | 9.49 | 936.86 | — | Full operator | FPS: 57.95 → 55.01 (-5.08%); CPU %: 7.69 → 9.49 (23.44%); memory MiB: 745.06 → 936.86 (25.74%) |
| table | 55.94 | — | 13.45 | 909.91 | — | Full operator | FPS: 57.99 → 55.94 (-3.53%); CPU %: 4.82 → 13.45 (179.10%); memory MiB: 742.42 → 909.91 (22.56%) |
| text | 56.01 | — | 59.34 | 1425.99 | — | Full operator | FPS: 57.98 → 56.01 (-3.40%); CPU %: 28.89 → 59.34 (105.43%); memory MiB: 1122.16 → 1425.99 (27.08%) |
| value | 55.93 | — | 12.41 | 935.20 | — | Full operator | FPS: 57.97 → 55.93 (-3.51%); CPU %: 5.78 → 12.41 (114.82%); memory MiB: 781.58 → 935.20 (19.66%) |
| value-curve | 55.91 | — | 14.34 | 1002.78 | — | Full operator | FPS: 57.95 → 55.91 (-3.52%); CPU %: 6.74 → 14.34 (112.78%); memory MiB: 915.75 → 1002.78 (9.50%) |
| number-text | 55.91 | — | 13.46 | 976.61 | — | Full operator | FPS: 57.96 → 55.91 (-3.55%); CPU %: 5.78 → 13.46 (132.79%); memory MiB: 797.03 → 976.61 (22.53%) |
| comparator | 55.93 | — | 13.41 | 978.42 | — | Full operator | FPS: 57.94 → 55.93 (-3.47%); CPU %: 5.77 → 13.41 (132.59%); memory MiB: 799.69 → 978.42 (22.35%) |
| waveform | 56.00 | — | 56.84 | 1313.50 | — | Full operator | FPS: 58.89 → 56.00 (-4.91%); memory MiB: 1123.47 → 1313.50 (16.91%) |
| audio-analysis | 55.96 | — | 30.61 | 1077.31 | — | Full operator | FPS: 57.99 → 55.96 (-3.50%); memory MiB: 851.53 → 1077.31 (26.51%) |
| video-laser | 56.88 | — | 59.83 | 1396.49 | — | Full operator | FPS: 58.91 → 56.88 (-3.46%); memory MiB: 1193.33 → 1396.49 (17.02%) |
| contours | 56.92 | — | 63.34 | 1462.47 | — | Full operator | FPS: 58.90 → 56.92 (-3.37%); CPU %: 51.90 → 63.34 (22.06%); memory MiB: 1214.00 → 1462.47 (20.47%) |
| vector-shapes | 56.02 | — | 49.85 | 1376.89 | — | Full operator | FPS: 58.96 → 56.02 (-4.99%); CPU %: 31.69 → 49.85 (57.28%); memory MiB: 1172.08 → 1376.89 (17.47%) |
| model-player | 55.94 | — | 29.56 | 1412.44 | — | Full operator | FPS: 57.97 → 55.94 (-3.51%); CPU %: 28.82 → 29.56 (2.60%); memory MiB: 1200.13 → 1412.44 (17.69%) |
| wireframe | 55.93 | — | 51.86 | 1416.38 | — | Full operator | FPS: 58.93 → 55.93 (-5.10%); CPU %: 41.57 → 51.86 (24.74%); memory MiB: 1200.59 → 1416.38 (17.97%) |
| vector-transform | 55.96 | — | 45.07 | 1418.74 | — | Full operator | FPS: 57.99 → 55.96 (-3.50%); CPU %: 16.34 → 45.07 (175.89%); memory MiB: 1202.49 → 1418.74 (17.98%) |
| vector-image | 55.95 | — | 58.88 | 1516.92 | — | Full operator | FPS: 58.95 → 55.95 (-5.08%); CPU %: 32.80 → 58.88 (79.52%); memory MiB: 1236.41 → 1516.92 (22.69%) |
| laser-output | 55.99 | — | 43.77 | 1440.50 | — | GPU preview; Helios unavailable | FPS: 57.98 → 55.99 (-3.43%); CPU %: 18.26 → 43.77 (139.77%); memory MiB: 1213.44 → 1440.50 (18.71%) |
| speech-to-text | 55.94 | — | 22.02 | 1775.93 | — | Full operator | FPS: 58.84 → 55.94 (-4.94%); CPU %: 18.33 → 22.02 (20.09%); memory MiB: 1569.83 → 1775.93 (13.13%) |
| prompt-shaper | 55.92 | — | 17.12 | 1048.80 | — | Full operator | FPS: 57.80 → 55.92 (-3.26%); CPU %: 5.77 → 17.12 (196.78%); memory MiB: 821.35 → 1048.80 (27.69%) |
| stream-diffusion | 56.95 | — | 52.56 | 5417.32 | — | Full operator | FPS: 56.96 → 56.95 (-0.02%); memory MiB: 5151.57 → 5417.32 (5.16%) |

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
