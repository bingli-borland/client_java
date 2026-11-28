# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-28T11:19:18Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 25.84K | ± 1.27K | ops/s | **fastest** |
| prometheusNoLabelsInc | 25.74K | ± 266.13 | ops/s | 1.0x slower |
| prometheusInc | 25.52K | ± 255.95 | ops/s | 1.0x slower |
| prometheusAdd | 24.65K | ± 585.74 | ops/s | 1.0x slower |
| simpleclientInc | 6.47K | ± 48.76 | ops/s | 4.0x slower |
| simpleclientAdd | 6.28K | ± 188.27 | ops/s | 4.1x slower |
| simpleclientNoLabelsInc | 6.21K | ± 50.89 | ops/s | 4.2x slower |
| openTelemetryAdd | 2.03K | ± 324.49 | ops/s | 13x slower |
| openTelemetryInc | 1.94K | ± 93.28 | ops/s | 13x slower |
| openTelemetryIncNoLabels | 1.91K | ± 104.84 | ops/s | 14x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.10K | ± 59.08 | ops/s | **fastest** |
| prometheusClassic | 2.16K | ± 324.93 | ops/s | 1.9x slower |
| prometheusNative | 1.98K | ± 287.06 | ops/s | 2.1x slower |
| openTelemetryClassic | 471.85 | ± 4.21 | ops/s | 8.7x slower |
| openTelemetryExponential | 378.76 | ± 32.50 | ops/s | 11x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 17.38K | ± 22.26 | ops/s | **fastest** |
| openMetricsWriteToNull | 17.33K | ± 33.15 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 295.39K | ± 873.17 | ops/s | **fastest** |
| prometheusWriteToByteArray | 291.80K | ± 1.71K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 276.35K | ± 805.88 | ops/s | 1.1x slower |
| openMetricsWriteToNull | 275.95K | ± 2.59K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      25837.385   ± 1269.132  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2027.669    ± 324.485  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1941.515     ± 93.278  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       1906.998    ± 104.845  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      24649.077    ± 585.744  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      25518.910    ± 255.947  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      25741.910    ± 266.130  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6278.995    ± 188.272  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6470.412     ± 48.763  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6208.058     ± 50.889  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        471.854      ± 4.206  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        378.758     ± 32.503  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2159.514    ± 324.934  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1975.401    ± 287.064  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4103.423     ± 59.078  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      17331.351     ± 33.154  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      17378.780     ± 22.262  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     276345.642    ± 805.883  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     275948.162   ± 2592.466  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     291799.589   ± 1708.128  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     295393.748    ± 873.167  ops/s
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
