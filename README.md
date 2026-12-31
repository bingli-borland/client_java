# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-31T10:25:39Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 75.00K | ± 3.15K | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.75K | ± 1.06K | ops/s | 1.1x slower |
| prometheusAdd | 62.78K | ± 1.10K | ops/s | 1.2x slower |
| codahaleIncNoLabels | 56.89K | ± 613.94 | ops/s | 1.3x slower |
| simpleclientInc | 7.68K | ± 153.11 | ops/s | 9.8x slower |
| simpleclientNoLabelsInc | 7.50K | ± 7.17 | ops/s | 10x slower |
| simpleclientAdd | 7.29K | ± 399.86 | ops/s | 10x slower |
| openTelemetryInc | 5.89K | ± 1.40K | ops/s | 13x slower |
| openTelemetryIncNoLabels | 5.23K | ± 259.67 | ops/s | 14x slower |
| openTelemetryAdd | 5.18K | ± 1.04K | ops/s | 14x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 7.22K | ± 2.23K | ops/s | **fastest** |
| simpleclient | 5.62K | ± 217.07 | ops/s | 1.3x slower |
| prometheusNative | 3.66K | ± 353.10 | ops/s | 2.0x slower |
| openTelemetryClassic | 972.31 | ± 43.27 | ops/s | 7.4x slower |
| openTelemetryExponential | 695.39 | ± 34.15 | ops/s | 10x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.89K | ± 222.45 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.08K | ± 388.66 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 682.86K | ± 12.06K | ops/s | **fastest** |
| prometheusWriteToByteArray | 653.99K | ± 3.55K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 634.60K | ± 5.57K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 603.84K | ± 10.78K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56892.572    ± 613.943  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       5181.039   ± 1036.860  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5892.117   ± 1400.451  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5226.393    ± 259.674  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62780.188   ± 1104.259  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      75001.365   ± 3147.989  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66747.451   ± 1059.143  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7294.133    ± 399.865  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7684.906    ± 153.112  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7495.860      ± 7.166  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        972.311     ± 43.266  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        695.386     ± 34.150  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7224.514   ± 2228.140  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3662.679    ± 353.098  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5620.585    ± 217.066  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34076.136    ± 388.660  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34886.974    ± 222.454  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     603844.217  ± 10778.283  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     634599.959   ± 5565.779  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     653987.924   ± 3554.689  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     682858.529  ± 12061.923  ops/s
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
