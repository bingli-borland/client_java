# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-15T22:44:30Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 74.74K | ± 3.04K | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.50K | ± 669.57 | ops/s | 1.1x slower |
| prometheusAdd | 63.42K | ± 834.76 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 57.08K | ± 664.92 | ops/s | 1.3x slower |
| simpleclientInc | 7.81K | ± 58.80 | ops/s | 9.6x slower |
| simpleclientAdd | 7.64K | ± 212.91 | ops/s | 9.8x slower |
| simpleclientNoLabelsInc | 7.49K | ± 8.19 | ops/s | 10.0x slower |
| openTelemetryIncNoLabels | 7.00K | ± 1.50K | ops/s | 11x slower |
| openTelemetryInc | 5.14K | ± 173.40 | ops/s | 15x slower |
| openTelemetryAdd | 4.37K | ± 287.09 | ops/s | 17x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 7.79K | ± 1.47K | ops/s | **fastest** |
| simpleclient | 5.81K | ± 51.56 | ops/s | 1.3x slower |
| prometheusNative | 3.63K | ± 152.21 | ops/s | 2.1x slower |
| openTelemetryClassic | 960.65 | ± 23.52 | ops/s | 8.1x slower |
| openTelemetryExponential | 713.26 | ± 21.26 | ops/s | 11x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.66K | ± 234.32 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.02K | ± 239.54 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 688.58K | ± 4.52K | ops/s | **fastest** |
| prometheusWriteToByteArray | 667.21K | ± 9.35K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 640.92K | ± 9.65K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 616.61K | ± 12.52K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      57075.607    ± 664.925  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       4368.749    ± 287.090  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5136.011    ± 173.405  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       6996.392   ± 1495.099  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      63417.156    ± 834.762  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      74743.509   ± 3038.295  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66497.834    ± 669.575  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7642.208    ± 212.914  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7808.099     ± 58.802  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7492.417      ± 8.194  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        960.652     ± 23.518  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        713.261     ± 21.263  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7792.776   ± 1465.660  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3631.540    ± 152.212  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5805.958     ± 51.558  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34024.226    ± 239.537  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34656.734    ± 234.321  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     616611.880  ± 12521.722  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     640919.223   ± 9646.040  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     667207.574   ± 9353.467  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     688582.433   ± 4519.222  ops/s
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
