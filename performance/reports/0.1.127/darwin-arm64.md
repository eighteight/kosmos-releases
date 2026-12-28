# Kosmos 0.1.127: darwin/arm64 performance

Source commit: 8284405054afa0d16222233ca8a33bed404326de

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.125.

Overall medians across 31 operators: FPS 57.94, CPU 53.36%, memory 1465.47 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.127/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.00 | — | 73.82 | 1476.01 | — | Full operator | CPU %: 72.81 → 73.82 (1.39%) |
| media:picture | 58.87 | — | 38.59 | 1246.12 | — | Full operator | No measured decrease |
| media:audio | 57.92 | — | 45.05 | 899.78 | — | Full operator | No measured decrease |
| shader | 28.55 | — | 166.80 | 1474.50 | — | Full operator | No measured decrease |
| granular | 49.95 | — | 89.22 | 1594.89 | — | Full operator | CPU %: 88.83 → 89.22 (0.44%) |
| motion-blur | 49.91 | — | 88.15 | 1507.33 | — | Full operator | CPU %: 86.31 → 88.15 (2.13%) |
| slit-scan | 49.99 | — | 81.16 | 1516.20 | — | Full operator | New — no baseline |
| feedback | 49.97 | — | 79.33 | 1501.02 | — | Full operator | New — no baseline |
| slow-motion | 50.92 | — | 83.53 | 1984.42 | — | Full operator | No measured decrease |
| video-input | 57.97 | 30.01 | 195.17 | 1604.05 | — | Full operator | CPU %: 195.01 → 195.17 (0.08%); memory MiB: 1597.87 → 1604.05 (0.39%) |
| audio-input | 57.99 | — | 38.63 | 1518.28 | — | Full operator | memory MiB: 1491.59 → 1518.28 (1.79%) |
| audio-output | 57.98 | — | 58.11 | 1430.42 | — | Full operator | CPU %: 50.51 → 58.11 (15.04%) |
| display | 56.94 | — | 63.20 | 1586.22 | — | Full operator | CPU %: 56.16 → 63.20 (12.54%) |
| texture-share | 56.26 | — | 53.36 | 1490.89 | — | Full operator | CPU %: 49.67 → 53.36 (7.41%) |
| key-trigger | 57.96 | — | 16.35 | 931.08 | — | Full operator | CPU %: 14.33 → 16.35 (14.06%) |
| osc-in | 57.95 | — | 15.32 | 949.98 | — | Full operator | CPU %: 13.42 → 15.32 (14.13%); memory MiB: 930.69 → 949.98 (2.07%) |
| osc-out | 57.95 | — | 10.53 | 928.05 | — | Full operator | CPU %: 8.56 → 10.53 (22.99%); memory MiB: 918.48 → 928.05 (1.04%) |
| table | 57.95 | — | 6.67 | 763.23 | — | Full operator | No measured decrease |
| text | 50.97 | — | 124.93 | 1184.44 | — | Full operator | FPS: 54.92 → 50.97 (-7.19%); CPU %: 52.31 → 124.93 (138.83%) |
| value | 57.94 | — | 6.67 | 836.77 | — | Full operator | No measured decrease |
| value-curve | 57.94 | — | 8.58 | 961.48 | — | Full operator | No measured decrease |
| number-text | 57.97 | — | 6.70 | 836.95 | — | Full operator | No measured decrease |
| comparator | 57.94 | — | 7.69 | 850.19 | — | Full operator | No measured decrease |
| waveform | 57.98 | — | 112.60 | 1465.47 | — | Full operator | No measured decrease |
| video-laser | 49.00 | — | 99.15 | 1579.77 | — | Full operator | No measured decrease |
| contours | 50.91 | — | 80.60 | 1570.02 | — | Full operator | No measured decrease |
| laser-output | 57.95 | — | 39.92 | 1486.25 | — | GPU preview; Helios unavailable | No measured decrease |
| text-in | 58.00 | — | 11.56 | 1015.64 | — | Full operator | memory MiB: 993.95 → 1015.64 (2.18%) |
| speech-to-text | 57.95 | — | 13.31 | 1305.28 | — | Full operator | No measured decrease |
| prompt-shaper | 57.95 | — | 6.67 | 836.00 | — | Full operator | No measured decrease |
| stream-diffusion | 51.87 | — | 169.98 | 5492.06 | — | Full operator | CPU %: 158.75 → 169.98 (7.08%) |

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
