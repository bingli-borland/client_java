# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-12T18:02:24Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| codahaleIncNoLabels | 26.58K | ± 144.38 | ops/s | **fastest** |
| prometheusNoLabelsInc | 25.67K | ± 241.78 | ops/s | 1.0x slower |
| prometheusInc | 25.66K | ± 52.74 | ops/s | 1.0x slower |
| prometheusAdd | 25.03K | ± 180.10 | ops/s | 1.1x slower |
| simpleclientInc | 6.42K | ± 75.47 | ops/s | 4.1x slower |
| simpleclientNoLabelsInc | 6.28K | ± 85.52 | ops/s | 4.2x slower |
| simpleclientAdd | 6.26K | ± 143.46 | ops/s | 4.2x slower |
| openTelemetryAdd | 2.37K | ± 100.28 | ops/s | 11x slower |
| openTelemetryIncNoLabels | 2.16K | ± 321.09 | ops/s | 12x slower |
| openTelemetryInc | 1.96K | ± 30.04 | ops/s | 14x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.06K | ± 20.70 | ops/s | **fastest** |
| prometheusClassic | 2.28K | ± 310.58 | ops/s | 1.8x slower |
| prometheusNative | 2.01K | ± 324.79 | ops/s | 2.0x slower |
| openTelemetryClassic | 500.60 | ± 15.38 | ops/s | 8.1x slower |
| openTelemetryExponential | 354.25 | ± 6.62 | ops/s | 11x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 17.33K | ± 42.37 | ops/s | **fastest** |
| openMetricsWriteToNull | 17.28K | ± 58.41 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 291.86K | ± 2.43K | ops/s | **fastest** |
| prometheusWriteToByteArray | 287.93K | ± 1.52K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 272.77K | ± 1.33K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 270.61K | ± 1.94K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      26583.143    ± 144.383  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2371.816    ± 100.285  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       1961.225     ± 30.042  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2164.550    ± 321.089  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      25025.924    ± 180.104  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      25657.306     ± 52.740  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      25673.784    ± 241.782  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6259.645    ± 143.457  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6418.069     ± 75.469  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6282.146     ± 85.519  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        500.598     ± 15.378  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        354.254      ± 6.618  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2277.991    ± 310.581  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2011.109    ± 324.786  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4061.672     ± 20.696  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      17278.833     ± 58.405  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      17326.958     ± 42.370  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     270605.074   ± 1936.072  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     272767.071   ± 1329.360  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     287930.562   ± 1523.624  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     291862.525   ± 2431.971  ops/s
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
