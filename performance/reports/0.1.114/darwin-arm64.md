# Kosmos 0.1.114: darwin/arm64 performance

Source commit: 1495c10da002e7b22658e6d66402c635f4cfd3f0

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.110. Performance decreases: 89 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.114/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 55.98 | — | 68.79 | 1488.03 | 1539.66 | Full operator | fps: 56.00 → 55.98 (-0.03%); memoryBytes: 1357790328.00 → 1560312712.00 (14.92%); peakMemoryBytes: 1396259912.00 → 1614445448.00 (15.63%) |
| media:picture | 58.95 | — | 38.74 | 1254.61 | 1335.78 | Full operator | fps: 58.95 → 58.95 (-0.01%); cpu: 38.53 → 38.74 (0.54%); memoryBytes: 1125268072.00 → 1315551584.00 (16.91%); peakMemoryBytes: 1243691552.00 → 1400666368.00 (12.62%) |
| media:audio | 57.94 | — | 69.77 | 998.66 | 1070.08 | Full operator | fps: 58.92 → 57.94 (-1.67%); cpu: 65.60 → 69.77 (6.36%) |
| shader | 27.97 | — | 166.34 | 1616.17 | 1752.91 | Full operator | fps: 28.99 → 27.97 (-3.50%); memoryBytes: 1572060928.00 → 1694678448.00 (7.80%); peakMemoryBytes: 1704607584.00 → 1838055072.00 (7.83%) |
| granular | 49.96 | — | 84.80 | 1664.33 | 1726.61 | Full operator | memoryBytes: 1703296744.00 → 1745174080.00 (2.46%); peakMemoryBytes: 1737457432.00 → 1810480704.00 (4.20%) |
| motion-blur | 49.95 | — | 85.10 | 1539.47 | 1573.45 | Full operator | fps: 49.95 → 49.95 (-0.01%); cpu: 84.56 → 85.10 (0.65%); memoryBytes: 1614134968.00 → 1614249464.00 (0.01%) |
| slow-motion | 49.93 | — | 93.08 | 2005.69 | 2063.25 | Full operator | fps: 49.97 → 49.93 (-0.09%); cpu: 85.45 → 93.08 (8.93%); peakMemoryBytes: 2157428432.00 → 2163473936.00 (0.28%) |
| video-input | 58.30 | 16.51 | 172.20 | 1630.56 | 1654.70 | Full operator | fps: 58.49 → 58.30 (-0.31%); memoryBytes: 1678082152.00 → 1709768496.00 (1.89%); captureFps: 30.08 → 16.51 (-45.11%) |
| audio-input | 57.80 | — | 41.90 | 1530.86 | 1600.19 | Full operator | fps: 58.92 → 57.80 (-1.91%); cpu: 37.85 → 41.90 (10.70%); memoryBytes: 1507934264.00 → 1605222096.00 (6.45%); peakMemoryBytes: 1607303224.00 → 1677917904.00 (4.39%) |
| audio-output | 55.98 | — | 57.32 | 1464.27 | 1543.94 | Full operator | fps: 58.88 → 55.98 (-4.93%); memoryBytes: 1327677496.00 → 1535393488.00 (15.65%); peakMemoryBytes: 1370013752.00 → 1618935504.00 (18.17%) |
| display | 53.95 | — | 59.33 | 1632.64 | 1660.89 | Full operator | fps: 56.99 → 53.95 (-5.33%); memoryBytes: 1444315216.00 → 1711947568.00 (18.53%); peakMemoryBytes: 1462255696.00 → 1741569864.00 (19.10%) |
| key-trigger | 55.93 | — | 13.42 | 1113.09 | 1330.17 | Full operator | fps: 57.97 → 55.93 (-3.51%); cpu: 7.65 → 13.42 (75.53%); memoryBytes: 761544688.00 → 1167163208.00 (53.26%); peakMemoryBytes: 1002635320.00 → 1394786120.00 (39.11%) |
| osc-in | 57.92 | — | 10.65 | 810.86 | 1031.05 | Full operator | fps: 57.96 → 57.92 (-0.07%); cpu: 5.78 → 10.65 (84.39%); memoryBytes: 743391216.00 → 850247352.00 (14.37%); peakMemoryBytes: 757268464.00 → 1081130680.00 (42.77%) |
| osc-out | 57.94 | — | 7.70 | 791.44 | 800.39 | Full operator | fps: 57.98 → 57.94 (-0.07%); memoryBytes: 752844784.00 → 829882016.00 (10.23%); peakMemoryBytes: 768098288.00 → 839270456.00 (9.27%) |
| table | 58.01 | — | 5.71 | 797.11 | 814.00 | Full operator | memoryBytes: 742129648.00 → 835829408.00 (12.63%); peakMemoryBytes: 761823216.00 → 853540512.00 (12.04%) |
| text | 50.96 | — | 116.44 | 1179.64 | 1278.28 | Full operator | fps: 52.94 → 50.96 (-3.73%); cpu: 113.43 → 116.44 (2.65%); memoryBytes: 1183531088.00 → 1236942472.00 (4.51%); peakMemoryBytes: 1281196088.00 → 1340374664.00 (4.62%) |
| value | 57.96 | — | 5.73 | 834.72 | 1070.33 | Full operator | fps: 57.98 → 57.96 (-0.02%); memoryBytes: 825458672.00 → 875265696.00 (6.03%); peakMemoryBytes: 1036271696.00 → 1122320080.00 (8.30%) |
| value-curve | 57.99 | — | 6.68 | 970.19 | 1170.86 | Full operator | cpu: 5.79 → 6.68 (15.27%); memoryBytes: 947290144.00 → 1017314976.00 (7.39%); peakMemoryBytes: 963264544.00 → 1227734688.00 (27.46%) |
| number-text | 57.99 | — | 5.73 | 851.58 | 876.41 | Full operator | cpu: 4.82 → 5.73 (18.87%); memoryBytes: 809402400.00 → 892944032.00 (10.32%); peakMemoryBytes: 824770592.00 → 918978208.00 (11.42%) |
| comparator | 57.94 | — | 5.72 | 856.66 | 871.09 | Full operator | fps: 57.97 → 57.94 (-0.06%); cpu: 4.82 → 5.72 (18.76%); memoryBytes: 810041400.00 → 898268832.00 (10.89%); peakMemoryBytes: 827523128.00 → 913407648.00 (10.38%) |
| waveform | 57.94 | — | 75.23 | 1217.89 | 1313.56 | Full operator | fps: 57.94 → 57.94 (-0.02%); cpu: 73.59 → 75.23 (2.23%); memoryBytes: 1182728272.00 → 1277050528.00 (7.97%); peakMemoryBytes: 1284620392.00 → 1377369760.00 (7.22%) |
| video-laser | 48.96 | — | 174.24 | 1463.73 | 1530.23 | Full operator | cpu: 162.23 → 174.24 (7.40%); memoryBytes: 1420951968.00 → 1534836624.00 (8.01%); peakMemoryBytes: 1479639456.00 → 1604567024.00 (8.44%) |
| contours | 47.01 | — | 152.96 | 1418.91 | 1451.33 | Full operator | fps: 48.95 → 47.01 (-3.97%); cpu: 147.72 → 152.96 (3.54%); memoryBytes: 1422475752.00 → 1487831048.00 (4.59%); peakMemoryBytes: 1503199696.00 → 1521828256.00 (1.24%) |
| laser-output | 56.33 | — | 88.73 | 1304.38 | 1412.16 | GPU preview; Helios unavailable | cpu: 83.37 → 88.73 (6.43%); memoryBytes: 1339753632.00 → 1367736616.00 (2.09%); peakMemoryBytes: 1432421128.00 → 1480753448.00 (3.37%) |
| text-in | 57.97 | — | 5.73 | 869.52 | 1085.50 | Full operator | cpu: 4.82 → 5.73 (19.02%); memoryBytes: 862683360.00 → 911753008.00 (5.69%); peakMemoryBytes: 1072382248.00 → 1138229088.00 (6.14%) |
| speech-to-text | 57.96 | — | 11.43 | 1338.88 | 1353.33 | Full operator | cpu: 8.67 → 11.43 (31.76%); memoryBytes: 1355171240.00 → 1403913232.00 (3.60%); peakMemoryBytes: 1369343400.00 → 1419068432.00 (3.63%) |
| prompt-shaper | 57.96 | — | 5.75 | 887.80 | 907.59 | Full operator | fps: 57.96 → 57.96 (-0.01%); memoryBytes: 889307336.00 → 930922312.00 (4.68%); peakMemoryBytes: 905756872.00 → 951680840.00 (5.07%) |
| stream-diffusion | 53.92 | — | 174.53 | 5571.35 | 5603.67 | Full operator | cpu: 160.94 → 174.53 (8.44%); memoryBytes: 5757553192.00 → 5841979392.00 (1.47%); peakMemoryBytes: 5775149560.00 → 5875878344.00 (1.74%) |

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
