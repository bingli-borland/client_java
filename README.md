# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-28T10:52:04Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 72.38K | ± 3.99K | ops/s | **fastest** |
| prometheusNoLabelsInc | 65.64K | ± 48.26 | ops/s | 1.1x slower |
| prometheusAdd | 63.60K | ± 921.54 | ops/s | 1.1x slower |
| codahaleIncNoLabels | 56.85K | ± 132.93 | ops/s | 1.3x slower |
| simpleclientAdd | 7.71K | ± 11.16 | ops/s | 9.4x slower |
| simpleclientInc | 7.67K | ± 73.44 | ops/s | 9.4x slower |
| simpleclientNoLabelsInc | 7.38K | ± 163.88 | ops/s | 9.8x slower |
| openTelemetryAdd | 6.63K | ± 209.98 | ops/s | 11x slower |
| openTelemetryIncNoLabels | 6.57K | ± 1.36K | ops/s | 11x slower |
| openTelemetryInc | 6.19K | ± 1.35K | ops/s | 12x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.74K | ± 2.38K | ops/s | **fastest** |
| simpleclient | 5.63K | ± 141.29 | ops/s | 1.2x slower |
| prometheusNative | 3.68K | ± 252.46 | ops/s | 1.8x slower |
| openTelemetryClassic | 988.16 | ± 52.22 | ops/s | 6.8x slower |
| openTelemetryExponential | 682.22 | ± 18.26 | ops/s | 9.9x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.79K | ± 58.55 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.25K | ± 409.86 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 668.57K | ± 26.41K | ops/s | **fastest** |
| prometheusWriteToByteArray | 650.52K | ± 28.57K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 649.46K | ± 7.49K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 626.30K | ± 2.89K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56852.680    ± 132.930  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       6626.240    ± 209.976  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       6187.874   ± 1351.645  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       6570.025   ± 1355.903  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      63596.594    ± 921.535  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      72384.142   ± 3987.876  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      65639.491     ± 48.262  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7708.691     ± 11.161  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7674.461     ± 73.442  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7382.133    ± 163.884  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        988.160     ± 52.217  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        682.216     ± 18.261  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6743.184   ± 2375.189  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3683.663    ± 252.455  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5634.848    ± 141.293  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34248.133    ± 409.858  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34790.216     ± 58.545  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     626300.925   ± 2891.559  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     649462.013   ± 7493.645  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     650524.632  ± 28566.604  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     668566.122  ± 26408.850  ops/s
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
