# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-27T11:59:52Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 77.19K | ± 1.24K | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.73K | ± 138.08 | ops/s | 1.2x slower |
| prometheusAdd | 62.95K | ± 948.63 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 56.34K | ± 1.96K | ops/s | 1.4x slower |
| simpleclientInc | 7.77K | ± 76.85 | ops/s | 9.9x slower |
| simpleclientNoLabelsInc | 7.66K | ± 267.00 | ops/s | 10x slower |
| simpleclientAdd | 7.56K | ± 139.59 | ops/s | 10x slower |
| openTelemetryIncNoLabels | 7.28K | ± 1.48K | ops/s | 11x slower |
| openTelemetryInc | 6.36K | ± 1.37K | ops/s | 12x slower |
| openTelemetryAdd | 5.94K | ± 1.08K | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.58K | ± 730.04 | ops/s | **fastest** |
| simpleclient | 5.44K | ± 157.32 | ops/s | 1.2x slower |
| prometheusNative | 3.84K | ± 208.43 | ops/s | 1.7x slower |
| openTelemetryClassic | 1.01K | ± 27.52 | ops/s | 6.5x slower |
| openTelemetryExponential | 708.57 | ± 23.23 | ops/s | 9.3x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.89K | ± 352.23 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.33K | ± 405.71 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 693.74K | ± 4.27K | ops/s | **fastest** |
| prometheusWriteToByteArray | 668.34K | ± 11.30K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 647.04K | ± 10.32K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 623.47K | ± 13.46K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56337.998   ± 1956.862  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       5944.193   ± 1076.473  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       6360.631   ± 1368.745  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       7281.530   ± 1481.197  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62949.541    ± 948.628  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      77191.382   ± 1242.014  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66726.450    ± 138.077  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7560.200    ± 139.591  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7769.303     ± 76.845  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7662.115    ± 267.002  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       1005.718     ± 27.519  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        708.570     ± 23.225  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6576.867    ± 730.037  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3835.794    ± 208.427  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5441.217    ± 157.316  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34332.308    ± 405.712  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34886.134    ± 352.226  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     623467.672  ± 13457.353  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     647036.843  ± 10321.537  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     668343.246  ± 11301.267  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     693736.113   ± 4266.041  ops/s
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
