# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-03T01:27:06Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusNoLabelsInc | 25.97K | ± 50.86 | ops/s | **fastest** |
| codahaleIncNoLabels | 25.77K | ± 1.50K | ops/s | 1.0x slower |
| prometheusInc | 25.75K | ± 90.78 | ops/s | 1.0x slower |
| prometheusAdd | 24.57K | ± 649.82 | ops/s | 1.1x slower |
| simpleclientInc | 6.48K | ± 32.16 | ops/s | 4.0x slower |
| simpleclientNoLabelsInc | 6.36K | ± 25.24 | ops/s | 4.1x slower |
| simpleclientAdd | 6.18K | ± 79.21 | ops/s | 4.2x slower |
| openTelemetryAdd | 2.39K | ± 384.23 | ops/s | 11x slower |
| openTelemetryInc | 2.08K | ± 120.15 | ops/s | 12x slower |
| openTelemetryIncNoLabels | 2.06K | ± 105.49 | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.05K | ± 15.10 | ops/s | **fastest** |
| prometheusClassic | 2.95K | ± 779.42 | ops/s | 1.4x slower |
| prometheusNative | 1.92K | ± 272.80 | ops/s | 2.1x slower |
| openTelemetryClassic | 480.49 | ± 17.23 | ops/s | 8.4x slower |
| openTelemetryExponential | 365.42 | ± 7.39 | ops/s | 11x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 17.41K | ± 59.19 | ops/s | **fastest** |
| openMetricsWriteToNull | 17.40K | ± 46.87 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 301.05K | ± 2.15K | ops/s | **fastest** |
| prometheusWriteToByteArray | 297.54K | ± 1.68K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 280.00K | ± 1.20K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 278.10K | ± 916.75 | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      25773.713   ± 1498.301  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2392.026    ± 384.228  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2084.016    ± 120.150  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2056.076    ± 105.486  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      24572.652    ± 649.820  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      25747.601     ± 90.777  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      25970.331     ± 50.864  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6178.453     ± 79.206  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6475.067     ± 32.164  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6355.655     ± 25.240  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        480.493     ± 17.225  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        365.418      ± 7.387  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2950.548    ± 779.417  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1918.570    ± 272.803  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4046.153     ± 15.102  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      17402.055     ± 46.872  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      17414.585     ± 59.195  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     278102.316    ± 916.746  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     280002.120   ± 1204.120  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     297544.051   ± 1684.944  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     301054.170   ± 2152.104  ops/s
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
