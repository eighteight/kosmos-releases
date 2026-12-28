# Kosmos 0.1.142: darwin/arm64 performance

Source commit: 85968cfd7685376252553604d9e5e77a71cd0f73

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.137.

Overall medians across 35 operators: FPS 57.92, CPU 62.35%, memory 1506.78 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.142/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.96 | — | 71.95 | 1498.14 | — | Full operator | FPS: 56.84 → 55.96 (-1.54%); CPU %: 68.68 → 71.95 (4.77%); memory MiB: 1493.09 → 1498.14 (0.34%) |
| media:picture | 58.96 | — | 38.79 | 1254.41 | — | Full operator | CPU %: 38.71 → 38.79 (0.19%) |
| media:audio | 57.99 | — | 71.78 | 1056.91 | — | Full operator | CPU %: 68.76 → 71.78 (4.40%); memory MiB: 1003.39 → 1056.91 (5.33%) |
| shader | 27.92 | — | 171.69 | 1603.06 | — | Full operator | FPS: 28.95 → 27.92 (-3.53%); CPU %: 169.98 → 171.69 (1.01%); memory MiB: 1583.80 → 1603.06 (1.22%) |
| granular | 49.97 | — | 81.97 | 1669.92 | — | Full operator | FPS: 49.99 → 49.97 (-0.03%); memory MiB: 1657.11 → 1669.92 (0.77%) |
| motion-blur | 49.97 | — | 81.10 | 1562.14 | — | Full operator | FPS: 50.95 → 49.97 (-1.92%) |
| gaussian-blur | 49.38 | — | 149.21 | 1677.77 | — | Full operator | FPS: 49.97 → 49.38 (-1.19%); CPU %: 83.05 → 149.21 (79.67%); memory MiB: 1517.61 → 1677.77 (10.55%) |
| slit-scan | 49.98 | — | 86.84 | 1559.58 | — | Full operator | CPU %: 81.16 → 86.84 (7.00%); memory MiB: 1505.95 → 1559.58 (3.56%) |
| feedback | 49.93 | — | 83.88 | 1506.78 | — | Full operator | FPS: 49.96 → 49.93 (-0.05%); CPU %: 83.10 → 83.88 (0.94%) |
| levels | 49.99 | — | 90.71 | 1534.44 | — | Full operator | FPS: 50.93 → 49.99 (-1.84%); CPU %: 81.19 → 90.71 (11.73%); memory MiB: 1509.81 → 1534.44 (1.63%) |
| curves | 49.91 | — | 88.79 | 1489.88 | — | Full operator | FPS: 50.02 → 49.91 (-0.21%); CPU %: 80.72 → 88.79 (10.00%) |
| hue-saturation | 49.94 | — | 85.60 | 1498.67 | — | Full operator | FPS: 50.00 → 49.94 (-0.12%); CPU %: 81.16 → 85.60 (5.48%); memory MiB: 1476.05 → 1498.67 (1.53%) |
| slow-motion | 50.00 | — | 89.19 | 2007.88 | — | Full operator | CPU %: 84.99 → 89.19 (4.94%); memory MiB: 1994.91 → 2007.88 (0.65%) |
| video-input | 57.92 | 30.16 | 267.76 | 1808.06 | — | Full operator | FPS: 57.93 → 57.92 (-0.03%); CPU %: 197.39 → 267.76 (35.65%); memory MiB: 1639.38 → 1808.06 (10.29%) |
| audio-input | 58.95 | — | 39.00 | 1596.88 | — | Full operator | memory MiB: 1531.56 → 1596.88 (4.26%) |
| audio-output | 58.97 | — | 66.40 | 1611.34 | — | Full operator | CPU %: 57.60 → 66.40 (15.28%); memory MiB: 1469.95 → 1611.34 (9.62%) |
| display | 56.91 | — | 62.35 | 1617.70 | — | Full operator | FPS: 57.75 → 56.91 (-1.46%); CPU %: 60.28 → 62.35 (3.44%) |
| texture-share | 55.61 | — | 50.72 | 1580.91 | — | Full operator | FPS: 56.92 → 55.61 (-2.30%); memory MiB: 1562.84 → 1580.91 (1.16%) |
| key-trigger | 58.00 | — | 17.38 | 1026.49 | — | Full operator | FPS: 58.02 → 58.00 (-0.04%); CPU %: 15.51 → 17.38 (12.08%); memory MiB: 982.94 → 1026.49 (4.43%) |
| osc-in | 57.97 | — | 15.28 | 999.19 | — | Full operator | FPS: 58.00 → 57.97 (-0.04%); CPU %: 14.56 → 15.28 (4.92%) |
| osc-out | 57.94 | — | 8.63 | 990.63 | — | Full operator | FPS: 57.98 → 57.94 (-0.06%); memory MiB: 974.02 → 990.63 (1.71%) |
| table | 57.98 | — | 12.44 | 1001.41 | — | Full operator | FPS: 57.99 → 57.98 (-0.03%); memory MiB: 984.48 → 1001.41 (1.72%) |
| text | 56.93 | — | 54.06 | 1492.22 | — | Full operator | FPS: 56.97 → 56.93 (-0.07%); CPU %: 49.39 → 54.06 (9.44%); memory MiB: 1477.42 → 1492.22 (1.00%) |
| value | 57.99 | — | 17.20 | 1088.08 | — | Full operator | CPU %: 14.48 → 17.20 (18.78%); memory MiB: 1011.25 → 1088.08 (7.60%) |
| value-curve | 58.01 | — | 21.05 | 1064.02 | — | Full operator | CPU %: 14.52 → 21.05 (44.95%) |
| number-text | 57.99 | — | 18.20 | 1055.33 | — | Full operator | CPU %: 14.49 → 18.20 (25.58%); memory MiB: 1034.03 → 1055.33 (2.06%) |
| comparator | 57.96 | — | 13.38 | 1027.05 | — | Full operator | FPS: 57.99 → 57.96 (-0.05%); memory MiB: 1020.17 → 1027.05 (0.67%) |
| waveform | 58.99 | — | 51.59 | 1425.52 | — | Full operator | No measured decrease |
| video-laser | 48.97 | — | 103.03 | 1658.59 | — | Full operator | FPS: 49.98 → 48.97 (-2.03%); CPU %: 95.81 → 103.03 (7.53%) |
| contours | 49.97 | — | 85.14 | 1614.75 | — | Full operator | FPS: 50.63 → 49.97 (-1.31%); CPU %: 78.24 → 85.14 (8.81%) |
| laser-output | 57.97 | — | 43.74 | 1545.64 | — | GPU preview; Helios unavailable | CPU %: 38.96 → 43.74 (12.25%) |
| text-in | 57.99 | — | 12.53 | 1198.41 | — | Full operator | memory MiB: 1027.81 → 1198.41 (16.60%) |
| speech-to-text | 57.93 | — | 28.77 | 1774.13 | — | Full operator | FPS: 58.00 → 57.93 (-0.11%); CPU %: 18.36 → 28.77 (56.67%); memory MiB: 1521.86 → 1774.13 (16.58%) |
| prompt-shaper | 57.96 | — | 15.32 | 1084.31 | — | Full operator | CPU %: 14.56 → 15.32 (5.19%); memory MiB: 1058.31 → 1084.31 (2.46%) |
| stream-diffusion | 54.91 | — | 92.71 | 5581.71 | — | Full operator | CPU %: 92.26 → 92.71 (0.48%) |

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
| lines-and-lasers | passed | 2 | 2 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
