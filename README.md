# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-06T11:25:24Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 34.12K | ± 1.18K | ops/s | **fastest** |
| prometheusAdd | 34.09K | ± 169.64 | ops/s | 1.0x slower |
| prometheusInc | 33.20K | ± 77.31 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.10K | ± 142.27 | ops/s | 1.1x slower |
| simpleclientInc | 7.61K | ± 53.80 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.59K | ± 11.72 | ops/s | 4.5x slower |
| simpleclientAdd | 7.51K | ± 55.73 | ops/s | 4.5x slower |
| openTelemetryInc | 2.92K | ± 400.01 | ops/s | 12x slower |
| openTelemetryIncNoLabels | 2.81K | ± 521.59 | ops/s | 12x slower |
| openTelemetryAdd | 2.78K | ± 404.26 | ops/s | 12x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.25K | ± 33.52 | ops/s | **fastest** |
| prometheusClassic | 3.26K | ± 1.82K | ops/s | 1.6x slower |
| prometheusNative | 2.25K | ± 140.32 | ops/s | 2.3x slower |
| openTelemetryClassic | 436.53 | ± 32.10 | ops/s | 12x slower |
| openTelemetryExponential | 301.91 | ± 5.33 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 24.19K | ± 68.28 | ops/s | **fastest** |
| prometheusWriteToNull | 24.14K | ± 72.60 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 432.50K | ± 7.49K | ops/s | **fastest** |
| prometheusWriteToNull | 428.21K | ± 1.39K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 411.97K | ± 6.45K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 408.64K | ± 7.12K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      34123.928   ± 1178.974  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2782.550    ± 404.258  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2916.656    ± 400.011  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2814.991    ± 521.591  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34085.285    ± 169.642  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33200.901     ± 77.315  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32103.728    ± 142.273  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7510.537     ± 55.726  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7609.208     ± 53.798  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7589.188     ± 11.724  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        436.532     ± 32.100  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        301.912      ± 5.329  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3259.206   ± 1816.649  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2246.290    ± 140.317  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5245.462     ± 33.518  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      24189.111     ± 68.277  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24136.365     ± 72.596  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     411973.610   ± 6450.087  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     408635.406   ± 7124.663  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     432501.710   ± 7494.195  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     428212.556   ± 1385.143  ops/s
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
