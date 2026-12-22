# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-22T09:57:57Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 66.64K | ± 469.03 | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.57K | ± 698.84 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 59.36K | ± 393.75 | ops/s | 1.1x slower |
| prometheusAdd | 55.40K | ± 535.73 | ops/s | 1.2x slower |
| simpleclientInc | 10.49K | ± 258.70 | ops/s | 6.4x slower |
| simpleclientAdd | 10.33K | ± 169.64 | ops/s | 6.5x slower |
| simpleclientNoLabelsInc | 10.32K | ± 131.96 | ops/s | 6.5x slower |
| openTelemetryInc | 5.83K | ± 598.24 | ops/s | 11x slower |
| openTelemetryIncNoLabels | 5.57K | ± 781.31 | ops/s | 12x slower |
| openTelemetryAdd | 4.67K | ± 112.23 | ops/s | 14x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.76K | ± 2.34K | ops/s | **fastest** |
| simpleclient | 6.61K | ± 25.43 | ops/s | 1.0x slower |
| prometheusNative | 4.38K | ± 82.51 | ops/s | 1.5x slower |
| openTelemetryClassic | 961.45 | ± 39.60 | ops/s | 7.0x slower |
| openTelemetryExponential | 747.13 | ± 16.11 | ops/s | 9.0x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 32.07K | ± 513.78 | ops/s | **fastest** |
| prometheusWriteToNull | 31.97K | ± 384.77 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 731.38K | ± 23.25K | ops/s | **fastest** |
| prometheusWriteToByteArray | 705.29K | ± 29.61K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 695.51K | ± 34.01K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 617.44K | ± 8.18K | ops/s | 1.2x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      59362.564    ± 393.753  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       4667.351    ± 112.226  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5832.423    ± 598.237  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5565.126    ± 781.306  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      55404.818    ± 535.729  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66640.346    ± 469.025  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66569.436    ± 698.842  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10330.077    ± 169.635  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      10491.711    ± 258.697  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10324.090    ± 131.956  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        961.452     ± 39.595  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        747.134     ± 16.109  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6759.802   ± 2342.625  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4378.188     ± 82.509  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6607.615     ± 25.432  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      32069.254    ± 513.777  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      31967.065    ± 384.774  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     617439.141   ± 8176.321  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     695507.487  ± 34014.923  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     705290.519  ± 29606.689  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     731384.216  ± 23253.627  ops/s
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
