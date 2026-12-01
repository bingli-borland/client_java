# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-01T20:15:34Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 62.88K | ± 3.04K | ops/s | **fastest** |
| prometheusNoLabelsInc | 55.85K | ± 912.11 | ops/s | 1.1x slower |
| prometheusAdd | 51.46K | ± 133.80 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 49.17K | ± 605.83 | ops/s | 1.3x slower |
| simpleclientInc | 6.46K | ± 31.50 | ops/s | 9.7x slower |
| simpleclientNoLabelsInc | 6.38K | ± 143.10 | ops/s | 9.9x slower |
| simpleclientAdd | 6.25K | ± 208.57 | ops/s | 10x slower |
| openTelemetryInc | 3.57K | ± 654.43 | ops/s | 18x slower |
| openTelemetryAdd | 3.48K | ± 117.89 | ops/s | 18x slower |
| openTelemetryIncNoLabels | 3.43K | ± 140.52 | ops/s | 18x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.20K | ± 1.29K | ops/s | **fastest** |
| simpleclient | 4.43K | ± 30.73 | ops/s | 1.4x slower |
| prometheusNative | 2.76K | ± 359.89 | ops/s | 2.2x slower |
| openTelemetryClassic | 821.38 | ± 26.53 | ops/s | 7.5x slower |
| openTelemetryExponential | 618.16 | ± 96.17 | ops/s | 10x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 24.10K | ± 101.75 | ops/s | **fastest** |
| openMetricsWriteToNull | 22.79K | ± 614.66 | ops/s | 1.1x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 450.57K | ± 6.63K | ops/s | **fastest** |
| prometheusWriteToByteArray | 444.44K | ± 18.05K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 425.91K | ± 3.28K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 413.09K | ± 21.96K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      49170.189    ± 605.830  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       3482.193    ± 117.893  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       3574.290    ± 654.428  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       3431.098    ± 140.522  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51455.999    ± 133.802  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      62875.245   ± 3044.065  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      55849.659    ± 912.109  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6245.508    ± 208.574  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6461.957     ± 31.505  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6380.620    ± 143.104  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        821.377     ± 26.530  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        618.163     ± 96.173  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6198.368   ± 1285.441  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2759.367    ± 359.889  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4429.158     ± 30.734  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      22791.556    ± 614.660  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24099.970    ± 101.748  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     425909.234   ± 3282.334  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     413086.401  ± 21957.706  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     444440.905  ± 18045.171  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     450572.680   ± 6631.652  ops/s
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
