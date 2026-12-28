# Kosmos 0.1.137: darwin/arm64 performance

Source commit: c19fd1c452747dd0128f647d4f8a5625ad90190b

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Baseline reset: not compared with 0.1.135, which was measured in another environment; this release is the new baseline.

Overall medians across 35 operators: FPS 57.75, CPU 60.28%, memory 1509.81 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.137/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 56.84 | — | 68.68 | 1493.09 | — | Full operator | Baseline reset — not compared |
| media:picture | 58.92 | — | 38.71 | 1283.42 | — | Full operator | Baseline reset — not compared |
| media:audio | 57.94 | — | 68.76 | 1003.39 | — | Full operator | Baseline reset — not compared |
| shader | 28.95 | — | 169.98 | 1583.80 | — | Full operator | Baseline reset — not compared |
| granular | 49.99 | — | 86.57 | 1657.11 | — | Full operator | Baseline reset — not compared |
| motion-blur | 50.95 | — | 87.97 | 1567.75 | — | Full operator | Baseline reset — not compared |
| gaussian-blur | 49.97 | — | 83.05 | 1517.61 | — | Full operator | Baseline reset — not compared |
| slit-scan | 49.94 | — | 81.16 | 1505.95 | — | Full operator | Baseline reset — not compared |
| feedback | 49.96 | — | 83.10 | 1543.98 | — | Full operator | Baseline reset — not compared |
| levels | 50.93 | — | 81.19 | 1509.81 | — | Full operator | Baseline reset — not compared |
| curves | 50.02 | — | 80.72 | 1523.98 | — | Full operator | Baseline reset — not compared |
| hue-saturation | 50.00 | — | 81.16 | 1476.05 | — | Full operator | Baseline reset — not compared |
| slow-motion | 49.98 | — | 84.99 | 1994.91 | — | Full operator | Baseline reset — not compared |
| video-input | 57.93 | 30.24 | 197.39 | 1639.38 | — | Full operator | Baseline reset — not compared |
| audio-input | 58.00 | — | 41.85 | 1531.56 | — | Full operator | Baseline reset — not compared |
| audio-output | 58.95 | — | 57.60 | 1469.95 | — | Full operator | Baseline reset — not compared |
| display | 57.75 | — | 60.28 | 1623.59 | — | Full operator | Baseline reset — not compared |
| texture-share | 56.92 | — | 52.71 | 1562.84 | — | Full operator | Baseline reset — not compared |
| key-trigger | 58.02 | — | 15.51 | 982.94 | — | Full operator | Baseline reset — not compared |
| osc-in | 58.00 | — | 14.56 | 1001.16 | — | Full operator | Baseline reset — not compared |
| osc-out | 57.98 | — | 9.59 | 974.02 | — | Full operator | Baseline reset — not compared |
| table | 57.99 | — | 12.50 | 984.48 | — | Full operator | Baseline reset — not compared |
| text | 56.97 | — | 49.39 | 1477.42 | — | Full operator | Baseline reset — not compared |
| value | 57.97 | — | 14.48 | 1011.25 | — | Full operator | Baseline reset — not compared |
| value-curve | 57.97 | — | 14.52 | 1116.17 | — | Full operator | Baseline reset — not compared |
| number-text | 57.95 | — | 14.49 | 1034.03 | — | Full operator | Baseline reset — not compared |
| comparator | 57.99 | — | 14.50 | 1020.17 | — | Full operator | Baseline reset — not compared |
| waveform | 57.97 | — | 107.46 | 1618.20 | — | Full operator | Baseline reset — not compared |
| video-laser | 49.98 | — | 95.81 | 1705.81 | — | Full operator | Baseline reset — not compared |
| contours | 50.63 | — | 78.24 | 1685.34 | — | Full operator | Baseline reset — not compared |
| laser-output | 57.97 | — | 38.96 | 1616.83 | — | GPU preview; Helios unavailable | Baseline reset — not compared |
| text-in | 57.98 | — | 13.50 | 1027.81 | — | Full operator | Baseline reset — not compared |
| speech-to-text | 58.00 | — | 18.36 | 1521.86 | — | Full operator | Baseline reset — not compared |
| prompt-shaper | 55.90 | — | 14.56 | 1058.31 | — | Full operator | Baseline reset — not compared |
| stream-diffusion | 53.95 | — | 92.26 | 5682.03 | — | Full operator | Baseline reset — not compared |

¹ CPU 100% means one busy core. Memory is application-process-group physical footprint. FPS counts display draws or completed beat evaluations; camera capture FPS is informational and is not compared. Sustained peak memory is the second-highest of the one-second memory samples, so a single transient sample is not treated as a peak. Measurements from different hardware/workloads are not directly comparable.

## Example shows

| Example | Result | Beats | Completed handovers | Hardware coverage |
| --- | --- | ---: | ---: | --- |
| rocket-science | passed | 4 | 4 | GPU runtime |
| after-reich | passed | 13 | 13 | OSC sent; phone hardware unavailable |
| media-handovers | passed | 3 | 3 | GPU runtime |
| time-laboratory | passed | 9 | 9 | GPU runtime |
| numbers-and-tables | passed | 2 | 2 | GPU runtime |
| osc-loopback | passed | 1 | 0 | GPU runtime |
| lines-and-lasers | passed | 2 | 2 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
