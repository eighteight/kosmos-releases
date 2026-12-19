# Kosmos 0.1.116: darwin/arm64 performance

Source commit: 0833b36a639348e715a745a7ac5a40934aafae33

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.114. Performance decreases: 30 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.116/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.67 | — | 71.70 | 1498.84 | 1571.01 | Full operator | cpu: 68.79 → 71.70 (4.22%); memoryBytes: 1560312712.00 → 1571650536.00 (0.73%); peakMemoryBytes: 1614445448.00 → 1647328280.00 (2.04%) |
| media:picture | 57.94 | — | 47.27 | 935.98 | 1280.17 | Full operator | fps: 58.95 → 57.94 (-1.71%); cpu: 38.74 → 47.27 (22.03%) |
| media:audio | 57.93 | — | 53.18 | 910.83 | 1001.48 | Full operator | fps: 57.94 → 57.93 (-0.01%) |
| shader | 10.55 | — | 214.84 | 1246.17 | 1280.33 | Full operator | fps: 27.97 → 10.55 (-62.28%); cpu: 166.34 → 214.84 (29.16%) |
| granular | 41.95 | — | 123.07 | 1290.16 | 1376.95 | Full operator | fps: 49.96 → 41.95 (-16.03%); cpu: 84.80 → 123.07 (45.13%) |
| motion-blur | 40.99 | — | 124.45 | 1174.86 | 1236.78 | Full operator | fps: 49.95 → 40.99 (-17.94%); cpu: 85.10 → 124.45 (46.23%) |
| slow-motion | 41.95 | — | 124.82 | 1638.48 | 1665.75 | Full operator | fps: 49.93 → 41.95 (-15.97%); cpu: 93.08 → 124.82 (34.10%) |
| video-input | 53.92 | 29.83 | 231.42 | 1212.27 | 1333.47 | Full operator | fps: 58.30 → 53.92 (-7.52%); cpu: 172.20 → 231.42 (34.39%) |
| audio-input | 57.96 | — | 69.70 | 1317.27 | 1327.64 | Full operator | cpu: 41.90 → 69.70 (66.37%) |
| audio-output | 58.97 | — | 74.77 | 1285.44 | 1297.48 | Full operator | cpu: 57.32 → 74.77 (30.44%) |
| display | 52.96 | — | 96.15 | 1394.48 | 1423.47 | Full operator | fps: 53.95 → 52.96 (-1.85%); cpu: 59.33 → 96.15 (62.07%) |
| key-trigger | 57.99 | — | 6.73 | 754.25 | 972.45 | Full operator | No decreases |
| osc-in | 57.95 | — | 4.80 | 752.64 | 763.86 | Full operator | No decreases |
| osc-out | 57.95 | — | 6.70 | 756.89 | 770.16 | Full operator | No decreases |
| table | 57.95 | — | 4.79 | 766.89 | 778.77 | Full operator | fps: 58.01 → 57.95 (-0.10%) |
| text | 52.93 | — | 87.58 | 1179.19 | 1273.80 | Full operator | No decreases |
| value | 57.96 | — | 4.81 | 835.41 | 1078.42 | Full operator | fps: 57.96 → 57.96 (-0.01%); memoryBytes: 875265696.00 → 875986544.00 (0.08%); peakMemoryBytes: 1122320080.00 → 1130806992.00 (0.76%) |
| value-curve | 58.00 | — | 5.77 | 932.31 | 943.00 | Full operator | No decreases |
| number-text | 57.97 | — | 4.80 | 808.03 | 823.55 | Full operator | fps: 57.99 → 57.97 (-0.03%) |
| comparator | 57.94 | — | 4.82 | 809.36 | 824.12 | Full operator | No decreases |
| waveform | 57.95 | — | 67.56 | 1172.58 | 1266.52 | Full operator | No decreases |
| video-laser | 43.97 | — | 143.28 | 1363.92 | 1420.12 | Full operator | fps: 48.96 → 43.97 (-10.19%) |
| contours | 42.96 | — | 133.73 | 1327.23 | 1362.47 | Full operator | fps: 47.01 → 42.96 (-8.62%) |
| laser-output | 56.94 | — | 76.27 | 1311.91 | 1393.13 | GPU preview; Helios unavailable | memoryBytes: 1367736616.00 → 1375633728.00 (0.58%) |
| text-in | 57.99 | — | 4.80 | 858.75 | 1085.97 | Full operator | peakMemoryBytes: 1138229088.00 → 1138720656.00 (0.04%) |
| speech-to-text | 57.97 | — | 8.66 | 1328.53 | 1344.63 | Full operator | No decreases |
| prompt-shaper | 57.97 | — | 4.80 | 881.17 | 894.22 | Full operator | No decreases |
| stream-diffusion | 46.95 | — | 140.49 | 5485.42 | 5525.80 | Full operator | fps: 53.92 → 46.95 (-12.92%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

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
