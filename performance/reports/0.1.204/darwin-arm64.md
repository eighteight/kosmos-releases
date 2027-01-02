# Kosmos 0.1.204: darwin/arm64 performance

Source commit: b253e8fa5d748d791506ef7ec4185d2b3386a078

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Baseline reset: not compared with 0.1.202, which was measured in another environment; this release is the new baseline.

Overall medians across 48 operators: FPS 55.98, CPU 31.77%, memory 1454.36 MiB, sustained peak 1535.59 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.204/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.95 | — | 72.06 | 1371.52 | 1429.11 | Full operator | Baseline reset — not compared |
| media:picture | 57.91 | — | 12.43 | 938.09 | 991.30 | Full operator | Baseline reset — not compared |
| media:audio | 57.97 | — | 98.77 | 1216.77 | 1248.47 | Full operator | Baseline reset — not compared |
| shader | 58.96 | — | 96.19 | 1556.45 | 1591.45 | Full operator | Baseline reset — not compared |
| granular | 58.92 | — | 35.38 | 1587.86 | 1630.19 | Full operator | Baseline reset — not compared |
| motion-blur | 58.96 | — | 94.87 | 1588.36 | 1633.47 | Full operator | Baseline reset — not compared |
| gaussian-blur | 58.86 | — | 31.51 | 1417.80 | 1496.34 | Full operator | Baseline reset — not compared |
| crop | 58.96 | — | 31.61 | 1374.02 | 1464.56 | Full operator | Baseline reset — not compared |
| slit-scan | 58.98 | — | 92.96 | 1504.66 | 1560.45 | Full operator | Baseline reset — not compared |
| feedback | 58.97 | — | 91.04 | 1557.58 | 1623.28 | Full operator | Baseline reset — not compared |
| levels | 58.95 | — | 36.57 | 1436.86 | 1498.42 | Full operator | Baseline reset — not compared |
| curves | 58.93 | — | 32.51 | 1424.66 | 1503.97 | Full operator | Baseline reset — not compared |
| hue-saturation | 58.92 | — | 32.41 | 1410.81 | 1464.69 | Full operator | Baseline reset — not compared |
| slow-motion | 56.01 | — | 31.48 | 1942.52 | 2013.50 | Full operator | Baseline reset — not compared |
| video-input | 56.92 | 16.47 | 31.92 | 1528.20 | 1602.31 | Full operator | Baseline reset — not compared |
| audio-input | 56.92 | — | 39.97 | 1361.11 | 1377.77 | Full operator | Baseline reset — not compared |
| audio-output | 56.98 | — | 62.36 | 1456.85 | 1488.08 | Full operator | Baseline reset — not compared |
| display | 56.81 | — | 54.61 | 1591.39 | 1664.83 | Full operator | Baseline reset — not compared |
| texture-share | 56.01 | — | 25.19 | 1574.44 | 1638.31 | Full operator | Baseline reset — not compared |
| key-trigger | 55.91 | — | 15.60 | 1048.41 | 1220.20 | Full operator | Baseline reset — not compared |
| osc-in | 54.95 | — | 80.07 | 1269.67 | 1347.47 | Full operator | Baseline reset — not compared |
| osc-out | 55.90 | — | 12.37 | 1054.67 | 1163.03 | Full operator | Baseline reset — not compared |
| table | 55.87 | — | 16.26 | 1046.74 | 1137.44 | Full operator | Baseline reset — not compared |
| text | 55.97 | — | 35.19 | 1451.88 | 1510.72 | Full operator | Baseline reset — not compared |
| value | 55.92 | — | 18.12 | 1035.42 | 1131.58 | Full operator | Baseline reset — not compared |
| value-curve | 55.90 | — | 19.05 | 1086.39 | 1174.92 | Full operator | Baseline reset — not compared |
| number-text | 55.91 | — | 18.09 | 1049.27 | 1073.57 | Full operator | Baseline reset — not compared |
| comparator | 55.87 | — | 17.17 | 1065.97 | 1159.96 | Full operator | Baseline reset — not compared |
| remap | 55.94 | — | 17.21 | 1142.38 | 1173.69 | Full operator | Baseline reset — not compared |
| switch | 55.84 | — | 18.16 | 1076.77 | 1184.88 | Full operator | Baseline reset — not compared |
| waveform | 55.93 | — | 101.83 | 1664.05 | 1677.58 | Full operator | Baseline reset — not compared |
| audio-analysis | 54.89 | — | 92.91 | 1365.22 | 1369.47 | Full operator | Baseline reset — not compared |
| video-laser | 55.99 | — | 49.26 | 1488.55 | 1694.63 | Full operator | Baseline reset — not compared |
| contours | 55.96 | — | 33.51 | 1555.75 | 1608.49 | Full operator | Baseline reset — not compared |
| ocean | 55.94 | — | 35.59 | 2024.96 | 2099.16 | Full operator | Baseline reset — not compared |
| location | 55.78 | — | 8.59 | 1261.02 | 1298.86 | Full operator | Baseline reset — not compared |
| date | 55.85 | — | 8.60 | 1267.63 | 1289.33 | Full operator | Baseline reset — not compared |
| clouds | 55.98 | — | 18.28 | 1732.80 | 1755.80 | Full operator | Baseline reset — not compared |
| vector-shapes | 56.93 | — | 24.19 | 1705.60 | 1733.53 | Full operator | Baseline reset — not compared |
| model-player | 55.95 | — | 27.96 | 1786.94 | 1821.22 | Full operator | Baseline reset — not compared |
| wireframe | 55.98 | — | 34.84 | 1716.69 | 1768.03 | Full operator | Baseline reset — not compared |
| vector-transform | 55.95 | — | 27.67 | 1731.39 | 1793.99 | Full operator | Baseline reset — not compared |
| trim-paths | 55.89 | — | 28.20 | 1719.72 | 1816.53 | Full operator | Baseline reset — not compared |
| vector-image | 56.89 | — | 89.99 | 2075.30 | 2122.53 | Full operator | Baseline reset — not compared |
| laser-output | 55.89 | — | 30.56 | 1775.89 | 1948.44 | GPU preview; Helios unavailable | Baseline reset — not compared |
| speech-to-text | 54.91 | — | 90.84 | 2516.63 | 2532.83 | Full operator | Baseline reset — not compared |
| prompt-shaper | 55.94 | — | 21.01 | 1440.74 | 1732.77 | Full operator | Baseline reset — not compared |
| stream-diffusion | 56.00 | — | 29.16 | 5754.90 | 5810.83 | Full operator | Baseline reset — not compared |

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
| drop-the-ball | passed | 2 | 2 | GPU runtime |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
