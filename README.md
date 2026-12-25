# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-25T10:06:31Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.08K | ± 108.26 | ops/s | **fastest** |
| codahaleIncNoLabels | 33.53K | ± 1.36K | ops/s | 1.0x slower |
| prometheusInc | 33.23K | ± 334.15 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.53K | ± 891.23 | ops/s | 1.0x slower |
| simpleclientAdd | 7.57K | ± 100.79 | ops/s | 4.5x slower |
| simpleclientInc | 7.56K | ± 73.82 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.55K | ± 7.65 | ops/s | 4.5x slower |
| openTelemetryIncNoLabels | 2.93K | ± 405.92 | ops/s | 12x slower |
| openTelemetryAdd | 2.56K | ± 539.90 | ops/s | 13x slower |
| openTelemetryInc | 2.47K | ± 234.98 | ops/s | 14x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.24K | ± 37.22 | ops/s | **fastest** |
| prometheusClassic | 2.86K | ± 187.80 | ops/s | 1.8x slower |
| prometheusNative | 2.28K | ± 272.30 | ops/s | 2.3x slower |
| openTelemetryClassic | 389.86 | ± 31.69 | ops/s | 13x slower |
| openTelemetryExponential | 302.95 | ± 16.76 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 24.07K | ± 45.60 | ops/s | **fastest** |
| prometheusWriteToNull | 24.02K | ± 51.97 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 435.90K | ± 1.93K | ops/s | **fastest** |
| prometheusWriteToByteArray | 435.49K | ± 5.25K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 400.67K | ± 6.99K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 397.41K | ± 3.38K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      33530.100   ± 1359.930  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2560.146    ± 539.900  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2472.724    ± 234.976  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2930.548    ± 405.923  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34081.383    ± 108.264  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33232.983    ± 334.149  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32528.228    ± 891.225  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7566.429    ± 100.791  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7559.614     ± 73.818  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7549.955      ± 7.654  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        389.862     ± 31.695  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        302.948     ± 16.765  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2858.155    ± 187.802  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2275.426    ± 272.301  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5244.850     ± 37.220  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      24067.125     ± 45.598  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24018.859     ± 51.966  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     397414.654   ± 3379.479  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     400673.842   ± 6991.448  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     435493.239   ± 5245.913  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     435900.376   ± 1927.105  ops/s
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
