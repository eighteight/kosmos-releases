# Kosmos 0.1.153: darwin/arm64 performance

Source commit: 6586e4e2635c3015d9f5659972eeeb403765e0f8

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.152. Performance decreases: 48 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.153/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.94 | — | 93.92 | 1068.61 | 1092.09 | Full operator | cpu: 71.19 → 93.92 (31.93%) |
| media:picture | 57.96 | — | 7.75 | 816.94 | 991.64 | Full operator | fps: 57.99 → 57.96 (-0.05%) |
| media:audio | 57.98 | — | 44.19 | 699.34 | 914.44 | Full operator | fps: 57.99 → 57.98 (-0.02%) |
| shader | 58.91 | — | 46.11 | 1035.80 | 1075.47 | Full operator | fps: 58.96 → 58.91 (-0.10%) |
| granular | 58.92 | — | 50.32 | 1178.45 | 1198.28 | Full operator | fps: 58.94 → 58.92 (-0.03%) |
| motion-blur | 58.95 | — | 48.20 | 1102.44 | 1129.14 | Full operator | fps: 59.97 → 58.95 (-1.70%) |
| gaussian-blur | 58.03 | — | 44.54 | 1058.00 | 1080.20 | Full operator | fps: 58.92 → 58.03 (-1.51%) |
| slit-scan | 58.92 | — | 47.10 | 1050.88 | 1061.48 | Full operator | fps: 58.93 → 58.92 (-0.01%) |
| feedback | 58.84 | — | 46.14 | 1081.48 | 1093.81 | Full operator | fps: 58.89 → 58.84 (-0.09%) |
| levels | 58.92 | — | 56.26 | 1176.95 | 1201.56 | Full operator | fps: 58.95 → 58.92 (-0.06%) |
| curves | 58.87 | — | 42.42 | 1061.89 | 1072.59 | Full operator | fps: 58.96 → 58.87 (-0.16%) |
| hue-saturation | 58.02 | — | 43.10 | 1062.47 | 1082.42 | Full operator | cpu: 43.01 → 43.10 (0.22%) |
| slow-motion | 58.94 | — | 47.42 | 1566.98 | 1583.80 | Full operator | cpu: 43.98 → 47.42 (7.82%) |
| video-input | 58.87 | 29.98 | 54.16 | 1222.31 | 1232.92 | Full operator | cpu: 48.87 → 54.16 (10.82%) |
| audio-input | 58.95 | — | 58.81 | 1252.61 | 1257.30 | Full operator | No decreases |
| audio-output | 56.96 | — | 92.47 | 1238.27 | 1270.97 | Full operator | fps: 56.97 → 56.96 (-0.01%); cpu: 86.46 → 92.47 (6.96%) |
| display | 58.09 | — | 57.65 | 1302.91 | 1316.81 | Full operator | No decreases |
| texture-share | 58.87 | — | 26.04 | 1160.24 | 1175.05 | Full operator | fps: 58.89 → 58.87 (-0.03%) |
| key-trigger | 57.98 | — | 7.70 | 722.63 | 820.80 | Full operator | fps: 57.99 → 57.98 (-0.02%); cpu: 7.68 → 7.70 (0.20%) |
| osc-in | 57.93 | — | 6.74 | 730.80 | 744.45 | Full operator | fps: 57.96 → 57.93 (-0.04%); cpu: 6.71 → 6.74 (0.41%) |
| osc-out | 57.95 | — | 7.69 | 745.06 | 752.59 | Full operator | fps: 57.95 → 57.95 (-0.00%) |
| table | 57.99 | — | 4.82 | 742.42 | 770.22 | Full operator | fps: 58.90 → 57.99 (-1.55%); cpu: 4.80 → 4.82 (0.39%) |
| text | 57.98 | — | 28.89 | 1122.16 | 1142.19 | Full operator | fps: 58.01 → 57.98 (-0.06%) |
| value | 57.97 | — | 5.78 | 781.58 | 861.50 | Full operator | fps: 58.84 → 57.97 (-1.48%); cpu: 4.80 → 5.78 (20.48%); peakMemoryBytes: 872482096.00 → 903349096.00 (3.54%) |
| value-curve | 57.95 | — | 6.74 | 915.75 | 949.19 | Full operator | fps: 58.03 → 57.95 (-0.14%) |
| number-text | 57.96 | — | 5.78 | 797.03 | 825.36 | Full operator | fps: 57.97 → 57.96 (-0.01%); cpu: 5.75 → 5.78 (0.60%) |
| comparator | 57.94 | — | 5.77 | 799.69 | 824.58 | Full operator | fps: 58.78 → 57.94 (-1.44%); cpu: 5.75 → 5.77 (0.28%) |
| waveform | 58.89 | — | 60.98 | 1123.47 | 1139.78 | Full operator | fps: 58.90 → 58.89 (-0.02%) |
| audio-analysis | 57.99 | — | 34.63 | 851.53 | 874.00 | Full operator | fps: 58.91 → 57.99 (-1.58%) |
| video-laser | 58.91 | — | 62.99 | 1193.33 | 1216.52 | Full operator | No decreases |
| contours | 58.90 | — | 51.90 | 1214.00 | 1232.45 | Full operator | No decreases |
| vector-shapes | 58.96 | — | 31.69 | 1172.08 | 1182.14 | Full operator | No decreases |
| model-player | 57.97 | — | 28.82 | 1200.13 | 1211.11 | Full operator | No decreases |
| wireframe | 58.93 | — | 41.57 | 1200.59 | 1212.94 | Full operator | No decreases |
| vector-transform | 57.99 | — | 16.34 | 1202.49 | 1226.19 | Full operator | cpu: 16.28 → 16.34 (0.34%); memoryBytes: 1211860680.00 → 1260897536.00 (4.05%); peakMemoryBytes: 1226540744.00 → 1285752064.00 (4.83%) |
| vector-image | 58.95 | — | 32.80 | 1236.41 | 1249.70 | Full operator | cpu: 29.65 → 32.80 (10.61%); memoryBytes: 1250526944.00 → 1296467224.00 (3.67%); peakMemoryBytes: 1271236320.00 → 1310410008.00 (3.08%) |
| laser-output | 57.98 | — | 18.26 | 1213.44 | 1232.60 | GPU preview; Helios unavailable | cpu: 15.46 → 18.26 (18.07%); memoryBytes: 1248250048.00 → 1272383248.00 (1.93%); peakMemoryBytes: 1263290560.00 → 1292470032.00 (2.31%) |
| speech-to-text | 58.84 | — | 18.33 | 1569.83 | 1658.97 | Full operator | memoryBytes: 1604340744.00 → 1646086696.00 (2.60%); peakMemoryBytes: 1690651656.00 → 1739557896.00 (2.89%) |
| prompt-shaper | 57.80 | — | 5.77 | 821.35 | 924.64 | Full operator | cpu: 5.75 → 5.77 (0.36%); peakMemoryBytes: 959825704.00 → 969557368.00 (1.01%) |
| stream-diffusion | 56.96 | — | 55.34 | 5151.57 | 5180.96 | Full operator | No decreases |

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
