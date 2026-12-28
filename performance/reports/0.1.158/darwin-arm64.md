# Kosmos 0.1.158: darwin/arm64 performance

Source commit: eb4a3bb76703d56ae8c6784e5db305649bd84006

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.155.

Overall medians across 40 operators: FPS 58.00, CPU 47.57%, memory 1351.42 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.158/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.93 | — | 68.05 | 1351.87 | — | Full operator | memory MiB: 1334.27 → 1351.87 (1.32%) |
| media:picture | 58.00 | — | 17.20 | 1006.48 | — | Full operator | CPU %: 8.66 → 17.20 (98.58%); memory MiB: 830.89 → 1006.48 (21.13%) |
| media:audio | 57.98 | — | 70.80 | 974.08 | — | Full operator | FPS: 58.01 → 57.98 (-0.06%); memory MiB: 967.53 → 974.08 (0.68%) |
| shader | 58.93 | — | 49.76 | 1201.69 | — | Full operator | FPS: 58.94 → 58.93 (-0.01%) |
| granular | 58.95 | — | 62.43 | 1529.74 | — | Full operator | No measured decrease |
| motion-blur | 59.94 | — | 112.58 | 1529.84 | — | Full operator | No measured decrease |
| gaussian-blur | 58.93 | — | 62.75 | 1396.99 | — | Full operator | FPS: 58.96 → 58.93 (-0.06%); memory MiB: 1386.14 → 1396.99 (0.78%) |
| slit-scan | 58.93 | — | 61.17 | 1339.88 | — | Full operator | FPS: 58.97 → 58.93 (-0.07%); memory MiB: 1331.06 → 1339.88 (0.66%) |
| feedback | 58.84 | — | 62.63 | 1394.45 | — | Full operator | FPS: 58.98 → 58.84 (-0.24%); memory MiB: 1377.59 → 1394.45 (1.22%) |
| levels | 58.96 | — | 64.50 | 1350.97 | — | Full operator | FPS: 58.97 → 58.96 (-0.03%) |
| curves | 58.95 | — | 62.29 | 1378.13 | — | Full operator | FPS: 58.96 → 58.95 (-0.03%) |
| hue-saturation | 57.97 | — | 51.77 | 1340.99 | — | Full operator | FPS: 58.95 → 57.97 (-1.67%) |
| slow-motion | 58.96 | — | 52.67 | 1890.91 | — | Full operator | FPS: 58.97 → 58.96 (-0.01%); memory MiB: 1864.64 → 1890.91 (1.41%) |
| video-input | 58.96 | 17.31 | 57.98 | 1507.06 | — | Full operator | memory MiB: 1506.99 → 1507.06 (0.01%) |
| audio-input | 58.92 | — | 43.42 | 1356.66 | — | Full operator | CPU %: 43.29 → 43.42 (0.31%) |
| audio-output | 58.96 | — | 57.53 | 1447.33 | — | Full operator | memory MiB: 1446.10 → 1447.33 (0.09%) |
| display | 58.90 | — | 34.87 | 1499.78 | — | Full operator | CPU %: 31.74 → 34.87 (9.88%) |
| texture-share | 57.99 | — | 21.96 | 1411.02 | — | Full operator | No measured decrease |
| key-trigger | 58.00 | — | 14.25 | 898.94 | — | Full operator | No measured decrease |
| osc-in | 58.02 | — | 14.34 | 919.22 | — | Full operator | No measured decrease |
| osc-out | 57.92 | — | 8.59 | 912.83 | — | Full operator | No measured decrease |
| table | 57.98 | — | 12.42 | 914.11 | — | Full operator | memory MiB: 909.91 → 914.11 (0.46%) |
| text | 58.01 | — | 57.47 | 1425.08 | — | Full operator | No measured decrease |
| value | 58.94 | — | 13.35 | 949.16 | — | Full operator | CPU %: 12.41 → 13.35 (7.58%); memory MiB: 935.20 → 949.16 (1.49%) |
| value-curve | 57.99 | — | 14.33 | 1004.36 | — | Full operator | memory MiB: 1002.78 → 1004.36 (0.16%) |
| number-text | 57.96 | — | 14.32 | 977.06 | — | Full operator | CPU %: 13.46 → 14.32 (6.42%); memory MiB: 976.61 → 977.06 (0.05%) |
| comparator | 57.99 | — | 14.31 | 976.64 | — | Full operator | CPU %: 13.41 → 14.31 (6.67%) |
| waveform | 58.93 | — | 54.30 | 1318.38 | — | Full operator | memory MiB: 1313.50 → 1318.38 (0.37%) |
| audio-analysis | 57.97 | — | 30.52 | 1065.14 | — | Full operator | No measured decrease |
| video-laser | 55.96 | — | 44.34 | 1451.41 | — | Full operator | FPS: 56.88 → 55.96 (-1.61%); memory MiB: 1396.49 → 1451.41 (3.93%) |
| contours | 55.94 | — | 55.09 | 1492.25 | — | Full operator | FPS: 56.92 → 55.94 (-1.73%); memory MiB: 1462.47 → 1492.25 (2.04%) |
| vector-shapes | 55.93 | — | 47.22 | 1387.85 | — | Full operator | FPS: 56.02 → 55.93 (-0.16%); memory MiB: 1376.89 → 1387.85 (0.80%) |
| model-player | 55.90 | — | 30.67 | 1336.38 | — | Full operator | FPS: 55.94 → 55.90 (-0.08%); CPU %: 29.56 → 30.67 (3.74%) |
| wireframe | 55.94 | — | 47.93 | 1343.41 | — | Full operator | No measured decrease |
| vector-transform | 55.95 | — | 45.70 | 1338.11 | — | Full operator | FPS: 55.96 → 55.95 (-0.01%); CPU %: 45.07 → 45.70 (1.38%) |
| vector-image | 57.96 | — | 60.64 | 1489.58 | — | Full operator | CPU %: 58.88 → 60.64 (2.99%) |
| laser-output | 57.95 | — | 40.13 | 1393.32 | — | GPU preview; Helios unavailable | No measured decrease |
| speech-to-text | 58.94 | — | 23.01 | 1761.22 | — | Full operator | CPU %: 22.02 → 23.01 (4.51%) |
| prompt-shaper | 57.95 | — | 16.22 | 1115.60 | — | Full operator | memory MiB: 1048.80 → 1115.60 (6.37%) |
| stream-diffusion | 58.97 | — | 54.47 | 5411.61 | — | Full operator | CPU %: 52.56 → 54.47 (3.64%) |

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
