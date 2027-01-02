# Kosmos release performance

Measured on every release by the release E2E check, which runs each operator in the packaged app. Results are recorded automatically; a slower result does not stop a release. Each release also carries readable and JSON performance assets.

Comparisons use the median over shared operators and notable changes across recent comparable releases. Peak memory is the sustained peak (second-highest of the 15 one-second memory samples) where recorded; the single-sample maximum remains in the JSON. Camera capture FPS is informational and is not used for regression counts or notable changes.

![Median FPS, CPU, memory and sustained peak memory in each release](charts/overview.svg)

A line breaks where the computer or the baseline changed. The two platforms are different computers; compare each with itself.

Comparisons use the median over the shared operators and only notable changes. The single-highest sample stays in the JSON but is not a comparison metric: peak memory here is the sustained peak (second-highest of the 15 one-second samples) where recorded. Camera capture FPS is informational and is not used for regression counts or notable changes.

A change is listed as notable when it is more than 5% outside the range of the last 5 comparable releases (at least 3) and at least 20% away from their median. Small differences are ordinary variation between runs. Comparable means the same computer and the same operator workload.

## Windows x64

Median over the 27 operators measured in every release.

| Release | FPS | CPU % | Memory MiB | Sustained peak MiB | Notably worse | Notably better | Notes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [0.1.210](reports/0.1.210/win32-x64.md) | 59.98 | 31.03 | 1261.98 | 1341.03 | 1 | 0 | Workload changed: texture-share |
| [0.1.208](reports/0.1.208/win32-x64.md) | 59.84 | 28.69 | 1351.88 | 1379.73 | — | — |  |
| [0.1.206](reports/0.1.206/win32-x64.md) | 59.96 | 29.16 | 1292.53 | 1374.50 | — | — |  |
| [0.1.203](reports/0.1.203/win32-x64.md) | 59.94 | 30.61 | 1356.01 | 1420.12 | — | — | New baseline; Workload changed: ocean, location |
| [0.1.201](reports/0.1.201/win32-x64.md) | 60.01 | 46.60 | 2258.34 | 2334.59 | 123 | 0 | New: ocean, location, date, clouds |
| [0.1.200](reports/0.1.200/win32-x64.md) | 59.98 | 31.82 | 1296.78 | 1373.39 | 0 | 0 |  |
| [0.1.199](reports/0.1.199/win32-x64.md) | 59.95 | 29.75 | 1345.66 | 1391.54 | 0 | 0 |  |
| [0.1.196](reports/0.1.196/win32-x64.md) | 59.92 | 31.60 | 1242.40 | 1309.76 | 0 | 0 |  |
| [0.1.194](reports/0.1.194/win32-x64.md) | 60.04 | 29.26 | 1305.89 | 1376.19 | 1 | 0 | New: crop |
| [0.1.193](reports/0.1.193/win32-x64.md) | 59.83 | 32.60 | 1303.08 | 1348.51 | 0 | 0 |  |
| [0.1.192](reports/0.1.192/win32-x64.md) | 59.86 | 29.61 | 1249.32 | 1330.00 | 1 | 1 |  |
| [0.1.190](reports/0.1.190/win32-x64.md) | 59.81 | 30.70 | 1297.58 | 1369.31 | 2 | 1 |  |
| [0.1.187](reports/0.1.187/win32-x64.md) | 59.85 | 24.34 | 1209.67 | 1272.48 | 0 | 0 |  |
| [0.1.184](reports/0.1.184/win32-x64.md) | 59.94 | 23.21 | 1206.59 | 1244.72 | 0 | 0 |  |
| [0.1.182](reports/0.1.182/win32-x64.md) | 59.90 | 24.77 | 1261.00 | 1304.71 | 0 | 0 | New: trim-paths |
| [0.1.180](reports/0.1.180/win32-x64.md) | 59.96 | 24.39 | 1279.92 | — | 0 | 0 |  |
| [0.1.178](reports/0.1.178/win32-x64.md) | 59.93 | 23.80 | 1204.14 | — | 1 | 4 |  |
| [0.1.176](reports/0.1.176/win32-x64.md) | 60.80 | 18.98 | 1274.75 | — | 0 | 7 |  |
| [0.1.174](reports/0.1.174/win32-x64.md) | 60.69 | 26.29 | 1269.05 | — | 0 | 0 |  |
| [0.1.173](reports/0.1.173/win32-x64.md) | 60.74 | 23.42 | 1293.25 | — | 0 | 0 | New: remap, switch |
| [0.1.171](reports/0.1.171/win32-x64.md) | 60.76 | 19.33 | 1243.78 | — | 0 | 1 |  |
| [0.1.169](reports/0.1.169/win32-x64.md) | 60.73 | 21.54 | 1225.41 | — | 0 | 4 |  |
| [0.1.167](reports/0.1.167/win32-x64.md) | 60.74 | 23.37 | 1234.82 | — | 1 | 9 |  |
| [0.1.164](reports/0.1.164/win32-x64.md) | 60.74 | 25.67 | 1217.46 | — | 1 | 22 |  |
| [0.1.163](reports/0.1.163/win32-x64.md) | 60.74 | 44.79 | 1255.11 | — | 0 | 10 |  |
| [0.1.161](reports/0.1.161/win32-x64.md) | 60.62 | 52.18 | 1374.23 | — | 3 | 0 |  |
| [0.1.159](reports/0.1.159/win32-x64.md) | 60.68 | 44.60 | 1410.59 | — | 1 | 0 |  |
| [0.1.157](reports/0.1.157/win32-x64.md) | 60.65 | 49.72 | 1348.82 | — | 4 | 0 |  |
| [0.1.156](reports/0.1.156/win32-x64.md) | 60.74 | 46.07 | 1382.24 | — | 6 | 0 |  |
| [0.1.154](reports/0.1.154/win32-x64.md) | 60.66 | 40.46 | 1299.95 | — | 0 | 2 |  |
| [0.1.151](reports/0.1.151/win32-x64.md) | 60.64 | 37.38 | 1297.77 | — | 0 | 7 | Workload changed for 14 operators |
| [0.1.150](reports/0.1.150/win32-x64.md) | 59.99 | 33.75 | 1350.74 | — | 0 | 36 |  |
| [0.1.148](reports/0.1.148/win32-x64.md) | 56.82 | 126.43 | 1562.13 | — | 1 | 1 | New: audio-analysis, vector-shapes, model-player, wireframe, vector-transform, vector-image |
| [0.1.145](reports/0.1.145/win32-x64.md) | 56.86 | 124.60 | 1479.69 | — | 0 | 0 |  |
| [0.1.144](reports/0.1.144/win32-x64.md) | 56.95 | 125.62 | 1446.53 | — | 2 | 0 |  |
| [0.1.141](reports/0.1.141/win32-x64.md) | 54.77 | 125.62 | 1453.66 | — | 4 | 0 |  |
| [0.1.139](reports/0.1.139/win32-x64.md) | 57.07 | 125.71 | 1444.31 | — | 0 | 0 | New: gaussian-blur, levels, curves, hue-saturation; Workload changed: display |
| [0.1.136](reports/0.1.136/win32-x64.md) | 56.56 | 127.28 | 1461.59 | — | 3 | 0 |  |
| [0.1.134](reports/0.1.134/win32-x64.md) | 56.82 | 118.89 | 1450.09 | — | 0 | 0 |  |
| [0.1.132](reports/0.1.132/win32-x64.md) | 56.02 | 123.50 | 1343.77 | — | 1 | 0 |  |
| [0.1.130](reports/0.1.130/win32-x64.md) | 57.74 | 74.09 | 1401.35 | — | 0 | 1 |  |
| [0.1.128](reports/0.1.128/win32-x64.md) | 57.75 | 119.85 | 1363.09 | — | 1 | 1 | New: slit-scan, feedback |
| [0.1.124](reports/0.1.124/win32-x64.md) | 55.71 | 123.67 | 1423.60 | — | 1 | 0 |  |
| [0.1.121](reports/0.1.121/win32-x64.md) | 55.94 | 81.16 | 1391.48 | — | — | — | New: texture-share |
| [0.1.117](reports/0.1.117/win32-x64.md) | 56.05 | 136.76 | 1426.71 | — | — | — |  |
| [0.1.115](reports/0.1.115/win32-x64.md) | 57.95 | 65.14 | 1427.25 | — | — | — |  |

Values are medians over the shared operators. Sustained peak is the second-highest of the 15 one-second memory samples; releases that predate this measurement show —, and their single-sample maximum remains in the JSON.

### Latest release on Windows x64

![Each operator's FPS, CPU and sustained peak memory in 0.1.210, beside its usual value](charts/reports/0.1.210/win32-x64.svg)

### Notable changes on Windows x64

#### 0.1.210

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 100.79 | 133.43 | +32% | Worse |

#### 0.1.201

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [slit-scan](operators/slit-scan-79011bf9.md) | CPU % | 29.09 | 142.76 | +391% | Worse |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 32.76 | 119.01 | +263% | Worse |
| [osc-out](operators/osc-out-49a9e9e2.md) | CPU % | 13.92 | 48.02 | +245% | Worse |
| [table](operators/table-3eb9810d.md) | CPU % | 18.37 | 54.72 | +198% | Worse |
| [text](operators/text-1e1d0f25.md) | CPU % | 29.26 | 79.18 | +171% | Worse |
| [vector-shapes](operators/vector-shapes-a7c86c57.md) | CPU % | 28.60 | 75.86 | +165% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1328.04 | 3393.64 | +156% | Worse |
| [wireframe](operators/wireframe-79f33869.md) | memory MiB | 1329.41 | 3386.80 | +155% | Worse |
| [vector-transform](operators/vector-transform-e23912ca.md) | sustained peak memory MiB | 1398.49 | 3521.59 | +152% | Worse |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | CPU % | 18.66 | 46.60 | +150% | Worse |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | memory MiB | 1296.78 | 3205.98 | +147% | Worse |
| [wireframe](operators/wireframe-79f33869.md) | sustained peak memory MiB | 1401.23 | 3458.71 | +147% | Worse |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | sustained peak memory MiB | 1373.39 | 3358.14 | +145% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | memory MiB | 1339.25 | 3264.76 | +144% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | sustained peak memory MiB | 1423.46 | 3459.36 | +143% | Worse |
| [vector-transform](operators/vector-transform-e23912ca.md) | memory MiB | 1340.96 | 3253.48 | +143% | Worse |
| [trim-paths](operators/trim-paths-82826790.md) | memory MiB | 1343.54 | 3217.59 | +139% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | sustained peak memory MiB | 1474.72 | 3445.16 | +134% | Worse |
| [key-trigger](operators/key-trigger-4284e1a8.md) | memory MiB | 1139.41 | 2660.79 | +134% | Worse |
| [trim-paths](operators/trim-paths-82826790.md) | sustained peak memory MiB | 1416.11 | 3296.39 | +133% | Worse |
| [switch](operators/switch-4291e782.md) | CPU % | 18.41 | 41.98 | +128% | Worse |
| [value](operators/value-a0b7821a.md) | CPU % | 18.19 | 41.38 | +128% | Worse |
| [key-trigger](operators/key-trigger-4284e1a8.md) | sustained peak memory MiB | 1259.48 | 2844.45 | +126% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | sustained peak memory MiB | 1191.15 | 2648.45 | +122% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 18.85 | 41.67 | +121% | Worse |
| [vector-shapes](operators/vector-shapes-a7c86c57.md) | memory MiB | 1315.35 | 2820.70 | +114% | Worse |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | sustained peak memory MiB | 1390.43 | 2875.38 | +107% | Worse |
| [model-player](operators/model-player-dcfac43a.md) | sustained peak memory MiB | 1451.32 | 2992.81 | +106% | Worse |
| [key-trigger](operators/key-trigger-4284e1a8.md) | CPU % | 20.81 | 42.88 | +106% | Worse |
| [model-player](operators/model-player-dcfac43a.md) | memory MiB | 1418.42 | 2913.07 | +105% | Worse |
| [vector-shapes](operators/vector-shapes-a7c86c57.md) | sustained peak memory MiB | 1450.15 | 2865.09 | +98% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 21.98 | 41.90 | +91% | Worse |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 21.65 | 40.79 | +88% | Worse |
| [levels](operators/levels-1a9fd7d8.md) | memory MiB | 1262.39 | 2355.20 | +87% | Worse |
| [wireframe](operators/wireframe-79f33869.md) | CPU % | 32.58 | 60.74 | +86% | Worse |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | sustained peak memory MiB | 2365.89 | 4390.89 | +86% | Worse |
| [table](operators/table-3eb9810d.md) | memory MiB | 1154.57 | 2139.73 | +85% | Worse |
| [value](operators/value-a0b7821a.md) | memory MiB | 1236.36 | 2290.54 | +85% | Worse |
| [value-curve](operators/value-curve-a3b4ed3b.md) | CPU % | 18.22 | 33.72 | +85% | Worse |
| [levels](operators/levels-1a9fd7d8.md) | sustained peak memory MiB | 1335.18 | 2469.55 | +85% | Worse |
| [switch](operators/switch-4291e782.md) | sustained peak memory MiB | 1264.32 | 2335.42 | +85% | Worse |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 29.37 | 53.75 | +83% | Worse |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | memory MiB | 2362.35 | 4309.19 | +82% | Worse |
| [switch](operators/switch-4291e782.md) | memory MiB | 1218.61 | 2222.49 | +82% | Worse |
| [table](operators/table-3eb9810d.md) | sustained peak memory MiB | 1195.43 | 2165.72 | +81% | Worse |
| [text](operators/text-1e1d0f25.md) | memory MiB | 1332.28 | 2410.98 | +81% | Worse |
| [feedback](operators/feedback-92da1327.md) | CPU % | 29.75 | 53.65 | +80% | Worse |
| [value](operators/value-a0b7821a.md) | sustained peak memory MiB | 1297.88 | 2334.59 | +80% | Worse |
| [model-player](operators/model-player-dcfac43a.md) | CPU % | 33.80 | 60.70 | +80% | Worse |
| [curves](operators/curves-8e8e9409.md) | memory MiB | 1321.14 | 2361.64 | +79% | Worse |
| [levels](operators/levels-1a9fd7d8.md) | CPU % | 33.00 | 58.86 | +78% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1169.88 | 2081.96 | +78% | Worse |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | memory MiB | 1316.73 | 2341.94 | +78% | Worse |
| [crop](operators/crop-119f2ccc.md) | memory MiB | 1310.00 | 2328.36 | +78% | Worse |
| [remap](operators/remap-9f96730c.md) | CPU % | 17.33 | 30.69 | +77% | Worse |
| [video-input](operators/video-input-c2206e74.md) | memory MiB | 1249.90 | 2197.00 | +76% | Worse |
| [text](operators/text-1e1d0f25.md) | sustained peak memory MiB | 1418.51 | 2490.61 | +76% | Worse |
| [curves](operators/curves-8e8e9409.md) | sustained peak memory MiB | 1388.20 | 2434.18 | +75% | Worse |
| [audio-input](operators/audio-input-e67419db.md) | memory MiB | 1263.25 | 2210.20 | +75% | Worse |
| [waveform](operators/waveform-fe418118.md) | sustained peak memory MiB | 1356.34 | 2364.88 | +74% | Worse |
| [value-curve](operators/value-curve-a3b4ed3b.md) | memory MiB | 1213.96 | 2108.31 | +74% | Worse |
| [crop](operators/crop-119f2ccc.md) | sustained peak memory MiB | 1381.99 | 2400.04 | +74% | Worse |
| [osc-out](operators/osc-out-49a9e9e2.md) | memory MiB | 1160.46 | 2000.30 | +72% | Worse |
| [waveform](operators/waveform-fe418118.md) | memory MiB | 1329.09 | 2289.82 | +72% | Worse |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1349.87 | 2322.84 | +72% | Worse |
| [value-curve](operators/value-curve-a3b4ed3b.md) | sustained peak memory MiB | 1314.46 | 2259.34 | +72% | Worse |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | sustained peak memory MiB | 1368.61 | 2351.88 | +72% | Worse |
| [osc-out](operators/osc-out-49a9e9e2.md) | sustained peak memory MiB | 1201.19 | 2052.14 | +71% | Worse |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1316.31 | 2239.95 | +70% | Worse |
| [audio-input](operators/audio-input-e67419db.md) | sustained peak memory MiB | 1330.58 | 2258.91 | +70% | Worse |
| [remap](operators/remap-9f96730c.md) | memory MiB | 1210.24 | 2048.43 | +69% | Worse |
| [comparator](operators/comparator-f3ffe11e.md) | sustained peak memory MiB | 1259.10 | 2129.74 | +69% | Worse |
| [texture-share](operators/texture-share-ed1acba9.md) | memory MiB | 1364.26 | 2304.12 | +69% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | sustained peak memory MiB | 1383.35 | 2324.98 | +68% | Worse |
| [video-input](operators/video-input-c2206e74.md) | sustained peak memory MiB | 1339.44 | 2245.13 | +68% | Worse |
| [feedback](operators/feedback-92da1327.md) | sustained peak memory MiB | 1407.58 | 2358.25 | +68% | Worse |
| [remap](operators/remap-9f96730c.md) | sustained peak memory MiB | 1257.26 | 2100.36 | +67% | Worse |
| [number-text](operators/number-text-37b8aae7.md) | sustained peak memory MiB | 1256.80 | 2089.32 | +66% | Worse |
| [comparator](operators/comparator-f3ffe11e.md) | memory MiB | 1213.64 | 2015.05 | +66% | Worse |
| [audio-analysis](operators/audio-analysis-fd517261.md) | memory MiB | 1346.71 | 2234.66 | +66% | Worse |
| [number-text](operators/number-text-37b8aae7.md) | memory MiB | 1219.39 | 2023.18 | +66% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | memory MiB | 1363.23 | 2258.34 | +66% | Worse |
| [audio-analysis](operators/audio-analysis-fd517261.md) | sustained peak memory MiB | 1388.91 | 2294.38 | +65% | Worse |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 38.67 | 63.76 | +65% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | sustained peak memory MiB | 1461.44 | 2406.88 | +65% | Worse |
| [curves](operators/curves-8e8e9409.md) | CPU % | 30.95 | 50.73 | +64% | Worse |
| [texture-share](operators/texture-share-ed1acba9.md) | sustained peak memory MiB | 1452.21 | 2373.27 | +63% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | memory MiB | 1419.69 | 2316.99 | +63% | Worse |
| [display](operators/display-5c6ce4ba.md) | memory MiB | 1400.04 | 2283.32 | +63% | Worse |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 38.17 | 61.33 | +61% | Worse |
| [display](operators/display-5c6ce4ba.md) | sustained peak memory MiB | 1494.33 | 2398.24 | +60% | Worse |
| [slit-scan](operators/slit-scan-79011bf9.md) | sustained peak memory MiB | 1385.32 | 2207.07 | +59% | Worse |
| [slit-scan](operators/slit-scan-79011bf9.md) | memory MiB | 1310.73 | 2080.09 | +59% | Worse |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 32.74 | 51.54 | +57% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 35.60 | 55.92 | +57% | Worse |
| [contours](operators/contours-dd4e621f.md) | memory MiB | 1490.59 | 2340.82 | +57% | Worse |
| [contours](operators/contours-dd4e621f.md) | sustained peak memory MiB | 1571.28 | 2461.41 | +57% | Worse |
| [number-text](operators/number-text-37b8aae7.md) | CPU % | 19.59 | 30.61 | +56% | Worse |
| [contours](operators/contours-dd4e621f.md) | CPU % | 29.75 | 45.94 | +54% | Worse |
| [movie](operators/movie-624789dd.md) | sustained peak memory MiB | 1602.20 | 2458.66 | +53% | Worse |
| [movie](operators/movie-624789dd.md) | memory MiB | 1561.21 | 2394.54 | +53% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 26.76 | 41.03 | +53% | Worse |
| [trim-paths](operators/trim-paths-82826790.md) | CPU % | 22.79 | 34.92 | +53% | Worse |
| [texture-share](operators/texture-share-ed1acba9.md) | CPU % | 30.49 | 46.65 | +53% | Worse |
| [vector-transform](operators/vector-transform-e23912ca.md) | CPU % | 23.04 | 34.86 | +51% | Worse |
| [slow-motion](operators/slow-motion-05557280.md) | memory MiB | 1919.23 | 2840.75 | +48% | Worse |
| [media:picture](operators/media-picture-729c3588.md) | sustained peak memory MiB | 1391.54 | 2057.44 | +48% | Worse |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 1091.66 | 1612.10 | +48% | Worse |
| [slow-motion](operators/slow-motion-05557280.md) | sustained peak memory MiB | 2010.08 | 2919.99 | +45% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 55.14 | 79.59 | +44% | Worse |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1304.60 | 1876.14 | +44% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | memory MiB | 1203.30 | 1721.93 | +43% | Worse |
| [shader](operators/shader-8d2155f4.md) | sustained peak memory MiB | 1364.48 | 1950.82 | +43% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | sustained peak memory MiB | 1248.23 | 1782.88 | +43% | Worse |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1433.29 | 1969.50 | +37% | Worse |
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1489.12 | 2035.36 | +37% | Worse |
| [granular](operators/granular-5ec7f7c5.md) | sustained peak memory MiB | 1558.08 | 2111.09 | +35% | Worse |
| [waveform](operators/waveform-fe418118.md) | CPU % | 40.00 | 54.05 | +35% | Worse |
| [motion-blur](operators/motion-blur-e33abaaa.md) | sustained peak memory MiB | 1506.80 | 2008.02 | +33% | Worse |
| [display](operators/display-5c6ce4ba.md) | CPU % | 62.98 | 81.96 | +30% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | sustained peak memory MiB | 7158.62 | 9053.68 | +26% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | memory MiB | 7126.50 | 8999.96 | +26% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 128.06 | 155.54 | +21% | Worse |

#### 0.1.194

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 88.00 | 128.11 | +46% | Worse |

#### 0.1.192

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [contours](operators/contours-dd4e621f.md) | CPU % | 24.34 | 34.55 | +42% | Worse |
| [display](operators/display-5c6ce4ba.md) | CPU % | 69.60 | 52.33 | -25% | Better |

#### 0.1.190

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [shader](operators/shader-8d2155f4.md) | CPU % | 28.23 | 51.46 | +82% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 40.85 | 56.33 | +38% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 111.85 | 82.44 | -26% | Better |

#### 0.1.178

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [laser-output](operators/laser-output-da33d1f1.md) | memory MiB | 1308.42 | 2225.99 | +70% | Worse |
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
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 2084.14 | 1288.83 | -38% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1761.92 | 1208.53 | -31% | Better |
| [text](operators/text-1e1d0f25.md) | CPU % | 78.96 | 58.49 | -26% | Better |

#### 0.1.161

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [vector-transform](operators/vector-transform-e23912ca.md) | CPU % | 30.64 | 46.70 | +52% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 32.52 | 45.34 | +39% | Worse |
| [contours](operators/contours-dd4e621f.md) | CPU % | 66.89 | 83.94 | +25% | Worse |

#### 0.1.159

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1490.15 | 2235.71 | +50% | Worse |

#### 0.1.157

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1259.58 | 2238.00 | +78% | Worse |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1304.83 | 1804.74 | +38% | Worse |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1285.09 | 1694.96 | +32% | Worse |
| [slow-motion](operators/slow-motion-05557280.md) | memory MiB | 2152.71 | 2804.87 | +30% | Worse |

#### 0.1.156

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-analysis](operators/audio-analysis-fd517261.md) | CPU % | 26.83 | 250.38 | +833% | Worse |
| [shader](operators/shader-8d2155f4.md) | CPU % | 82.09 | 332.19 | +305% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 153.21 | 281.11 | +83% | Worse |
| [audio-analysis](operators/audio-analysis-fd517261.md) | memory MiB | 1340.02 | 2121.17 | +58% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1427.31 | 2084.14 | +46% | Worse |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1259.58 | 1676.02 | +33% | Worse |

#### 0.1.154

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 58.49 | 7.49 | -87% | Better |
| [waveform](operators/waveform-fe418118.md) | CPU % | 339.02 | 59.02 | -83% | Better |

#### 0.1.151

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 257.19 | 10.90 | -96% | Better |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 59.26 | 8.05 | -86% | Better |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 362.35 | 58.05 | -84% | Better |
| [waveform](operators/waveform-fe418118.md) | CPU % | 339.02 | 63.72 | -81% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 1294.38 | 979.71 | -24% | Better |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1442.56 | 1101.08 | -24% | Better |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 48.04 | 37.38 | -22% | Better |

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
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 59.16 | 73.49 | +24% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1144.71 | 1421.88 | +24% | Worse |

#### 0.1.136

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [key-trigger](operators/key-trigger-4284e1a8.md) | CPU % | 11.09 | 22.24 | +100% | Worse |
| [feedback](operators/feedback-92da1327.md) | FPS | 15.99 | 9.47 | -41% | Worse |
| [slit-scan](operators/slit-scan-79011bf9.md) | FPS | 15.18 | 9.50 | -37% | Worse |

#### 0.1.132

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1074.78 | 1319.88 | +23% | Worse |

#### 0.1.130

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 1550.20 | 941.01 | -39% | Better |

#### 0.1.128

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [video-laser](operators/video-laser-433d538c.md) | FPS | 16.99 | 11.96 | -30% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 192.15 | 119.85 | -38% | Better |

#### 0.1.124

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 14.07 | 261.05 | +1756% | Worse |

## macOS arm64

Median over the 27 operators measured in every release.

| Release | FPS | CPU % | Memory MiB | Sustained peak MiB | Notably worse | Notably better | Notes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| [0.1.209](reports/0.1.209/darwin-arm64.md) | 57.98 | 38.84 | 1167.37 | 1176.89 | 4 | 25 | Workload changed: texture-share |
| [0.1.207](reports/0.1.207/darwin-arm64.md) | 56.86 | 37.81 | 1385.08 | 1491.49 | — | — |  |
| [0.1.205](reports/0.1.205/darwin-arm64.md) | 58.78 | 44.92 | 1186.30 | 1243.44 | — | — |  |
| [0.1.204](reports/0.1.204/darwin-arm64.md) | 55.97 | 33.51 | 1451.88 | 1510.72 | — | — | New baseline; Workload changed: ocean, location |
| [0.1.202](reports/0.1.202/darwin-arm64.md) | 58.89 | 45.77 | 1164.20 | 1170.61 | 15 | 43 | New: ocean, location, date, clouds |
| [0.1.198](reports/0.1.198/darwin-arm64.md) | 57.96 | 36.03 | 1358.41 | 1412.35 | 0 | 0 |  |
| [0.1.197](reports/0.1.197/darwin-arm64.md) | 56.90 | 37.07 | 1389.13 | 1453.13 | 0 | 0 |  |
| [0.1.195](reports/0.1.195/darwin-arm64.md) | 58.24 | 38.00 | 1356.89 | 1411.53 | 0 | 0 | New: crop |
| [0.1.191](reports/0.1.191/darwin-arm64.md) | 58.01 | 36.44 | 1376.42 | 1414.81 | 0 | 0 |  |
| [0.1.190](reports/0.1.190/darwin-arm64.md) | 55.94 | 36.15 | 1370.42 | 1441.88 | 0 | 0 |  |
| [0.1.189](reports/0.1.189/darwin-arm64.md) | 58.00 | 36.46 | 1411.47 | 1470.47 | 10 | 0 |  |
| [0.1.186](reports/0.1.186/darwin-arm64.md) | 55.95 | 32.26 | 1349.56 | 1415.97 | 2 | 2 |  |
| [0.1.185](reports/0.1.185/darwin-arm64.md) | 58.00 | 32.91 | 1121.44 | 1126.59 | 0 | 1 |  |
| [0.1.183](reports/0.1.183/darwin-arm64.md) | 57.98 | 43.00 | 1054.56 | 1072.38 | 5 | 7 | New: trim-paths |
| [0.1.181](reports/0.1.181/darwin-arm64.md) | 57.96 | 33.89 | 1395.85 | — | 2 | 2 |  |
| [0.1.179](reports/0.1.179/darwin-arm64.md) | 57.98 | 35.93 | 1300.33 | — | 1 | 0 |  |
| [0.1.177](reports/0.1.177/darwin-arm64.md) | 57.97 | 37.05 | 1143.77 | — | 0 | 10 |  |
| [0.1.175](reports/0.1.175/darwin-arm64.md) | 58.00 | 39.04 | 1158.41 | — | 13 | 14 |  |
| [0.1.172](reports/0.1.172/darwin-arm64.md) | 58.84 | 35.23 | 1412.28 | — | 0 | 0 | New: remap, switch |
| [0.1.170](reports/0.1.170/darwin-arm64.md) | 56.85 | 34.32 | 1398.86 | — | 1 | 0 |  |
| [0.1.168](reports/0.1.168/darwin-arm64.md) | 58.07 | 37.26 | 1363.64 | — | 0 | 2 |  |
| [0.1.166](reports/0.1.166/darwin-arm64.md) | 55.96 | 35.02 | 1397.82 | — | 5 | 5 |  |
| [0.1.165](reports/0.1.165/darwin-arm64.md) | 57.99 | 33.48 | 1179.60 | — | 4 | 11 |  |
| [0.1.162](reports/0.1.162/darwin-arm64.md) | 55.95 | 42.80 | 1360.98 | — | 0 | 0 |  |
| [0.1.160](reports/0.1.160/darwin-arm64.md) | 58.01 | 42.57 | 1346.83 | — | 0 | 1 |  |
| [0.1.158](reports/0.1.158/darwin-arm64.md) | 58.02 | 43.42 | 1351.87 | — | 0 | 1 |  |
| [0.1.155](reports/0.1.155/darwin-arm64.md) | 56.01 | 43.77 | 1359.05 | — | 4 | 0 |  |
| [0.1.153](reports/0.1.153/darwin-arm64.md) | 57.98 | 44.19 | 1102.44 | — | 2 | 5 |  |
| [0.1.152](reports/0.1.152/darwin-arm64.md) | 58.01 | 43.98 | 1190.42 | — | 2 | 4 | Workload changed for 14 operators |
| [0.1.150](reports/0.1.150/darwin-arm64.md) | 58.80 | 35.04 | 1106.89 | — | 0 | 45 | Workload changed: display |
| [0.1.148](reports/0.1.148/darwin-arm64.md) | 55.93 | 48.53 | 1507.30 | — | 0 | 1 | New: audio-analysis, vector-shapes, model-player, wireframe, vector-transform, vector-image |
| [0.1.145](reports/0.1.145/darwin-arm64.md) | 57.95 | 68.31 | 1331.56 | — | 7 | 4 |  |
| [0.1.143](reports/0.1.143/darwin-arm64.md) | 55.99 | 51.61 | 1498.99 | — | — | — |  |
| [0.1.142](reports/0.1.142/darwin-arm64.md) | 57.96 | 51.59 | 1498.14 | — | — | — |  |
| [0.1.137](reports/0.1.137/darwin-arm64.md) | 57.95 | 49.39 | 1493.09 | — | — | — | New baseline; New: gaussian-blur, levels, curves, hue-saturation |
| [0.1.135](reports/0.1.135/darwin-arm64.md) | 55.94 | 52.83 | 1477.16 | — | 0 | 0 |  |
| [0.1.133](reports/0.1.133/darwin-arm64.md) | 55.97 | 54.65 | 1480.66 | — | 0 | 0 |  |
| [0.1.131](reports/0.1.131/darwin-arm64.md) | 56.91 | 52.40 | 1479.72 | — | 0 | 0 |  |
| [0.1.129](reports/0.1.129/darwin-arm64.md) | 55.92 | 50.41 | 1492.06 | — | 1 | 1 |  |
| [0.1.127](reports/0.1.127/darwin-arm64.md) | 57.94 | 45.05 | 1430.42 | — | 1 | 3 | New: slit-scan, feedback |
| [0.1.125](reports/0.1.125/darwin-arm64.md) | 55.89 | 50.51 | 1481.95 | — | 4 | 2 |  |
| [0.1.123](reports/0.1.123/darwin-arm64.md) | 55.96 | 50.46 | 1332.89 | — | 4 | 0 |  |
| [0.1.118](reports/0.1.118/darwin-arm64.md) | 57.92 | 64.70 | 1306.61 | — | 4 | 0 | New: texture-share |
| [0.1.116](reports/0.1.116/darwin-arm64.md) | 57.94 | 69.70 | 1179.19 | — | 6 | 4 |  |
| [0.1.114](reports/0.1.114/darwin-arm64.md) | 57.80 | 59.33 | 1304.38 | — | — | — |  |
| [0.1.110](reports/0.1.110/darwin-arm64.md) | 57.95 | 73.59 | 1266.17 | — | — | — |  |
| [0.1.105](reports/0.1.105/darwin-arm64.md) | 57.99 | 49.53 | 1352.78 | — | — | — |  |

Values are medians over the shared operators. Sustained peak is the second-highest of the 15 one-second memory samples; releases that predate this measurement show —, and their single-sample maximum remains in the JSON.

### Latest release on macOS arm64

![Each operator's FPS, CPU and sustained peak memory in 0.1.209, beside its usual value](charts/reports/0.1.209/darwin-arm64.svg)

### Notable changes on macOS arm64

#### 0.1.209

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [curves](operators/curves-8e8e9409.md) | CPU % | 36.59 | 67.90 | +86% | Worse |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 35.74 | 63.35 | +77% | Worse |
| [crop](operators/crop-119f2ccc.md) | CPU % | 34.92 | 61.38 | +76% | Worse |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 39.63 | 66.42 | +68% | Worse |
| [media:audio](operators/media-audio-b1ac70dd.md) | sustained peak memory MiB | 1248.47 | 666.05 | -47% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | memory MiB | 1216.77 | 658.27 | -46% | Better |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1556.45 | 978.23 | -37% | Better |
| [shader](operators/shader-8d2155f4.md) | sustained peak memory MiB | 1591.45 | 1016.08 | -36% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 938.09 | 608.55 | -35% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | sustained peak memory MiB | 1548.22 | 1037.11 | -33% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1588.36 | 1070.09 | -33% | Better |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1557.58 | 1051.22 | -33% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | memory MiB | 1504.66 | 1018.20 | -32% | Better |
| [curves](operators/curves-8e8e9409.md) | sustained peak memory MiB | 1503.97 | 1033.45 | -31% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | sustained peak memory MiB | 1493.78 | 1029.70 | -31% | Better |
| [crop](operators/crop-119f2ccc.md) | sustained peak memory MiB | 1464.56 | 1020.22 | -30% | Better |
| [movie](operators/movie-624789dd.md) | sustained peak memory MiB | 1429.11 | 1013.05 | -29% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | sustained peak memory MiB | 1464.69 | 1040.84 | -29% | Better |
| [curves](operators/curves-8e8e9409.md) | memory MiB | 1424.66 | 1024.22 | -28% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | memory MiB | 1417.80 | 1021.12 | -28% | Better |
| [granular](operators/granular-5ec7f7c5.md) | sustained peak memory MiB | 1630.19 | 1176.89 | -28% | Better |
| [movie](operators/movie-624789dd.md) | memory MiB | 1371.52 | 999.06 | -27% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1410.81 | 1028.73 | -27% | Better |
| [crop](operators/crop-119f2ccc.md) | memory MiB | 1374.02 | 1003.16 | -27% | Better |
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1587.86 | 1167.37 | -26% | Better |
| [video-input](operators/video-input-c2206e74.md) | sustained peak memory MiB | 1602.31 | 1195.13 | -25% | Better |
| [media:picture](operators/media-picture-729c3588.md) | sustained peak memory MiB | 991.30 | 772.86 | -22% | Better |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 49.26 | 38.84 | -21% | Better |
| [levels](operators/levels-1a9fd7d8.md) | memory MiB | 1436.86 | 1133.22 | -21% | Better |

#### 0.1.202

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [contours](operators/contours-dd4e621f.md) | CPU % | 32.58 | 64.91 | +99% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 39.67 | 75.29 | +90% | Worse |
| [slow-motion](operators/slow-motion-05557280.md) | CPU % | 35.36 | 64.87 | +83% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 58.61 | 107.07 | +83% | Worse |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | CPU % | 31.52 | 57.19 | +81% | Worse |
| [levels](operators/levels-1a9fd7d8.md) | CPU % | 33.82 | 61.32 | +81% | Worse |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 37.50 | 63.38 | +69% | Worse |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 43.59 | 73.40 | +68% | Worse |
| [crop](operators/crop-119f2ccc.md) | CPU % | 33.44 | 55.02 | +65% | Worse |
| [curves](operators/curves-8e8e9409.md) | CPU % | 33.68 | 54.68 | +62% | Worse |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 37.67 | 60.68 | +61% | Worse |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | CPU % | 34.53 | 55.12 | +60% | Worse |
| [display](operators/display-5c6ce4ba.md) | CPU % | 52.41 | 72.40 | +38% | Worse |
| [text](operators/text-1e1d0f25.md) | CPU % | 33.97 | 45.77 | +35% | Worse |
| [wireframe](operators/wireframe-79f33869.md) | CPU % | 38.25 | 48.35 | +26% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 79.49 | 9.55 | -88% | Better |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 88.30 | 14.62 | -83% | Better |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 88.22 | 28.63 | -68% | Better |
| [comparator](operators/comparator-f3ffe11e.md) | CPU % | 18.27 | 7.64 | -58% | Better |
| [number-text](operators/number-text-37b8aae7.md) | CPU % | 19.13 | 8.59 | -55% | Better |
| [audio-analysis](operators/audio-analysis-fd517261.md) | CPU % | 92.16 | 43.34 | -53% | Better |
| [shader](operators/shader-8d2155f4.md) | CPU % | 96.42 | 55.48 | -42% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | sustained peak memory MiB | 1252.91 | 746.52 | -40% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | memory MiB | 1181.78 | 715.56 | -39% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | CPU % | 95.30 | 58.39 | -39% | Better |
| [feedback](operators/feedback-92da1327.md) | CPU % | 90.22 | 56.16 | -38% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | CPU % | 90.03 | 56.31 | -37% | Better |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1181.64 | 746.78 | -37% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 96.13 | 62.88 | -35% | Better |
| [osc-in](operators/osc-in-67f38174.md) | sustained peak memory MiB | 1201.56 | 787.19 | -34% | Better |
| [waveform](operators/waveform-fe418118.md) | CPU % | 106.18 | 70.52 | -34% | Better |
| [audio-analysis](operators/audio-analysis-fd517261.md) | memory MiB | 1331.91 | 889.30 | -33% | Better |
| [audio-analysis](operators/audio-analysis-fd517261.md) | sustained peak memory MiB | 1338.10 | 904.45 | -32% | Better |
| [shader](operators/shader-8d2155f4.md) | sustained peak memory MiB | 1584.69 | 1073.36 | -32% | Better |
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1521.34 | 1044.64 | -31% | Better |
| [feedback](operators/feedback-92da1327.md) | sustained peak memory MiB | 1601.19 | 1132.50 | -29% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | sustained peak memory MiB | 1553.30 | 1102.48 | -29% | Better |
| [osc-out](operators/osc-out-49a9e9e2.md) | sustained peak memory MiB | 1093.38 | 782.11 | -28% | Better |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1552.88 | 1115.64 | -28% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | sustained peak memory MiB | 1601.44 | 1160.39 | -28% | Better |
| [waveform](operators/waveform-fe418118.md) | sustained peak memory MiB | 1612.35 | 1170.61 | -27% | Better |
| [waveform](operators/waveform-fe418118.md) | memory MiB | 1595.99 | 1164.20 | -27% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | memory MiB | 1491.63 | 1093.13 | -27% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1563.48 | 1146.13 | -27% | Better |
| [granular](operators/granular-5ec7f7c5.md) | sustained peak memory MiB | 1659.53 | 1234.19 | -26% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | sustained peak memory MiB | 1446.99 | 1085.50 | -25% | Better |
| [curves](operators/curves-8e8e9409.md) | sustained peak memory MiB | 1445.08 | 1090.88 | -25% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | sustained peak memory MiB | 1462.03 | 1104.28 | -24% | Better |
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1601.84 | 1226.11 | -23% | Better |
| [curves](operators/curves-8e8e9409.md) | memory MiB | 1392.81 | 1075.78 | -23% | Better |
| [crop](operators/crop-119f2ccc.md) | sustained peak memory MiB | 1412.89 | 1091.91 | -23% | Better |
| [video-laser](operators/video-laser-433d538c.md) | sustained peak memory MiB | 1611.69 | 1250.10 | -22% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | memory MiB | 1398.69 | 1090.97 | -22% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1373.33 | 1071.23 | -22% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | sustained peak memory MiB | 1509.31 | 1178.58 | -22% | Better |
| [contours](operators/contours-dd4e621f.md) | sustained peak memory MiB | 1619.10 | 1273.25 | -21% | Better |
| [crop](operators/crop-119f2ccc.md) | memory MiB | 1365.83 | 1082.67 | -21% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | memory MiB | 1448.81 | 1156.70 | -20% | Better |

#### 0.1.189

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [osc-in](operators/osc-in-67f38174.md) | sustained peak memory MiB | 751.50 | 1279.14 | +70% | Worse |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | sustained peak memory MiB | 900.17 | 1403.21 | +56% | Worse |
| [key-trigger](operators/key-trigger-4284e1a8.md) | sustained peak memory MiB | 814.30 | 1091.78 | +34% | Worse |
| [remap](operators/remap-9f96730c.md) | sustained peak memory MiB | 836.70 | 1107.05 | +32% | Worse |
| [text](operators/text-1e1d0f25.md) | sustained peak memory MiB | 1134.08 | 1497.03 | +32% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | sustained peak memory MiB | 1262.03 | 1626.33 | +29% | Worse |
| [wireframe](operators/wireframe-79f33869.md) | sustained peak memory MiB | 1224.31 | 1493.03 | +22% | Worse |
| [display](operators/display-5c6ce4ba.md) | sustained peak memory MiB | 1357.34 | 1654.33 | +22% | Worse |
| [vector-transform](operators/vector-transform-e23912ca.md) | sustained peak memory MiB | 1248.67 | 1518.03 | +22% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1464.83 | 1765.03 | +20% | Worse |

#### 0.1.186

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 28.01 | 82.81 | +196% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1270.64 | 1651.47 | +30% | Worse |
| [levels](operators/levels-1a9fd7d8.md) | CPU % | 49.96 | 29.96 | -40% | Better |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 43.00 | 32.26 | -25% | Better |

#### 0.1.185

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [video-input](operators/video-input-c2206e74.md) | CPU % | 45.03 | 32.91 | -27% | Better |

#### 0.1.183

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [contours](operators/contours-dd4e621f.md) | CPU % | 31.50 | 56.59 | +80% | Worse |
| [video-laser](operators/video-laser-433d538c.md) | CPU % | 38.55 | 60.27 | +56% | Worse |
| [granular](operators/granular-5ec7f7c5.md) | CPU % | 38.40 | 59.61 | +55% | Worse |
| [movie](operators/movie-624789dd.md) | CPU % | 73.57 | 113.52 | +54% | Worse |
| [vector-image](operators/vector-image-117aafee.md) | CPU % | 26.07 | 37.92 | +45% | Worse |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 85.75 | 20.32 | -76% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | memory MiB | 1196.94 | 647.81 | -46% | Better |
| [movie](operators/movie-624789dd.md) | memory MiB | 1335.50 | 992.28 | -26% | Better |
| [value](operators/value-a0b7821a.md) | memory MiB | 980.28 | 771.91 | -21% | Better |
| [vector-transform](operators/vector-transform-e23912ca.md) | memory MiB | 1422.24 | 1125.33 | -21% | Better |
| [video-input](operators/video-input-c2206e74.md) | memory MiB | 1465.06 | 1162.14 | -21% | Better |
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1463.85 | 1162.67 | -21% | Better |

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
| [audio-analysis](operators/audio-analysis-fd517261.md) | memory MiB | 1233.92 | 862.20 | -30% | Better |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | memory MiB | 1131.78 | 830.55 | -27% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 884.09 | 659.08 | -25% | Better |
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
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1561.78 | 1069.16 | -32% | Better |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1585.69 | 1137.66 | -28% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | memory MiB | 1543.33 | 1117.34 | -28% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 90.81 | 66.73 | -27% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1581.61 | 1167.58 | -26% | Better |
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1613.17 | 1230.20 | -24% | Better |
| [curves](operators/curves-8e8e9409.md) | memory MiB | 1427.73 | 1106.59 | -22% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1397.30 | 1088.59 | -22% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | memory MiB | 1430.84 | 1117.67 | -22% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | memory MiB | 1479.99 | 1177.89 | -20% | Better |

#### 0.1.170

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [osc-in](operators/osc-in-67f38174.md) | CPU % | 16.20 | 84.82 | +423% | Worse |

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
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 916.47 | 1179.11 | +29% | Worse |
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
| [vector-image](operators/vector-image-117aafee.md) | memory MiB | 1503.96 | 1171.10 | -22% | Better |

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

#### 0.1.153

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 69.07 | 92.47 | +34% | Worse |
| [movie](operators/movie-624789dd.md) | CPU % | 71.19 | 93.92 | +32% | Worse |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 34.67 | 7.75 | -78% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | CPU % | 72.42 | 44.19 | -39% | Better |
| [speech-to-text](operators/speech-to-text-e45d2968.md) | CPU % | 28.77 | 18.33 | -36% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 1265.87 | 816.94 | -35% | Better |
| [movie](operators/movie-624789dd.md) | memory MiB | 1497.66 | 1068.61 | -29% | Better |

#### 0.1.152

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [audio-input](operators/audio-input-e67419db.md) | CPU % | 43.65 | 60.72 | +39% | Worse |
| [audio-output](operators/audio-output-ac0c86e8.md) | CPU % | 67.90 | 86.46 | +27% | Worse |
| [media:picture](operators/media-picture-729c3588.md) | CPU % | 36.86 | 8.62 | -77% | Better |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 43.36 | 15.46 | -64% | Better |
| [media:picture](operators/media-picture-729c3588.md) | memory MiB | 1265.87 | 959.09 | -24% | Better |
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
| [shader](operators/shader-8d2155f4.md) | memory MiB | 1583.80 | 1013.33 | -36% | Better |
| [gaussian-blur](operators/gaussian-blur-800cee4c.md) | memory MiB | 1646.34 | 1064.52 | -35% | Better |
| [video-input](operators/video-input-c2206e74.md) | memory MiB | 1791.67 | 1169.27 | -35% | Better |
| [media:audio](operators/media-audio-b1ac70dd.md) | memory MiB | 1033.70 | 712.61 | -31% | Better |
| [curves](operators/curves-8e8e9409.md) | memory MiB | 1502.00 | 1036.16 | -31% | Better |
| [key-trigger](operators/key-trigger-4284e1a8.md) | memory MiB | 1004.00 | 701.36 | -30% | Better |
| [hue-saturation](operators/hue-saturation-a6c278f1.md) | memory MiB | 1476.05 | 1035.22 | -30% | Better |
| [table](operators/table-3eb9810d.md) | memory MiB | 987.36 | 693.38 | -30% | Better |
| [slit-scan](operators/slit-scan-79011bf9.md) | memory MiB | 1516.06 | 1064.91 | -30% | Better |
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1657.11 | 1166.72 | -30% | Better |
| [motion-blur](operators/motion-blur-e33abaaa.md) | memory MiB | 1562.14 | 1106.89 | -29% | Better |
| [video-laser](operators/video-laser-433d538c.md) | memory MiB | 1633.91 | 1161.02 | -29% | Better |
| [text](operators/text-1e1d0f25.md) | memory MiB | 1492.22 | 1060.99 | -29% | Better |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 1000.78 | 714.63 | -29% | Better |
| [texture-share](operators/texture-share-ed1acba9.md) | memory MiB | 1562.84 | 1123.83 | -28% | Better |
| [feedback](operators/feedback-92da1327.md) | memory MiB | 1506.98 | 1089.48 | -28% | Better |
| [contours](operators/contours-dd4e621f.md) | memory MiB | 1614.75 | 1173.31 | -27% | Better |
| [number-text](operators/number-text-37b8aae7.md) | memory MiB | 1029.34 | 754.63 | -27% | Better |
| [value](operators/value-a0b7821a.md) | memory MiB | 1011.25 | 742.69 | -27% | Better |
| [comparator](operators/comparator-f3ffe11e.md) | memory MiB | 1020.17 | 761.19 | -25% | Better |
| [osc-out](operators/osc-out-49a9e9e2.md) | memory MiB | 984.95 | 748.30 | -24% | Better |
| [audio-input](operators/audio-input-e67419db.md) | memory MiB | 1583.67 | 1206.17 | -24% | Better |
| [audio-output](operators/audio-output-ac0c86e8.md) | memory MiB | 1578.20 | 1205.58 | -24% | Better |
| [slow-motion](operators/slow-motion-05557280.md) | memory MiB | 1994.91 | 1545.05 | -23% | Better |
| [levels](operators/levels-1a9fd7d8.md) | memory MiB | 1510.16 | 1177.59 | -22% | Better |
| [video-laser](operators/video-laser-433d538c.md) | FPS | 48.97 | 58.97 | +20% | Better |

#### 0.1.148

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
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
| [value](operators/value-a0b7821a.md) | memory MiB | 1059.56 | 817.22 | -23% | Better |
| [prompt-shaper](operators/prompt-shaper-795265fe.md) | memory MiB | 1058.31 | 829.31 | -22% | Better |
| [number-text](operators/number-text-37b8aae7.md) | memory MiB | 1034.03 | 823.84 | -20% | Better |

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
| [video-laser](operators/video-laser-433d538c.md) | FPS | 47.98 | 35.95 | -25% | Worse |
| [laser-output](operators/laser-output-da33d1f1.md) | CPU % | 83.37 | 41.53 | -50% | Better |
| [contours](operators/contours-dd4e621f.md) | CPU % | 147.72 | 96.52 | -35% | Better |

#### 0.1.123

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | FPS | 51.97 | 37.85 | -27% | Worse |
| [text](operators/text-1e1d0f25.md) | memory MiB | 1179.64 | 1473.67 | +25% | Worse |
| [stream-diffusion](operators/stream-diffusion-91d1c375.md) | CPU % | 160.94 | 197.21 | +23% | Worse |
| [table](operators/table-3eb9810d.md) | memory MiB | 797.11 | 960.19 | +20% | Worse |

#### 0.1.118

| Operator | Measure | Usual | This release | Change | |
| --- | --- | ---: | ---: | ---: | --- |
| [value](operators/value-a0b7821a.md) | memory MiB | 835.06 | 1092.61 | +31% | Worse |
| [osc-in](operators/osc-in-67f38174.md) | memory MiB | 781.75 | 975.36 | +25% | Worse |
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
| [granular](operators/granular-5ec7f7c5.md) | memory MiB | 1624.39 | 1290.16 | -21% | Better |

## All reports

| Release | Platform | CPU | Operators | Results |
| --- | --- | --- | ---: | --- |
| [0.1.210](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.210-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 48 | [Report](reports/0.1.210/win32-x64.md) |
| [0.1.209](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.209) | darwin/arm64 | Apple M4 Pro | 48 | [Report](reports/0.1.209/darwin-arm64.md) |
| [0.1.208](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.208-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 48 | [Report](reports/0.1.208/win32-x64.md) |
| [0.1.207](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.207) | darwin/arm64 | Apple M4 Pro | 48 | [Report](reports/0.1.207/darwin-arm64.md) |
| [0.1.206](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.206-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 48 | [Report](reports/0.1.206/win32-x64.md) |
| [0.1.205](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.205) | darwin/arm64 | Apple M4 Pro | 48 | [Report](reports/0.1.205/darwin-arm64.md) |
| [0.1.204](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.204) | darwin/arm64 | Apple M4 Pro | 48 | [Report](reports/0.1.204/darwin-arm64.md) |
| [0.1.203](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.203-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 48 | [Report](reports/0.1.203/win32-x64.md) |
| [0.1.202](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.202) | darwin/arm64 | Apple M4 Pro | 48 | [Report](reports/0.1.202/darwin-arm64.md) |
| [0.1.201](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.201-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 48 | [Report](reports/0.1.201/win32-x64.md) |
| [0.1.200](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.200-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 44 | [Report](reports/0.1.200/win32-x64.md) |
| [0.1.199](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.199-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 44 | [Report](reports/0.1.199/win32-x64.md) |
| [0.1.198](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.198) | darwin/arm64 | Apple M4 Pro | 44 | [Report](reports/0.1.198/darwin-arm64.md) |
| [0.1.197](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.197) | darwin/arm64 | Apple M4 Pro | 44 | [Report](reports/0.1.197/darwin-arm64.md) |
| [0.1.196](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.196-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 44 | [Report](reports/0.1.196/win32-x64.md) |
| [0.1.195](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.195) | darwin/arm64 | Apple M4 Pro | 44 | [Report](reports/0.1.195/darwin-arm64.md) |
| [0.1.194](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.194-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 44 | [Report](reports/0.1.194/win32-x64.md) |
| [0.1.193](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.193-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 43 | [Report](reports/0.1.193/win32-x64.md) |
| [0.1.192](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.192-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 43 | [Report](reports/0.1.192/win32-x64.md) |
| [0.1.191](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.191) | darwin/arm64 | Apple M4 Pro | 43 | [Report](reports/0.1.191/darwin-arm64.md) |
| [0.1.190](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.190) | darwin/arm64 | Apple M4 Pro | 43 | [Report](reports/0.1.190/darwin-arm64.md) |
| [0.1.190](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.190-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 43 | [Report](reports/0.1.190/win32-x64.md) |
| [0.1.189](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.189) | darwin/arm64 | Apple M4 Pro | 43 | [Report](reports/0.1.189/darwin-arm64.md) |
| [0.1.187](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.187-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 43 | [Report](reports/0.1.187/win32-x64.md) |
| [0.1.186](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.186) | darwin/arm64 | Apple M4 Pro | 43 | [Report](reports/0.1.186/darwin-arm64.md) |
| [0.1.185](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.185) | darwin/arm64 | Apple M4 Pro | 43 | [Report](reports/0.1.185/darwin-arm64.md) |
| [0.1.184](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.184-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 43 | [Report](reports/0.1.184/win32-x64.md) |
| [0.1.183](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.183) | darwin/arm64 | Apple M4 Pro | 43 | [Report](reports/0.1.183/darwin-arm64.md) |
| [0.1.182](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.182-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 43 | [Report](reports/0.1.182/win32-x64.md) |
| [0.1.181](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.181) | darwin/arm64 | Apple M4 Pro | 42 | [Report](reports/0.1.181/darwin-arm64.md) |
| [0.1.180](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.180-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | [Report](reports/0.1.180/win32-x64.md) |
| [0.1.179](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.179) | darwin/arm64 | Apple M4 Pro | 42 | [Report](reports/0.1.179/darwin-arm64.md) |
| [0.1.178](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.178-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | [Report](reports/0.1.178/win32-x64.md) |
| [0.1.177](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.177) | darwin/arm64 | Apple M4 Pro | 42 | [Report](reports/0.1.177/darwin-arm64.md) |
| [0.1.176](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.176-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | [Report](reports/0.1.176/win32-x64.md) |
| [0.1.175](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.175) | darwin/arm64 | Apple M4 Pro | 42 | [Report](reports/0.1.175/darwin-arm64.md) |
| [0.1.174](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.174-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | [Report](reports/0.1.174/win32-x64.md) |
| [0.1.173](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.173-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 42 | [Report](reports/0.1.173/win32-x64.md) |
| [0.1.172](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.172) | darwin/arm64 | Apple M4 Pro | 42 | [Report](reports/0.1.172/darwin-arm64.md) |
| [0.1.171](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.171-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.171/win32-x64.md) |
| [0.1.170](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.170) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.170/darwin-arm64.md) |
| [0.1.169](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.169-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.169/win32-x64.md) |
| [0.1.168](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.168) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.168/darwin-arm64.md) |
| [0.1.167](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.167-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.167/win32-x64.md) |
| [0.1.166](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.166) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.166/darwin-arm64.md) |
| [0.1.165](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.165) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.165/darwin-arm64.md) |
| [0.1.164](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.164-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.164/win32-x64.md) |
| [0.1.163](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.163-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.163/win32-x64.md) |
| [0.1.162](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.162) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.162/darwin-arm64.md) |
| [0.1.161](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.161-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.161/win32-x64.md) |
| [0.1.160](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.160) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.160/darwin-arm64.md) |
| [0.1.159](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.159-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.159/win32-x64.md) |
| [0.1.158](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.158) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.158/darwin-arm64.md) |
| [0.1.157](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.157-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.157/win32-x64.md) |
| [0.1.156](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.156-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.156/win32-x64.md) |
| [0.1.155](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.155) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.155/darwin-arm64.md) |
| [0.1.154](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.154-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.154/win32-x64.md) |
| [0.1.153](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.153) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.153/darwin-arm64.md) |
| [0.1.152](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.152) | darwin/arm64 | Apple M4 Pro | 40 | [Report](reports/0.1.152/darwin-arm64.md) |
| [0.1.151](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.151-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 40 | [Report](reports/0.1.151/win32-x64.md) |
| [0.1.150](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.150) | darwin/arm64 | Apple M4 Pro | 41 | [Report](reports/0.1.150/darwin-arm64.md) |
| [0.1.150](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.150-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 41 | [Report](reports/0.1.150/win32-x64.md) |
| [0.1.148](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.148) | darwin/arm64 | Apple M4 Pro | 41 | [Report](reports/0.1.148/darwin-arm64.md) |
| [0.1.148](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.148-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 41 | [Report](reports/0.1.148/win32-x64.md) |
| [0.1.145](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.145) | darwin/arm64 | Apple M4 Pro | 35 | [Report](reports/0.1.145/darwin-arm64.md) |
| [0.1.145](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.145-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 35 | [Report](reports/0.1.145/win32-x64.md) |
| [0.1.144](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.144-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 35 | [Report](reports/0.1.144/win32-x64.md) |
| [0.1.143](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.143) | darwin/arm64 | Apple M4 Pro | 35 | [Report](reports/0.1.143/darwin-arm64.md) |
| [0.1.142](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.142) | darwin/arm64 | Apple M4 Pro | 35 | [Report](reports/0.1.142/darwin-arm64.md) |
| [0.1.141](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.141-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 35 | [Report](reports/0.1.141/win32-x64.md) |
| [0.1.139](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.139-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 35 | [Report](reports/0.1.139/win32-x64.md) |
| [0.1.137](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.137) | darwin/arm64 | Apple M4 Pro | 35 | [Report](reports/0.1.137/darwin-arm64.md) |
| [0.1.136](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.136-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | [Report](reports/0.1.136/win32-x64.md) |
| [0.1.135](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.135) | darwin/arm64 | Apple M4 Pro | 31 | [Report](reports/0.1.135/darwin-arm64.md) |
| [0.1.134](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.134-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | [Report](reports/0.1.134/win32-x64.md) |
| [0.1.133](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.133) | darwin/arm64 | Apple M4 Pro | 31 | [Report](reports/0.1.133/darwin-arm64.md) |
| [0.1.132](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.132-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | [Report](reports/0.1.132/win32-x64.md) |
| [0.1.131](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.131) | darwin/arm64 | Apple M4 Pro | 31 | [Report](reports/0.1.131/darwin-arm64.md) |
| [0.1.130](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.130-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | [Report](reports/0.1.130/win32-x64.md) |
| [0.1.129](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.129) | darwin/arm64 | Apple M4 Pro | 31 | [Report](reports/0.1.129/darwin-arm64.md) |
| [0.1.128](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.128-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 31 | [Report](reports/0.1.128/win32-x64.md) |
| [0.1.127](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.127) | darwin/arm64 | Apple M4 Pro | 31 | [Report](reports/0.1.127/darwin-arm64.md) |
| [0.1.125](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.125) | darwin/arm64 | Apple M4 Pro | 29 | [Report](reports/0.1.125/darwin-arm64.md) |
| [0.1.124](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.124-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 29 | [Report](reports/0.1.124/win32-x64.md) |
| [0.1.123](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.123) | darwin/arm64 | Apple M4 Pro | 29 | [Report](reports/0.1.123/darwin-arm64.md) |
| [0.1.121](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.121-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 29 | [Report](reports/0.1.121/win32-x64.md) |
| [0.1.118](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.118) | darwin/arm64 | Apple M4 Pro | 29 | [Report](reports/0.1.118/darwin-arm64.md) |
| [0.1.117](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.117-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 28 | [Report](reports/0.1.117/win32-x64.md) |
| [0.1.116](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.116) | darwin/arm64 | Apple M4 Pro | 28 | [Report](reports/0.1.116/darwin-arm64.md) |
| [0.1.115](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.115-windows) | win32/x64 | 13th Gen Intel(R) Core(TM) i7-13700H | 28 | [Report](reports/0.1.115/win32-x64.md) |
| [0.1.114](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.114) | darwin/arm64 | Apple M4 Pro | 28 | [Report](reports/0.1.114/darwin-arm64.md) |
| [0.1.110](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.110) | darwin/arm64 | Apple M4 Pro | 28 | [Report](reports/0.1.110/darwin-arm64.md) |
| [0.1.105](https://github.com/eighteight/kosmos-releases/releases/tag/v0.1.105) | darwin/arm64 | Apple M4 Pro | 28 | [Report](reports/0.1.105/darwin-arm64.md) |

## Operator history

- [audio-analysis](operators/audio-analysis-fd517261.md)
- [audio-input](operators/audio-input-e67419db.md)
- [audio-output](operators/audio-output-ac0c86e8.md)
- [clouds](operators/clouds-c1f578d0.md)
- [comparator](operators/comparator-f3ffe11e.md)
- [contours](operators/contours-dd4e621f.md)
- [crop](operators/crop-119f2ccc.md)
- [curves](operators/curves-8e8e9409.md)
- [date](operators/date-e9a1b694.md)
- [display](operators/display-5c6ce4ba.md)
- [feedback](operators/feedback-92da1327.md)
- [gaussian-blur](operators/gaussian-blur-800cee4c.md)
- [granular](operators/granular-5ec7f7c5.md)
- [hue-saturation](operators/hue-saturation-a6c278f1.md)
- [key-trigger](operators/key-trigger-4284e1a8.md)
- [laser-output](operators/laser-output-da33d1f1.md)
- [levels](operators/levels-1a9fd7d8.md)
- [location](operators/location-1d147ff5.md)
- [media:audio](operators/media-audio-b1ac70dd.md)
- [media:picture](operators/media-picture-729c3588.md)
- [model-player](operators/model-player-dcfac43a.md)
- [motion-blur](operators/motion-blur-e33abaaa.md)
- [movie](operators/movie-624789dd.md)
- [number-text](operators/number-text-37b8aae7.md)
- [ocean](operators/ocean-00152633.md)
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
- [trim-paths](operators/trim-paths-82826790.md)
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
