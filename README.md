# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-30T12:38:18Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 34.83K | ± 2.17K | ops/s | **fastest** |
| prometheusAdd | 33.92K | ± 194.43 | ops/s | 1.0x slower |
| prometheusInc | 33.04K | ± 87.16 | ops/s | 1.1x slower |
| prometheusNoLabelsInc | 32.37K | ± 819.65 | ops/s | 1.1x slower |
| simpleclientNoLabelsInc | 7.54K | ± 27.27 | ops/s | 4.6x slower |
| simpleclientInc | 7.53K | ± 88.55 | ops/s | 4.6x slower |
| simpleclientAdd | 7.41K | ± 36.49 | ops/s | 4.7x slower |
| openTelemetryIncNoLabels | 2.61K | ± 263.86 | ops/s | 13x slower |
| openTelemetryAdd | 2.43K | ± 83.25 | ops/s | 14x slower |
| openTelemetryInc | 2.27K | ± 251.57 | ops/s | 15x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.26K | ± 60.70 | ops/s | **fastest** |
| prometheusClassic | 2.25K | ± 215.86 | ops/s | 2.3x slower |
| prometheusNative | 2.05K | ± 82.07 | ops/s | 2.6x slower |
| openTelemetryClassic | 419.45 | ± 32.71 | ops/s | 13x slower |
| openTelemetryExponential | 314.12 | ± 14.38 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 23.97K | ± 76.70 | ops/s | **fastest** |
| prometheusWriteToNull | 23.88K | ± 89.31 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 422.70K | ± 2.13K | ops/s | **fastest** |
| prometheusWriteToByteArray | 419.51K | ± 4.61K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 391.82K | ± 2.31K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 390.53K | ± 1.27K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34830.974   ± 2171.216  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2430.951     ± 83.252  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2274.515    ± 251.565  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2610.706    ± 263.855  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33919.705    ± 194.429  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33043.801     ± 87.164  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32373.706    ± 819.650  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7411.476     ± 36.488  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7532.083     ± 88.548  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7539.594     ± 27.266  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        419.452     ± 32.707  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        314.119     ± 14.382  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2249.591    ± 215.860  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2047.758     ± 82.067  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5257.901     ± 60.703  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23971.535     ± 76.702  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23881.202     ± 89.309  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     390532.232   ± 1269.037  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     391823.129   ± 2305.601  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     419512.134   ± 4606.891  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     422695.332   ± 2125.474  ops/s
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
