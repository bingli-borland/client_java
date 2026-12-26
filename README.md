# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-26T09:43:54Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.19K | ± 215.85 | ops/s | **fastest** |
| codahaleIncNoLabels | 34.07K | ± 2.21K | ops/s | 1.0x slower |
| prometheusInc | 33.34K | ± 206.65 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.05K | ± 129.86 | ops/s | 1.1x slower |
| simpleclientAdd | 7.56K | ± 104.12 | ops/s | 4.5x slower |
| simpleclientInc | 7.56K | ± 86.24 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.55K | ± 78.41 | ops/s | 4.5x slower |
| openTelemetryInc | 2.73K | ± 237.71 | ops/s | 13x slower |
| openTelemetryIncNoLabels | 2.50K | ± 391.03 | ops/s | 14x slower |
| openTelemetryAdd | 2.19K | ± 61.51 | ops/s | 16x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.29K | ± 23.89 | ops/s | **fastest** |
| prometheusNative | 2.27K | ± 132.38 | ops/s | 2.3x slower |
| prometheusClassic | 2.09K | ± 196.41 | ops/s | 2.5x slower |
| openTelemetryClassic | 406.10 | ± 22.83 | ops/s | 13x slower |
| openTelemetryExponential | 299.56 | ± 11.80 | ops/s | 18x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 24.47K | ± 126.31 | ops/s | **fastest** |
| openMetricsWriteToNull | 24.44K | ± 97.55 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 469.71K | ± 8.31K | ops/s | **fastest** |
| prometheusWriteToNull | 458.94K | ± 15.12K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 435.48K | ± 6.21K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 434.81K | ± 5.07K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34072.384   ± 2211.127  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2193.048     ± 61.513  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2727.433    ± 237.707  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2504.792    ± 391.029  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34187.814    ± 215.854  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33342.023    ± 206.654  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32046.604    ± 129.864  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7559.750    ± 104.117  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7556.510     ± 86.237  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7551.624     ± 78.414  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        406.102     ± 22.829  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        299.560     ± 11.803  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2087.141    ± 196.409  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2265.865    ± 132.381  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5287.200     ± 23.887  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      24439.163     ± 97.555  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24472.318    ± 126.308  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     434805.731   ± 5071.714  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     435483.185   ± 6212.631  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     469709.752   ± 8314.639  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     458941.009  ± 15119.419  ops/s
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
