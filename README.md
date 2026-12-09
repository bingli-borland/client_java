# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-09T15:51:09Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 33.70K | ± 146.34 | ops/s | **fastest** |
| codahaleIncNoLabels | 33.11K | ± 1.83K | ops/s | 1.0x slower |
| prometheusInc | 32.83K | ± 84.24 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.57K | ± 1.16K | ops/s | 1.0x slower |
| simpleclientInc | 7.57K | ± 29.01 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.53K | ± 31.96 | ops/s | 4.5x slower |
| simpleclientAdd | 7.44K | ± 44.68 | ops/s | 4.5x slower |
| openTelemetryInc | 2.57K | ± 621.98 | ops/s | 13x slower |
| openTelemetryIncNoLabels | 2.51K | ± 97.63 | ops/s | 13x slower |
| openTelemetryAdd | 2.32K | ± 402.70 | ops/s | 15x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.23K | ± 46.99 | ops/s | **fastest** |
| prometheusClassic | 3.20K | ± 293.67 | ops/s | 1.6x slower |
| prometheusNative | 2.14K | ± 459.66 | ops/s | 2.4x slower |
| openTelemetryClassic | 391.60 | ± 51.69 | ops/s | 13x slower |
| openTelemetryExponential | 303.27 | ± 24.81 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 23.82K | ± 48.39 | ops/s | **fastest** |
| prometheusWriteToNull | 23.81K | ± 59.35 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 423.13K | ± 4.53K | ops/s | **fastest** |
| prometheusWriteToByteArray | 417.05K | ± 2.41K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 390.06K | ± 1.32K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 389.94K | ± 1.35K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33108.456   ± 1831.358  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2322.486    ± 402.696  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2566.891    ± 621.980  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2512.516     ± 97.628  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33702.244    ± 146.341  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      32832.934     ± 84.238  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32570.544   ± 1160.222  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7436.052     ± 44.675  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7568.743     ± 29.014  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7532.845     ± 31.957  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        391.604     ± 51.690  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        303.273     ± 24.812  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3200.681    ± 293.670  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2135.558    ± 459.662  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5229.207     ± 46.992  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23824.364     ± 48.395  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23813.552     ± 59.353  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     390059.400   ± 1322.919  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     389939.895   ± 1345.075  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     417046.206   ± 2410.187  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     423129.803   ± 4532.126  ops/s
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
