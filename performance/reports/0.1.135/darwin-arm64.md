# Kosmos 0.1.135: darwin/arm64 performance

Source commit: 60feb74297d18db48a8d50a72f8bb91406def564

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.133.

Overall medians across 31 operators: FPS 55.93, CPU 52.83%, memory 1479.28 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.135/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.79 | — | 70.27 | 1477.16 | — | Full operator | CPU %: 70.17 → 70.27 (0.14%) |
| media:picture | 58.95 | — | 37.83 | 1255.08 | — | Full operator | CPU %: 36.63 → 37.83 (3.28%); memory MiB: 1244.41 → 1255.08 (0.86%) |
| media:audio | 57.95 | — | 72.44 | 1106.09 | — | Full operator | FPS: 58.00 → 57.95 (-0.09%); CPU %: 71.47 → 72.44 (1.36%); memory MiB: 1083.52 → 1106.09 (2.08%) |
| shader | 27.97 | — | 165.59 | 1569.36 | — | Full operator | No measured decrease |
| granular | 49.00 | — | 83.32 | 1650.20 | — | Full operator | FPS: 49.96 → 49.00 (-1.91%); memory MiB: 1635.69 → 1650.20 (0.89%) |
| motion-blur | 49.92 | — | 83.89 | 1524.61 | — | Full operator | FPS: 49.95 → 49.92 (-0.06%); CPU %: 81.71 → 83.89 (2.66%) |
| slit-scan | 49.14 | — | 84.36 | 1484.69 | — | Full operator | FPS: 49.96 → 49.14 (-1.65%) |
| feedback | 49.93 | — | 87.57 | 1498.70 | — | Full operator | FPS: 49.93 → 49.93 (-0.00%); CPU %: 83.28 → 87.57 (5.15%) |
| slow-motion | 49.90 | — | 85.30 | 1999.14 | — | Full operator | FPS: 49.91 → 49.90 (-0.04%); memory MiB: 1994.45 → 1999.14 (0.24%) |
| video-input | 57.96 | 30.36 | 197.44 | 1599.92 | — | Full operator | FPS: 57.99 → 57.96 (-0.05%); CPU %: 173.26 → 197.44 (13.96%) |
| audio-input | 58.93 | — | 44.87 | 1479.28 | — | Full operator | CPU %: 42.65 → 44.87 (5.20%) |
| audio-output | 57.97 | — | 57.68 | 1457.34 | — | Full operator | CPU %: 57.66 → 57.68 (0.04%) |
| display | 55.97 | — | 58.81 | 1580.42 | — | Full operator | No measured decrease |
| texture-share | 55.93 | — | 47.94 | 1548.36 | — | Full operator | No measured decrease |
| key-trigger | 57.98 | — | 14.48 | 961.38 | — | Full operator | No measured decrease |
| osc-in | 57.98 | — | 14.41 | 975.80 | — | Full operator | CPU %: 13.51 → 14.41 (6.64%); memory MiB: 971.83 → 975.80 (0.41%) |
| osc-out | 57.97 | — | 8.67 | 973.27 | — | Full operator | memory MiB: 960.66 → 973.27 (1.31%) |
| table | 57.98 | — | 12.49 | 979.50 | — | Full operator | CPU %: 11.62 → 12.49 (7.45%); memory MiB: 957.66 → 979.50 (2.28%) |
| text | 56.92 | — | 52.83 | 1451.95 | — | Full operator | memory MiB: 1438.75 → 1451.95 (0.92%) |
| value | 57.95 | — | 13.47 | 974.86 | — | Full operator | CPU %: 11.62 → 13.47 (15.95%); memory MiB: 972.61 → 974.86 (0.23%) |
| value-curve | 55.93 | — | 14.43 | 1019.92 | — | Full operator | FPS: 56.80 → 55.93 (-1.53%); CPU %: 13.57 → 14.43 (6.35%) |
| number-text | 55.86 | — | 12.48 | 1001.34 | — | Full operator | FPS: 55.93 → 55.86 (-0.12%); memory MiB: 992.19 → 1001.34 (0.92%) |
| comparator | 55.94 | — | 14.39 | 1019.64 | — | Full operator | FPS: 55.96 → 55.94 (-0.04%); CPU %: 13.54 → 14.39 (6.28%); memory MiB: 997.74 → 1019.64 (2.20%) |
| waveform | 55.91 | — | 105.71 | 1586.92 | — | Full operator | memory MiB: 1544.13 → 1586.92 (2.77%) |
| video-laser | 48.52 | — | 89.66 | 1697.25 | — | Full operator | memory MiB: 1636.36 → 1697.25 (3.72%) |
| contours | 48.02 | — | 79.26 | 1692.24 | — | Full operator | memory MiB: 1625.17 → 1692.24 (4.13%) |
| laser-output | 55.91 | — | 41.55 | 1592.38 | — | GPU preview; Helios unavailable | CPU %: 39.89 → 41.55 (4.19%); memory MiB: 1537.50 → 1592.38 (3.57%) |
| text-in | 55.97 | — | 13.43 | 1013.66 | — | Full operator | FPS: 56.83 → 55.97 (-1.53%); memory MiB: 970.95 → 1013.66 (4.40%) |
| speech-to-text | 55.92 | — | 19.29 | 1502.64 | — | Full operator | FPS: 56.07 → 55.92 (-0.27%); CPU %: 17.36 → 19.29 (11.10%); memory MiB: 1464.80 → 1502.64 (2.58%) |
| prompt-shaper | 55.93 | — | 15.37 | 1115.00 | — | Full operator | FPS: 56.85 → 55.93 (-1.62%); CPU %: 13.59 → 15.37 (13.11%); memory MiB: 1094.28 → 1115.00 (1.89%) |
| stream-diffusion | 53.98 | — | 89.97 | 5622.88 | — | Full operator | memory MiB: 5591.58 → 5622.88 (0.56%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 5 | 5 | GPU runtime |
| numbers-and-tables | passed | 2 | 2 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 2 | 2 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
