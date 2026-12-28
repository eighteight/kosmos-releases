# Kosmos 0.1.162: darwin/arm64 performance

Source commit: c2c1b937ce59eb764a181b1c2b49c41546a2b0f6

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.160.

Overall medians across 40 operators: FPS 55.95, CPU 48.72%, memory 1388.88 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.162/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.01 | — | 69.85 | 1324.20 | — | Full operator | FPS: 58.81 → 58.01 (-1.35%); memory MiB: 1312.92 → 1324.20 (0.86%) |
| media:picture | 57.95 | — | 9.51 | 854.06 | — | Full operator | FPS: 57.97 → 57.95 (-0.03%); CPU %: 7.62 → 9.51 (24.91%); memory MiB: 837.78 → 854.06 (1.94%) |
| media:audio | 57.98 | — | 70.60 | 1021.59 | — | Full operator | memory MiB: 1015.25 → 1021.59 (0.62%) |
| shader | 57.88 | — | 66.08 | 1360.98 | — | Full operator | FPS: 58.96 → 57.88 (-1.84%); memory MiB: 1346.83 → 1360.98 (1.05%) |
| granular | 55.99 | — | 62.98 | 1514.53 | — | Full operator | FPS: 58.94 → 55.99 (-5.00%); memory MiB: 1509.75 → 1514.53 (0.32%) |
| motion-blur | 57.03 | — | 101.51 | 1529.23 | — | Full operator | FPS: 59.97 → 57.03 (-4.90%); CPU %: 100.80 → 101.51 (0.70%); memory MiB: 1511.31 → 1529.23 (1.19%) |
| gaussian-blur | 55.99 | — | 59.22 | 1411.81 | — | Full operator | FPS: 58.92 → 55.99 (-4.97%); memory MiB: 1404.23 → 1411.81 (0.54%) |
| slit-scan | 56.00 | — | 60.36 | 1356.42 | — | Full operator | FPS: 58.95 → 56.00 (-5.00%); memory MiB: 1329.00 → 1356.42 (2.06%) |
| feedback | 55.96 | — | 61.89 | 1392.09 | — | Full operator | FPS: 58.88 → 55.96 (-4.97%); memory MiB: 1390.14 → 1392.09 (0.14%) |
| levels | 56.03 | — | 61.37 | 1378.22 | — | Full operator | FPS: 58.95 → 56.03 (-4.96%); memory MiB: 1331.48 → 1378.22 (3.51%) |
| curves | 56.04 | — | 63.11 | 1392.80 | — | Full operator | FPS: 58.96 → 56.04 (-4.96%); memory MiB: 1373.88 → 1392.80 (1.38%) |
| hue-saturation | 55.92 | — | 61.92 | 1318.39 | — | Full operator | FPS: 57.98 → 55.92 (-3.57%) |
| slow-motion | 55.98 | — | 60.87 | 1888.14 | — | Full operator | FPS: 56.03 → 55.98 (-0.09%); memory MiB: 1876.86 → 1888.14 (0.60%) |
| video-input | 55.95 | 29.77 | 62.82 | 1548.70 | — | Full operator | FPS: 57.00 → 55.95 (-1.84%); CPU %: 61.43 → 62.82 (2.26%); memory MiB: 1527.14 → 1548.70 (1.41%) |
| audio-input | 55.95 | — | 41.47 | 1394.49 | — | Full operator | FPS: 58.94 → 55.95 (-5.06%); memory MiB: 1385.58 → 1394.49 (0.64%) |
| audio-output | 56.97 | — | 58.17 | 1446.24 | — | Full operator | FPS: 58.97 → 56.97 (-3.40%); CPU %: 57.49 → 58.17 (1.17%); memory MiB: 1425.13 → 1446.24 (1.48%) |
| display | 55.91 | — | 31.75 | 1524.05 | — | Full operator | FPS: 58.89 → 55.91 (-5.06%); memory MiB: 1515.64 → 1524.05 (0.55%) |
| texture-share | 55.98 | — | 27.93 | 1380.55 | — | Full operator | FPS: 57.99 → 55.98 (-3.48%); CPU %: 22.91 → 27.93 (21.94%) |
| key-trigger | 55.92 | — | 15.23 | 903.89 | — | Full operator | FPS: 57.96 → 55.92 (-3.52%); CPU %: 13.43 → 15.23 (13.36%); memory MiB: 894.13 → 903.89 (1.09%) |
| osc-in | 55.90 | — | 16.20 | 916.47 | — | Full operator | FPS: 57.99 → 55.90 (-3.60%); CPU %: 15.29 → 16.20 (6.01%); memory MiB: 912.10 → 916.47 (0.48%) |
| osc-out | 55.89 | — | 9.50 | 914.94 | — | Full operator | FPS: 57.93 → 55.89 (-3.53%); CPU %: 8.59 → 9.50 (10.66%); memory MiB: 907.41 → 914.94 (0.83%) |
| table | 55.98 | — | 13.35 | 925.31 | — | Full operator | FPS: 58.90 → 55.98 (-4.96%); CPU %: 11.48 → 13.35 (16.30%); memory MiB: 906.22 → 925.31 (2.11%) |
| text | 55.94 | — | 62.93 | 1437.85 | — | Full operator | FPS: 58.01 → 55.94 (-3.56%); CPU %: 61.61 → 62.93 (2.15%); memory MiB: 1425.97 → 1437.85 (0.83%) |
| value | 55.99 | — | 13.31 | 951.66 | — | Full operator | FPS: 58.79 → 55.99 (-4.77%); memory MiB: 945.19 → 951.66 (0.68%) |
| value-curve | 55.94 | — | 15.28 | 1018.10 | — | Full operator | FPS: 58.01 → 55.94 (-3.57%); CPU %: 14.34 → 15.28 (6.53%); memory MiB: 1002.78 → 1018.10 (1.53%) |
| number-text | 55.89 | — | 15.38 | 988.31 | — | Full operator | FPS: 57.96 → 55.89 (-3.58%); CPU %: 14.33 → 15.38 (7.35%); memory MiB: 974.33 → 988.31 (1.44%) |
| comparator | 55.92 | — | 15.45 | 990.94 | — | Full operator | FPS: 58.01 → 55.92 (-3.60%); CPU %: 13.37 → 15.45 (15.56%); memory MiB: 976.92 → 990.94 (1.43%) |
| waveform | 55.92 | — | 52.99 | 1350.78 | — | Full operator | FPS: 58.89 → 55.92 (-5.05%); CPU %: 50.26 → 52.99 (5.43%); memory MiB: 1332.69 → 1350.78 (1.36%) |
| audio-analysis | 55.89 | — | 28.54 | 1100.27 | — | Full operator | FPS: 57.97 → 55.89 (-3.58%); CPU %: 26.89 → 28.54 (6.14%); memory MiB: 1073.81 → 1100.27 (2.46%) |
| video-laser | 55.95 | — | 44.24 | 1447.83 | — | Full operator | FPS: 58.92 → 55.95 (-5.04%); CPU %: 42.57 → 44.24 (3.92%) |
| contours | 55.94 | — | 62.99 | 1497.67 | — | Full operator | FPS: 58.95 → 55.94 (-5.10%); CPU %: 55.02 → 62.99 (14.50%); memory MiB: 1478.55 → 1497.67 (1.29%) |
| vector-shapes | 56.02 | — | 47.13 | 1385.67 | — | Full operator | FPS: 58.95 → 56.02 (-4.98%); CPU %: 44.04 → 47.13 (7.01%); memory MiB: 1380.46 → 1385.67 (0.38%) |
| model-player | 55.90 | — | 27.93 | 1445.42 | — | Full operator | FPS: 58.00 → 55.90 (-3.61%); memory MiB: 1430.38 → 1445.42 (1.05%) |
| wireframe | 55.93 | — | 50.46 | 1406.46 | — | Full operator | FPS: 57.98 → 55.93 (-3.54%); CPU %: 50.00 → 50.46 (0.93%); memory MiB: 1372.30 → 1406.46 (2.49%) |
| vector-transform | 55.96 | — | 41.95 | 1453.86 | — | Full operator | FPS: 57.98 → 55.96 (-3.48%); memory MiB: 1429.94 → 1453.86 (1.67%) |
| vector-image | 55.86 | — | 62.53 | 1541.80 | — | Full operator | FPS: 57.99 → 55.86 (-3.68%); CPU %: 61.15 → 62.53 (2.25%); memory MiB: 1503.96 → 1541.80 (2.52%) |
| laser-output | 55.95 | — | 42.80 | 1452.50 | — | GPU preview; Helios unavailable | FPS: 57.96 → 55.95 (-3.47%); CPU %: 40.25 → 42.80 (6.32%); memory MiB: 1432.19 → 1452.50 (1.42%) |
| speech-to-text | 55.94 | — | 23.84 | 1819.05 | — | Full operator | FPS: 55.97 → 55.94 (-0.05%); CPU %: 21.01 → 23.84 (13.47%); memory MiB: 1779.39 → 1819.05 (2.23%) |
| prompt-shaper | 55.94 | — | 16.18 | 1076.44 | — | Full operator | memory MiB: 1055.55 → 1076.44 (1.98%) |
| stream-diffusion | 56.93 | — | 50.32 | 5435.07 | — | Full operator | FPS: 58.96 → 56.93 (-3.44%); CPU %: 42.80 → 50.32 (17.56%); memory MiB: 5164.38 → 5435.07 (5.24%) |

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
