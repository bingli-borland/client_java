# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-23T09:51:56Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 76.61K | ± 1.85K | ops/s | **fastest** |
| prometheusNoLabelsInc | 65.94K | ± 675.72 | ops/s | 1.2x slower |
| prometheusAdd | 62.64K | ± 1.15K | ops/s | 1.2x slower |
| codahaleIncNoLabels | 55.47K | ± 1.74K | ops/s | 1.4x slower |
| simpleclientInc | 7.80K | ± 118.32 | ops/s | 9.8x slower |
| simpleclientAdd | 7.61K | ± 292.58 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 7.50K | ± 10.80 | ops/s | 10x slower |
| openTelemetryInc | 5.84K | ± 1.58K | ops/s | 13x slower |
| openTelemetryIncNoLabels | 5.52K | ± 529.34 | ops/s | 14x slower |
| openTelemetryAdd | 4.60K | ± 111.79 | ops/s | 17x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.07K | ± 1.15K | ops/s | **fastest** |
| simpleclient | 5.49K | ± 76.79 | ops/s | 1.1x slower |
| prometheusNative | 3.56K | ± 317.70 | ops/s | 1.7x slower |
| openTelemetryClassic | 916.55 | ± 14.50 | ops/s | 6.6x slower |
| openTelemetryExponential | 667.13 | ± 14.04 | ops/s | 9.1x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.72K | ± 229.94 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.21K | ± 190.53 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 670.24K | ± 7.45K | ops/s | **fastest** |
| prometheusWriteToByteArray | 640.26K | ± 14.11K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 626.07K | ± 5.94K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 607.84K | ± 5.30K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      55466.376   ± 1743.153  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       4599.846    ± 111.788  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5842.672   ± 1583.338  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5518.441    ± 529.340  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62644.976   ± 1153.933  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      76608.781   ± 1848.804  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      65940.839    ± 675.724  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7612.661    ± 292.579  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7804.742    ± 118.315  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7495.069     ± 10.803  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        916.552     ± 14.500  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        667.132     ± 14.039  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6073.936   ± 1145.117  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3564.666    ± 317.703  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5486.444     ± 76.790  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34205.668    ± 190.530  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34716.489    ± 229.942  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     607844.264   ± 5304.364  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     626067.605   ± 5935.547  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     640264.562  ± 14114.356  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     670239.842   ± 7450.804  ops/s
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
