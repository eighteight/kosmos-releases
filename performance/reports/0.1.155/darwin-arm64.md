# Kosmos 0.1.155: darwin/arm64 performance

Source commit: fd26e6f33cc1862108257569e2354e36546f0e3e

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.153. Performance decreases: 138 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.155/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.76 | — | 71.07 | 1334.27 | 1403.91 | Full operator | fps: 58.94 → 58.76 (-0.30%); memoryBytes: 1120517936.00 → 1399078920.00 (24.86%); peakMemoryBytes: 1145143544.00 → 1472102432.00 (28.55%) |
| media:picture | 57.96 | — | 8.66 | 830.89 | 1209.75 | Full operator | cpu: 7.75 → 8.66 (11.74%); memoryBytes: 856620032.00 → 871251136.00 (1.71%); peakMemoryBytes: 1039809632.00 → 1268514104.00 (21.99%) |
| media:audio | 58.01 | — | 72.08 | 967.53 | 1028.45 | Full operator | cpu: 44.19 → 72.08 (63.10%); memoryBytes: 733315080.00 → 1014530296.00 (38.35%); peakMemoryBytes: 958857224.00 → 1078411512.00 (12.47%) |
| shader | 58.94 | — | 68.90 | 1382.47 | 1501.34 | Full operator | cpu: 46.11 → 68.90 (49.42%); memoryBytes: 1086111704.00 → 1449624064.00 (33.47%); peakMemoryBytes: 1127710824.00 → 1574273656.00 (39.60%) |
| granular | 58.94 | — | 66.29 | 1533.20 | 1606.61 | Full operator | cpu: 50.32 → 66.29 (31.74%); memoryBytes: 1235697648.00 → 1607680560.00 (30.10%); peakMemoryBytes: 1256489424.00 → 1684652544.00 (34.08%) |
| motion-blur | 59.93 | — | 119.36 | 1543.44 | 1631.16 | Full operator | cpu: 48.20 → 119.36 (147.63%); memoryBytes: 1155989512.00 → 1618412176.00 (40.00%); peakMemoryBytes: 1183989768.00 → 1710391952.00 (44.46%) |
| gaussian-blur | 58.96 | — | 63.91 | 1386.14 | 1454.74 | Full operator | cpu: 44.54 → 63.91 (43.49%); memoryBytes: 1109393440.00 → 1453474496.00 (31.02%); peakMemoryBytes: 1132675584.00 → 1525400256.00 (34.67%) |
| slit-scan | 58.97 | — | 63.52 | 1331.06 | 1403.78 | Full operator | cpu: 47.10 → 63.52 (34.86%); memoryBytes: 1101922384.00 → 1395720920.00 (26.66%); peakMemoryBytes: 1113047120.00 → 1471972056.00 (32.25%) |
| feedback | 58.98 | — | 64.30 | 1377.59 | 1471.67 | Full operator | cpu: 46.14 → 64.30 (39.34%); memoryBytes: 1134018664.00 → 1444512520.00 (27.38%); peakMemoryBytes: 1146945640.00 → 1543160584.00 (34.55%) |
| levels | 58.97 | — | 64.50 | 1374.52 | 1420.31 | Full operator | cpu: 56.26 → 64.50 (14.64%); memoryBytes: 1234124904.00 → 1441284896.00 (16.79%); peakMemoryBytes: 1259929704.00 → 1489306400.00 (18.21%) |
| curves | 58.96 | — | 65.38 | 1408.22 | 1466.09 | Full operator | cpu: 42.42 → 65.38 (54.13%); memoryBytes: 1113473152.00 → 1476625184.00 (32.61%); peakMemoryBytes: 1124696192.00 → 1537311520.00 (36.69%) |
| hue-saturation | 58.95 | — | 61.34 | 1352.75 | 1427.55 | Full operator | cpu: 43.10 → 61.34 (42.30%); memoryBytes: 1114079408.00 → 1418462008.00 (27.32%); peakMemoryBytes: 1135002256.00 → 1496892192.00 (31.88%) |
| slow-motion | 58.97 | — | 61.53 | 1864.64 | 1943.66 | Full operator | cpu: 47.42 → 61.53 (29.74%); memoryBytes: 1643102432.00 → 1955218280.00 (19.00%); peakMemoryBytes: 1660731616.00 → 2038072168.00 (22.72%) |
| video-input | 58.95 | 29.86 | 60.73 | 1506.99 | 1578.88 | Full operator | cpu: 54.16 → 60.73 (12.12%); memoryBytes: 1281688064.00 → 1580188832.00 (23.29%); peakMemoryBytes: 1292812800.00 → 1655571616.00 (28.06%); captureFps: 29.98 → 29.86 (-0.41%) |
| audio-input | 56.93 | — | 43.29 | 1359.05 | 1381.77 | Full operator | fps: 58.95 → 56.93 (-3.44%); memoryBytes: 1313456616.00 → 1425065120.00 (8.50%); peakMemoryBytes: 1318371816.00 → 1448887480.00 (9.90%) |
| audio-output | 56.97 | — | 60.31 | 1446.10 | 1469.75 | Full operator | memoryBytes: 1298416176.00 → 1516340528.00 (16.78%); peakMemoryBytes: 1332708104.00 → 1541145928.00 (15.64%) |
| display | 55.93 | — | 31.74 | 1558.58 | 1597.91 | Full operator | fps: 58.09 → 55.93 (-3.72%); memoryBytes: 1366196856.00 → 1634289064.00 (19.62%); peakMemoryBytes: 1380778616.00 → 1675527592.00 (21.35%) |
| texture-share | 55.93 | — | 23.91 | 1469.24 | 1535.28 | Full operator | fps: 58.87 → 55.93 (-4.99%); memoryBytes: 1216594576.00 → 1540605400.00 (26.63%); peakMemoryBytes: 1232126608.00 → 1609860568.00 (30.66%) |
| key-trigger | 55.89 | — | 16.19 | 947.05 | 1036.56 | Full operator | fps: 57.98 → 55.89 (-3.59%); cpu: 7.70 → 16.19 (110.36%); memoryBytes: 757727912.00 → 993052192.00 (31.06%); peakMemoryBytes: 860668584.00 → 1086916128.00 (26.29%) |
| osc-in | 55.85 | — | 16.18 | 952.10 | 966.74 | Full operator | fps: 57.93 → 55.85 (-3.59%); cpu: 6.74 → 16.18 (139.92%); memoryBytes: 766296768.00 → 998344248.00 (30.28%); peakMemoryBytes: 780616384.00 → 1013696056.00 (29.86%) |
| osc-out | 55.01 | — | 9.49 | 936.86 | 1042.94 | Full operator | fps: 57.95 → 55.01 (-5.08%); cpu: 7.69 → 9.49 (23.44%); memoryBytes: 781255432.00 → 982369872.00 (25.74%); peakMemoryBytes: 789152520.00 → 1093600848.00 (38.58%) |
| table | 55.94 | — | 13.45 | 909.91 | 929.47 | Full operator | fps: 57.99 → 55.94 (-3.53%); cpu: 4.82 → 13.45 (179.10%); memoryBytes: 778486560.00 → 954107496.00 (22.56%); peakMemoryBytes: 807633696.00 → 974620264.00 (20.68%) |
| text | 56.01 | — | 59.34 | 1425.99 | 1491.52 | Full operator | fps: 57.98 → 56.01 (-3.40%); cpu: 28.89 → 59.34 (105.43%); memoryBytes: 1176666960.00 → 1495254704.00 (27.08%); peakMemoryBytes: 1197671248.00 → 1563969200.00 (30.58%) |
| value | 55.93 | — | 12.41 | 935.20 | 1010.22 | Full operator | fps: 57.97 → 55.93 (-3.51%); cpu: 5.78 → 12.41 (114.82%); memoryBytes: 819544936.00 → 980633312.00 (19.66%); peakMemoryBytes: 903349096.00 → 1059292896.00 (17.26%) |
| value-curve | 55.91 | — | 14.34 | 1002.78 | 1079.95 | Full operator | fps: 57.95 → 55.91 (-3.52%); cpu: 6.74 → 14.34 (112.78%); memoryBytes: 960234368.00 → 1051494136.00 (9.50%); peakMemoryBytes: 995296128.00 → 1132414712.00 (13.78%) |
| number-text | 55.91 | — | 13.46 | 976.61 | 1075.11 | Full operator | fps: 57.96 → 55.91 (-3.55%); cpu: 5.78 → 13.46 (132.79%); memoryBytes: 835748808.00 → 1024050960.00 (22.53%); peakMemoryBytes: 865453000.00 → 1127335696.00 (30.26%) |
| comparator | 55.93 | — | 13.41 | 978.42 | 1056.56 | Full operator | fps: 57.94 → 55.93 (-3.47%); cpu: 5.77 → 13.41 (132.59%); memoryBytes: 838534112.00 → 1025951528.00 (22.35%); peakMemoryBytes: 864633824.00 → 1107887912.00 (28.13%) |
| waveform | 56.00 | — | 56.84 | 1313.50 | 1341.94 | Full operator | fps: 58.89 → 56.00 (-4.91%); memoryBytes: 1178043384.00 → 1377306432.00 (16.91%); peakMemoryBytes: 1195148280.00 → 1407125336.00 (17.74%) |
| audio-analysis | 55.96 | — | 30.61 | 1077.31 | 1167.41 | Full operator | fps: 57.99 → 55.96 (-3.50%); memoryBytes: 892896320.00 → 1129645984.00 (26.51%); peakMemoryBytes: 916456512.00 → 1224116128.00 (33.57%) |
| video-laser | 56.88 | — | 59.83 | 1396.49 | 1428.94 | Full operator | fps: 58.91 → 56.88 (-3.46%); memoryBytes: 1251296392.00 → 1464322072.00 (17.02%); peakMemoryBytes: 1275610248.00 → 1498351640.00 (17.46%) |
| contours | 56.92 | — | 63.34 | 1462.47 | 1545.81 | Full operator | fps: 58.90 → 56.92 (-3.37%); cpu: 51.90 → 63.34 (22.06%); memoryBytes: 1272972472.00 → 1533511728.00 (20.47%); peakMemoryBytes: 1292321976.00 → 1620903984.00 (25.43%) |
| vector-shapes | 56.02 | — | 49.85 | 1376.89 | 1447.44 | Full operator | fps: 58.96 → 56.02 (-4.99%); cpu: 31.69 → 49.85 (57.28%); memoryBytes: 1229014224.00 → 1443776728.00 (17.47%); peakMemoryBytes: 1239565520.00 → 1517750488.00 (22.44%) |
| model-player | 55.94 | — | 29.56 | 1412.44 | 1485.46 | Full operator | fps: 57.97 → 55.94 (-3.51%); cpu: 28.82 → 29.56 (2.60%); memoryBytes: 1258423528.00 → 1481050352.00 (17.69%); peakMemoryBytes: 1269941480.00 → 1557612784.00 (22.65%) |
| wireframe | 55.93 | — | 51.86 | 1416.38 | 1481.58 | Full operator | fps: 58.93 → 55.93 (-5.10%); cpu: 41.57 → 51.86 (24.74%); memoryBytes: 1258915048.00 → 1485179144.00 (17.97%); peakMemoryBytes: 1271858408.00 → 1553549576.00 (22.15%) |
| vector-transform | 55.96 | — | 45.07 | 1418.74 | 1505.21 | Full operator | fps: 57.99 → 55.96 (-3.50%); cpu: 16.34 → 45.07 (175.89%); memoryBytes: 1260897536.00 → 1487653152.00 (17.98%); peakMemoryBytes: 1285752064.00 → 1578322208.00 (22.75%) |
| vector-image | 55.95 | — | 58.88 | 1516.92 | 1603.56 | Full operator | fps: 58.95 → 55.95 (-5.08%); cpu: 32.80 → 58.88 (79.52%); memoryBytes: 1296467224.00 → 1590610232.00 (22.69%); peakMemoryBytes: 1310410008.00 → 1681459512.00 (28.32%) |
| laser-output | 55.99 | — | 43.77 | 1440.50 | 1556.16 | GPU preview; Helios unavailable | fps: 57.98 → 55.99 (-3.43%); cpu: 18.26 → 43.77 (139.77%); memoryBytes: 1272383248.00 → 1510476592.00 (18.71%); peakMemoryBytes: 1292470032.00 → 1631750960.00 (26.25%) |
| speech-to-text | 55.94 | — | 22.02 | 1775.93 | 1782.47 | Full operator | fps: 58.84 → 55.94 (-4.94%); cpu: 18.33 → 22.02 (20.09%); memoryBytes: 1646086696.00 → 1862192760.00 (13.13%); peakMemoryBytes: 1739557896.00 → 1869057656.00 (7.44%) |
| prompt-shaper | 55.92 | — | 17.12 | 1048.80 | 1165.36 | Full operator | fps: 57.80 → 55.92 (-3.26%); cpu: 5.77 → 17.12 (196.78%); memoryBytes: 861242744.00 → 1099745712.00 (27.69%); peakMemoryBytes: 969557368.00 → 1221970328.00 (26.03%) |
| stream-diffusion | 56.95 | — | 52.56 | 5417.32 | 5505.57 | Full operator | fps: 56.96 → 56.95 (-0.02%); memoryBytes: 5401808240.00 → 5680468632.00 (5.16%); peakMemoryBytes: 5432626544.00 → 5773005464.00 (6.27%) |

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
