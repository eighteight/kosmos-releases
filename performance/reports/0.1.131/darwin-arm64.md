# Kosmos 0.1.131: darwin/arm64 performance

Source commit: 9417cca595669e10b9ba8f939109117432b1bc1b

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.129.

Overall medians across 31 operators: FPS 55.98, CPU 52.40%, memory 1493.31 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.131/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.91 | — | 68.97 | 1493.31 | — | Full operator | memory MiB: 1492.06 → 1493.31 (0.08%) |
| media:picture | 58.92 | — | 36.63 | 1233.03 | — | Full operator | FPS: 58.93 → 58.92 (-0.02%) |
| media:audio | 57.98 | — | 70.75 | 1105.03 | — | Full operator | No measured decrease |
| shader | 29.00 | — | 166.43 | 1514.08 | — | Full operator | No measured decrease |
| granular | 49.96 | — | 81.69 | 1661.42 | — | Full operator | CPU %: 76.31 → 81.69 (7.05%); memory MiB: 1660.39 → 1661.42 (0.06%) |
| motion-blur | 50.88 | — | 79.77 | 1558.53 | — | Full operator | CPU %: 78.69 → 79.77 (1.37%) |
| slit-scan | 49.98 | — | 91.50 | 1532.80 | — | Full operator | CPU %: 81.66 → 91.50 (12.05%); memory MiB: 1531.34 → 1532.80 (0.09%) |
| feedback | 49.99 | — | 82.59 | 1514.75 | — | Full operator | No measured decrease |
| slow-motion | 50.09 | — | 90.28 | 1956.25 | — | Full operator | CPU %: 84.82 → 90.28 (6.44%) |
| video-input | 57.99 | 30.08 | 203.81 | 1646.86 | — | Full operator | CPU %: 173.05 → 203.81 (17.78%); memory MiB: 1616.25 → 1646.86 (1.89%) |
| audio-input | 58.93 | — | 43.46 | 1513.78 | — | Full operator | CPU %: 41.63 → 43.46 (4.39%) |
| audio-output | 57.97 | — | 56.24 | 1444.86 | — | Full operator | CPU %: 50.41 → 56.24 (11.56%) |
| display | 57.93 | — | 58.82 | 1572.33 | — | Full operator | No measured decrease |
| texture-share | 54.84 | — | 50.23 | 1545.86 | — | Full operator | memory MiB: 1513.67 → 1545.86 (2.13%) |
| key-trigger | 55.98 | — | 15.27 | 959.78 | — | Full operator | No measured decrease |
| osc-in | 55.91 | — | 13.39 | 961.98 | — | Full operator | FPS: 55.94 → 55.91 (-0.05%) |
| osc-out | 55.92 | — | 7.67 | 951.39 | — | Full operator | FPS: 55.92 → 55.92 (-0.01%); CPU %: 7.66 → 7.67 (0.15%); memory MiB: 947.89 → 951.39 (0.37%) |
| table | 55.95 | — | 11.61 | 953.36 | — | Full operator | FPS: 56.05 → 55.95 (-0.18%); CPU %: 11.51 → 11.61 (0.87%); memory MiB: 945.70 → 953.36 (0.81%) |
| text | 55.53 | — | 52.40 | 1441.73 | — | Full operator | CPU %: 50.50 → 52.40 (3.77%); memory MiB: 1430.70 → 1441.73 (0.77%) |
| value | 55.94 | — | 12.43 | 966.00 | — | Full operator | FPS: 55.99 → 55.94 (-0.09%); CPU %: 11.52 → 12.43 (7.91%); memory MiB: 958.67 → 966.00 (0.76%) |
| value-curve | 58.03 | — | 14.25 | 1015.39 | — | Full operator | memory MiB: 1000.77 → 1015.39 (1.46%) |
| number-text | 58.00 | — | 14.27 | 977.77 | — | Full operator | CPU %: 13.46 → 14.27 (6.00%); memory MiB: 973.23 → 977.77 (0.47%) |
| comparator | 57.95 | — | 13.35 | 992.78 | — | Full operator | memory MiB: 983.72 → 992.78 (0.92%) |
| waveform | 57.93 | — | 108.69 | 1577.05 | — | Full operator | CPU %: 106.80 → 108.69 (1.76%); memory MiB: 1574.22 → 1577.05 (0.18%) |
| video-laser | 49.99 | — | 97.12 | 1666.94 | — | Full operator | CPU %: 95.31 → 97.12 (1.90%) |
| contours | 49.99 | — | 79.21 | 1640.61 | — | Full operator | CPU %: 77.56 → 79.21 (2.13%) |
| laser-output | 57.95 | — | 38.62 | 1573.20 | — | GPU preview; Helios unavailable | memory MiB: 1553.69 → 1573.20 (1.26%) |
| text-in | 57.97 | — | 12.46 | 1008.42 | — | Full operator | No measured decrease |
| speech-to-text | 57.99 | — | 18.22 | 1479.72 | — | Full operator | memory MiB: 1475.64 → 1479.72 (0.28%) |
| prompt-shaper | 57.97 | — | 13.50 | 1104.78 | — | Full operator | memory MiB: 1094.64 → 1104.78 (0.93%) |
| stream-diffusion | 55.00 | — | 92.89 | 5644.55 | — | Full operator | CPU %: 91.09 → 92.89 (1.98%); memory MiB: 5627.42 → 5644.55 (0.30%) |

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
