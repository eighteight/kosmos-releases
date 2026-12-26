# Kosmos 0.1.162: darwin/arm64 performance

Source commit: c2c1b937ce59eb764a181b1c2b49c41546a2b0f6

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.160. Performance decreases: 129 (recorded automatically; they do not stop a release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.162/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.01 | — | 69.85 | 1324.20 | 1437.06 | Full operator | fps: 58.81 → 58.01 (-1.35%); memoryBytes: 1376698184.00 → 1388527528.00 (0.86%); peakMemoryBytes: 1465155376.00 → 1506869184.00 (2.85%) |
| media:picture | 57.95 | — | 9.51 | 854.06 | 1187.30 | Full operator | fps: 57.97 → 57.95 (-0.03%); cpu: 7.62 → 9.51 (24.91%); memoryBytes: 878476432.00 → 895548608.00 (1.94%) |
| media:audio | 57.98 | — | 70.60 | 1021.59 | 1056.41 | Full operator | memoryBytes: 1064567320.00 → 1071218720.00 (0.62%) |
| shader | 57.88 | — | 66.08 | 1360.98 | 1476.00 | Full operator | fps: 58.96 → 57.88 (-1.84%); memoryBytes: 1412252136.00 → 1427095968.00 (1.05%) |
| granular | 55.99 | — | 62.98 | 1514.53 | 1587.58 | Full operator | fps: 58.94 → 55.99 (-5.00%); memoryBytes: 1583088080.00 → 1588101488.00 (0.32%); peakMemoryBytes: 1652048336.00 → 1664696688.00 (0.77%) |
| motion-blur | 57.03 | — | 101.51 | 1529.23 | 1596.70 | Full operator | fps: 59.97 → 57.03 (-4.90%); cpu: 100.80 → 101.51 (0.70%); memoryBytes: 1584726552.00 → 1603518904.00 (1.19%); peakMemoryBytes: 1657324032.00 → 1674265016.00 (1.02%) |
| gaussian-blur | 55.99 | — | 59.22 | 1411.81 | 1497.95 | Full operator | fps: 58.92 → 55.99 (-4.97%); memoryBytes: 1472447000.00 → 1480393192.00 (0.54%); peakMemoryBytes: 1512718872.00 → 1570718184.00 (3.83%) |
| slit-scan | 56.00 | — | 60.36 | 1356.42 | 1447.98 | Full operator | fps: 58.95 → 56.00 (-5.00%); memoryBytes: 1393558064.00 → 1422311960.00 (2.06%); peakMemoryBytes: 1449181744.00 → 1518322200.00 (4.77%) |
| feedback | 55.96 | — | 61.89 | 1392.09 | 1463.77 | Full operator | fps: 58.88 → 55.96 (-4.97%); memoryBytes: 1457668704.00 → 1459716704.00 (0.14%); peakMemoryBytes: 1529070176.00 → 1534870112.00 (0.38%) |
| levels | 56.03 | — | 61.37 | 1378.22 | 1466.17 | Full operator | fps: 58.95 → 56.03 (-4.96%); memoryBytes: 1396163168.00 → 1445167712.00 (3.51%); peakMemoryBytes: 1487929952.00 → 1537393248.00 (3.32%) |
| curves | 56.04 | — | 63.11 | 1392.80 | 1476.44 | Full operator | fps: 58.96 → 56.04 (-4.96%); memoryBytes: 1440612984.00 → 1460453984.00 (1.38%); peakMemoryBytes: 1480245880.00 → 1548157536.00 (4.59%) |
| hue-saturation | 55.92 | — | 61.92 | 1318.39 | 1399.80 | Full operator | fps: 57.98 → 55.92 (-3.57%) |
| slow-motion | 55.98 | — | 60.87 | 1888.14 | 1959.02 | Full operator | fps: 56.03 → 55.98 (-0.09%); memoryBytes: 1968030472.00 → 1979859720.00 (0.60%) |
| video-input | 55.95 | 29.77 | 62.82 | 1548.70 | 1587.06 | Full operator | fps: 57.00 → 55.95 (-1.84%); cpu: 61.43 → 62.82 (2.26%); memoryBytes: 1601324048.00 → 1623933944.00 (1.41%); captureFps: 29.85 → 29.77 (-0.24%) |
| audio-input | 55.95 | — | 41.47 | 1394.49 | 1410.14 | Full operator | fps: 58.94 → 55.95 (-5.06%); memoryBytes: 1452885008.00 → 1462223864.00 (0.64%); peakMemoryBytes: 1459176464.00 → 1478640656.00 (1.33%) |
| audio-output | 56.97 | — | 58.17 | 1446.24 | 1465.34 | Full operator | fps: 58.97 → 56.97 (-3.40%); cpu: 57.49 → 58.17 (1.17%); memoryBytes: 1494352984.00 → 1516487744.00 (1.48%); peakMemoryBytes: 1535951984.00 → 1536525376.00 (0.04%) |
| display | 55.91 | — | 31.75 | 1524.05 | 1583.45 | Full operator | fps: 58.89 → 55.91 (-5.06%); memoryBytes: 1589265640.00 → 1598080232.00 (0.55%) |
| texture-share | 55.98 | — | 27.93 | 1380.55 | 1508.45 | Full operator | fps: 57.99 → 55.98 (-3.48%); cpu: 22.91 → 27.93 (21.94%); peakMemoryBytes: 1579697504.00 → 1581729072.00 (0.13%) |
| key-trigger | 55.92 | — | 15.23 | 903.89 | 938.49 | Full operator | fps: 57.96 → 55.92 (-3.52%); cpu: 13.43 → 15.23 (13.36%); memoryBytes: 937559416.00 → 947799848.00 (1.09%) |
| osc-in | 55.90 | — | 16.20 | 916.47 | 939.70 | Full operator | fps: 57.99 → 55.90 (-3.60%); cpu: 15.29 → 16.20 (6.01%); memoryBytes: 956401040.00 → 960988512.00 (0.48%); peakMemoryBytes: 974521744.00 → 985351520.00 (1.11%) |
| osc-out | 55.89 | — | 9.50 | 914.94 | 948.95 | Full operator | fps: 57.93 → 55.89 (-3.53%); cpu: 8.59 → 9.50 (10.66%); memoryBytes: 951485864.00 → 959382904.00 (0.83%); peakMemoryBytes: 969950632.00 → 995050872.00 (2.59%) |
| table | 55.98 | — | 13.35 | 925.31 | 934.52 | Full operator | fps: 58.90 → 55.98 (-4.96%); cpu: 11.48 → 13.35 (16.30%); memoryBytes: 950240704.00 → 970261904.00 (2.11%); peakMemoryBytes: 971032000.00 → 979912080.00 (0.91%) |
| text | 55.94 | — | 62.93 | 1437.85 | 1508.27 | Full operator | fps: 58.01 → 55.94 (-3.56%); cpu: 61.61 → 62.93 (2.15%); memoryBytes: 1495238152.00 → 1507689944.00 (0.83%); peakMemoryBytes: 1574389280.00 → 1581532632.00 (0.45%) |
| value | 55.99 | — | 13.31 | 951.66 | 1019.47 | Full operator | fps: 58.79 → 55.99 (-4.77%); memoryBytes: 991102496.00 → 997885424.00 (0.68%); peakMemoryBytes: 1051592248.00 → 1068991984.00 (1.65%) |
| value-curve | 55.94 | — | 15.28 | 1018.10 | 1110.89 | Full operator | fps: 58.01 → 55.94 (-3.57%); cpu: 14.34 → 15.28 (6.53%); memoryBytes: 1051493968.00 → 1067550192.00 (1.53%); peakMemoryBytes: 1135609424.00 → 1164854768.00 (2.58%) |
| number-text | 55.89 | — | 15.38 | 988.31 | 1005.58 | Full operator | fps: 57.96 → 55.89 (-3.58%); cpu: 14.33 → 15.38 (7.35%); memoryBytes: 1021658728.00 → 1036322312.00 (1.44%); peakMemoryBytes: 1032193640.00 → 1054426632.00 (2.15%) |
| comparator | 55.92 | — | 15.45 | 990.94 | 1007.50 | Full operator | fps: 58.01 → 55.92 (-3.60%); cpu: 13.37 → 15.45 (15.56%); memoryBytes: 1024378496.00 → 1039074848.00 (1.43%); peakMemoryBytes: 1039615952.00 → 1056441888.00 (1.62%) |
| waveform | 55.92 | — | 52.99 | 1350.78 | 1405.94 | Full operator | fps: 58.89 → 55.92 (-5.05%); cpu: 50.26 → 52.99 (5.43%); memoryBytes: 1397425840.00 → 1416398440.00 (1.36%); peakMemoryBytes: 1442399944.00 → 1474233984.00 (2.21%) |
| audio-analysis | 55.89 | — | 28.54 | 1100.27 | 1118.72 | Full operator | fps: 57.97 → 55.89 (-3.58%); cpu: 26.89 → 28.54 (6.14%); memoryBytes: 1125975824.00 → 1153713840.00 (2.46%); peakMemoryBytes: 1145259792.00 → 1173063344.00 (2.43%) |
| video-laser | 55.95 | — | 44.24 | 1447.83 | 1553.97 | Full operator | fps: 58.92 → 55.95 (-5.04%); cpu: 42.57 → 44.24 (3.92%); peakMemoryBytes: 1583581136.00 → 1629456216.00 (2.90%) |
| contours | 55.94 | — | 62.99 | 1497.67 | 1574.95 | Full operator | fps: 58.95 → 55.94 (-5.10%); cpu: 55.02 → 62.99 (14.50%); memoryBytes: 1550370768.00 → 1570424712.00 (1.29%); peakMemoryBytes: 1641269200.00 → 1651459976.00 (0.62%) |
| vector-shapes | 56.02 | — | 47.13 | 1385.67 | 1456.88 | Full operator | fps: 58.95 → 56.02 (-4.98%); cpu: 44.04 → 47.13 (7.01%); memoryBytes: 1447512160.00 → 1452984392.00 (0.38%) |
| model-player | 55.90 | — | 27.93 | 1445.42 | 1476.30 | Full operator | fps: 58.00 → 55.90 (-3.61%); memoryBytes: 1499859088.00 → 1515636832.00 (1.05%); peakMemoryBytes: 1542375568.00 → 1548011616.00 (0.37%) |
| wireframe | 55.93 | — | 50.46 | 1406.46 | 1456.69 | Full operator | fps: 57.98 → 55.93 (-3.54%); cpu: 50.00 → 50.46 (0.93%); memoryBytes: 1438959784.00 → 1474775136.00 (2.49%) |
| vector-transform | 55.96 | — | 41.95 | 1453.86 | 1488.99 | Full operator | fps: 57.98 → 55.96 (-3.48%); memoryBytes: 1499400408.00 → 1524484216.00 (1.67%); peakMemoryBytes: 1561037016.00 → 1561315448.00 (0.02%) |
| vector-image | 55.86 | — | 62.53 | 1541.80 | 1679.88 | Full operator | fps: 57.99 → 55.86 (-3.68%); cpu: 61.15 → 62.53 (2.25%); memoryBytes: 1577011440.00 → 1616693416.00 (2.52%); peakMemoryBytes: 1640777968.00 → 1761478824.00 (7.36%) |
| laser-output | 55.95 | — | 42.80 | 1452.50 | 1563.46 | GPU preview; Helios unavailable | fps: 57.96 → 55.95 (-3.47%); cpu: 40.25 → 42.80 (6.32%); memoryBytes: 1501760208.00 → 1523059336.00 (1.42%); peakMemoryBytes: 1572834000.00 → 1639402120.00 (4.23%) |
| speech-to-text | 55.94 | — | 23.84 | 1819.05 | 1825.22 | Full operator | fps: 55.97 → 55.94 (-0.05%); cpu: 21.01 → 23.84 (13.47%); memoryBytes: 1865829888.00 → 1907412384.00 (2.23%); peakMemoryBytes: 1872317952.00 → 1913884064.00 (2.22%) |
| prompt-shaper | 55.94 | — | 16.18 | 1076.44 | 1200.66 | Full operator | memoryBytes: 1106823432.00 → 1128728840.00 (1.98%); peakMemoryBytes: 1243384096.00 → 1258981640.00 (1.25%) |
| stream-diffusion | 56.93 | — | 50.32 | 5435.07 | 5536.22 | Full operator | fps: 58.96 → 56.93 (-3.44%); cpu: 42.80 → 50.32 (17.56%); memoryBytes: 5415244176.00 → 5699080664.00 (5.24%); peakMemoryBytes: 5513565040.00 → 5805150680.00 (5.29%) |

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
