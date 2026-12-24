# Kosmos 0.1.150: darwin/arm64 performance

Source commit: 97be32717600c18bb0ab2a46e3a087cf388fae3c

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.148. Performance decreases: 11 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.150/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.81 | — | 71.06 | 1497.66 | 1596.22 | Full operator | peakMemoryBytes: 1655210136.00 → 1673756776.00 (1.12%) |
| media:picture | 57.99 | — | 10.51 | 1030.97 | 1413.16 | Full operator | peakMemoryBytes: 1419181584.00 → 1481801064.00 (4.41%) |
| media:audio | 57.93 | — | 68.85 | 712.61 | 1043.47 | Full operator | No decreases |
| shader | 58.80 | — | 39.23 | 1013.33 | 1045.89 | Full operator | No decreases |
| granular | 58.96 | — | 39.23 | 1166.72 | 1179.58 | Full operator | No decreases |
| motion-blur | 58.84 | — | 35.04 | 1106.89 | 1121.41 | Full operator | No decreases |
| gaussian-blur | 58.79 | — | 33.51 | 1064.52 | 1071.42 | Full operator | No decreases |
| slit-scan | 57.95 | — | 35.35 | 1064.91 | 1073.98 | Full operator | No decreases |
| feedback | 58.84 | — | 36.48 | 1089.48 | 1100.00 | Full operator | No decreases |
| levels | 58.85 | — | 46.45 | 1177.59 | 1194.67 | Full operator | No decreases |
| curves | 58.03 | — | 35.37 | 1036.16 | 1051.72 | Full operator | No decreases |
| hue-saturation | 57.98 | — | 32.58 | 1035.22 | 1053.05 | Full operator | No decreases |
| slow-motion | 58.01 | — | 39.77 | 1545.05 | 1565.84 | Full operator | No decreases |
| video-input | 58.07 | 16.41 | 38.37 | 1169.27 | 1183.45 | Full operator | captureFps: 16.50 → 16.41 (-0.54%) |
| audio-input | 58.92 | — | 46.44 | 1206.17 | 1243.78 | Full operator | cpu: 43.65 → 46.44 (6.41%) |
| audio-output | 56.97 | — | 75.06 | 1205.58 | 1239.97 | Full operator | cpu: 67.90 → 75.06 (10.55%) |
| display | 58.92 | — | 69.95 | 1258.66 | 1313.19 | Full operator | cpu: 64.18 → 69.95 (8.98%) |
| texture-share | 57.97 | — | 28.80 | 1123.83 | 1131.80 | Full operator | No decreases |
| key-trigger | 57.99 | — | 6.70 | 701.36 | 817.67 | Full operator | No decreases |
| osc-in | 57.95 | — | 6.76 | 714.63 | 724.03 | Full operator | No decreases |
| osc-out | 57.97 | — | 11.51 | 748.30 | 1018.38 | Full operator | cpu: 8.68 → 11.51 (32.55%) |
| table | 58.85 | — | 6.80 | 693.38 | 711.64 | Full operator | No decreases |
| text | 57.99 | — | 27.20 | 1060.99 | 1073.83 | Full operator | No decreases |
| value | 58.88 | — | 4.79 | 742.69 | 800.84 | Full operator | No decreases |
| value-curve | 58.00 | — | 7.67 | 878.20 | 889.44 | Full operator | No decreases |
| number-text | 57.97 | — | 6.68 | 754.63 | 769.55 | Full operator | No decreases |
| comparator | 58.84 | — | 7.65 | 761.19 | 1060.67 | Full operator | peakMemoryBytes: 1071957656.00 → 1112196256.00 (3.75%) |
| waveform | 58.93 | — | 41.59 | 1295.99 | 1315.17 | Full operator | No decreases |
| audio-analysis | 58.01 | — | 31.80 | 826.75 | 861.95 | Full operator | cpu: 26.08 → 31.80 (21.90%) |
| video-laser | 58.97 | — | 57.12 | 1161.02 | 1182.41 | Full operator | No decreases |
| contours | 58.91 | — | 35.42 | 1173.31 | 1197.92 | Full operator | No decreases |
| vector-shapes | 58.96 | — | 26.81 | 1145.25 | 1156.70 | Full operator | No decreases |
| model-player | 57.98 | — | 19.16 | 1113.67 | 1193.10 | Full operator | No decreases |
| wireframe | 58.96 | — | 36.43 | 1151.31 | 1156.89 | Full operator | No decreases |
| vector-transform | 57.95 | — | 23.86 | 1158.70 | 1171.02 | Full operator | No decreases |
| vector-image | 58.01 | — | 26.85 | 1412.74 | 1561.55 | Full operator | No decreases |
| laser-output | 57.98 | — | 24.29 | 1375.78 | 1419.44 | GPU preview; Helios unavailable | No decreases |
| text-in | 57.97 | — | 14.41 | 982.36 | 1066.47 | Full operator | cpu: 11.57 → 14.41 (24.55%) |
| speech-to-text | 58.95 | — | 23.96 | 1734.39 | 1780.27 | Full operator | peakMemoryBytes: 1849544168.00 → 1866746768.00 (0.93%) |
| prompt-shaper | 57.97 | — | 6.67 | 851.36 | 1119.63 | Full operator | No decreases |
| stream-diffusion | 58.96 | — | 40.88 | 5165.91 | 5185.74 | Full operator | No decreases |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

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
