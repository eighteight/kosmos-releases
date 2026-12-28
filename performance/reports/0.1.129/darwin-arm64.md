# Kosmos 0.1.129: darwin/arm64 performance

Source commit: eb942875badc1b7aaf28ba72b4d5bf74665407c8

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.127.

Overall medians across 31 operators: FPS 55.90, CPU 50.50%, memory 1497.89 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.129/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.97 | — | 69.97 | 1492.06 | — | Full operator | FPS: 56.00 → 55.97 (-0.07%); memory MiB: 1476.01 → 1492.06 (1.09%) |
| media:picture | 58.93 | — | 37.55 | 1260.59 | — | Full operator | memory MiB: 1246.12 → 1260.59 (1.16%) |
| media:audio | 55.92 | — | 74.77 | 1124.17 | — | Full operator | FPS: 57.92 → 55.92 (-3.46%); CPU %: 45.05 → 74.77 (65.97%); memory MiB: 899.78 → 1124.17 (24.94%) |
| shader | 27.83 | — | 167.48 | 1595.92 | — | Full operator | FPS: 28.55 → 27.83 (-2.54%); CPU %: 166.80 → 167.48 (0.41%); memory MiB: 1474.50 → 1595.92 (8.23%) |
| granular | 48.26 | — | 76.31 | 1660.39 | — | Full operator | FPS: 49.95 → 48.26 (-3.39%); memory MiB: 1594.89 → 1660.39 (4.11%) |
| motion-blur | 48.28 | — | 78.69 | 1593.62 | — | Full operator | FPS: 49.91 → 48.28 (-3.26%); memory MiB: 1507.33 → 1593.62 (5.73%) |
| slit-scan | 47.98 | — | 81.66 | 1531.34 | — | Full operator | FPS: 49.99 → 47.98 (-4.02%); CPU %: 81.16 → 81.66 (0.61%); memory MiB: 1516.20 → 1531.34 (1.00%) |
| feedback | 47.93 | — | 83.27 | 1523.59 | — | Full operator | FPS: 49.97 → 47.93 (-4.09%); CPU %: 79.33 → 83.27 (4.97%); memory MiB: 1501.02 → 1523.59 (1.50%) |
| slow-motion | 47.94 | — | 84.82 | 1984.33 | — | Full operator | FPS: 50.92 → 47.94 (-5.86%); CPU %: 83.53 → 84.82 (1.55%) |
| video-input | 55.98 | 16.51 | 173.05 | 1616.25 | — | Full operator | FPS: 57.97 → 55.98 (-3.44%); memory MiB: 1604.05 → 1616.25 (0.76%) |
| audio-input | 56.90 | — | 41.63 | 1525.87 | — | Full operator | FPS: 57.99 → 56.90 (-1.89%); CPU %: 38.63 → 41.63 (7.77%); memory MiB: 1518.28 → 1525.87 (0.50%) |
| audio-output | 55.96 | — | 50.41 | 1497.89 | — | Full operator | FPS: 57.98 → 55.96 (-3.48%); memory MiB: 1430.42 → 1497.89 (4.72%) |
| display | 54.93 | — | 59.35 | 1575.61 | — | Full operator | FPS: 56.94 → 54.93 (-3.53%) |
| texture-share | 53.96 | — | 54.18 | 1513.67 | — | Full operator | FPS: 56.26 → 53.96 (-4.07%); CPU %: 53.36 → 54.18 (1.55%); memory MiB: 1490.89 → 1513.67 (1.53%) |
| key-trigger | 55.96 | — | 15.30 | 967.55 | — | Full operator | FPS: 57.96 → 55.96 (-3.46%); memory MiB: 931.08 → 967.55 (3.92%) |
| osc-in | 55.94 | — | 14.41 | 964.08 | — | Full operator | FPS: 57.95 → 55.94 (-3.46%); memory MiB: 949.98 → 964.08 (1.48%) |
| osc-out | 55.92 | — | 7.66 | 947.89 | — | Full operator | FPS: 57.95 → 55.92 (-3.50%); memory MiB: 928.05 → 947.89 (2.14%) |
| table | 56.05 | — | 11.51 | 945.70 | — | Full operator | FPS: 57.95 → 56.05 (-3.28%); CPU %: 6.67 → 11.51 (72.43%); memory MiB: 763.23 → 945.70 (23.91%) |
| text | 55.01 | — | 50.50 | 1430.70 | — | Full operator | memory MiB: 1184.44 → 1430.70 (20.79%) |
| value | 55.99 | — | 11.52 | 958.67 | — | Full operator | FPS: 57.94 → 55.99 (-3.37%); CPU %: 6.67 → 11.52 (72.75%); memory MiB: 836.77 → 958.67 (14.57%) |
| value-curve | 56.00 | — | 14.29 | 1000.77 | — | Full operator | FPS: 57.94 → 56.00 (-3.35%); CPU %: 8.58 → 14.29 (66.57%); memory MiB: 961.48 → 1000.77 (4.09%) |
| number-text | 55.89 | — | 13.46 | 973.23 | — | Full operator | FPS: 57.97 → 55.89 (-3.59%); CPU %: 6.70 → 13.46 (100.87%); memory MiB: 836.95 → 973.23 (16.28%) |
| comparator | 55.89 | — | 13.40 | 983.72 | — | Full operator | FPS: 57.94 → 55.89 (-3.54%); CPU %: 7.69 → 13.40 (74.19%); memory MiB: 850.19 → 983.72 (15.71%) |
| waveform | 55.90 | — | 106.80 | 1574.22 | — | Full operator | FPS: 57.98 → 55.90 (-3.59%); memory MiB: 1465.47 → 1574.22 (7.42%) |
| video-laser | 47.97 | — | 95.31 | 1689.98 | — | Full operator | FPS: 49.00 → 47.97 (-2.10%); memory MiB: 1579.77 → 1689.98 (6.98%) |
| contours | 47.96 | — | 77.56 | 1662.56 | — | Full operator | FPS: 50.91 → 47.96 (-5.80%); memory MiB: 1570.02 → 1662.56 (5.89%) |
| laser-output | 55.88 | — | 39.55 | 1553.69 | — | GPU preview; Helios unavailable | FPS: 57.95 → 55.88 (-3.57%); memory MiB: 1486.25 → 1553.69 (4.54%) |
| text-in | 55.96 | — | 13.37 | 1063.14 | — | Full operator | FPS: 58.00 → 55.96 (-3.51%); CPU %: 11.56 → 13.37 (15.68%); memory MiB: 1015.64 → 1063.14 (4.68%) |
| speech-to-text | 55.92 | — | 19.12 | 1475.64 | — | Full operator | FPS: 57.95 → 55.92 (-3.50%); CPU %: 13.31 → 19.12 (43.70%); memory MiB: 1305.28 → 1475.64 (13.05%) |
| prompt-shaper | 55.96 | — | 14.34 | 1094.64 | — | Full operator | FPS: 57.95 → 55.96 (-3.43%); CPU %: 6.67 → 14.34 (115.02%); memory MiB: 836.00 → 1094.64 (30.94%) |
| stream-diffusion | 53.99 | — | 91.09 | 5627.42 | — | Full operator | memory MiB: 5492.06 → 5627.42 (2.46%) |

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
