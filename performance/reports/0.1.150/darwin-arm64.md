# Kosmos 0.1.150: darwin/arm64 performance

Source commit: 97be32717600c18bb0ab2a46e3a087cf388fae3c

CPU: Apple M4 Pro (14 cores). GPU: Apple M4 Pro. RAM: 24.00 GiB. OS: 27.3.0.

15 samples per operator, 5000 ms warmup. Compared with 0.1.148.

Overall medians across 41 operators: FPS 58.03, CPU 32.58%, memory 1106.89 MiB.

The operator table reports the measured values. Decreases include ordinary run-to-run variation; possible regressions are identified as notable changes in the performance history.

![Each operator's FPS, CPU and sustained peak memory](../../charts/reports/0.1.150/darwin-arm64.svg)

| Operator | FPS | Camera FPS | CPU %¹ | Memory MiB | Sustained peak MiB | Coverage | Measured decrease |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| movie | 58.81 | — | 71.06 | 1497.66 | — | Full operator | No measured decrease |
| media:picture | 57.99 | — | 10.51 | 1030.97 | — | Full operator | No measured decrease |
| media:audio | 57.93 | — | 68.85 | 712.61 | — | Full operator | No measured decrease |
| shader | 58.80 | — | 39.23 | 1013.33 | — | Full operator | No measured decrease |
| granular | 58.96 | — | 39.23 | 1166.72 | — | Full operator | No measured decrease |
| motion-blur | 58.84 | — | 35.04 | 1106.89 | — | Full operator | No measured decrease |
| gaussian-blur | 58.79 | — | 33.51 | 1064.52 | — | Full operator | No measured decrease |
| slit-scan | 57.95 | — | 35.35 | 1064.91 | — | Full operator | No measured decrease |
| feedback | 58.84 | — | 36.48 | 1089.48 | — | Full operator | No measured decrease |
| levels | 58.85 | — | 46.45 | 1177.59 | — | Full operator | No measured decrease |
| curves | 58.03 | — | 35.37 | 1036.16 | — | Full operator | No measured decrease |
| hue-saturation | 57.98 | — | 32.58 | 1035.22 | — | Full operator | No measured decrease |
| slow-motion | 58.01 | — | 39.77 | 1545.05 | — | Full operator | No measured decrease |
| video-input | 58.07 | 16.41 | 38.37 | 1169.27 | — | Full operator | No measured decrease |
| audio-input | 58.92 | — | 46.44 | 1206.17 | — | Full operator | CPU %: 43.65 → 46.44 (6.41%) |
| audio-output | 56.97 | — | 75.06 | 1205.58 | — | Full operator | CPU %: 67.90 → 75.06 (10.55%) |
| display | 58.92 | — | 69.95 | 1258.66 | — | Full operator | CPU %: 64.18 → 69.95 (8.98%) |
| texture-share | 57.97 | — | 28.80 | 1123.83 | — | Full operator | No measured decrease |
| key-trigger | 57.99 | — | 6.70 | 701.36 | — | Full operator | No measured decrease |
| osc-in | 57.95 | — | 6.76 | 714.63 | — | Full operator | No measured decrease |
| osc-out | 57.97 | — | 11.51 | 748.30 | — | Full operator | CPU %: 8.68 → 11.51 (32.55%) |
| table | 58.85 | — | 6.80 | 693.38 | — | Full operator | No measured decrease |
| text | 57.99 | — | 27.20 | 1060.99 | — | Full operator | No measured decrease |
| value | 58.88 | — | 4.79 | 742.69 | — | Full operator | No measured decrease |
| value-curve | 58.00 | — | 7.67 | 878.20 | — | Full operator | No measured decrease |
| number-text | 57.97 | — | 6.68 | 754.63 | — | Full operator | No measured decrease |
| comparator | 58.84 | — | 7.65 | 761.19 | — | Full operator | No measured decrease |
| waveform | 58.93 | — | 41.59 | 1295.99 | — | Full operator | No measured decrease |
| audio-analysis | 58.01 | — | 31.80 | 826.75 | — | Full operator | CPU %: 26.08 → 31.80 (21.90%) |
| video-laser | 58.97 | — | 57.12 | 1161.02 | — | Full operator | No measured decrease |
| contours | 58.91 | — | 35.42 | 1173.31 | — | Full operator | No measured decrease |
| vector-shapes | 58.96 | — | 26.81 | 1145.25 | — | Full operator | No measured decrease |
| model-player | 57.98 | — | 19.16 | 1113.67 | — | Full operator | No measured decrease |
| wireframe | 58.96 | — | 36.43 | 1151.31 | — | Full operator | No measured decrease |
| vector-transform | 57.95 | — | 23.86 | 1158.70 | — | Full operator | No measured decrease |
| vector-image | 58.01 | — | 26.85 | 1412.74 | — | Full operator | No measured decrease |
| laser-output | 57.98 | — | 24.29 | 1375.78 | — | GPU preview; Helios unavailable | No measured decrease |
| text-in | 57.97 | — | 14.41 | 982.36 | — | Full operator | CPU %: 11.57 → 14.41 (24.55%) |
| speech-to-text | 58.95 | — | 23.96 | 1734.39 | — | Full operator | No measured decrease |
| prompt-shaper | 57.97 | — | 6.67 | 851.36 | — | Full operator | No measured decrease |
| stream-diffusion | 58.96 | — | 40.88 | 5165.91 | — | Full operator | No measured decrease |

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
