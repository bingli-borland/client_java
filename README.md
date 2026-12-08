# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-08T14:17:40Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 66.42K | ± 537.39 | ops/s | **fastest** |
| prometheusNoLabelsInc | 56.72K | ± 401.68 | ops/s | 1.2x slower |
| prometheusAdd | 49.19K | ± 3.82K | ops/s | 1.4x slower |
| codahaleIncNoLabels | 48.64K | ± 1.45K | ops/s | 1.4x slower |
| simpleclientInc | 6.47K | ± 27.63 | ops/s | 10x slower |
| simpleclientAdd | 6.39K | ± 56.01 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 6.33K | ± 111.90 | ops/s | 10x slower |
| openTelemetryAdd | 3.48K | ± 429.49 | ops/s | 19x slower |
| openTelemetryIncNoLabels | 3.42K | ± 680.49 | ops/s | 19x slower |
| openTelemetryInc | 3.10K | ± 131.01 | ops/s | 21x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.83K | ± 1.79K | ops/s | **fastest** |
| simpleclient | 4.38K | ± 52.12 | ops/s | 1.3x slower |
| prometheusNative | 2.95K | ± 281.21 | ops/s | 2.0x slower |
| openTelemetryClassic | 816.41 | ± 16.07 | ops/s | 7.1x slower |
| openTelemetryExponential | 628.96 | ± 83.62 | ops/s | 9.3x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 23.85K | ± 780.52 | ops/s | **fastest** |
| prometheusWriteToNull | 23.02K | ± 897.71 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 448.49K | ± 6.95K | ops/s | **fastest** |
| prometheusWriteToByteArray | 439.64K | ± 4.19K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 426.59K | ± 3.98K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 425.59K | ± 6.18K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      48635.744   ± 1450.305  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       3475.267    ± 429.490  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       3098.824    ± 131.015  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       3422.111    ± 680.487  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      49192.966   ± 3815.209  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      66422.882    ± 537.389  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      56723.778    ± 401.683  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6393.028     ± 56.015  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6472.613     ± 27.625  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6330.671    ± 111.896  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        816.411     ± 16.065  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        628.960     ± 83.619  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5831.535   ± 1794.334  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2949.162    ± 281.210  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4375.818     ± 52.124  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23853.530    ± 780.523  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23016.971    ± 897.707  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     426587.625   ± 3980.152  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     425591.664   ± 6184.516  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     439638.921   ± 4190.519  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     448485.457   ± 6950.649  ops/s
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
