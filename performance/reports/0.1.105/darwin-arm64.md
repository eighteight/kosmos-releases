# Kosmos 0.1.105: darwin/arm64 performance

Source commit: c5bb212e398081ce5ce57fe052443b64ec69fc22

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with no earlier release.

Overall medians across 28 operators: FPS 57.99, CPU 45.63%, memory 1347.41 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.105/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.99 | — | 72.08 | 1285.92 | — | Full operator | New — no baseline |
| media:picture | 58.93 | — | 40.68 | 1053.40 | — | Full operator | New — no baseline |
| media:audio | 58.00 | — | 70.90 | 1010.87 | — | Full operator | New — no baseline |
| shader | 30.03 | — | 162.59 | 1491.11 | — | Full operator | New — no baseline |
| granular | 49.44 | — | 80.87 | 1524.52 | — | Full operator | New — no baseline |
| motion-blur | 49.64 | — | 81.64 | 1440.58 | — | Full operator | New — no baseline |
| slow-motion | 49.90 | — | 83.83 | 1928.30 | — | Full operator | New — no baseline |
| video-input | 58.87 | 30.16 | 208.28 | 1509.67 | — | Full operator | New — no baseline |
| audio-input | 58.92 | — | 33.85 | 1407.98 | — | Full operator | New — no baseline |
| audio-output | 57.99 | — | 49.62 | 1352.78 | — | Full operator | New — no baseline |
| display | 55.94 | — | 55.49 | 1519.34 | — | Full operator | New — no baseline |
| key-trigger | 58.85 | — | 14.31 | 853.05 | — | Full operator | New — no baseline |
| osc-in | 57.97 | — | 13.50 | 854.20 | — | Full operator | New — no baseline |
| osc-out | 58.07 | — | 8.59 | 832.44 | — | Full operator | New — no baseline |
| table | 58.84 | — | 12.41 | 843.22 | — | Full operator | New — no baseline |
| text | 55.94 | — | 51.54 | 1353.94 | — | Full operator | New — no baseline |
| value | 58.01 | — | 9.62 | 868.20 | — | Full operator | New — no baseline |
| value-curve | 58.81 | — | 13.40 | 907.73 | — | Full operator | New — no baseline |
| number-text | 57.99 | — | 13.35 | 887.31 | — | Full operator | New — no baseline |
| comparator | 58.83 | — | 13.39 | 895.09 | — | Full operator | New — no baseline |
| waveform | 58.98 | — | 49.53 | 1342.03 | — | Full operator | New — no baseline |
| video-laser | 50.98 | — | 90.68 | 1520.13 | — | Full operator | New — no baseline |
| contours | 47.99 | — | 74.02 | 1471.28 | — | Full operator | New — no baseline |
| laser-output | 55.99 | — | 41.73 | 1511.11 | — | GPU preview; Helios unavailable | New — no baseline |
| text-in | 56.91 | — | 11.54 | 904.19 | — | Full operator | New — no baseline |
| speech-to-text | 57.99 | — | 17.20 | 1393.70 | — | Full operator | New — no baseline |
| prompt-shaper | 57.99 | — | 14.31 | 990.55 | — | Full operator | New — no baseline |
| stream-diffusion | 54.81 | — | 90.66 | 5512.89 | — | Full operator | New — no baseline |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

