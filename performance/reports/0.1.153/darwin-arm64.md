# Kosmos 0.1.153: darwin/arm64 performance

Source commit: 6586e4e2635c3015d9f5659972eeeb403765e0f8

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.152.

Overall medians across 40 operators: FPS 58.06, CPU 41.99%, memory 1112.30 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.153/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.94 | — | 93.92 | 1068.61 | — | Full operator | CPU %: 71.19 → 93.92 (31.93%) |
| media:picture | 57.96 | — | 7.75 | 816.94 | — | Full operator | FPS: 57.99 → 57.96 (-0.05%) |
| media:audio | 57.98 | — | 44.19 | 699.34 | — | Full operator | FPS: 57.99 → 57.98 (-0.02%) |
| shader | 58.91 | — | 46.11 | 1035.80 | — | Full operator | FPS: 58.96 → 58.91 (-0.10%) |
| granular | 58.92 | — | 50.32 | 1178.45 | — | Full operator | FPS: 58.94 → 58.92 (-0.03%) |
| motion-blur | 58.95 | — | 48.20 | 1102.44 | — | Full operator | FPS: 59.97 → 58.95 (-1.70%) |
| gaussian-blur | 58.03 | — | 44.54 | 1058.00 | — | Full operator | FPS: 58.92 → 58.03 (-1.51%) |
| slit-scan | 58.92 | — | 47.10 | 1050.88 | — | Full operator | FPS: 58.93 → 58.92 (-0.01%) |
| feedback | 58.84 | — | 46.14 | 1081.48 | — | Full operator | FPS: 58.89 → 58.84 (-0.09%) |
| levels | 58.92 | — | 56.26 | 1176.95 | — | Full operator | FPS: 58.95 → 58.92 (-0.06%) |
| curves | 58.87 | — | 42.42 | 1061.89 | — | Full operator | FPS: 58.96 → 58.87 (-0.16%) |
| hue-saturation | 58.02 | — | 43.10 | 1062.47 | — | Full operator | CPU %: 43.01 → 43.10 (0.22%) |
| slow-motion | 58.94 | — | 47.42 | 1566.98 | — | Full operator | CPU %: 43.98 → 47.42 (7.82%) |
| video-input | 58.87 | 29.98 | 54.16 | 1222.31 | — | Full operator | CPU %: 48.87 → 54.16 (10.82%) |
| audio-input | 58.95 | — | 58.81 | 1252.61 | — | Full operator | No measured decrease |
| audio-output | 56.96 | — | 92.47 | 1238.27 | — | Full operator | FPS: 56.97 → 56.96 (-0.01%); CPU %: 86.46 → 92.47 (6.96%) |
| display | 58.09 | — | 57.65 | 1302.91 | — | Full operator | No measured decrease |
| texture-share | 58.87 | — | 26.04 | 1160.24 | — | Full operator | FPS: 58.89 → 58.87 (-0.03%) |
| key-trigger | 57.98 | — | 7.70 | 722.63 | — | Full operator | FPS: 57.99 → 57.98 (-0.02%); CPU %: 7.68 → 7.70 (0.20%) |
| osc-in | 57.93 | — | 6.74 | 730.80 | — | Full operator | FPS: 57.96 → 57.93 (-0.04%); CPU %: 6.71 → 6.74 (0.41%) |
| osc-out | 57.95 | — | 7.69 | 745.06 | — | Full operator | FPS: 57.95 → 57.95 (-0.00%) |
| table | 57.99 | — | 4.82 | 742.42 | — | Full operator | FPS: 58.90 → 57.99 (-1.55%); CPU %: 4.80 → 4.82 (0.39%) |
| text | 57.98 | — | 28.89 | 1122.16 | — | Full operator | FPS: 58.01 → 57.98 (-0.06%) |
| value | 57.97 | — | 5.78 | 781.58 | — | Full operator | FPS: 58.84 → 57.97 (-1.48%); CPU %: 4.80 → 5.78 (20.48%) |
| value-curve | 57.95 | — | 6.74 | 915.75 | — | Full operator | FPS: 58.03 → 57.95 (-0.14%) |
| number-text | 57.96 | — | 5.78 | 797.03 | — | Full operator | FPS: 57.97 → 57.96 (-0.01%); CPU %: 5.75 → 5.78 (0.60%) |
| comparator | 57.94 | — | 5.77 | 799.69 | — | Full operator | FPS: 58.78 → 57.94 (-1.44%); CPU %: 5.75 → 5.77 (0.28%) |
| waveform | 58.89 | — | 60.98 | 1123.47 | — | Full operator | FPS: 58.90 → 58.89 (-0.02%) |
| audio-analysis | 57.99 | — | 34.63 | 851.53 | — | Full operator | FPS: 58.91 → 57.99 (-1.58%) |
| video-laser | 58.91 | — | 62.99 | 1193.33 | — | Full operator | No measured decrease |
| contours | 58.90 | — | 51.90 | 1214.00 | — | Full operator | No measured decrease |
| vector-shapes | 58.96 | — | 31.69 | 1172.08 | — | Full operator | No measured decrease |
| model-player | 57.97 | — | 28.82 | 1200.13 | — | Full operator | No measured decrease |
| wireframe | 58.93 | — | 41.57 | 1200.59 | — | Full operator | No measured decrease |
| vector-transform | 57.99 | — | 16.34 | 1202.49 | — | Full operator | CPU %: 16.28 → 16.34 (0.34%); memory MiB: 1155.72 → 1202.49 (4.05%) |
| vector-image | 58.95 | — | 32.80 | 1236.41 | — | Full operator | CPU %: 29.65 → 32.80 (10.61%); memory MiB: 1192.60 → 1236.41 (3.67%) |
| laser-output | 57.98 | — | 18.26 | 1213.44 | — | GPU preview; Helios unavailable | CPU %: 15.46 → 18.26 (18.07%); memory MiB: 1190.42 → 1213.44 (1.93%) |
| speech-to-text | 58.84 | — | 18.33 | 1569.83 | — | Full operator | memory MiB: 1530.02 → 1569.83 (2.60%) |
| prompt-shaper | 57.80 | — | 5.77 | 821.35 | — | Full operator | CPU %: 5.75 → 5.77 (0.36%) |
| stream-diffusion | 56.96 | — | 55.34 | 5151.57 | — | Full operator | No measured decrease |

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
| lines-and-lasers | passed | 5 | 5 | GPU preview; Helios unavailable |
| live-captions | passed | 1 | 0 | GPU runtime |
| generative-stage | passed | 2 | 2 | GPU runtime |

Space and playback-end handovers are exercised through the normal editor transport, including the final return. OSC Loopback sends and receives inside one Beat.
