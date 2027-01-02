# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2027-01-02T10:14:05Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 77.06K | ± 65.48 | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.62K | ± 971.32 | ops/s | 1.2x slower |
| prometheusAdd | 62.33K | ± 209.32 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 56.56K | ± 228.53 | ops/s | 1.4x slower |
| simpleclientInc | 7.78K | ± 73.02 | ops/s | 9.9x slower |
| simpleclientNoLabelsInc | 7.51K | ± 26.48 | ops/s | 10x slower |
| simpleclientAdd | 7.46K | ± 349.97 | ops/s | 10x slower |
| openTelemetryAdd | 5.39K | ± 984.69 | ops/s | 14x slower |
| openTelemetryIncNoLabels | 5.32K | ± 490.97 | ops/s | 14x slower |
| openTelemetryInc | 5.13K | ± 4.35 | ops/s | 15x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 7.17K | ± 1.08K | ops/s | **fastest** |
| simpleclient | 5.61K | ± 69.99 | ops/s | 1.3x slower |
| prometheusNative | 3.64K | ± 77.53 | ops/s | 2.0x slower |
| openTelemetryClassic | 885.84 | ± 11.87 | ops/s | 8.1x slower |
| openTelemetryExponential | 709.63 | ± 33.43 | ops/s | 10x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 34.14K | ± 569.19 | ops/s | **fastest** |
| prometheusWriteToNull | 33.92K | ± 1.12K | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 691.85K | ± 11.16K | ops/s | **fastest** |
| prometheusWriteToByteArray | 670.68K | ± 7.45K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 639.41K | ± 3.27K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 576.02K | ± 33.40K | ops/s | 1.2x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56562.809    ± 228.529  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       5385.500    ± 984.692  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5133.586      ± 4.353  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5315.462    ± 490.971  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62329.517    ± 209.321  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      77058.237     ± 65.477  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66623.747    ± 971.322  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7464.108    ± 349.974  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7776.092     ± 73.017  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7506.460     ± 26.484  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        885.837     ± 11.872  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        709.634     ± 33.427  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7172.528   ± 1084.963  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3644.801     ± 77.532  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5607.229     ± 69.989  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34138.930    ± 569.193  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      33923.153   ± 1124.969  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     576019.839  ± 33400.162  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     639405.489   ± 3265.749  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     670682.793   ± 7445.055  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     691851.334  ± 11159.469  ops/s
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
