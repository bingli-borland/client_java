# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-24T13:32:42Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1017-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusNoLabelsInc | 26.00K | ± 189.47 | ops/s | **fastest** |
| prometheusInc | 25.91K | ± 53.75 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 25.88K | ± 941.03 | ops/s | 1.0x slower |
| prometheusAdd | 25.15K | ± 153.13 | ops/s | 1.0x slower |
| simpleclientNoLabelsInc | 6.41K | ± 10.35 | ops/s | 4.1x slower |
| simpleclientInc | 6.41K | ± 106.17 | ops/s | 4.1x slower |
| simpleclientAdd | 6.29K | ± 60.05 | ops/s | 4.1x slower |
| openTelemetryIncNoLabels | 2.33K | ± 361.68 | ops/s | 11x slower |
| openTelemetryInc | 2.06K | ± 139.03 | ops/s | 13x slower |
| openTelemetryAdd | 2.00K | ± 46.04 | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.10K | ± 34.42 | ops/s | **fastest** |
| prometheusClassic | 2.66K | ± 604.76 | ops/s | 1.5x slower |
| prometheusNative | 2.19K | ± 213.79 | ops/s | 1.9x slower |
| openTelemetryClassic | 501.55 | ± 17.69 | ops/s | 8.2x slower |
| openTelemetryExponential | 408.87 | ± 48.32 | ops/s | 10x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 17.54K | ± 42.72 | ops/s | **fastest** |
| openMetricsWriteToNull | 17.50K | ± 36.14 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 301.51K | ± 1.70K | ops/s | **fastest** |
| prometheusWriteToByteArray | 298.78K | ± 1.56K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 282.69K | ± 780.99 | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 279.70K | ± 1.33K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      25880.649    ± 941.025  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2000.297     ± 46.042  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2058.172    ± 139.034  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2327.362    ± 361.683  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      25150.651    ± 153.125  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      25906.381     ± 53.754  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      26002.532    ± 189.469  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6291.682     ± 60.053  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6410.607    ± 106.168  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6412.719     ± 10.352  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        501.549     ± 17.691  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        408.866     ± 48.319  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2660.764    ± 604.761  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2191.268    ± 213.788  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4104.818     ± 34.418  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      17498.030     ± 36.138  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      17540.456     ± 42.723  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     279697.081   ± 1331.203  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     282691.528    ± 780.985  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     298783.793   ± 1557.873  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     301509.814   ± 1696.175  ops/s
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
