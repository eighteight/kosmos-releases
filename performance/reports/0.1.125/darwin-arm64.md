# Kosmos 0.1.125: darwin/arm64 performance

Source commit: ce725d32c3294562ceb436567b0727da71731406

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.123.

Overall medians across 29 operators: FPS 55.89, CPU 49.67%, memory 1481.95 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.125/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 53.99 | — | 72.81 | 1496.75 | — | Full operator | FPS: 56.43 → 53.99 (-4.32%); CPU %: 68.69 → 72.81 (6.00%) |
| media:picture | 55.91 | — | 38.65 | 1254.34 | — | Full operator | FPS: 57.99 → 55.91 (-3.59%); CPU %: 36.80 → 38.65 (5.03%); memory MiB: 1244.59 → 1254.34 (0.78%) |
| media:audio | 55.88 | — | 73.51 | 1123.98 | — | Full operator | FPS: 57.98 → 55.88 (-3.63%); CPU %: 72.73 → 73.51 (1.08%) |
| shader | 18.97 | — | 202.68 | 1586.73 | — | Full operator | FPS: 20.09 → 18.97 (-5.58%); CPU %: 195.64 → 202.68 (3.60%); memory MiB: 1574.42 → 1586.73 (0.78%) |
| granular | 47.97 | — | 88.83 | 1651.75 | — | Full operator | FPS: 49.56 → 47.97 (-3.22%); CPU %: 88.55 → 88.83 (0.32%) |
| motion-blur | 47.91 | — | 86.31 | 1520.28 | — | Full operator | FPS: 48.95 → 47.91 (-2.12%) |
| slow-motion | 43.90 | — | 99.77 | 2009.81 | — | Full operator | FPS: 48.93 → 43.90 (-10.27%); CPU %: 92.11 → 99.77 (8.31%) |
| video-input | 52.03 | 16.45 | 195.01 | 1597.87 | — | Full operator | FPS: 53.96 → 52.03 (-3.58%) |
| audio-input | 55.96 | — | 40.47 | 1491.59 | — | Full operator | FPS: 58.91 → 55.96 (-5.00%) |
| audio-output | 55.99 | — | 50.51 | 1481.95 | — | Full operator | FPS: 58.91 → 55.99 (-4.95%); memory MiB: 1477.41 → 1481.95 (0.31%) |
| display | 53.94 | — | 56.16 | 1619.00 | — | Full operator | FPS: 56.94 → 53.94 (-5.27%); memory MiB: 1615.70 → 1619.00 (0.20%) |
| texture-share | 53.97 | — | 49.67 | 1543.72 | — | Full operator | FPS: 56.02 → 53.97 (-3.65%); CPU %: 47.47 → 49.67 (4.65%); memory MiB: 1541.02 → 1543.72 (0.18%) |
| key-trigger | 55.99 | — | 14.33 | 936.27 | — | Full operator | FPS: 58.93 → 55.99 (-4.98%); CPU %: 14.30 → 14.33 (0.22%) |
| osc-in | 55.96 | — | 13.42 | 930.69 | — | Full operator | FPS: 57.88 → 55.96 (-3.31%); CPU %: 13.36 → 13.42 (0.46%) |
| osc-out | 55.94 | — | 8.56 | 918.48 | — | Full operator | CPU %: 7.61 → 8.56 (12.42%) |
| table | 55.89 | — | 11.54 | 930.73 | — | Full operator | FPS: 55.94 → 55.89 (-0.09%); CPU %: 11.51 → 11.54 (0.31%) |
| text | 54.92 | — | 52.31 | 1418.83 | — | Full operator | FPS: 54.99 → 54.92 (-0.14%); CPU %: 50.46 → 52.31 (3.67%) |
| value | 56.77 | — | 11.45 | 945.20 | — | Full operator | No measured decrease |
| value-curve | 55.98 | — | 13.38 | 987.53 | — | Full operator | FPS: 56.00 → 55.98 (-0.02%) |
| number-text | 55.93 | — | 13.38 | 968.66 | — | Full operator | FPS: 55.97 → 55.93 (-0.07%); CPU %: 13.37 → 13.38 (0.11%) |
| comparator | 55.99 | — | 12.45 | 964.97 | — | Full operator | No measured decrease |
| waveform | 54.87 | — | 136.32 | 1662.73 | — | Full operator | FPS: 55.99 → 54.87 (-2.00%); CPU %: 47.50 → 136.32 (186.98%); memory MiB: 1329.30 → 1662.73 (25.08%) |
| video-laser | 35.95 | — | 139.85 | 1687.36 | — | Full operator | FPS: 44.18 → 35.95 (-18.64%); CPU %: 106.18 → 139.85 (31.71%); memory MiB: 1623.91 → 1687.36 (3.91%) |
| contours | 40.95 | — | 96.52 | 1626.31 | — | Full operator | FPS: 40.98 → 40.95 (-0.05%); memory MiB: 1332.89 → 1626.31 (22.01%) |
| laser-output | 55.91 | — | 41.53 | 1548.98 | — | GPU preview; Helios unavailable | memory MiB: 1374.47 → 1548.98 (12.70%) |
| text-in | 55.99 | — | 13.40 | 993.95 | — | Full operator | FPS: 58.93 → 55.99 (-4.99%); CPU %: 6.72 → 13.40 (99.37%); memory MiB: 856.31 → 993.95 (16.07%) |
| speech-to-text | 55.95 | — | 16.29 | 1472.42 | — | Full operator | FPS: 57.98 → 55.95 (-3.50%); CPU %: 10.52 → 16.29 (54.79%); memory MiB: 1321.42 → 1472.42 (11.43%) |
| prompt-shaper | 55.96 | — | 12.56 | 1006.81 | — | Full operator | FPS: 57.97 → 55.96 (-3.46%); CPU %: 5.75 → 12.56 (118.59%); memory MiB: 875.38 → 1006.81 (15.01%) |
| stream-diffusion | 33.97 | — | 158.75 | 5659.97 | — | Full operator | FPS: 37.85 → 33.97 (-10.23%); memory MiB: 5470.39 → 5659.97 (3.47%) |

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
