# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-29T11:21:55Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.17K | ± 277.74 | ops/s | **fastest** |
| prometheusInc | 33.59K | ± 662.63 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 33.42K | ± 1.18K | ops/s | 1.0x slower |
| codahaleIncNoLabels | 33.19K | ± 1.35K | ops/s | 1.0x slower |
| simpleclientInc | 7.58K | ± 108.80 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.57K | ± 10.01 | ops/s | 4.5x slower |
| simpleclientAdd | 7.46K | ± 24.70 | ops/s | 4.6x slower |
| openTelemetryIncNoLabels | 3.12K | ± 43.14 | ops/s | 11x slower |
| openTelemetryAdd | 2.57K | ± 467.77 | ops/s | 13x slower |
| openTelemetryInc | 2.32K | ± 103.94 | ops/s | 15x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.22K | ± 27.15 | ops/s | **fastest** |
| prometheusClassic | 2.85K | ± 513.52 | ops/s | 1.8x slower |
| prometheusNative | 2.16K | ± 331.16 | ops/s | 2.4x slower |
| openTelemetryClassic | 400.41 | ± 19.77 | ops/s | 13x slower |
| openTelemetryExponential | 312.05 | ± 11.44 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 24.04K | ± 55.88 | ops/s | **fastest** |
| prometheusWriteToNull | 24.01K | ± 66.29 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 421.25K | ± 3.05K | ops/s | **fastest** |
| prometheusWriteToNull | 421.02K | ± 1.67K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 394.26K | ± 1.28K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 392.16K | ± 1.43K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33188.588   ± 1348.609  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2573.831    ± 467.768  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2324.698    ± 103.935  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       3119.345     ± 43.145  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34165.295    ± 277.738  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33593.356    ± 662.633  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      33423.411   ± 1176.554  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7461.695     ± 24.700  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7582.242    ± 108.802  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7567.708     ± 10.006  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        400.413     ± 19.767  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        312.046     ± 11.444  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2849.658    ± 513.522  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2159.410    ± 331.163  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5216.759     ± 27.152  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      24041.407     ± 55.877  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24009.683     ± 66.295  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     392158.847   ± 1432.583  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     394257.990   ± 1284.963  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     421249.971   ± 3051.268  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     421022.856   ± 1666.817  ops/s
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
