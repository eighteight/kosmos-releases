# Kosmos 0.1.131: darwin/arm64 performance

Source commit: 9417cca595669e10b9ba8f939109117432b1bc1b

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.129. Performance decreases: 56 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.131/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.91 | — | 68.97 | 1493.31 | 1582.97 | Full operator | memoryBytes: 1564539880.00 → 1565850840.00 (0.08%); peakMemoryBytes: 1637825656.00 → 1659862232.00 (1.35%) |
| media:picture | 58.92 | — | 36.63 | 1233.03 | 1384.76 | Full operator | fps: 58.93 → 58.92 (-0.02%) |
| media:audio | 57.98 | — | 70.75 | 1105.03 | 1259.89 | Full operator | peakMemoryBytes: 1306017176.00 → 1321090600.00 (1.15%) |
| shader | 29.00 | — | 166.43 | 1514.08 | 1674.61 | Full operator | No decreases |
| granular | 49.96 | — | 81.69 | 1661.42 | 1697.87 | Full operator | cpu: 76.31 → 81.69 (7.05%); memoryBytes: 1741045336.00 → 1742126728.00 (0.06%); peakMemoryBytes: 1780022992.00 → 1780350672.00 (0.02%) |
| motion-blur | 50.88 | — | 79.77 | 1558.53 | 1588.55 | Full operator | cpu: 78.69 → 79.77 (1.37%) |
| slit-scan | 49.98 | — | 91.50 | 1532.80 | 1569.44 | Full operator | cpu: 81.66 → 91.50 (12.05%); memoryBytes: 1605729856.00 → 1607253664.00 (0.09%) |
| feedback | 49.99 | — | 82.59 | 1514.75 | 1580.36 | Full operator | peakMemoryBytes: 1641840216.00 → 1657126608.00 (0.93%) |
| slow-motion | 50.09 | — | 90.28 | 1956.25 | 2033.17 | Full operator | cpu: 84.82 → 90.28 (6.44%) |
| video-input | 57.99 | 30.08 | 203.81 | 1646.86 | 1703.22 | Full operator | cpu: 173.05 → 203.81 (17.78%); memoryBytes: 1694760800.00 → 1726857248.00 (1.89%); peakMemoryBytes: 1747615632.00 → 1785954336.00 (2.19%) |
| audio-input | 58.93 | — | 43.46 | 1513.78 | 1587.70 | Full operator | cpu: 41.63 → 43.46 (4.39%); peakMemoryBytes: 1651801904.00 → 1664827424.00 (0.79%) |
| audio-output | 57.97 | — | 56.24 | 1444.86 | 1512.44 | Full operator | cpu: 50.41 → 56.24 (11.56%) |
| display | 57.93 | — | 58.82 | 1572.33 | 1614.88 | Full operator | peakMemoryBytes: 1692041152.00 → 1693319200.00 (0.08%) |
| texture-share | 54.84 | — | 50.23 | 1545.86 | 1577.75 | Full operator | memoryBytes: 1587200032.00 → 1620951072.00 (2.13%); peakMemoryBytes: 1611431968.00 → 1654390864.00 (2.67%) |
| key-trigger | 55.98 | — | 15.27 | 959.78 | 1358.03 | Full operator | peakMemoryBytes: 1356070992.00 → 1423999080.00 (5.01%) |
| osc-in | 55.91 | — | 13.39 | 961.98 | 995.19 | Full operator | fps: 55.94 → 55.91 (-0.05%); peakMemoryBytes: 1028571000.00 → 1043529688.00 (1.45%) |
| osc-out | 55.92 | — | 7.67 | 951.39 | 997.52 | Full operator | fps: 55.92 → 55.92 (-0.01%); cpu: 7.66 → 7.67 (0.15%); memoryBytes: 993935200.00 → 997605312.00 (0.37%); peakMemoryBytes: 1034796896.00 → 1045970880.00 (1.08%) |
| table | 55.95 | — | 11.61 | 953.36 | 965.17 | Full operator | fps: 56.05 → 55.95 (-0.18%); cpu: 11.51 → 11.61 (0.87%); memoryBytes: 991641440.00 → 999669696.00 (0.81%) |
| text | 55.53 | — | 52.40 | 1441.73 | 1467.50 | Full operator | cpu: 50.50 → 52.40 (3.77%); memoryBytes: 1500200920.00 → 1511768024.00 (0.77%) |
| value | 55.94 | — | 12.43 | 966.00 | 1238.06 | Full operator | fps: 55.99 → 55.94 (-0.09%); cpu: 11.52 → 12.43 (7.91%); memoryBytes: 1005240208.00 → 1012924328.00 (0.76%) |
| value-curve | 58.03 | — | 14.25 | 1015.39 | 1026.59 | Full operator | memoryBytes: 1049378656.00 → 1064714152.00 (1.46%) |
| number-text | 58.00 | — | 14.27 | 977.77 | 1017.00 | Full operator | cpu: 13.46 → 14.27 (6.00%); memoryBytes: 1020510048.00 → 1025261480.00 (0.47%); peakMemoryBytes: 1047134048.00 → 1066401704.00 (1.84%) |
| comparator | 57.95 | — | 13.35 | 992.78 | 1024.17 | Full operator | memoryBytes: 1031503712.00 → 1041006504.00 (0.92%); peakMemoryBytes: 1061764960.00 → 1073921960.00 (1.14%) |
| waveform | 57.93 | — | 108.69 | 1577.05 | 1586.67 | Full operator | cpu: 106.80 → 108.69 (1.76%); memoryBytes: 1650688032.00 → 1653653560.00 (0.18%) |
| video-laser | 49.99 | — | 97.12 | 1666.94 | 1703.38 | Full operator | cpu: 95.31 → 97.12 (1.90%) |
| contours | 49.99 | — | 79.21 | 1640.61 | 1704.78 | Full operator | cpu: 77.56 → 79.21 (2.13%); peakMemoryBytes: 1775124752.00 → 1787593120.00 (0.70%) |
| laser-output | 57.95 | — | 38.62 | 1573.20 | 1630.39 | GPU preview; Helios unavailable | memoryBytes: 1629160152.00 → 1649623888.00 (1.26%); peakMemoryBytes: 1679180504.00 → 1709589376.00 (1.81%) |
| text-in | 57.97 | — | 12.46 | 1008.42 | 1185.23 | Full operator | No decreases |
| speech-to-text | 57.99 | — | 18.22 | 1479.72 | 1556.31 | Full operator | memoryBytes: 1547322624.00 → 1551598992.00 (0.28%); peakMemoryBytes: 1611384064.00 → 1631913360.00 (1.27%) |
| prompt-shaper | 57.97 | — | 13.50 | 1104.78 | 1140.02 | Full operator | memoryBytes: 1147813920.00 → 1158447304.00 (0.93%); peakMemoryBytes: 1187692576.00 → 1195393224.00 (0.65%) |
| stream-diffusion | 55.00 | — | 92.89 | 5644.55 | 5712.52 | Full operator | cpu: 91.09 → 92.89 (1.98%); memoryBytes: 5900781784.00 → 5918738816.00 (0.30%); peakMemoryBytes: 5946820872.00 → 5990009312.00 (0.73%) |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is separate. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 5 | 5 | GPU runtime |
| numbers-and-tables | passed | 2 | 2 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 2 | 2 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
