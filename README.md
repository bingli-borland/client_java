# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-25T12:19:51Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1014-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 34.20K | ± 489.95 | ops/s | **fastest** |
| prometheusInc | 33.03K | ± 121.81 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.52K | ± 725.35 | ops/s | 1.1x slower |
| codahaleIncNoLabels | 31.81K | ± 181.60 | ops/s | 1.1x slower |
| simpleclientInc | 7.62K | ± 21.08 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.59K | ± 23.07 | ops/s | 4.5x slower |
| simpleclientAdd | 7.48K | ± 115.78 | ops/s | 4.6x slower |
| openTelemetryInc | 2.72K | ± 470.29 | ops/s | 13x slower |
| openTelemetryIncNoLabels | 2.70K | ± 350.13 | ops/s | 13x slower |
| openTelemetryAdd | 2.68K | ± 207.95 | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.28K | ± 44.13 | ops/s | **fastest** |
| prometheusClassic | 3.70K | ± 2.34K | ops/s | 1.4x slower |
| prometheusNative | 1.91K | ± 159.72 | ops/s | 2.8x slower |
| openTelemetryClassic | 365.29 | ± 13.01 | ops/s | 14x slower |
| openTelemetryExponential | 309.47 | ± 22.03 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 24.03K | ± 54.29 | ops/s | **fastest** |
| prometheusWriteToNull | 23.98K | ± 55.66 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 427.59K | ± 4.08K | ops/s | **fastest** |
| prometheusWriteToNull | 423.05K | ± 1.81K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 415.04K | ± 5.89K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 395.80K | ± 2.94K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      31810.066    ± 181.605  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2682.699    ± 207.952  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2719.501    ± 470.295  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2699.797    ± 350.135  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      34202.778    ± 489.948  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33028.166    ± 121.810  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32521.298    ± 725.353  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7484.638    ± 115.780  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7622.261     ± 21.080  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7588.107     ± 23.068  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        365.295     ± 13.007  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        309.473     ± 22.032  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3699.101   ± 2343.488  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       1910.148    ± 159.720  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5276.484     ± 44.126  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      24031.676     ± 54.290  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23983.637     ± 55.662  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     415039.888   ± 5894.553  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     395803.292   ± 2935.725  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     427593.504   ± 4081.555  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     423046.756   ± 1810.931  ops/s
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
