# Kosmos 0.1.177: darwin/arm64 performance

Source commit: 3cdb08d69e6bbbcbf4cf18412708081ff1ae1218

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.175. Performance decreases: 58 (recorded automatically; they do not stop a release).

Average per-operator change from 0.1.175 across 42 matched operators: FPS +0.13%, CPU -2.48%, memory -2.50%, peak memory -1.35%, camera capture FPS -16.72%. Lower CPU and memory use and higher FPS are better; these means cover every matched operator, not only the decreases listed above.

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.177/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 57.95 | — | 83.47 | 1269.88 | 1417.75 | Full operator | fps: 58.96 → 57.95 (-1.71%); cpu: 72.55 → 83.47 (15.06%); peakMemoryBytes: 1387708352.00 → 1486618704.00 (7.13%) |
| media:picture | 57.95 | — | 10.52 | 659.08 | 830.67 | Full operator | No decreases |
| media:audio | 57.96 | — | 57.06 | 696.89 | 916.03 | Full operator | fps: 57.99 → 57.96 (-0.05%) |
| shader | 57.99 | — | 41.84 | 1035.09 | 1076.05 | Full operator | fps: 58.00 → 57.99 (-0.01%); cpu: 41.67 → 41.84 (0.40%) |
| granular | 58.95 | — | 38.40 | 1197.09 | 1236.95 | Full operator | No decreases |
| motion-blur | 58.05 | — | 37.05 | 1138.83 | 1155.91 | Full operator | fps: 58.93 → 58.05 (-1.49%); cpu: 34.62 → 37.05 (7.03%) |
| gaussian-blur | 58.90 | — | 40.52 | 1098.02 | 1105.98 | Full operator | No decreases |
| slit-scan | 58.92 | — | 38.03 | 1083.78 | 1097.83 | Full operator | No decreases |
| feedback | 57.95 | — | 36.28 | 1091.16 | 1105.44 | Full operator | fps: 58.87 → 57.95 (-1.56%) |
| levels | 58.84 | — | 49.96 | 1179.55 | 1205.14 | Full operator | No decreases |
| curves | 58.89 | — | 40.25 | 1065.69 | 1091.19 | Full operator | No decreases |
| hue-saturation | 57.97 | — | 35.49 | 1074.11 | 1094.81 | Full operator | fps: 58.00 → 57.97 (-0.05%) |
| slow-motion | 58.88 | — | 40.90 | 1593.17 | 1613.00 | Full operator | fps: 58.89 → 58.88 (-0.01%) |
| video-input | 57.99 | 24.87 | 45.03 | 1236.14 | 1249.53 | Full operator | fps: 58.01 → 57.99 (-0.04%); captureFps: 29.86 → 24.87 (-16.72%) |
| audio-input | 58.95 | — | 51.36 | 1263.28 | 1289.92 | Full operator | No decreases |
| audio-output | 56.98 | — | 79.53 | 1263.33 | 1278.20 | Full operator | No decreases |
| display | 57.98 | — | 67.98 | 1325.41 | 1360.30 | Full operator | cpu: 61.19 → 67.98 (11.11%); memoryBytes: 1383105456.00 → 1389790104.00 (0.48%); peakMemoryBytes: 1400587160.00 → 1426375576.00 (1.84%) |
| texture-share | 58.92 | — | 30.75 | 1180.92 | 1211.06 | Full operator | memoryBytes: 1235108808.00 → 1238287304.00 (0.26%); peakMemoryBytes: 1252492232.00 → 1269892040.00 (1.39%) |
| key-trigger | 57.95 | — | 8.57 | 752.03 | 867.74 | Full operator | cpu: 7.63 → 8.57 (12.37%); peakMemoryBytes: 889111544.00 → 909886456.00 (2.34%) |
| osc-in | 57.93 | — | 7.67 | 756.25 | 784.61 | Full operator | fps: 57.97 → 57.93 (-0.07%); cpu: 7.62 → 7.67 (0.76%) |
| osc-out | 57.92 | — | 10.51 | 774.53 | 805.38 | Full operator | cpu: 9.51 → 10.51 (10.53%); peakMemoryBytes: 821396496.00 → 844497960.00 (2.81%) |
| table | 57.95 | — | 5.70 | 771.03 | 795.13 | Full operator | fps: 58.00 → 57.95 (-0.08%); cpu: 5.69 → 5.70 (0.13%) |
| text | 58.83 | — | 35.28 | 1154.89 | 1391.20 | Full operator | peakMemoryBytes: 1232847984.00 → 1458783368.00 (18.33%) |
| value | 57.97 | — | 16.15 | 979.33 | 1082.14 | Full operator | fps: 58.03 → 57.97 (-0.11%); cpu: 5.73 → 16.15 (181.75%); memoryBytes: 854181000.00 → 1026901176.00 (20.22%); peakMemoryBytes: 941917320.00 → 1134707896.00 (20.47%) |
| value-curve | 57.97 | — | 8.70 | 927.45 | 970.92 | Full operator | cpu: 8.54 → 8.70 (1.89%) |
| number-text | 57.92 | — | 6.68 | 801.95 | 825.83 | Full operator | fps: 57.95 → 57.92 (-0.05%) |
| comparator | 57.93 | — | 6.68 | 806.06 | 835.63 | Full operator | fps: 57.96 → 57.93 (-0.05%) |
| remap | 57.93 | — | 6.65 | 810.33 | 837.47 | Full operator | fps: 57.95 → 57.93 (-0.04%); cpu: 5.69 → 6.65 (16.88%) |
| switch | 57.94 | — | 6.66 | 820.11 | 844.97 | Full operator | fps: 57.96 → 57.94 (-0.02%); cpu: 5.76 → 6.66 (15.66%) |
| waveform | 58.04 | — | 47.31 | 1143.77 | 1155.00 | Full operator | No decreases |
| audio-analysis | 57.99 | — | 29.43 | 862.20 | 890.60 | Full operator | No decreases |
| video-laser | 58.86 | — | 52.95 | 1202.03 | 1223.56 | Full operator | fps: 58.92 → 58.86 (-0.11%) |
| contours | 58.87 | — | 38.24 | 1218.45 | 1232.74 | Full operator | fps: 58.91 → 58.87 (-0.07%) |
| vector-shapes | 58.92 | — | 26.66 | 1201.06 | 1207.10 | Full operator | memoryBytes: 1206830864.00 → 1259407048.00 (4.36%); peakMemoryBytes: 1220298392.00 → 1265731272.00 (3.72%) |
| model-player | 57.98 | — | 24.76 | 1208.14 | 1228.85 | Full operator | fps: 57.99 → 57.98 (-0.02%); memoryBytes: 1236649624.00 → 1266829024.00 (2.44%); peakMemoryBytes: 1245333168.00 → 1288537824.00 (3.47%) |
| wireframe | 58.01 | — | 38.34 | 1207.11 | 1218.06 | Full operator | fps: 58.84 → 58.01 (-1.40%); memoryBytes: 1234339480.00 → 1265747680.00 (2.54%); peakMemoryBytes: 1245922968.00 → 1277232864.00 (2.51%) |
| vector-transform | 57.96 | — | 20.92 | 1207.60 | 1221.75 | Full operator | fps: 57.99 → 57.96 (-0.06%); cpu: 15.18 → 20.92 (37.78%) |
| vector-image | 58.09 | — | 28.01 | 1246.88 | 1272.91 | Full operator | memoryBytes: 1295435464.00 → 1307445008.00 (0.93%); peakMemoryBytes: 1311835848.00 → 1334740752.00 (1.75%) |
| laser-output | 57.96 | — | 21.92 | 1226.17 | 1241.16 | GPU preview; Helios unavailable | fps: 57.97 → 57.96 (-0.01%); cpu: 21.81 → 21.92 (0.52%); memoryBytes: 1277397184.00 → 1285736688.00 (0.65%) |
| speech-to-text | 58.84 | — | 26.57 | 1565.30 | 1644.82 | Full operator | cpu: 21.90 → 26.57 (21.31%) |
| prompt-shaper | 57.93 | — | 7.63 | 830.55 | 948.06 | Full operator | fps: 57.95 → 57.93 (-0.04%); cpu: 6.65 → 7.63 (14.69%) |
| stream-diffusion | 58.99 | — | 48.37 | 5147.58 | 5192.80 | Full operator | No decreases |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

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
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
