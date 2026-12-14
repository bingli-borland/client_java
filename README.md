# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-14T18:23:43Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 33.58K | ± 827.81 | ops/s | **fastest** |
| codahaleIncNoLabels | 33.28K | ± 748.44 | ops/s | 1.0x slower |
| prometheusInc | 33.07K | ± 66.46 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.47K | ± 1.26K | ops/s | 1.0x slower |
| simpleclientInc | 7.59K | ± 32.40 | ops/s | 4.4x slower |
| simpleclientNoLabelsInc | 7.57K | ± 34.48 | ops/s | 4.4x slower |
| simpleclientAdd | 7.48K | ± 93.97 | ops/s | 4.5x slower |
| openTelemetryInc | 2.34K | ± 280.28 | ops/s | 14x slower |
| openTelemetryAdd | 2.28K | ± 353.37 | ops/s | 15x slower |
| openTelemetryIncNoLabels | 2.25K | ± 343.83 | ops/s | 15x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.29K | ± 33.08 | ops/s | **fastest** |
| prometheusClassic | 3.00K | ± 855.07 | ops/s | 1.8x slower |
| prometheusNative | 2.38K | ± 314.68 | ops/s | 2.2x slower |
| openTelemetryClassic | 381.57 | ± 50.70 | ops/s | 14x slower |
| openTelemetryExponential | 283.57 | ± 12.54 | ops/s | 19x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 24.14K | ± 54.20 | ops/s | **fastest** |
| openMetricsWriteToNull | 24.03K | ± 98.92 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 430.37K | ± 6.12K | ops/s | **fastest** |
| prometheusWriteToByteArray | 423.05K | ± 2.16K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 398.65K | ± 3.12K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 396.54K | ± 2.47K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33283.762    ± 748.436  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2284.750    ± 353.370  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2339.924    ± 280.282  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2247.780    ± 343.833  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33580.944    ± 827.814  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33074.442     ± 66.462  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32468.635   ± 1257.335  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7475.051     ± 93.966  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7594.781     ± 32.401  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7565.592     ± 34.483  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        381.570     ± 50.703  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        283.573     ± 12.539  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2999.911    ± 855.073  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2383.547    ± 314.677  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5289.555     ± 33.080  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      24030.164     ± 98.918  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24138.206     ± 54.195  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     398649.173   ± 3118.742  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     396537.628   ± 2473.078  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     423054.635   ± 2157.857  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     430368.508   ± 6118.910  ops/s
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
