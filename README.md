# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-07T12:32:52Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.14K | ± 92.24 | ops/s | **fastest** |
| prometheusNoLabelsInc | 33.60K | ± 490.38 | ops/s | 1.0x slower |
| prometheusInc | 33.23K | ± 184.11 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 32.79K | ± 1.11K | ops/s | 1.0x slower |
| simpleclientInc | 7.62K | ± 65.88 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.58K | ± 31.90 | ops/s | 4.5x slower |
| simpleclientAdd | 7.46K | ± 316.65 | ops/s | 4.6x slower |
| openTelemetryAdd | 2.56K | ± 424.40 | ops/s | 13x slower |
| openTelemetryIncNoLabels | 2.47K | ± 221.88 | ops/s | 14x slower |
| openTelemetryInc | 2.42K | ± 40.41 | ops/s | 14x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.25K | ± 114.71 | ops/s | **fastest** |
| prometheusClassic | 2.51K | ± 458.87 | ops/s | 2.1x slower |
| prometheusNative | 1.98K | ± 265.03 | ops/s | 2.6x slower |
| openTelemetryClassic | 412.05 | ± 34.47 | ops/s | 13x slower |
| openTelemetryExponential | 289.23 | ± 5.25 | ops/s | 18x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 24.51K | ± 32.51 | ops/s | **fastest** |
| openMetricsWriteToNull | 24.48K | ± 38.03 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 428.77K | ± 5.83K | ops/s | **fastest** |
| prometheusWriteToNull | 417.96K | ± 1.48K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 409.35K | ± 25.26K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 391.80K | ± 3.93K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32790.274   ± 1108.750  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2563.289    ± 424.404  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2423.137     ± 40.412  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2473.010    ± 221.881  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34141.993     ± 92.237  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33227.282    ± 184.107  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      33597.186    ± 490.381  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7456.568    ± 316.652  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7619.655     ± 65.883  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7579.280     ± 31.896  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        412.048     ± 34.466  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        289.226      ± 5.254  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2507.918    ± 458.872  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1981.081    ± 265.033  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5249.822    ± 114.712  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      24484.196     ± 38.034  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24506.903     ± 32.513  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     409350.272  ± 25264.455  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     391799.384   ± 3934.336  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     428771.876   ± 5825.437  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     417964.478   ± 1483.724  ops/s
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
