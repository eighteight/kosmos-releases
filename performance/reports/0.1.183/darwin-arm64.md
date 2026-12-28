# Kosmos 0.1.183: darwin/arm64 performance

Source commit: bb5475acfa8d61ee9744490e1fc284c5b3cf18fa

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.181.

Overall medians across 43 operators: FPS 57.99, CPU 37.92%, memory 1056.84 MiB, sustained peak 1072.38 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.183/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 57.93 | — | 113.52 | 992.28 | 1008.78 | Full operator | FPS: 58.01 → 57.93 (-0.13%); CPU %: 77.01 → 113.52 (47.41%) |
| media:picture | 57.94 | — | 11.48 | 760.92 | 774.39 | Full operator | FPS: 57.95 → 57.94 (-0.02%); CPU %: 10.60 → 11.48 (8.31%) |
| media:audio | 57.95 | — | 57.58 | 647.81 | 658.08 | Full operator | FPS: 58.92 → 57.95 (-1.66%) |
| shader | 58.84 | — | 51.95 | 962.03 | 977.98 | Full operator | FPS: 59.03 → 58.84 (-0.31%) |
| granular | 58.85 | — | 59.61 | 1131.72 | 1147.45 | Full operator | CPU %: 33.89 → 59.61 (75.90%) |
| motion-blur | 58.89 | — | 55.96 | 1054.56 | 1072.38 | Full operator | FPS: 59.03 → 58.89 (-0.24%) |
| gaussian-blur | 58.03 | — | 53.75 | 1022.63 | 1030.66 | Full operator | FPS: 58.93 → 58.03 (-1.52%); CPU %: 29.11 → 53.75 (84.66%) |
| slit-scan | 58.02 | — | 53.53 | 1013.81 | 1032.28 | Full operator | FPS: 59.88 → 58.02 (-3.11%) |
| feedback | 58.88 | — | 50.98 | 1056.84 | 1066.03 | Full operator | FPS: 58.98 → 58.88 (-0.16%) |
| levels | 58.02 | — | 56.44 | 1127.48 | 1145.73 | Full operator | FPS: 58.93 → 58.02 (-1.55%); CPU %: 32.08 → 56.44 (75.95%) |
| curves | 57.99 | — | 52.84 | 1011.48 | 1028.67 | Full operator | FPS: 58.91 → 57.99 (-1.57%); CPU %: 29.06 → 52.84 (81.82%) |
| hue-saturation | 58.04 | — | 51.81 | 1014.34 | 1036.78 | Full operator | FPS: 58.93 → 58.04 (-1.52%); CPU %: 27.77 → 51.81 (86.56%) |
| slow-motion | 58.92 | — | 49.85 | 1530.23 | 1537.28 | Full operator | FPS: 58.96 → 58.92 (-0.06%); CPU %: 32.08 → 49.85 (55.41%) |
| video-input | 58.01 | 29.94 | 51.05 | 1162.14 | 1181.05 | Full operator | CPU %: 35.84 → 51.05 (42.43%) |
| audio-input | 58.91 | — | 59.87 | 1196.49 | 1223.94 | Full operator | CPU %: 43.54 → 59.87 (37.51%) |
| audio-output | 58.93 | — | 67.25 | 1287.22 | 1326.09 | Full operator | CPU %: 61.50 → 67.25 (9.35%) |
| display | 57.97 | — | 53.54 | 1318.59 | 1357.34 | Full operator | FPS: 58.94 → 57.97 (-1.64%) |
| texture-share | 58.04 | — | 27.80 | 1158.00 | 1175.22 | Full operator | FPS: 58.91 → 58.04 (-1.49%); CPU %: 23.13 → 27.80 (20.19%) |
| key-trigger | 57.96 | — | 8.64 | 728.63 | 814.30 | Full operator | No measured decrease |
| osc-in | 57.98 | — | 7.68 | 735.17 | 751.50 | Full operator | No measured decrease |
| osc-out | 57.98 | — | 9.59 | 742.00 | 751.38 | Full operator | CPU %: 9.59 → 9.59 (0.06%) |
| table | 57.94 | — | 5.77 | 746.50 | 753.60 | Full operator | FPS: 57.95 → 57.94 (-0.01%) |
| text | 57.98 | — | 36.55 | 1122.30 | 1134.08 | Full operator | FPS: 58.01 → 57.98 (-0.04%); CPU %: 29.05 → 36.55 (25.81%) |
| value | 57.99 | — | 5.75 | 771.91 | 843.56 | Full operator | No measured decrease |
| value-curve | 57.95 | — | 8.64 | 913.85 | 947.69 | Full operator | FPS: 57.95 → 57.95 (-0.01%) |
| number-text | 57.95 | — | 6.70 | 796.55 | 815.16 | Full operator | No measured decrease |
| comparator | 57.98 | — | 5.81 | 794.88 | 824.86 | Full operator | No measured decrease |
| remap | 57.96 | — | 5.75 | 807.53 | 836.70 | Full operator | No measured decrease |
| switch | 57.98 | — | 6.73 | 810.41 | 851.17 | Full operator | FPS: 57.99 → 57.98 (-0.02%) |
| waveform | 58.03 | — | 63.98 | 1134.94 | 1143.36 | Full operator | FPS: 58.93 → 58.03 (-1.52%) |
| audio-analysis | 57.99 | — | 35.53 | 852.58 | 865.77 | Full operator | No measured decrease |
| video-laser | 58.93 | — | 60.27 | 1193.39 | 1203.63 | Full operator | FPS: 58.94 → 58.93 (-0.01%); CPU %: 37.80 → 60.27 (59.43%) |
| contours | 58.04 | — | 56.59 | 1202.91 | 1219.83 | Full operator | FPS: 58.89 → 58.04 (-1.46%); CPU %: 30.86 → 56.59 (83.39%) |
| vector-shapes | 58.00 | — | 27.89 | 1188.75 | 1206.67 | Full operator | FPS: 58.90 → 58.00 (-1.53%) |
| model-player | 57.95 | — | 31.70 | 1213.02 | 1228.85 | Full operator | FPS: 57.97 → 57.95 (-0.03%); CPU %: 30.77 → 31.70 (3.00%) |
| wireframe | 58.86 | — | 44.43 | 1185.80 | 1189.41 | Full operator | CPU %: 34.95 → 44.43 (27.13%) |
| vector-transform | 57.96 | — | 24.94 | 1125.33 | 1135.47 | Full operator | FPS: 57.97 → 57.96 (-0.01%); CPU %: 22.14 → 24.94 (12.64%) |
| trim-paths | 57.96 | — | 19.21 | 1129.08 | 1152.75 | Full operator | New — no baseline |
| vector-image | 57.94 | — | 37.92 | 1162.67 | 1174.55 | Full operator | FPS: 57.98 → 57.94 (-0.07%); CPU %: 26.07 → 37.92 (45.48%) |
| laser-output | 57.94 | — | 18.23 | 1170.11 | 1181.56 | GPU preview; Helios unavailable | FPS: 57.96 → 57.94 (-0.02%) |
| speech-to-text | 58.90 | — | 20.32 | 1532.33 | 1606.03 | Full operator | No measured decrease |
| prompt-shaper | 57.90 | — | 6.72 | 881.53 | 900.17 | Full operator | FPS: 57.95 → 57.90 (-0.09%) |
| stream-diffusion | 58.94 | — | 43.00 | 5214.71 | 5223.43 | Full operator | FPS: 58.96 → 58.94 (-0.03%); CPU %: 38.08 → 43.00 (12.92%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 9 | 9 | GPU runtime |
| numbers-and-tables | passed | 3 | 3 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| event-horizon | passed | 1 | 0 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
