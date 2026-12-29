# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-29T10:36:15Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6973P-C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusNoLabelsInc | 36.22K | ± 635.60 | ops/s | **fastest** |
| prometheusAdd | 35.59K | ± 681.12 | ops/s | 1.0x slower |
| prometheusInc | 34.73K | ± 702.12 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 31.65K | ± 1.01K | ops/s | 1.1x slower |
| simpleclientInc | 8.94K | ± 139.40 | ops/s | 4.1x slower |
| simpleclientNoLabelsInc | 8.75K | ± 226.54 | ops/s | 4.1x slower |
| simpleclientAdd | 8.65K | ± 290.94 | ops/s | 4.2x slower |
| openTelemetryInc | 2.38K | ± 476.79 | ops/s | 15x slower |
| openTelemetryAdd | 2.24K | ± 662.96 | ops/s | 16x slower |
| openTelemetryIncNoLabels | 2.05K | ± 92.90 | ops/s | 18x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.86K | ± 134.66 | ops/s | **fastest** |
| prometheusClassic | 2.86K | ± 1.52K | ops/s | 2.0x slower |
| prometheusNative | 2.31K | ± 513.96 | ops/s | 2.5x slower |
| openTelemetryClassic | 588.63 | ± 34.39 | ops/s | 9.9x slower |
| openTelemetryExponential | 442.25 | ± 27.17 | ops/s | 13x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 24.38K | ± 704.75 | ops/s | **fastest** |
| openMetricsWriteToNull | 24.30K | ± 594.08 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 334.59K | ± 4.51K | ops/s | **fastest** |
| prometheusWriteToByteArray | 332.22K | ± 3.24K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 317.46K | ± 2.21K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 316.97K | ± 2.85K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      31646.777   ± 1012.465  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2241.096    ± 662.963  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2379.457    ± 476.790  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2047.241     ± 92.898  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      35589.345    ± 681.122  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      34727.395    ± 702.122  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      36216.992    ± 635.604  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       8650.561    ± 290.935  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       8938.532    ± 139.399  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       8754.025    ± 226.541  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        588.631     ± 34.391  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        442.248     ± 27.175  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2857.897   ± 1518.821  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2310.014    ± 513.964  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5856.122    ± 134.662  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      24302.229    ± 594.085  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24381.962    ± 704.750  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     316968.903   ± 2852.598  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     317458.341   ± 2213.935  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     332219.320   ± 3236.204  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     334592.930   ± 4509.900  ops/s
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
