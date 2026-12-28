# Kosmos 0.1.123: darwin/arm64 performance

Source commit: d987cb46a6880831eac0f3b41277539c7651cb01

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.118.

Overall medians across 29 operators: FPS 55.97, CPU 47.50%, memory 1332.89 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.123/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.43 | — | 68.69 | 1498.16 | — | Full operator | memory MiB: 1496.73 → 1498.16 (0.09%) |
| media:picture | 57.99 | — | 36.80 | 1244.59 | — | Full operator | FPS: 58.91 → 57.99 (-1.56%); CPU %: 36.29 → 36.80 (1.41%) |
| media:audio | 57.98 | — | 72.73 | 1138.73 | — | Full operator | CPU %: 68.04 → 72.73 (6.89%); memory MiB: 1116.30 → 1138.73 (2.01%) |
| shader | 20.09 | — | 195.64 | 1574.42 | — | Full operator | FPS: 26.99 → 20.09 (-25.55%); CPU %: 175.92 → 195.64 (11.21%); memory MiB: 1555.89 → 1574.42 (1.19%) |
| granular | 49.56 | — | 88.55 | 1657.83 | — | Full operator | FPS: 49.93 → 49.56 (-0.74%); CPU %: 87.50 → 88.55 (1.20%); memory MiB: 1645.22 → 1657.83 (0.77%) |
| motion-blur | 48.95 | — | 90.17 | 1555.95 | — | Full operator | FPS: 49.06 → 48.95 (-0.23%); CPU %: 86.89 → 90.17 (3.78%); memory MiB: 1551.83 → 1555.95 (0.27%) |
| slow-motion | 48.93 | — | 92.11 | 2027.25 | — | Full operator | FPS: 49.02 → 48.93 (-0.20%); CPU %: 88.80 → 92.11 (3.73%); memory MiB: 1998.16 → 2027.25 (1.46%) |
| video-input | 53.96 | 29.99 | 228.02 | 1604.86 | — | Full operator | FPS: 57.36 → 53.96 (-5.94%); CPU %: 205.19 → 228.02 (11.12%) |
| audio-input | 58.91 | — | 41.46 | 1524.86 | — | Full operator | FPS: 58.98 → 58.91 (-0.12%); CPU %: 33.54 → 41.46 (23.60%) |
| audio-output | 58.91 | — | 57.20 | 1477.41 | — | Full operator | CPU %: 53.23 → 57.20 (7.45%) |
| display | 56.94 | — | 57.40 | 1615.70 | — | Full operator | memory MiB: 1597.09 → 1615.70 (1.17%) |
| texture-share | 56.02 | — | 47.47 | 1541.02 | — | Full operator | FPS: 56.95 → 56.02 (-1.64%); memory MiB: 1509.30 → 1541.02 (2.10%) |
| key-trigger | 58.93 | — | 14.30 | 969.14 | — | Full operator | CPU %: 12.46 → 14.30 (14.82%) |
| osc-in | 57.88 | — | 13.36 | 969.50 | — | Full operator | FPS: 57.99 → 57.88 (-0.19%); CPU %: 12.47 → 13.36 (7.12%) |
| osc-out | 55.93 | — | 7.61 | 948.81 | — | Full operator | FPS: 58.00 → 55.93 (-3.56%); memory MiB: 799.72 → 948.81 (18.64%) |
| table | 55.94 | — | 11.51 | 960.19 | — | Full operator | FPS: 57.92 → 55.94 (-3.42%); CPU %: 5.72 → 11.51 (101.27%); memory MiB: 800.56 → 960.19 (19.94%) |
| text | 54.99 | — | 50.46 | 1473.67 | — | Full operator | memory MiB: 1221.89 → 1473.67 (20.61%) |
| value | 55.96 | — | 11.48 | 976.45 | — | Full operator | FPS: 58.08 → 55.96 (-3.66%) |
| value-curve | 56.00 | — | 13.42 | 1027.00 | — | Full operator | FPS: 57.96 → 56.00 (-3.39%) |
| number-text | 55.97 | — | 13.37 | 990.37 | — | Full operator | FPS: 57.97 → 55.97 (-3.45%) |
| comparator | 55.93 | — | 12.48 | 989.61 | — | Full operator | FPS: 57.98 → 55.93 (-3.54%); CPU %: 11.63 → 12.48 (7.37%) |
| waveform | 55.99 | — | 47.50 | 1329.30 | — | Full operator | FPS: 57.92 → 55.99 (-3.34%); memory MiB: 1210.20 → 1329.30 (9.84%) |
| video-laser | 44.18 | — | 106.18 | 1623.91 | — | Full operator | FPS: 48.96 → 44.18 (-9.77%); memory MiB: 1477.81 → 1623.91 (9.89%) |
| contours | 40.98 | — | 136.11 | 1332.89 | — | Full operator | FPS: 47.53 → 40.98 (-13.79%) |
| laser-output | 55.90 | — | 78.36 | 1374.47 | — | GPU preview; Helios unavailable | No measured decrease |
| text-in | 58.93 | — | 6.72 | 856.31 | — | Full operator | CPU %: 4.79 → 6.72 (40.39%); memory MiB: 836.67 → 856.31 (2.35%) |
| speech-to-text | 57.98 | — | 10.52 | 1321.42 | — | Full operator | CPU %: 9.58 → 10.52 (9.83%); memory MiB: 1306.61 → 1321.42 (1.13%) |
| prompt-shaper | 57.97 | — | 5.75 | 875.38 | — | Full operator | CPU %: 5.73 → 5.75 (0.33%); memory MiB: 858.97 → 875.38 (1.91%) |
| stream-diffusion | 37.85 | — | 197.21 | 5470.39 | — | Full operator | FPS: 51.97 → 37.85 (-27.18%); CPU %: 166.65 → 197.21 (18.34%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 3 | 3 | GPU runtime |
| numbers-and-tables | passed | 2 | 2 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 2 | 2 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
