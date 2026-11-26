# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-26T11:57:49Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1014-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 33.86K | ± 350.98 | ops/s | **fastest** |
| prometheusNoLabelsInc | 33.66K | ± 1.27K | ops/s | 1.0x slower |
| prometheusInc | 33.18K | ± 155.22 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 32.61K | ± 499.74 | ops/s | 1.0x slower |
| simpleclientInc | 7.54K | ± 79.83 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.50K | ± 49.24 | ops/s | 4.5x slower |
| simpleclientAdd | 7.48K | ± 90.26 | ops/s | 4.5x slower |
| openTelemetryIncNoLabels | 2.67K | ± 286.94 | ops/s | 13x slower |
| openTelemetryInc | 2.64K | ± 438.63 | ops/s | 13x slower |
| openTelemetryAdd | 2.61K | ± 300.25 | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.20K | ± 60.39 | ops/s | **fastest** |
| prometheusClassic | 3.31K | ± 507.02 | ops/s | 1.6x slower |
| prometheusNative | 2.21K | ± 307.92 | ops/s | 2.4x slower |
| openTelemetryClassic | 383.67 | ± 24.97 | ops/s | 14x slower |
| openTelemetryExponential | 323.05 | ± 17.74 | ops/s | 16x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 23.92K | ± 49.54 | ops/s | **fastest** |
| prometheusWriteToNull | 23.90K | ± 50.81 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 440.61K | ± 8.77K | ops/s | **fastest** |
| prometheusWriteToByteArray | 433.65K | ± 6.56K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 417.68K | ± 6.09K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 395.71K | ± 2.77K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32608.507    ± 499.744  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2611.847    ± 300.255  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2636.073    ± 438.629  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2667.976    ± 286.941  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33864.784    ± 350.983  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33177.297    ± 155.221  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      33659.503   ± 1269.264  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7479.729     ± 90.259  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7542.148     ± 79.827  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7503.606     ± 49.236  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        383.674     ± 24.975  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        323.050     ± 17.741  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3309.383    ± 507.018  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2210.403    ± 307.918  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5203.279     ± 60.392  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23922.828     ± 49.536  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23904.503     ± 50.806  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     395708.788   ± 2766.702  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     417684.760   ± 6088.307  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     433645.077   ± 6560.216  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     440608.630   ± 8766.726  ops/s
```

## Notes

- **Score** = Throughput in operations per second (higher is better)
- **Error** = 99.9% confidence interval

## Benchmark Descriptions

| Benchmark | Description |
|:----------|:------------|
| **CounterBenchmark** | Counter increment performance: Prometheus, OpenTelemetry, simpleclient, Codahale |
| **HistogramBenchmark** | Histogram observation performance (classic vs native/exponential) |
| **TextFormatUtilBenchmark** | Metric exposition format writing speed |
