# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-30T10:27:07Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 66.01K | ± 404.11 | ops/s | **fastest** |
| prometheusNoLabelsInc | 55.34K | ± 2.46K | ops/s | 1.2x slower |
| prometheusAdd | 51.28K | ± 318.71 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 48.16K | ± 1.59K | ops/s | 1.4x slower |
| simpleclientInc | 6.53K | ± 64.98 | ops/s | 10x slower |
| simpleclientAdd | 6.25K | ± 195.73 | ops/s | 11x slower |
| simpleclientNoLabelsInc | 6.20K | ± 101.69 | ops/s | 11x slower |
| openTelemetryInc | 3.09K | ± 170.26 | ops/s | 21x slower |
| openTelemetryAdd | 2.91K | ± 160.32 | ops/s | 23x slower |
| openTelemetryIncNoLabels | 2.84K | ± 49.66 | ops/s | 23x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.60K | ± 1.43K | ops/s | **fastest** |
| simpleclient | 4.37K | ± 64.07 | ops/s | 1.3x slower |
| prometheusNative | 3.13K | ± 110.47 | ops/s | 1.8x slower |
| openTelemetryClassic | 831.09 | ± 55.99 | ops/s | 6.7x slower |
| openTelemetryExponential | 557.64 | ± 37.36 | ops/s | 10x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 23.68K | ± 711.46 | ops/s | **fastest** |
| openMetricsWriteToNull | 23.27K | ± 591.54 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 472.59K | ± 3.68K | ops/s | **fastest** |
| prometheusWriteToByteArray | 463.59K | ± 2.83K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 448.35K | ± 6.06K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 444.36K | ± 1.64K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48163.797   ± 1585.170  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2905.401    ± 160.322  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       3092.823    ± 170.257  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2838.652     ± 49.662  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51276.178    ± 318.706  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66014.356    ± 404.114  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      55344.065   ± 2455.088  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6246.833    ± 195.731  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6530.943     ± 64.977  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6196.855    ± 101.686  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        831.088     ± 55.995  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        557.644     ± 37.357  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5601.332   ± 1430.140  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3132.170    ± 110.468  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4371.389     ± 64.072  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23265.776    ± 591.537  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23683.338    ± 711.463  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     444361.578   ± 1637.759  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     448353.200   ± 6057.544  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     463587.166   ± 2828.596  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     472588.398   ± 3681.423  ops/s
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
