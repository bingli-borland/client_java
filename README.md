# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-21T09:57:07Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 31.36K | ± 27.71 | ops/s | **fastest** |
| prometheusNoLabelsInc | 30.65K | ± 1.22K | ops/s | 1.0x slower |
| codahaleIncNoLabels | 28.88K | ± 217.62 | ops/s | 1.1x slower |
| prometheusAdd | 28.19K | ± 76.95 | ops/s | 1.1x slower |
| simpleclientInc | 6.29K | ± 149.73 | ops/s | 5.0x slower |
| simpleclientAdd | 6.10K | ± 144.85 | ops/s | 5.1x slower |
| simpleclientNoLabelsInc | 5.94K | ± 73.76 | ops/s | 5.3x slower |
| openTelemetryIncNoLabels | 2.68K | ± 116.94 | ops/s | 12x slower |
| openTelemetryInc | 2.57K | ± 153.97 | ops/s | 12x slower |
| openTelemetryAdd | 2.38K | ± 278.86 | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.12K | ± 154.48 | ops/s | **fastest** |
| prometheusClassic | 3.01K | ± 1.08K | ops/s | 1.4x slower |
| prometheusNative | 2.17K | ± 18.89 | ops/s | 1.9x slower |
| openTelemetryClassic | 602.37 | ± 11.05 | ops/s | 6.8x slower |
| openTelemetryExponential | 447.66 | ± 19.60 | ops/s | 9.2x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 18.12K | ± 48.66 | ops/s | **fastest** |
| openMetricsWriteToNull | 18.00K | ± 147.24 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 295.29K | ± 5.93K | ops/s | **fastest** |
| prometheusWriteToNull | 292.25K | ± 3.66K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 283.05K | ± 3.51K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 276.36K | ± 2.32K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      28884.612    ± 217.624  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2380.350    ± 278.857  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2565.036    ± 153.967  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2684.946    ± 116.940  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      28190.302     ± 76.946  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      31355.594     ± 27.706  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      30647.177   ± 1222.203  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6095.059    ± 144.850  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6292.219    ± 149.733  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       5938.758     ± 73.755  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        602.367     ± 11.048  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        447.659     ± 19.598  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3010.028   ± 1080.395  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2171.728     ± 18.888  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4120.462    ± 154.481  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      18002.467    ± 147.242  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      18124.825     ± 48.656  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     276362.828   ± 2324.854  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     283047.090   ± 3506.253  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     295290.492   ± 5925.710  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     292248.033   ± 3661.630  ops/s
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
