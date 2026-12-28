# Kosmos release performance

Measured on every release by the release E2E check, which runs each operator in the packaged app. Results are recorded automatically; a slower result does not stop a release. Each release also carries readable and JSON performance assets.

![Median FPS, CPU, memory and peak memory in each release](charts/overview.svg)

A line breaks where the computer or the baseline changed. The two platforms are different computers; compare each with itself.

A change is listed as notable when it is more than 5% outside the range of the last 5 comparable releases (at least 3) and at least 20% away from their median. Small differences are ordinary variation between runs. Comparable means the same computer and the same operator workload.

## macOS arm64

Median over the 27 operators measured in every release.

| Release | FPS | CPU % | Memory MiB | Peak MiB | Average change (FPS / CPU / memory) | Notably worse | Notably better | Notes |
| --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| [0.1.181](reports/0.1.181/darwin-arm64.md) | 57.96 | 33.89 | 1395.85 | 1421.20 | +1.41% / +7.25% / +5.34% | 2 | 2 |  |
| [0.1.179](reports/0.1.179/darwin-arm64.md) | 57.98 | 35.93 | 1300.33 | 1407.83 | -1.24% / +58.06% / +21.21% | 1 | 0 |  |
| [0.1.177](reports/0.1.177/darwin-arm64.md) | 57.97 | 37.05 | 1143.77 | 1155.91 | +0.13% / -2.48% / -2.50% | 0 | 14 |  |
| [0.1.175](reports/0.1.175/darwin-arm64.md) | 58.00 | 39.04 | 1158.41 | 1184.25 | -0.32% / -3.30% / -18.86% | 13 | 26 |  |
| [0.1.172](reports/0.1.172/darwin-arm64.md) | 58.84 | 35.23 | 1412.28 | 1429.70 | +2.10% / -4.02% / +0.91% | 0 | 0 | New: remap, switch |
| [0.1.170](reports/0.1.170/darwin-arm64.md) | 56.85 | 34.32 | 1398.86 | 1443.85 | -2.13% / +3.28% / +0.65% | 2 | 0 |  |
| [0.1.168](reports/0.1.168/darwin-arm64.md) | 58.07 | 37.26 | 1363.64 | 1440.44 | +3.88% / +3.28% / -1.58% | 0 | 2 |  |
| [0.1.166](reports/0.1.166/darwin-arm64.md) | 55.96 | 35.02 | 1397.82 | 1472.94 | -3.73% / +61.51% / +15.34% | 8 | 5 |  |
| [0.1.165](reports/0.1.165/darwin-arm64.md) | 57.99 | 33.48 | 1179.60 | 1241.25 | +4.02% / -21.98% / -7.12% | 4 | 14 |  |
| [0.1.162](reports/0.1.162/darwin-arm64.md) | 55.95 | 42.80 | 1360.98 | 1437.06 | -3.50% / +3.77% / +1.13% | 0 | 0 |  |
| [0.1.160](reports/0.1.160/darwin-arm64.md) | 58.01 | 42.57 | 1346.83 | 1397.28 | +0.29% / -0.74% / +0.14% | 0 | 1 |  |
| [0.1.158](reports/0.1.158/darwin-arm64.md) | 58.02 | 43.42 | 1351.87 | 1404.14 | +1.89% / -1.84% / -0.46% | 0 | 1 |  |
| [0.1.155](reports/0.1.155/darwin-arm64.md) | 56.01 | 43.77 | 1359.05 | 1403.91 | -2.22% / +54.43% / +22.36% | 5 | 0 |  |
| [0.1.153](reports/0.1.153/darwin-arm64.md) | 57.98 | 44.19 | 1102.44 | 1129.14 | +0.46% / -6.39% / -6.80% | 2 | 8 |  |
| [0.1.152](reports/0.1.152/darwin-arm64.md) | 58.01 | 43.98 | 1190.42 | 1240.10 | -0.80% / +6.99% / +4.59% | 2 | 6 | Workload changed for 14 operators |
| [0.1.150](reports/0.1.150/darwin-arm64.md) | 58.80 | 35.04 | 1106.89 | 1179.58 | +12.15% / -38.63% / -24.38% | 0 | 67 | Workload changed: display |
| [0.1.148](reports/0.1.148/darwin-arm64.md) | 55.93 | 48.53 | 1507.30 | 1578.53 | -1.68% / +13.82% / +10.81% | 1 | 1 | New: audio-analysis, vector-shapes, model-player, wireframe, vector-transform, vector-image |
| [0.1.145](reports/0.1.145/darwin-arm64.md) | 57.95 | 68.31 | 1331.56 | 1377.67 | -0.75% / -0.16% / -7.91% | 7 | 7 |  |
| [0.1.143](reports/0.1.143/darwin-arm64.md) | 55.99 | 51.61 | 1498.99 | 1558.77 | -0.99% / -0.23% / -1.22% | — | — |  |
| [0.1.142](reports/0.1.142/darwin-arm64.md) | 57.96 | 51.59 | 1498.14 | 1576.87 | -0.25% / +8.29% / +1.95% | — | — |  |
| [0.1.137](reports/0.1.137/darwin-arm64.md) | 57.95 | 49.39 | 1493.09 | 1594.36 | — | — | — | New baseline; New: gaussian-blur, levels, curves, hue-saturation |
| [0.1.135](reports/0.1.135/darwin-arm64.md) | 55.94 | 52.83 | 1477.16 | 1554.23 | +0.66% / +1.23% / +0.44% | 0 | 0 |  |
| [0.1.133](reports/0.1.133/darwin-arm64.md) | 55.97 | 54.65 | 1480.66 | 1547.19 | -1.55% / +0.74% / +0.21% | 0 | 0 |  |
| [0.1.131](reports/0.1.131/darwin-arm64.md) | 56.91 | 52.40 | 1479.72 | 1556.31 | +2.89% / +1.31% / -0.45% | 0 | 0 |  |
| [0.1.129](reports/0.1.129/darwin-arm64.md) | 55.92 | 50.41 | 1492.06 | 1551.95 | -2.71% / +13.58% / +7.53% | 1 | 1 |  |
| [0.1.127](reports/0.1.127/darwin-arm64.md) | 57.94 | 45.05 | 1430.42 | 1516.16 | +9.28% / -6.72% / -5.79% | 1 | 3 | New: slit-scan, feedback |
| [0.1.125](reports/0.1.125/darwin-arm64.md) | 55.89 | 50.51 | 1481.95 | 1515.47 | -3.62% / +14.01% / +2.60% | 7 | 2 |  |
| [0.1.123](reports/0.1.123/darwin-arm64.md) | 55.96 | 50.46 | 1332.89 | 1414.59 | -3.38% / +2.65% / +2.22% | 6 | 0 |  |
| [0.1.118](reports/0.1.118/darwin-arm64.md) | 57.92 | 64.70 | 1306.61 | 1362.45 | +9.05% / +28.72% / +15.26% | 7 | 0 | New: texture-share |
| [0.1.116](reports/0.1.116/darwin-arm64.md) | 57.94 | 69.70 | 1179.19 | 1280.17 | -4.98% / -0.03% / -9.64% | 6 | 7 |  |
| [0.1.114](reports/0.1.114/darwin-arm64.md) | 57.80 | 59.33 | 1304.38 | 1353.33 | -0.80% / +7.35% / +8.42% | — | — |  |
| [0.1.110](reports/0.1.110/darwin-arm64.md) | 57.95 | 73.59 | 1266.17 | 1305.91 | -0.64% / +6.06% / -5.90% | — | — |  |
| [0.1.105](reports/0.1.105/darwin-arm64.md) | 57.99 | 49.53 | 1352.78 | 1379.12 | — | — | — |  |

Average change is the signed mean of each matched operator's percentage change from the previous comparable release. Higher FPS is better; lower CPU and memory are better. It includes every matched operator, not only the notable changes below.

### Latest release on macOS arm64

![Each operator's FPS, CPU and peak memory in 0.1.181, beside its usual value](charts/reports/0.1.181/darwin-arm64.svg)

### Notable changes on macOS arm64

#### 0.1.181

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [slit-scan](operators/slit-scan-79011bf9.md) | CPU % | 49.64 | 93.52 | +88% | Worse |
| [feedback](operators/feedback-92da1327.md) | CPU % | 50.56 | 94.58 | +87% | Worse |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 40.52 | 29.11 | -28% | Better |
| [curves](operators/curves-8e8e9409.md) | CPU % | 40.25 | 29.06 | -28% | Better |

#### 0.1.179

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 38.21 | 48.81 | +28% | Worse |

#### 0.1.177

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-analysis](operators/audio-analysis-fd517261.md) | CPU % | 93.76 | 29.43 | -69% | Better |
| [feedback](operators/feedback-92da1327.md) | CPU % | 86.87 | 36.28 | -58% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | CPU % | 84.97 | 38.03 | -55% | Better |
| [waveform](operators/waveform-fe418118.md) | CPU % | 105.37 | 47.31 | -55% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | memory MiB | 1189.95 | 696.89 | -41% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 89.74 | 57.06 | -36% | Better |
| [media:picture](operators/media-picture-729c3588.md) | peak memory MiB | 1191.53 | 830.67 | -30% | Better |
| [audio-analysis](operators/audio-analysis-fd517261.md) | memory MiB | 1233.92 | 862.20 | -30% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | peak memory MiB | 1291.81 | 916.03 | -29% | Better |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | memory MiB | 1131.78 | 830.55 | -27% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 884.09 | 659.08 | -25% | Better |
| [contours](operators/contours-dd4e621f.md) | peak memory MiB | 1602.00 | 1232.74 | -23% | Better |
| [number-text](operators/number-text-37b8aae7.md) | peak memory MiB | 1057.19 | 825.83 | -22% | Better |
| [contours](operators/contours-dd4e621f.md) | memory MiB | 1530.96 | 1218.45 | -20% | Better |

#### 0.1.175

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [curves](operators/curves-8e8e9409.md) | CPU % | 30.48 | 57.97 | +90% | Worse |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 34.25 | 60.69 | +77% | Worse |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 29.49 | 50.73 | +72% | Worse |
| [levels](operators/levels-1a9fd7d8.md) | CPU % | 32.37 | 53.73 | +66% | Worse |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 31.65 | 51.87 | +64% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 59.25 | 94.02 | +59% | Worse |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 44.04 | 66.10 | +50% | Worse |
| [texture-share](operators/texture-share-ed1acba9.md) | CPU % | 26.54 | 39.01 | +47% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 39.76 | 56.96 | +43% | Worse |
| [contours](operators/contours-dd4e621f.md) | CPU % | 31.50 | 44.97 | +43% | Worse |
| [wireframe](operators/wireframe-79f33869.md) | CPU % | 33.66 | 47.96 | +42% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 39.18 | 54.70 | +40% | Worse |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 37.26 | 51.61 | +38% | Worse |
| [motion-blur](operators/motion-blur-e33abaaa.md) | CPU % | 99.45 | 34.62 | -65% | Better |
| [shader](operators/shader-8d2155f4.md) | CPU % | 102.24 | 41.67 | -59% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | CPU % | 86.14 | 49.64 | -42% | Better |
| [feedback](operators/feedback-92da1327.md) | CPU % | 86.87 | 50.56 | -42% | Better |
| [shader](operators/shader-8d2155f4.md) | peak memory MiB | 1625.48 | 1096.31 | -33% | Better |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1561.78 | 1069.16 | -32% | Better |
| [feedback](operators/feedback-92da1327.md) | peak memory MiB | 1665.42 | 1159.17 | -30% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | peak memory MiB | 1593.67 | 1133.81 | -29% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | peak memory MiB | 1642.95 | 1174.30 | -29% | Better |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1585.69 | 1137.66 | -28% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | memory MiB | 1543.33 | 1117.34 | -28% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 90.81 | 66.73 | -27% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1581.61 | 1167.58 | -26% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | peak memory MiB | 1506.05 | 1129.00 | -25% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | peak memory MiB | 1475.53 | 1113.83 | -25% | Better |
| [granular](operators/granular-5ec7f7c5.md) | peak memory MiB | 1674.20 | 1266.20 | -24% | Better |
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1613.17 | 1230.20 | -24% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | peak memory MiB | 1557.13 | 1194.47 | -23% | Better |
| [curves](operators/curves-8e8e9409.md) | peak memory MiB | 1479.91 | 1142.44 | -23% | Better |
| [curves](operators/curves-8e8e9409.md) | memory MiB | 1427.73 | 1106.59 | -22% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1397.30 | 1088.59 | -22% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | memory MiB | 1430.84 | 1117.67 | -22% | Better |
| [video-input](operators/video-input-c2206e74.md) | peak memory MiB | 1602.66 | 1257.42 | -22% | Better |
| [key-trigger](operators/key-trigger-4284e1a8.md) | peak memory MiB | 1069.41 | 847.92 | -21% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | memory MiB | 1479.99 | 1177.89 | -20% | Better |
| [vector-shapes](operators/vector-shapes-a7c86c57.md) | peak memory MiB | 1460.21 | 1163.77 | -20% | Better |

#### 0.1.170

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 16.20 | 84.82 | +423% | Worse |
| [video-input](operators/video-input-c2206e74.md) | camera FPS | 29.77 | 16.26 | -45% | Worse |

#### 0.1.168

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 60.64 | 23.04 | -62% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 51.77 | 26.99 | -48% | Better |

#### 0.1.166

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 15.29 | 77.02 | +404% | Worse |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 22.02 | 83.58 | +280% | Worse |
| [audio-analysis](operators/audio-analysis-fd517261.md) | CPU % | 28.54 | 94.39 | +231% | Worse |
| [waveform](operators/waveform-fe418118.md) | CPU % | 52.99 | 106.09 | +100% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | peak memory MiB | 939.70 | 1267.30 | +35% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 916.47 | 1179.11 | +29% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | peak memory MiB | 1056.41 | 1291.81 | +22% | Worse |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | peak memory MiB | 1782.47 | 2153.13 | +21% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 60.64 | 24.64 | -59% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 62.75 | 27.52 | -56% | Better |
| [contours](operators/contours-dd4e621f.md) | CPU % | 55.09 | 25.97 | -53% | Better |
| [wireframe](operators/wireframe-79f33869.md) | CPU % | 50.00 | 33.66 | -33% | Better |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 50.32 | 35.91 | -29% | Better |

#### 0.1.165

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [shader](operators/shader-8d2155f4.md) | CPU % | 66.08 | 100.31 | +52% | Worse |
| [slit-scan](operators/slit-scan-79011bf9.md) | CPU % | 61.17 | 90.73 | +48% | Worse |
| [feedback](operators/feedback-92da1327.md) | CPU % | 62.63 | 86.15 | +38% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 70.80 | 94.77 | +34% | Worse |
| [levels](operators/levels-1a9fd7d8.md) | CPU % | 64.50 | 29.96 | -54% | Better |
| [curves](operators/curves-8e8e9409.md) | CPU % | 63.11 | 29.55 | -53% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 61.34 | 29.49 | -52% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 62.75 | 32.36 | -48% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 60.87 | 33.48 | -45% | Better |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 62.98 | 35.54 | -44% | Better |
| [vector-shapes](operators/vector-shapes-a7c86c57.md) | CPU % | 47.13 | 26.73 | -43% | Better |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 60.73 | 36.38 | -40% | Better |
| [contours](operators/contours-dd4e621f.md) | CPU % | 55.09 | 39.99 | -27% | Better |
| [wireframe](operators/wireframe-79f33869.md) | CPU % | 50.00 | 37.48 | -25% | Better |
| [vector-image](operators/vector-image-117aafee.md) | peak memory MiB | 1564.77 | 1183.96 | -24% | Better |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1503.96 | 1171.10 | -22% | Better |
| [vector-transform](operators/vector-transform-e23912ca.md) | peak memory MiB | 1488.72 | 1161.63 | -22% | Better |
| [wireframe](operators/wireframe-79f33869.md) | peak memory MiB | 1456.69 | 1144.28 | -21% | Better |

#### 0.1.160

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 54.91 | 42.80 | -22% | Better |

#### 0.1.158

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 62.99 | 44.34 | -30% | Better |

#### 0.1.155

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | CPU % | 5.77 | 17.12 | +197% | Worse |
| [vector-transform](operators/vector-transform-e23912ca.md) | CPU % | 20.10 | 45.07 | +124% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 31.22 | 58.88 | +89% | Worse |
| [vector-shapes](operators/vector-shapes-a7c86c57.md) | CPU % | 31.84 | 49.85 | +57% | Worse |
| [number-text](operators/number-text-37b8aae7.md) | peak memory MiB | 843.19 | 1075.11 | +28% | Worse |

#### 0.1.153

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 69.07 | 92.47 | +34% | Worse |
| [movie](operators/movie-624789dd.md) | CPU % | 71.19 | 93.92 | +32% | Worse |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 34.67 | 7.75 | -78% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 72.42 | 44.19 | -39% | Better |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 28.77 | 18.33 | -36% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 1265.87 | 816.94 | -35% | Better |
| [movie](operators/movie-624789dd.md) | peak memory MiB | 1578.53 | 1092.09 | -31% | Better |
| [movie](operators/movie-624789dd.md) | memory MiB | 1497.66 | 1068.61 | -29% | Better |
| [media:picture](operators/media-picture-729c3588.md) | peak memory MiB | 1379.66 | 991.64 | -28% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | peak memory MiB | 1259.34 | 914.44 | -27% | Better |

#### 0.1.152

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 43.65 | 60.72 | +39% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 67.90 | 86.46 | +27% | Worse |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 36.86 | 8.62 | -77% | Better |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 43.36 | 15.46 | -64% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 1265.87 | 959.09 | -24% | Better |
| [laser-output](operators/laser-output-da33d1f1.md) | peak memory MiB | 1571.69 | 1204.77 | -23% | Better |
| [osc-out](operators/osc-out-49a9e9e2.md) | peak memory MiB | 1015.74 | 781.19 | -23% | Better |
| [laser-output](operators/laser-output-da33d1f1.md) | memory MiB | 1536.69 | 1190.42 | -23% | Better |

#### 0.1.150

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [shader](operators/shader-8d2155f4.md) | FPS | 27.97 | 58.80 | +110% | Better |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 260.25 | 38.37 | -85% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 153.15 | 33.51 | -78% | Better |
| [shader](operators/shader-8d2155f4.md) | CPU % | 169.98 | 39.23 | -77% | Better |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 37.86 | 10.51 | -72% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 86.73 | 32.58 | -62% | Better |
| [curves](operators/curves-8e8e9409.md) | CPU % | 89.68 | 35.37 | -61% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | CPU % | 86.84 | 35.35 | -59% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | CPU % | 85.79 | 35.04 | -59% | Better |
| [feedback](operators/feedback-92da1327.md) | CPU % | 87.80 | 36.48 | -58% | Better |
| [contours](operators/contours-dd4e621f.md) | CPU % | 85.14 | 35.42 | -58% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 91.95 | 39.77 | -57% | Better |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 92.71 | 40.88 | -56% | Better |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 85.94 | 39.23 | -54% | Better |
| [text](operators/text-1e1d0f25.md) | CPU % | 54.06 | 27.20 | -50% | Better |
| [levels](operators/levels-1a9fd7d8.md) | CPU % | 90.71 | 46.45 | -49% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | CPU % | 52.71 | 28.80 | -45% | Better |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 101.97 | 57.12 | -44% | Better |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 43.36 | 24.29 | -44% | Better |
| [shader](operators/shader-8d2155f4.md) | peak memory MiB | 1745.63 | 1045.89 | -40% | Better |
| [key-trigger](operators/key-trigger-4284e1a8.md) | peak memory MiB | 1325.99 | 817.67 | -38% | Better |
| [value](operators/value-a0b7821a.md) | peak memory MiB | 1284.86 | 800.84 | -38% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | peak memory MiB | 1689.41 | 1071.42 | -37% | Better |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1583.80 | 1013.33 | -36% | Better |
| [video-input](operators/video-input-c2206e74.md) | peak memory MiB | 1840.74 | 1183.45 | -36% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | memory MiB | 1646.34 | 1064.52 | -35% | Better |
| [video-input](operators/video-input-c2206e74.md) | memory MiB | 1791.67 | 1169.27 | -35% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | peak memory MiB | 1586.63 | 1073.98 | -32% | Better |
| [curves](operators/curves-8e8e9409.md) | peak memory MiB | 1548.64 | 1051.72 | -32% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | memory MiB | 1033.70 | 712.61 | -31% | Better |
| [curves](operators/curves-8e8e9409.md) | memory MiB | 1502.00 | 1036.16 | -31% | Better |
| [granular](operators/granular-5ec7f7c5.md) | peak memory MiB | 1701.44 | 1179.58 | -31% | Better |
| [feedback](operators/feedback-92da1327.md) | peak memory MiB | 1577.30 | 1100.00 | -30% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | peak memory MiB | 1607.17 | 1121.41 | -30% | Better |
| [key-trigger](operators/key-trigger-4284e1a8.md) | memory MiB | 1004.00 | 701.36 | -30% | Better |
| [text](operators/text-1e1d0f25.md) | peak memory MiB | 1536.38 | 1073.83 | -30% | Better |
| [video-laser](operators/video-laser-433d538c.md) | peak memory MiB | 1690.94 | 1182.41 | -30% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | peak memory MiB | 1502.02 | 1053.05 | -30% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1476.05 | 1035.22 | -30% | Better |
| [table](operators/table-3eb9810d.md) | memory MiB | 987.36 | 693.38 | -30% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | memory MiB | 1516.06 | 1064.91 | -30% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | peak memory MiB | 1607.84 | 1131.80 | -30% | Better |
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1657.11 | 1166.72 | -30% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1562.14 | 1106.89 | -29% | Better |
| [video-laser](operators/video-laser-433d538c.md) | memory MiB | 1633.91 | 1161.02 | -29% | Better |
| [text](operators/text-1e1d0f25.md) | memory MiB | 1492.22 | 1060.99 | -29% | Better |
| [table](operators/table-3eb9810d.md) | peak memory MiB | 999.00 | 711.64 | -29% | Better |
| [osc-in](operators/osc-in-67f38174.md) | peak memory MiB | 1015.70 | 724.03 | -29% | Better |
| [contours](operators/contours-dd4e621f.md) | peak memory MiB | 1679.72 | 1197.92 | -29% | Better |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1000.78 | 714.63 | -29% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | memory MiB | 1562.84 | 1123.83 | -28% | Better |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1506.98 | 1089.48 | -28% | Better |
| [contours](operators/contours-dd4e621f.md) | memory MiB | 1614.75 | 1173.31 | -27% | Better |
| [number-text](operators/number-text-37b8aae7.md) | memory MiB | 1029.34 | 754.63 | -27% | Better |
| [value](operators/value-a0b7821a.md) | memory MiB | 1011.25 | 742.69 | -27% | Better |
| [number-text](operators/number-text-37b8aae7.md) | peak memory MiB | 1037.49 | 769.55 | -26% | Better |
| [comparator](operators/comparator-f3ffe11e.md) | memory MiB | 1020.17 | 761.19 | -25% | Better |
| [osc-out](operators/osc-out-49a9e9e2.md) | memory MiB | 984.95 | 748.30 | -24% | Better |
| [audio-input](operators/audio-input-e67419db.md) | peak memory MiB | 1634.83 | 1243.78 | -24% | Better |
| [audio-input](operators/audio-input-e67419db.md) | memory MiB | 1583.67 | 1206.17 | -24% | Better |
| [levels](operators/levels-1a9fd7d8.md) | peak memory MiB | 1566.77 | 1194.67 | -24% | Better |
| [audio-output](operators/audio-output-ac0c86e8.md) | memory MiB | 1578.20 | 1205.58 | -24% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | peak memory MiB | 2048.27 | 1565.84 | -24% | Better |
| [audio-output](operators/audio-output-ac0c86e8.md) | peak memory MiB | 1614.17 | 1239.97 | -23% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | memory MiB | 1994.91 | 1545.05 | -23% | Better |
| [levels](operators/levels-1a9fd7d8.md) | memory MiB | 1510.16 | 1177.59 | -22% | Better |
| [video-laser](operators/video-laser-433d538c.md) | FPS | 48.97 | 58.97 | +20% | Better |

#### 0.1.148

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [video-input](operators/video-input-c2206e74.md) | camera FPS | 30.15 | 16.50 | -45% | Worse |
| [waveform](operators/waveform-fe418118.md) | CPU % | 68.85 | 48.53 | -30% | Better |

#### 0.1.145

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 43.36 | 86.26 | +99% | Worse |
| [texture-share](operators/texture-share-ed1acba9.md) | CPU % | 52.71 | 97.32 | +85% | Worse |
| [text](operators/text-1e1d0f25.md) | CPU % | 54.06 | 94.66 | +75% | Worse |
| [contours](operators/contours-dd4e621f.md) | CPU % | 84.95 | 129.73 | +53% | Worse |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 28.77 | 43.85 | +52% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 92.26 | 134.09 | +45% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 101.97 | 137.85 | +35% | Worse |
| [text-in](operators/text-in-d0bf4b95.md) | memory MiB | 1158.31 | 844.39 | -27% | Better |
| [number-text](operators/number-text-37b8aae7.md) | peak memory MiB | 1124.67 | 852.05 | -24% | Better |
| [value](operators/value-a0b7821a.md) | memory MiB | 1059.56 | 817.22 | -23% | Better |
| [key-trigger](operators/key-trigger-4284e1a8.md) | peak memory MiB | 1325.99 | 1037.33 | -22% | Better |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | memory MiB | 1058.31 | 829.31 | -22% | Better |
| [number-text](operators/number-text-37b8aae7.md) | memory MiB | 1034.03 | 823.84 | -20% | Better |
| [value](operators/value-a0b7821a.md) | peak memory MiB | 1284.86 | 1026.05 | -20% | Better |

#### 0.1.129

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | memory MiB | 875.38 | 1094.64 | +25% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 166.65 | 91.09 | -45% | Better |

#### 0.1.127

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [text](operators/text-1e1d0f25.md) | CPU % | 87.58 | 124.93 | +43% | Worse |
| [contours](operators/contours-dd4e621f.md) | CPU % | 136.11 | 80.60 | -41% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 69.77 | 45.05 | -35% | Better |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 143.28 | 99.15 | -31% | Better |

#### 0.1.125

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [waveform](operators/waveform-fe418118.md) | CPU % | 67.56 | 136.32 | +102% | Worse |
| [waveform](operators/waveform-fe418118.md) | memory MiB | 1210.20 | 1662.73 | +37% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | FPS | 51.92 | 33.97 | -35% | Worse |
| [waveform](operators/waveform-fe418118.md) | peak memory MiB | 1301.80 | 1738.45 | +34% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | FPS | 47.98 | 35.95 | -25% | Worse |
| [text-in](operators/text-in-d0bf4b95.md) | peak memory MiB | 1078.64 | 1319.67 | +22% | Worse |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | peak memory MiB | 890.73 | 1082.17 | +21% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 83.37 | 41.53 | -50% | Better |
| [contours](operators/contours-dd4e621f.md) | CPU % | 147.72 | 96.52 | -35% | Better |

#### 0.1.123

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | FPS | 51.97 | 37.85 | -27% | Worse |
| [text](operators/text-1e1d0f25.md) | memory MiB | 1179.64 | 1473.67 | +25% | Worse |
| [osc-out](operators/osc-out-49a9e9e2.md) | peak memory MiB | 800.39 | 988.83 | +24% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 160.94 | 197.21 | +23% | Worse |
| [table](operators/table-3eb9810d.md) | memory MiB | 797.11 | 960.19 | +20% | Worse |
| [table](operators/table-3eb9810d.md) | peak memory MiB | 814.00 | 979.87 | +20% | Worse |

#### 0.1.118

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [comparator](operators/comparator-f3ffe11e.md) | peak memory MiB | 847.61 | 1129.25 | +33% | Worse |
| [value](operators/value-a0b7821a.md) | memory MiB | 835.06 | 1092.61 | +31% | Worse |
| [value](operators/value-a0b7821a.md) | peak memory MiB | 1074.37 | 1362.45 | +27% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 781.75 | 975.36 | +25% | Worse |
| [number-text](operators/number-text-37b8aae7.md) | peak memory MiB | 849.98 | 1057.67 | +24% | Worse |
| [number-text](operators/number-text-37b8aae7.md) | memory MiB | 829.80 | 1026.17 | +24% | Worse |
| [comparator](operators/comparator-f3ffe11e.md) | memory MiB | 833.01 | 1010.08 | +21% | Worse |

#### 0.1.116

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 37.85 | 69.70 | +84% | Worse |
| [shader](operators/shader-8d2155f4.md) | FPS | 28.99 | 10.55 | -64% | Worse |
| [motion-blur](operators/motion-blur-e33abaaa.md) | CPU % | 84.56 | 124.45 | +47% | Worse |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 85.45 | 124.82 | +46% | Worse |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 84.80 | 123.07 | +45% | Worse |
| [shader](operators/shader-8d2155f4.md) | CPU % | 166.34 | 214.84 | +29% | Worse |
| [video-input](operators/video-input-c2206e74.md) | memory MiB | 1600.34 | 1212.27 | -24% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 69.77 | 53.18 | -24% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1539.36 | 1174.86 | -24% | Better |
| [shader](operators/shader-8d2155f4.md) | peak memory MiB | 1632.81 | 1280.33 | -22% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | peak memory MiB | 1573.45 | 1236.78 | -21% | Better |
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1624.39 | 1290.16 | -21% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | peak memory MiB | 1255.03 | 1001.48 | -20% | Better |

## Windows x64

Median over the 27 operators measured in every release.

| Release | FPS | CPU % | Memory MiB | Peak MiB | Average change (FPS / CPU / memory) | Notably worse | Notably better | Notes |
| --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| [0.1.180](reports/0.1.180/win32-x64.md) | 59.96 | 24.39 | 1279.92 | 1375.58 | -0.24% / +3.88% / +3.49% | 2 | 0 |  |
| [0.1.178](reports/0.1.178/win32-x64.md) | 59.93 | 23.80 | 1204.14 | 1301.21 | -0.67% / +19.33% / -3.45% | 2 | 4 |  |
| [0.1.176](reports/0.1.176/win32-x64.md) | 60.80 | 18.98 | 1274.75 | 1355.37 | +0.39% / -21.03% / +2.03% | 0 | 7 |  |
| [0.1.174](reports/0.1.174/win32-x64.md) | 60.69 | 26.29 | 1269.05 | 1354.19 | +0.15% / +11.29% / -2.39% | 0 | 0 |  |
| [0.1.173](reports/0.1.173/win32-x64.md) | 60.74 | 23.42 | 1293.25 | 1373.24 | +0.10% / +6.20% / +2.71% | 0 | 1 | New: remap, switch |
| [0.1.171](reports/0.1.171/win32-x64.md) | 60.76 | 19.33 | 1243.78 | 1340.71 | -0.07% / -0.47% / +1.33% | 0 | 1 |  |
| [0.1.169](reports/0.1.169/win32-x64.md) | 60.73 | 21.54 | 1225.41 | 1305.37 | -0.19% / +3.58% / -1.05% | 0 | 4 |  |
| [0.1.167](reports/0.1.167/win32-x64.md) | 60.74 | 23.37 | 1234.82 | 1354.93 | +0.23% / +2.54% / +1.70% | 2 | 9 |  |
| [0.1.164](reports/0.1.164/win32-x64.md) | 60.74 | 25.67 | 1217.46 | 1331.29 | -0.12% / -25.04% / +1.34% | 3 | 23 |  |
| [0.1.163](reports/0.1.163/win32-x64.md) | 60.74 | 44.79 | 1255.11 | 1330.10 | +0.26% / -25.03% / -10.98% | 0 | 13 |  |
| [0.1.161](reports/0.1.161/win32-x64.md) | 60.62 | 52.18 | 1374.23 | 1464.45 | +0.09% / +56.80% / -2.12% | 6 | 1 |  |
| [0.1.159](reports/0.1.159/win32-x64.md) | 60.68 | 44.60 | 1410.59 | 1511.78 | -0.05% / +3.61% / +1.94% | 1 | 1 |  |
| [0.1.157](reports/0.1.157/win32-x64.md) | 60.65 | 49.72 | 1348.82 | 1436.41 | -0.18% / +61.53% / +0.23% | 7 | 0 |  |
| [0.1.156](reports/0.1.156/win32-x64.md) | 60.74 | 46.07 | 1382.24 | 1478.33 | +0.16% / +65.84% / +9.79% | 9 | 0 |  |
| [0.1.154](reports/0.1.154/win32-x64.md) | 60.66 | 40.46 | 1299.95 | 1386.06 | -0.01% / +4.74% / +0.50% | 0 | 2 |  |
| [0.1.151](reports/0.1.151/win32-x64.md) | 60.64 | 37.38 | 1297.77 | 1387.97 | +0.13% / +2.76% / -4.41% | 1 | 10 | Workload changed for 14 operators |
| [0.1.150](reports/0.1.150/win32-x64.md) | 59.99 | 33.75 | 1350.74 | 1465.44 | +116.05% / -40.41% / -10.17% | 0 | 37 |  |
| [0.1.148](reports/0.1.148/win32-x64.md) | 56.82 | 126.43 | 1562.13 | 1645.30 | +0.75% / +0.06% / +6.04% | 1 | 1 | New: audio-analysis, vector-shapes, model-player, wireframe, vector-transform, vector-image |
| [0.1.145](reports/0.1.145/win32-x64.md) | 56.86 | 124.60 | 1479.69 | 1577.44 | +1.30% / -0.51% / +0.55% | 0 | 0 |  |
| [0.1.144](reports/0.1.144/win32-x64.md) | 56.95 | 125.62 | 1446.53 | 1602.72 | +9.37% / +0.01% / +0.72% | 2 | 0 |  |
| [0.1.141](reports/0.1.141/win32-x64.md) | 54.77 | 125.62 | 1453.66 | 1609.02 | -5.36% / +9.26% / -2.40% | 5 | 1 |  |
| [0.1.139](reports/0.1.139/win32-x64.md) | 57.07 | 125.71 | 1444.31 | 1538.75 | +14.13% / -5.67% / +1.38% | 0 | 0 | New: gaussian-blur, levels, curves, hue-saturation; Workload changed: display |
| [0.1.136](reports/0.1.136/win32-x64.md) | 56.56 | 127.28 | 1461.59 | 1564.55 | -9.54% / +11.68% / -0.51% | 3 | 0 |  |
| [0.1.134](reports/0.1.134/win32-x64.md) | 56.82 | 118.89 | 1450.09 | 1583.58 | +3.40% / -5.70% / +6.91% | 2 | 0 |  |
| [0.1.132](reports/0.1.132/win32-x64.md) | 56.02 | 123.50 | 1343.77 | 1521.15 | -2.87% / +85.90% / -0.38% | 9 | 0 |  |
| [0.1.130](reports/0.1.130/win32-x64.md) | 57.74 | 74.09 | 1401.35 | 1456.08 | +5.86% / -9.58% / +0.26% | 0 | 2 |  |
| [0.1.128](reports/0.1.128/win32-x64.md) | 57.75 | 119.85 | 1363.09 | 1441.37 | +5.18% / +1.89% / -2.18% | 1 | 1 | New: slit-scan, feedback |
| [0.1.124](reports/0.1.124/win32-x64.md) | 55.71 | 123.67 | 1423.60 | 1504.58 | +0.53% / +49.58% / +0.02% | 2 | 0 |  |
| [0.1.121](reports/0.1.121/win32-x64.md) | 55.94 | 81.16 | 1391.48 | 1496.51 | +0.56% / -4.92% / -0.90% | — | — | New: texture-share |
| [0.1.117](reports/0.1.117/win32-x64.md) | 56.05 | 136.76 | 1426.71 | 1517.76 | -8.70% / +38.12% / -1.18% | — | — |  |
| [0.1.115](reports/0.1.115/win32-x64.md) | 57.95 | 65.14 | 1427.25 | 1548.48 | — | — | — |  |

Average change is the signed mean of each matched operator's percentage change from the previous comparable release. Higher FPS is better; lower CPU and memory are better. It includes every matched operator, not only the notable changes below.

### Latest release on Windows x64

![Each operator's FPS, CPU and peak memory in 0.1.180, beside its usual value](charts/reports/0.1.180/win32-x64.svg)

### Notable changes on Windows x64

#### 0.1.180

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [value](operators/value-a0b7821a.md) | peak memory MiB | 1231.54 | 2579.63 | +109% | Worse |
| [media:picture](operators/media-picture-729c3588.md) | peak memory MiB | 1476.58 | 2414.64 | +64% | Worse |

#### 0.1.178

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [laser-output](operators/laser-output-da33d1f1.md) | memory MiB | 1308.42 | 2225.99 | +70% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | peak memory MiB | 1414.97 | 2359.94 | +67% | Worse |
| [movie](operators/movie-624789dd.md) | CPU % | 151.02 | 81.71 | -46% | Better |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 44.98 | 30.51 | -32% | Better |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 47.86 | 35.47 | -26% | Better |
| [display](operators/display-5c6ce4ba.md) | CPU % | 86.31 | 65.84 | -24% | Better |

#### 0.1.176

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [movie](operators/movie-624789dd.md) | CPU % | 151.02 | 88.57 | -41% | Better |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 29.14 | 18.98 | -35% | Better |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 36.88 | 26.19 | -29% | Better |
| [movie](operators/movie-624789dd.md) | FPS | 44.19 | 56.97 | +29% | Better |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 44.98 | 34.48 | -23% | Better |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 48.90 | 38.01 | -22% | Better |
| [display](operators/display-5c6ce4ba.md) | CPU % | 88.09 | 69.39 | -21% | Better |

#### 0.1.173

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [video-input](operators/video-input-c2206e74.md) | camera FPS | 7.70 | 16.58 | +115% | Better |

#### 0.1.171

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 149.78 | 115.43 | -23% | Better |

#### 0.1.169

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 71.15 | 21.54 | -70% | Better |
| [contours](operators/contours-dd4e621f.md) | CPU % | 62.86 | 20.77 | -67% | Better |
| [vector-shapes](operators/vector-shapes-a7c86c57.md) | CPU % | 39.01 | 17.55 | -55% | Better |
| [vector-transform](operators/vector-transform-e23912ca.md) | CPU % | 30.15 | 15.34 | -49% | Better |

#### 0.1.167

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [display](operators/display-5c6ce4ba.md) | CPU % | 41.89 | 96.48 | +130% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | peak memory MiB | 1487.89 | 2476.11 | +66% | Worse |
| [motion-blur](operators/motion-blur-e33abaaa.md) | CPU % | 315.71 | 25.63 | -92% | Better |
| [audio-analysis](operators/audio-analysis-fd517261.md) | CPU % | 257.91 | 24.27 | -91% | Better |
| [curves](operators/curves-8e8e9409.md) | CPU % | 74.93 | 19.03 | -75% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 74.61 | 21.21 | -72% | Better |
| [text](operators/text-1e1d0f25.md) | CPU % | 75.73 | 23.37 | -69% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 71.15 | 24.67 | -65% | Better |
| [waveform](operators/waveform-fe418118.md) | CPU % | 74.41 | 32.47 | -56% | Better |
| [wireframe](operators/wireframe-79f33869.md) | CPU % | 46.80 | 22.85 | -51% | Better |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 62.03 | 46.26 | -25% | Better |

#### 0.1.164

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [display](operators/display-5c6ce4ba.md) | CPU % | 34.58 | 89.11 | +158% | Worse |
| [key-trigger](operators/key-trigger-4284e1a8.md) | peak memory MiB | 1238.12 | 2301.52 | +86% | Worse |
| [value](operators/value-a0b7821a.md) | peak memory MiB | 1279.61 | 2366.23 | +85% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 301.81 | 17.61 | -94% | Better |
| [feedback](operators/feedback-92da1327.md) | CPU % | 322.05 | 18.91 | -94% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 313.66 | 20.73 | -93% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | CPU % | 321.45 | 22.64 | -93% | Better |
| [shader](operators/shader-8d2155f4.md) | CPU % | 332.19 | 27.74 | -92% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | CPU % | 320.84 | 27.79 | -91% | Better |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 59.79 | 15.54 | -74% | Better |
| [curves](operators/curves-8e8e9409.md) | CPU % | 76.07 | 21.74 | -71% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 74.61 | 22.81 | -69% | Better |
| [text](operators/text-1e1d0f25.md) | CPU % | 78.96 | 25.67 | -67% | Better |
| [contours](operators/contours-dd4e621f.md) | CPU % | 66.89 | 22.28 | -67% | Better |
| [levels](operators/levels-1a9fd7d8.md) | CPU % | 70.57 | 24.41 | -65% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 71.15 | 27.38 | -62% | Better |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 70.49 | 28.16 | -60% | Better |
| [vector-shapes](operators/vector-shapes-a7c86c57.md) | CPU % | 44.31 | 18.66 | -58% | Better |
| [vector-transform](operators/vector-transform-e23912ca.md) | CPU % | 37.29 | 16.62 | -55% | Better |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 38.66 | 17.59 | -54% | Better |
| [waveform](operators/waveform-fe418118.md) | CPU % | 78.83 | 36.82 | -53% | Better |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 2084.14 | 1218.37 | -42% | Better |
| [wireframe](operators/wireframe-79f33869.md) | CPU % | 46.80 | 30.32 | -35% | Better |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 75.79 | 49.34 | -35% | Better |
| [video-input](operators/video-input-c2206e74.md) | peak memory MiB | 1788.18 | 1331.29 | -26% | Better |
| [video-input](operators/video-input-c2206e74.md) | memory MiB | 1596.48 | 1194.18 | -25% | Better |

#### 0.1.163

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-analysis](operators/audio-analysis-fd517261.md) | CPU % | 257.91 | 26.77 | -90% | Better |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 301.81 | 65.81 | -78% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | CPU % | 320.84 | 71.54 | -78% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 313.66 | 71.90 | -77% | Better |
| [feedback](operators/feedback-92da1327.md) | CPU % | 322.05 | 78.64 | -76% | Better |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 19.34 | 9.04 | -53% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 280.26 | 132.33 | -53% | Better |
| [vector-image](operators/vector-image-117aafee.md) | peak memory MiB | 2515.65 | 1404.04 | -44% | Better |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 2084.14 | 1288.83 | -38% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | peak memory MiB | 2025.87 | 1300.02 | -36% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1761.92 | 1208.53 | -31% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | peak memory MiB | 2924.63 | 2090.92 | -29% | Better |
| [text](operators/text-1e1d0f25.md) | CPU % | 78.96 | 58.49 | -26% | Better |

#### 0.1.161

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [text](operators/text-1e1d0f25.md) | peak memory MiB | 1412.32 | 2607.61 | +85% | Worse |
| [texture-share](operators/texture-share-ed1acba9.md) | peak memory MiB | 1499.54 | 2511.88 | +68% | Worse |
| [vector-transform](operators/vector-transform-e23912ca.md) | CPU % | 30.64 | 46.70 | +52% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 32.52 | 45.34 | +39% | Worse |
| [contours](operators/contours-dd4e621f.md) | CPU % | 66.89 | 83.94 | +25% | Worse |
| [osc-out](operators/osc-out-49a9e9e2.md) | peak memory MiB | 1188.56 | 1464.45 | +23% | Worse |
| [video-input](operators/video-input-c2206e74.md) | camera FPS | 7.62 | 16.56 | +117% | Better |

#### 0.1.159

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1490.15 | 2235.71 | +50% | Worse |
| [video-input](operators/video-input-c2206e74.md) | camera FPS | 7.61 | 9.84 | +29% | Better |

#### 0.1.157

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [shader](operators/shader-8d2155f4.md) | peak memory MiB | 1361.57 | 2605.60 | +91% | Worse |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1259.58 | 2238.00 | +78% | Worse |
| [motion-blur](operators/motion-blur-e33abaaa.md) | peak memory MiB | 1396.82 | 2119.69 | +52% | Worse |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1304.83 | 1804.74 | +38% | Worse |
| [feedback](operators/feedback-92da1327.md) | peak memory MiB | 1359.84 | 1877.52 | +38% | Worse |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1285.09 | 1694.96 | +32% | Worse |
| [slow-motion](operators/slow-motion-05557280.md) | memory MiB | 2152.71 | 2804.87 | +30% | Worse |

#### 0.1.156

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-analysis](operators/audio-analysis-fd517261.md) | CPU % | 26.83 | 250.38 | +833% | Worse |
| [shader](operators/shader-8d2155f4.md) | CPU % | 82.09 | 332.19 | +305% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 153.21 | 281.11 | +83% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | peak memory MiB | 1529.29 | 2525.86 | +65% | Worse |
| [audio-analysis](operators/audio-analysis-fd517261.md) | peak memory MiB | 1412.92 | 2243.10 | +59% | Worse |
| [audio-analysis](operators/audio-analysis-fd517261.md) | memory MiB | 1340.02 | 2121.17 | +58% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1427.31 | 2084.14 | +46% | Worse |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1259.58 | 1676.02 | +33% | Worse |
| [shader](operators/shader-8d2155f4.md) | peak memory MiB | 1361.57 | 1775.82 | +30% | Worse |

#### 0.1.154

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 58.49 | 7.49 | -87% | Better |
| [waveform](operators/waveform-fe418118.md) | CPU % | 339.02 | 59.02 | -83% | Better |

#### 0.1.151

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [value](operators/value-a0b7821a.md) | peak memory MiB | 1404.80 | 2790.13 | +99% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 257.19 | 10.90 | -96% | Better |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 59.26 | 8.05 | -86% | Better |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 362.35 | 58.05 | -84% | Better |
| [waveform](operators/waveform-fe418118.md) | CPU % | 339.02 | 63.72 | -81% | Better |
| [osc-in](operators/osc-in-67f38174.md) | peak memory MiB | 1656.69 | 1113.70 | -33% | Better |
| [key-trigger](operators/key-trigger-4284e1a8.md) | peak memory MiB | 1520.85 | 1137.68 | -25% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 1294.38 | 979.71 | -24% | Better |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1442.56 | 1101.08 | -24% | Better |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 48.04 | 37.38 | -22% | Better |
| [audio-input](operators/audio-input-e67419db.md) | peak memory MiB | 1720.68 | 1352.04 | -21% | Better |

#### 0.1.150

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [shader](operators/shader-8d2155f4.md) | FPS | 4.50 | 59.91 | +1231% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | FPS | 14.41 | 59.67 | +314% | Better |
| [granular](operators/granular-5ec7f7c5.md) | FPS | 14.69 | 59.73 | +307% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | FPS | 14.91 | 59.84 | +301% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | FPS | 14.99 | 59.75 | +299% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | FPS | 15.94 | 60.75 | +281% | Better |
| [contours](operators/contours-dd4e621f.md) | FPS | 15.70 | 59.75 | +280% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | FPS | 15.89 | 59.98 | +278% | Better |
| [curves](operators/curves-8e8e9409.md) | FPS | 16.09 | 59.80 | +272% | Better |
| [feedback](operators/feedback-92da1327.md) | FPS | 16.13 | 59.65 | +270% | Better |
| [levels](operators/levels-1a9fd7d8.md) | FPS | 16.94 | 59.92 | +254% | Better |
| [video-laser](operators/video-laser-433d538c.md) | FPS | 18.34 | 60.04 | +227% | Better |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | FPS | 25.67 | 60.72 | +137% | Better |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 1532.86 | 165.16 | -89% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 201.84 | 28.25 | -86% | Better |
| [contours](operators/contours-dd4e621f.md) | CPU % | 211.67 | 30.63 | -86% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 207.08 | 30.79 | -85% | Better |
| [feedback](operators/feedback-92da1327.md) | CPU % | 208.14 | 32.48 | -84% | Better |
| [curves](operators/curves-8e8e9409.md) | CPU % | 203.55 | 32.36 | -84% | Better |
| [levels](operators/levels-1a9fd7d8.md) | CPU % | 208.05 | 35.00 | -83% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 211.19 | 37.91 | -82% | Better |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 60.21 | 11.12 | -82% | Better |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 207.28 | 40.05 | -81% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | CPU % | 109.26 | 24.54 | -78% | Better |
| [text](operators/text-1e1d0f25.md) | CPU % | 125.71 | 29.74 | -76% | Better |
| [display](operators/display-5c6ce4ba.md) | CPU % | 135.22 | 33.44 | -75% | Better |
| [shader](operators/shader-8d2155f4.md) | CPU % | 222.66 | 61.77 | -72% | Better |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 85.44 | 23.73 | -72% | Better |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 190.68 | 66.49 | -65% | Better |
| [display](operators/display-5c6ce4ba.md) | FPS | 39.82 | 59.76 | +50% | Better |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 65.24 | 33.75 | -48% | Better |
| [video-input](operators/video-input-c2206e74.md) | FPS | 42.27 | 60.60 | +43% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | FPS | 42.80 | 59.74 | +40% | Better |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 69.68 | 43.02 | -38% | Better |
| [text](operators/text-1e1d0f25.md) | FPS | 44.79 | 60.70 | +36% | Better |
| [waveform](operators/waveform-fe418118.md) | peak memory MiB | 1778.42 | 1393.23 | -22% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 1300.10 | 1029.92 | -21% | Better |

#### 0.1.148

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [text-in](operators/text-in-d0bf4b95.md) | memory MiB | 1128.11 | 1403.99 | +24% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | FPS | 17.97 | 24.99 | +39% | Better |

#### 0.1.144

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 45.52 | 60.05 | +32% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 57.15 | 68.84 | +20% | Worse |

#### 0.1.141

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 177.25 | 378.49 | +114% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | FPS | 23.77 | 13.91 | -41% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | peak memory MiB | 1201.78 | 1611.94 | +34% | Worse |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 59.16 | 73.49 | +24% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1144.71 | 1421.88 | +24% | Worse |
| [video-input](operators/video-input-c2206e74.md) | camera FPS | 7.62 | 10.03 | +32% | Better |

#### 0.1.136

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [key-trigger](operators/key-trigger-4284e1a8.md) | CPU % | 11.09 | 22.24 | +100% | Worse |
| [feedback](operators/feedback-92da1327.md) | FPS | 15.99 | 9.47 | -41% | Worse |
| [slit-scan](operators/slit-scan-79011bf9.md) | FPS | 15.18 | 9.50 | -37% | Worse |

#### 0.1.134

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [key-trigger](operators/key-trigger-4284e1a8.md) | peak memory MiB | 1394.82 | 2398.19 | +72% | Worse |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | peak memory MiB | 2207.64 | 3562.59 | +61% | Worse |

#### 0.1.132

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [table](operators/table-3eb9810d.md) | peak memory MiB | 1098.27 | 2371.51 | +116% | Worse |
| [osc-out](operators/osc-out-49a9e9e2.md) | peak memory MiB | 1105.93 | 2355.15 | +113% | Worse |
| [number-text](operators/number-text-37b8aae7.md) | peak memory MiB | 1152.84 | 2400.94 | +108% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | peak memory MiB | 1463.13 | 2916.27 | +99% | Worse |
| [text-in](operators/text-in-d0bf4b95.md) | peak memory MiB | 1456.58 | 2445.13 | +68% | Worse |
| [waveform](operators/waveform-fe418118.md) | peak memory MiB | 1535.24 | 2575.44 | +68% | Worse |
| [granular](operators/granular-5ec7f7c5.md) | peak memory MiB | 1804.75 | 2992.86 | +66% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | peak memory MiB | 1105.46 | 1486.73 | +34% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1074.78 | 1319.88 | +23% | Worse |

#### 0.1.130

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 1550.20 | 941.01 | -39% | Better |
| [waveform](operators/waveform-fe418118.md) | peak memory MiB | 1635.61 | 1304.75 | -20% | Better |

#### 0.1.128

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [video-laser](operators/video-laser-433d538c.md) | FPS | 16.99 | 11.96 | -30% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 192.15 | 119.85 | -38% | Better |

#### 0.1.124

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 14.07 | 261.05 | +1756% | Worse |
| [shader](operators/shader-8d2155f4.md) | peak memory MiB | 1591.99 | 3000.68 | +88% | Worse |

## All reports

| Release | Platform | CPU | Operators | Any decrease¹ | Results |
| --- | --- | --- | ---: | ---: | --- |
| [0.1.181](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.181) | darwin/arm64 | Apple M4 Pro | 42 | 91 | [Report](reports/0.1.181/darwin-arm64.md) |
| [0.1.180](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.180-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | 132 | [Report](reports/0.1.180/win32-x64.md) |
| [0.1.179](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.179) | darwin/arm64 | Apple M4 Pro | 42 | 128 | [Report](reports/0.1.179/darwin-arm64.md) |
| [0.1.178](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.178-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | 72 | [Report](reports/0.1.178/win32-x64.md) |
| [0.1.177](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.177) | darwin/arm64 | Apple M4 Pro | 42 | 58 | [Report](reports/0.1.177/darwin-arm64.md) |
| [0.1.176](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.176-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | 91 | [Report](reports/0.1.176/win32-x64.md) |
| [0.1.175](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.175) | darwin/arm64 | Apple M4 Pro | 42 | 52 | [Report](reports/0.1.175/darwin-arm64.md) |
| [0.1.174](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.174-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | 53 | [Report](reports/0.1.174/win32-x64.md) |
| [0.1.173](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.173-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | 114 | [Report](reports/0.1.173/win32-x64.md) |
| [0.1.172](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.172) | darwin/arm64 | Apple M4 Pro | 42 | 74 | [Report](reports/0.1.172/darwin-arm64.md) |
| [0.1.171](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.171-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 109 | [Report](reports/0.1.171/win32-x64.md) |
| [0.1.170](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.170) | darwin/arm64 | Apple M4 Pro | 40 | 118 | [Report](reports/0.1.170/darwin-arm64.md) |
| [0.1.169](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.169-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 73 | [Report](reports/0.1.169/win32-x64.md) |
| [0.1.168](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.168) | darwin/arm64 | Apple M4 Pro | 40 | 51 | [Report](reports/0.1.168/darwin-arm64.md) |
| [0.1.167](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.167-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 110 | [Report](reports/0.1.167/win32-x64.md) |
| [0.1.166](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.166) | darwin/arm64 | Apple M4 Pro | 40 | 132 | [Report](reports/0.1.166/darwin-arm64.md) |
| [0.1.165](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.165) | darwin/arm64 | Apple M4 Pro | 40 | 37 | [Report](reports/0.1.165/darwin-arm64.md) |
| [0.1.164](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.164-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 89 | [Report](reports/0.1.164/win32-x64.md) |
| [0.1.163](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.163-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 21 | [Report](reports/0.1.163/win32-x64.md) |
| [0.1.162](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.162) | darwin/arm64 | Apple M4 Pro | 40 | 129 | [Report](reports/0.1.162/darwin-arm64.md) |
| [0.1.161](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.161-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 68 | [Report](reports/0.1.161/win32-x64.md) |
| [0.1.160](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.160) | darwin/arm64 | Apple M4 Pro | 40 | 78 | [Report](reports/0.1.160/darwin-arm64.md) |
| [0.1.159](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.159-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 101 | [Report](reports/0.1.159/win32-x64.md) |
| [0.1.158](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.158) | darwin/arm64 | Apple M4 Pro | 40 | 59 | [Report](reports/0.1.158/darwin-arm64.md) |
| [0.1.157](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.157-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 75 | [Report](reports/0.1.157/win32-x64.md) |
| [0.1.156](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.156-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 105 | [Report](reports/0.1.156/win32-x64.md) |
| [0.1.155](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.155) | darwin/arm64 | Apple M4 Pro | 40 | 138 | [Report](reports/0.1.155/darwin-arm64.md) |
| [0.1.154](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.154-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 93 | [Report](reports/0.1.154/win32-x64.md) |
| [0.1.153](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.153) | darwin/arm64 | Apple M4 Pro | 40 | 48 | [Report](reports/0.1.153/darwin-arm64.md) |
| [0.1.152](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.152) | darwin/arm64 | Apple M4 Pro | 40 | 109 | [Report](reports/0.1.152/darwin-arm64.md) |
| [0.1.151](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.151-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | 57 | [Report](reports/0.1.151/win32-x64.md) |
| [0.1.150](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.150) | darwin/arm64 | Apple M4 Pro | 41 | 11 | [Report](reports/0.1.150/darwin-arm64.md) |
| [0.1.150](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.150-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 41 | 30 | [Report](reports/0.1.150/win32-x64.md) |
| [0.1.148](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.148) | darwin/arm64 | Apple M4 Pro | 41 | 114 | [Report](reports/0.1.148/darwin-arm64.md) |
| [0.1.148](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.148-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 41 | 105 | [Report](reports/0.1.148/win32-x64.md) |
| [0.1.145](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.145) | darwin/arm64 | Apple M4 Pro | 35 | 57 | [Report](reports/0.1.145/darwin-arm64.md) |
| [0.1.145](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.145-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 35 | 77 | [Report](reports/0.1.145/win32-x64.md) |
| [0.1.144](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.144-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 35 | 74 | [Report](reports/0.1.144/win32-x64.md) |
| [0.1.143](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.143) | darwin/arm64 | Apple M4 Pro | 35 | 58 | [Report](reports/0.1.143/darwin-arm64.md) |
| [0.1.142](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.142) | darwin/arm64 | Apple M4 Pro | 35 | 93 | [Report](reports/0.1.142/darwin-arm64.md) |
| [0.1.141](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.141-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 35 | 61 | [Report](reports/0.1.141/win32-x64.md) |
| [0.1.139](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.139-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 35 | 0 | [Report](reports/0.1.139/win32-x64.md) |
| [0.1.137](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.137) | darwin/arm64 | Apple M4 Pro | 35 | 0 | [Report](reports/0.1.137/darwin-arm64.md) |
| [0.1.136](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.136-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | 78 | [Report](reports/0.1.136/win32-x64.md) |
| [0.1.135](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.135) | darwin/arm64 | Apple M4 Pro | 31 | 64 | [Report](reports/0.1.135/darwin-arm64.md) |
| [0.1.134](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.134-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | 65 | [Report](reports/0.1.134/win32-x64.md) |
| [0.1.133](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.133) | darwin/arm64 | Apple M4 Pro | 31 | 79 | [Report](reports/0.1.133/darwin-arm64.md) |
| [0.1.132](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.132-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | 74 | [Report](reports/0.1.132/win32-x64.md) |
| [0.1.131](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.131) | darwin/arm64 | Apple M4 Pro | 31 | 56 | [Report](reports/0.1.131/darwin-arm64.md) |
| [0.1.130](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.130-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | 52 | [Report](reports/0.1.130/win32-x64.md) |
| [0.1.129](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.129) | darwin/arm64 | Apple M4 Pro | 31 | 98 | [Report](reports/0.1.129/darwin-arm64.md) |
| [0.1.128](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.128-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | 42 | [Report](reports/0.1.128/win32-x64.md) |
| [0.1.127](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.127) | darwin/arm64 | Apple M4 Pro | 31 | 23 | [Report](reports/0.1.127/darwin-arm64.md) |
| [0.1.125](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.125) | darwin/arm64 | Apple M4 Pro | 29 | 71 | [Report](reports/0.1.125/darwin-arm64.md) |
| [0.1.124](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.124-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 29 | 61 | [Report](reports/0.1.124/win32-x64.md) |
| [0.1.123](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.123) | darwin/arm64 | Apple M4 Pro | 29 | 72 | [Report](reports/0.1.123/darwin-arm64.md) |
| [0.1.121](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.121-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 29 | 47 | [Report](reports/0.1.121/win32-x64.md) |
| [0.1.118](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.118) | darwin/arm64 | Apple M4 Pro | 29 | 74 | [Report](reports/0.1.118/darwin-arm64.md) |
| [0.1.117](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.117-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 28 | 78 | [Report](reports/0.1.117/win32-x64.md) |
| [0.1.116](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.116) | darwin/arm64 | Apple M4 Pro | 28 | 30 | [Report](reports/0.1.116/darwin-arm64.md) |
| [0.1.115](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.115-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 28 | 0 | [Report](reports/0.1.115/win32-x64.md) |
| [0.1.114](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.114) | darwin/arm64 | Apple M4 Pro | 28 | 89 | [Report](reports/0.1.114/darwin-arm64.md) |
| [0.1.110](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.110) | darwin/arm64 | Apple M4 Pro | 28 | 50 | [Report](reports/0.1.110/darwin-arm64.md) |
| [0.1.105](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.105) | darwin/arm64 | Apple M4 Pro | 28 | 0 | [Report](reports/0.1.105/darwin-arm64.md) |

¹ Every measurement lower than in the previous release, however small. Most are ordinary variation between runs.

## Operator history

- [audio-analysis](operators/audio-analysis-fd517261.md)
- [audio-input](operators/audio-input-e67419db.md)
- [audio-output](operators/audio-output-ac0c86e8.md)
- [comparator](operators/comparator-f3ffe11e.md)
- [contours](operators/contours-dd4e621f.md)
- [curves](operators/curves-8e8e9409.md)
- [display](operators/display-5c6ce4ba.md)
- [feedback](operators/feedback-92da1327.md)
- [gaussian-blur](operators/gaussian-blur-800cee4c.md)
- [granular](operators/granular-5ec7f7c5.md)
- [hue-saturation](operators/hue-saturation-a6c278f1.md)
- [key-trigger](operators/key-trigger-4284e1a8.md)
- [laser-output](operators/laser-output-da33d1f1.md)
- [levels](operators/levels-1a9fd7d8.md)
- [media:audio](operators/media-audio-b1ac70dd.md)
- [media:picture](operators/media-picture-729c3588.md)
- [model-player](operators/model-player-dcfac43a.md)
- [motion-blur](operators/motion-blur-e33abaaa.md)
- [movie](operators/movie-624789dd.md)
- [number-text](operators/number-text-37b8aae7.md)
- [osc-in](operators/osc-in-67f38174.md)
- [osc-out](operators/osc-out-49a9e9e2.md)
- [prompt-shaper](operators/prompt-shaper-795265fe.md)
- [remap](operators/remap-9f96730c.md)
- [shader](operators/shader-8d2155f4.md)
- [slit-scan](operators/slit-scan-79011bf9.md)
- [slow-motion](operators/slow-motion-05557280.md)
- [speech-to-text](operators/speech-to-text-e45d2968.md)
- [stream-diffusion](operators/stream-diffusion-91d1c375.md)
- [switch](operators/switch-4291e782.md)
- [table](operators/table-3eb9810d.md)
- [text](operators/text-1e1d0f25.md)
- [text-in](operators/text-in-d0bf4b95.md)
- [texture-share](operators/texture-share-ed1acba9.md)
- [value](operators/value-a0b7821a.md)
- [value-curve](operators/value-curve-a3b4ed3b.md)
- [vector-image](operators/vector-image-117aafee.md)
- [vector-shapes](operators/vector-shapes-a7c86c57.md)
- [vector-transform](operators/vector-transform-e23912ca.md)
- [video-input](operators/video-input-c2206e74.md)
- [video-laser](operators/video-laser-433d538c.md)
- [waveform](operators/waveform-fe418118.md)
- [wireframe](operators/wireframe-79f33869.md)

CPU, GPU, capture dimensions and workload hashes accompany the results. Compare only the same benchmark environment. Intel Mac qualification is currently deferred.
