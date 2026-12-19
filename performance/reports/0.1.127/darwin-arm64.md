# Kosmos 0.1.127: darwin/arm64 performance

Source commit: 8284405054afa0d16222233ca8a33bed404326de

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.2.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.125. Performance decreases: 23 (explicitly accepted for this release).

![Each operator's FPS, CPU and peak memory](../../charts/reports/0.1.127/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Peak MiB | Coverage | Change |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.00 | — | 73.82 | 1476.01 | 1591.25 | Full operator | cpu: 72.81 → 73.82 (1.39%); peakMemoryBytes: 1621441488.00 → 1668545632.00 (2.91%) |
| media:picture | 58.87 | — | 38.59 | 1246.12 | 1348.08 | Full operator | No decreases |
| media:audio | 57.92 | — | 45.05 | 899.78 | 1010.22 | Full operator | No decreases |
| shader | 28.55 | — | 166.80 | 1474.50 | 1613.98 | Full operator | No decreases |
| granular | 49.95 | — | 89.22 | 1594.89 | 1638.80 | Full operator | cpu: 88.83 → 89.22 (0.44%) |
| motion-blur | 49.91 | — | 88.15 | 1507.33 | 1555.67 | Full operator | cpu: 86.31 → 88.15 (2.13%) |
| slit-scan | 49.99 | — | 81.16 | 1516.20 | 1578.27 | Full operator | New — no baseline |
| feedback | 49.97 | — | 79.33 | 1501.02 | 1543.64 | Full operator | New — no baseline |
| slow-motion | 50.92 | — | 83.53 | 1984.42 | 2031.37 | Full operator | No decreases |
| video-input | 57.97 | 30.01 | 195.17 | 1604.05 | 1663.59 | Full operator | cpu: 195.01 → 195.17 (0.08%); memoryBytes: 1675493192.00 → 1681964944.00 (0.39%); peakMemoryBytes: 1716141896.00 → 1744404416.00 (1.65%) |
| audio-input | 57.99 | — | 38.63 | 1518.28 | 1557.75 | Full operator | memoryBytes: 1564049128.00 → 1592033312.00 (1.79%); peakMemoryBytes: 1589083880.00 → 1633419296.00 (2.79%) |
| audio-output | 57.98 | — | 58.11 | 1430.42 | 1486.30 | Full operator | cpu: 50.51 → 58.11 (15.04%) |
| display | 56.94 | — | 63.20 | 1586.22 | 1626.78 | Full operator | cpu: 56.16 → 63.20 (12.54%) |
| texture-share | 56.26 | — | 53.36 | 1490.89 | 1529.56 | Full operator | cpu: 49.67 → 53.36 (7.41%) |
| key-trigger | 57.96 | — | 16.35 | 931.08 | 1313.88 | Full operator | cpu: 14.33 → 16.35 (14.06%) |
| osc-in | 57.95 | — | 15.32 | 949.98 | 957.27 | Full operator | cpu: 13.42 → 15.32 (14.13%); memoryBytes: 975896320.00 → 996130728.00 (2.07%) |
| osc-out | 57.95 | — | 10.53 | 928.05 | 992.52 | Full operator | cpu: 8.56 → 10.53 (22.99%); memoryBytes: 963100416.00 → 973127568.00 (1.04%); peakMemoryBytes: 980303616.00 → 1040727928.00 (6.16%) |
| table | 57.95 | — | 6.67 | 763.23 | 788.09 | Full operator | No decreases |
| text | 50.97 | — | 124.93 | 1184.44 | 1271.95 | Full operator | fps: 54.92 → 50.97 (-7.19%); cpu: 52.31 → 124.93 (138.83%) |
| value | 57.94 | — | 6.67 | 836.77 | 1074.58 | Full operator | No decreases |
| value-curve | 57.94 | — | 8.58 | 961.48 | 978.37 | Full operator | No decreases |
| number-text | 57.97 | — | 6.70 | 836.95 | 848.95 | Full operator | No decreases |
| comparator | 57.94 | — | 7.69 | 850.19 | 1149.75 | Full operator | peakMemoryBytes: 1093189352.00 → 1205600144.00 (10.28%) |
| waveform | 57.98 | — | 112.60 | 1465.47 | 1516.16 | Full operator | No decreases |
| video-laser | 49.00 | — | 99.15 | 1579.77 | 1635.50 | Full operator | No decreases |
| contours | 50.91 | — | 80.60 | 1570.02 | 1603.06 | Full operator | No decreases |
| laser-output | 57.95 | — | 39.92 | 1486.25 | 1539.59 | GPU preview; Helios unavailable | No decreases |
| text-in | 58.00 | — | 11.56 | 1015.64 | 1241.44 | Full operator | memoryBytes: 1042235448.00 → 1064976584.00 (2.18%) |
| speech-to-text | 57.95 | — | 13.31 | 1305.28 | 1522.58 | Full operator | No decreases |
| prompt-shaper | 57.95 | — | 6.67 | 836.00 | 858.92 | Full operator | No decreases |
| stream-diffusion | 51.87 | — | 169.98 | 5492.06 | 5577.64 | Full operator | cpu: 158.75 → 169.98 (7.08%) |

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
