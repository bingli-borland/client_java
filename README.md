# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-22T10:51:43Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1017-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 64.14K | ± 1.79K | ops/s | **fastest** |
| prometheusNoLabelsInc | 56.80K | ± 523.55 | ops/s | 1.1x slower |
| prometheusAdd | 51.05K | ± 383.17 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 48.09K | ± 1.60K | ops/s | 1.3x slower |
| simpleclientInc | 6.48K | ± 31.38 | ops/s | 9.9x slower |
| simpleclientNoLabelsInc | 6.25K | ± 26.52 | ops/s | 10x slower |
| simpleclientAdd | 6.24K | ± 214.04 | ops/s | 10x slower |
| openTelemetryInc | 3.90K | ± 306.57 | ops/s | 16x slower |
| openTelemetryAdd | 3.55K | ± 278.76 | ops/s | 18x slower |
| openTelemetryIncNoLabels | 3.12K | ± 502.86 | ops/s | 21x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.28K | ± 1.65K | ops/s | **fastest** |
| simpleclient | 4.42K | ± 44.18 | ops/s | 1.2x slower |
| prometheusNative | 3.09K | ± 107.93 | ops/s | 1.7x slower |
| openTelemetryClassic | 844.47 | ± 31.77 | ops/s | 6.2x slower |
| openTelemetryExponential | 695.16 | ± 100.21 | ops/s | 7.6x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 23.91K | ± 343.16 | ops/s | **fastest** |
| openMetricsWriteToNull | 23.42K | ± 195.84 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 473.05K | ± 1.17K | ops/s | **fastest** |
| prometheusWriteToByteArray | 468.83K | ± 2.28K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 452.27K | ± 3.34K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 441.31K | ± 2.24K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48087.662   ± 1603.627  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       3553.741    ± 278.762  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       3897.424    ± 306.573  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       3117.115    ± 502.856  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51049.899    ± 383.174  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      64141.354   ± 1794.493  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56795.297    ± 523.549  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6244.482    ± 214.037  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6478.397     ± 31.377  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6248.699     ± 26.517  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        844.466     ± 31.765  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        695.156    ± 100.213  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5275.189   ± 1652.226  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3085.827    ± 107.927  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4415.077     ± 44.185  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23421.546    ± 195.837  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23912.032    ± 343.156  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     441313.484   ± 2239.395  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     452272.422   ± 3335.769  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     468828.237   ± 2278.781  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     473046.891   ± 1166.205  ops/s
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
