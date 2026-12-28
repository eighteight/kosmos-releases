# Kosmos 0.1.170: darwin/arm64 performance

Source commit: 81deefbb07efd23d43278ae75517e35dabfde552

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.168.

Overall medians across 40 operators: FPS 56.82, CPU 33.49%, memory 1440.92 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.170/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.80 | — | 74.56 | 1336.52 | — | Full operator | CPU %: 72.69 → 74.56 (2.58%) |
| media:picture | 57.96 | — | 7.60 | 832.73 | — | Full operator | FPS: 57.98 → 57.96 (-0.04%) |
| media:audio | 58.94 | — | 95.69 | 1189.95 | — | Full operator | FPS: 58.96 → 58.94 (-0.03%); CPU %: 88.12 → 95.69 (8.59%) |
| shader | 59.95 | — | 107.09 | 1569.72 | — | Full operator | CPU %: 102.24 → 107.09 (4.74%); memory MiB: 1537.45 → 1569.72 (2.10%) |
| granular | 58.05 | — | 38.02 | 1613.17 | — | Full operator | FPS: 58.88 → 58.05 (-1.40%); memory MiB: 1612.27 → 1613.17 (0.06%) |
| motion-blur | 59.92 | — | 100.16 | 1602.67 | — | Full operator | FPS: 59.95 → 59.92 (-0.04%); CPU %: 96.82 → 100.16 (3.45%); memory MiB: 1581.61 → 1602.67 (1.33%) |
| gaussian-blur | 58.94 | — | 33.45 | 1456.00 | — | Full operator | CPU %: 31.65 → 33.45 (5.69%); memory MiB: 1430.84 → 1456.00 (1.76%) |
| slit-scan | 59.94 | — | 88.70 | 1543.33 | — | Full operator | FPS: 59.94 → 59.94 (-0.01%); CPU %: 83.95 → 88.70 (5.66%); memory MiB: 1523.92 → 1543.33 (1.27%) |
| feedback | 58.97 | — | 89.86 | 1585.69 | — | Full operator | CPU %: 86.87 → 89.86 (3.45%); memory MiB: 1578.47 → 1585.69 (0.46%) |
| levels | 58.92 | — | 35.25 | 1457.19 | — | Full operator | CPU %: 34.31 → 35.25 (2.73%); memory MiB: 1444.84 → 1457.19 (0.85%) |
| curves | 58.96 | — | 32.39 | 1450.41 | — | Full operator | CPU %: 30.48 → 32.39 (6.26%); memory MiB: 1427.73 → 1450.41 (1.59%) |
| hue-saturation | 58.98 | — | 30.37 | 1398.24 | — | Full operator | CPU %: 26.99 → 30.37 (12.54%); memory MiB: 1397.30 → 1398.24 (0.07%) |
| slow-motion | 58.91 | — | 34.25 | 1935.39 | — | Full operator | memory MiB: 1924.59 → 1935.39 (0.56%) |
| video-input | 58.00 | 16.26 | 34.32 | 1539.42 | — | Full operator | FPS: 58.03 → 58.00 (-0.04%); memory MiB: 1533.11 → 1539.42 (0.41%) |
| audio-input | 56.94 | — | 45.00 | 1343.94 | — | Full operator | FPS: 58.93 → 56.94 (-3.39%); CPU %: 43.36 → 45.00 (3.77%) |
| audio-output | 56.95 | — | 60.11 | 1413.20 | — | Full operator | FPS: 58.98 → 56.95 (-3.44%); CPU %: 59.25 → 60.11 (1.46%) |
| display | 56.02 | — | 60.65 | 1527.22 | — | Full operator | FPS: 58.96 → 56.02 (-4.99%); CPU %: 53.03 → 60.65 (14.37%); memory MiB: 1523.89 → 1527.22 (0.22%) |
| texture-share | 56.79 | — | 27.49 | 1507.00 | — | Full operator | FPS: 57.99 → 56.79 (-2.07%); CPU %: 24.05 → 27.49 (14.30%); memory MiB: 1474.53 → 1507.00 (2.20%) |
| key-trigger | 55.90 | — | 17.06 | 944.20 | — | Full operator | FPS: 57.96 → 55.90 (-3.55%); CPU %: 16.24 → 17.06 (5.09%); memory MiB: 930.75 → 944.20 (1.45%) |
| osc-in | 56.00 | — | 84.82 | 1180.61 | — | Full operator | FPS: 58.01 → 56.00 (-3.48%); CPU %: 75.26 → 84.82 (12.69%); memory MiB: 1145.85 → 1180.61 (3.03%) |
| osc-out | 54.99 | — | 10.45 | 968.36 | — | Full operator | FPS: 57.94 → 54.99 (-5.09%); CPU %: 9.54 → 10.45 (9.52%); memory MiB: 944.33 → 968.36 (2.54%) |
| table | 55.91 | — | 14.33 | 968.39 | — | Full operator | FPS: 57.99 → 55.91 (-3.58%); memory MiB: 954.50 → 968.39 (1.46%) |
| text | 56.77 | — | 31.31 | 1398.86 | — | Full operator | FPS: 57.99 → 56.77 (-2.09%); memory MiB: 1355.47 → 1398.86 (3.20%) |
| value | 55.94 | — | 14.33 | 985.19 | — | Full operator | FPS: 58.93 → 55.94 (-5.08%); memory MiB: 970.56 → 985.19 (1.51%) |
| value-curve | 55.94 | — | 17.12 | 1028.31 | — | Full operator | FPS: 58.01 → 55.94 (-3.57%); CPU %: 16.28 → 17.12 (5.13%); memory MiB: 1021.88 → 1028.31 (0.63%) |
| number-text | 55.89 | — | 17.11 | 1003.69 | — | Full operator | FPS: 57.97 → 55.89 (-3.60%); CPU %: 16.20 → 17.11 (5.63%); memory MiB: 995.42 → 1003.69 (0.83%) |
| comparator | 55.92 | — | 16.20 | 1011.80 | — | Full operator | FPS: 57.95 → 55.92 (-3.51%); memory MiB: 1003.83 → 1011.80 (0.79%) |
| waveform | 56.93 | — | 108.12 | 1509.10 | — | Full operator | FPS: 58.95 → 56.93 (-3.44%); CPU %: 105.37 → 108.12 (2.61%); memory MiB: 1486.22 → 1509.10 (1.54%) |
| audio-analysis | 55.95 | — | 96.49 | 1233.92 | — | Full operator | CPU %: 93.76 → 96.49 (2.91%); memory MiB: 1222.66 → 1233.92 (0.92%) |
| video-laser | 56.85 | — | 39.18 | 1456.33 | — | Full operator | FPS: 56.90 → 56.85 (-0.09%) |
| contours | 56.89 | — | 33.01 | 1530.96 | — | Full operator | FPS: 58.94 → 56.89 (-3.49%); CPU %: 30.98 → 33.01 (6.56%); memory MiB: 1520.94 → 1530.96 (0.66%) |
| vector-shapes | 56.80 | — | 33.20 | 1416.91 | — | Full operator | FPS: 58.97 → 56.80 (-3.68%); CPU %: 29.68 → 33.20 (11.86%); memory MiB: 1406.31 → 1416.91 (0.75%) |
| model-player | 55.91 | — | 31.35 | 1472.91 | — | Full operator | FPS: 58.01 → 55.91 (-3.61%); CPU %: 30.54 → 31.35 (2.66%); memory MiB: 1467.47 → 1472.91 (0.37%) |
| wireframe | 55.99 | — | 33.52 | 1434.13 | — | Full operator | FPS: 57.99 → 55.99 (-3.45%); CPU %: 33.45 → 33.52 (0.22%); memory MiB: 1415.71 → 1434.13 (1.30%) |
| vector-transform | 55.97 | — | 24.63 | 1436.49 | — | Full operator | FPS: 58.74 → 55.97 (-4.71%); memory MiB: 1428.99 → 1436.49 (0.52%) |
| vector-image | 55.91 | — | 25.55 | 1493.33 | — | Full operator | FPS: 58.96 → 55.91 (-5.17%); CPU %: 23.04 → 25.55 (10.88%); memory MiB: 1485.46 → 1493.33 (0.53%) |
| laser-output | 55.97 | — | 23.69 | 1445.35 | — | GPU preview; Helios unavailable | FPS: 58.88 → 55.97 (-4.95%); CPU %: 22.06 → 23.69 (7.38%); memory MiB: 1442.10 → 1445.35 (0.23%) |
| speech-to-text | 55.90 | — | 87.69 | 2151.14 | — | Full operator | FPS: 57.94 → 55.90 (-3.54%); CPU %: 84.13 → 87.69 (4.24%) |
| prompt-shaper | 55.89 | — | 18.17 | 1131.78 | — | Full operator | FPS: 57.88 → 55.89 (-3.44%); CPU %: 17.11 → 18.17 (6.18%) |
| stream-diffusion | 58.97 | — | 42.55 | 5438.82 | — | Full operator | CPU %: 39.76 → 42.55 (7.01%) |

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
