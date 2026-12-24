# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-24T09:51:16Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 77.15K | ± 1.88K | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.75K | ± 1.05K | ops/s | 1.2x slower |
| prometheusAdd | 62.63K | ± 70.93 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 56.84K | ± 124.37 | ops/s | 1.4x slower |
| simpleclientInc | 7.86K | ± 13.50 | ops/s | 9.8x slower |
| simpleclientAdd | 7.60K | ± 238.02 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 7.59K | ± 218.66 | ops/s | 10x slower |
| openTelemetryIncNoLabels | 5.76K | ± 1.38K | ops/s | 13x slower |
| openTelemetryInc | 5.67K | ± 1.17K | ops/s | 14x slower |
| openTelemetryAdd | 4.43K | ± 80.61 | ops/s | 17x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.98K | ± 2.34K | ops/s | **fastest** |
| simpleclient | 5.71K | ± 89.63 | ops/s | 1.2x slower |
| prometheusNative | 3.76K | ± 344.83 | ops/s | 1.9x slower |
| openTelemetryClassic | 931.69 | ± 32.57 | ops/s | 7.5x slower |
| openTelemetryExponential | 677.29 | ± 18.82 | ops/s | 10x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.69K | ± 351.16 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.10K | ± 308.09 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 675.47K | ± 3.43K | ops/s | **fastest** |
| prometheusWriteToByteArray | 662.41K | ± 7.67K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 630.76K | ± 5.88K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 623.02K | ± 4.98K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56836.727    ± 124.373  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       4429.632     ± 80.606  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5669.044   ± 1170.457  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5760.859   ± 1375.374  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62628.671     ± 70.925  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      77150.161   ± 1876.190  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66752.927   ± 1052.735  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7598.928    ± 238.024  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7860.656     ± 13.498  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7593.730    ± 218.657  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        931.686     ± 32.567  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        677.291     ± 18.821  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6978.525   ± 2344.930  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3764.470    ± 344.825  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5711.684     ± 89.635  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34099.433    ± 308.088  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34692.467    ± 351.159  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     623015.226   ± 4975.373  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     630756.852   ± 5878.452  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     662405.466   ± 7673.791  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     675472.041   ± 3425.088  ops/s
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
