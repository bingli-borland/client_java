# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-18T09:13:20Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 67.50K | ± 1.53K | ops/s | **fastest** |
| prometheusNoLabelsInc | 65.71K | ± 440.54 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 60.36K | ± 1.18K | ops/s | 1.1x slower |
| prometheusAdd | 57.80K | ± 1.84K | ops/s | 1.2x slower |
| simpleclientInc | 10.59K | ± 444.96 | ops/s | 6.4x slower |
| simpleclientNoLabelsInc | 10.48K | ± 177.48 | ops/s | 6.4x slower |
| simpleclientAdd | 10.39K | ± 118.54 | ops/s | 6.5x slower |
| openTelemetryInc | 6.14K | ± 832.67 | ops/s | 11x slower |
| openTelemetryIncNoLabels | 6.03K | ± 784.06 | ops/s | 11x slower |
| openTelemetryAdd | 5.27K | ± 916.67 | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 8.85K | ± 2.48K | ops/s | **fastest** |
| simpleclient | 6.82K | ± 166.97 | ops/s | 1.3x slower |
| prometheusNative | 4.78K | ± 371.95 | ops/s | 1.8x slower |
| openTelemetryClassic | 943.51 | ± 32.23 | ops/s | 9.4x slower |
| openTelemetryExponential | 725.56 | ± 12.71 | ops/s | 12x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 33.56K | ± 362.30 | ops/s | **fastest** |
| prometheusWriteToNull | 32.92K | ± 519.88 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 737.80K | ± 36.94K | ops/s | **fastest** |
| prometheusWriteToNull | 730.50K | ± 41.18K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 680.25K | ± 37.73K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 641.08K | ± 45.12K | ops/s | 1.2x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      60357.719   ± 1180.606  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       5273.376    ± 916.673  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       6142.368    ± 832.668  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       6032.619    ± 784.056  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      57801.601   ± 1837.486  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      67500.114   ± 1525.916  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      65706.388    ± 440.536  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10386.745    ± 118.538  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      10594.815    ± 444.961  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10479.574    ± 177.483  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        943.510     ± 32.227  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        725.557     ± 12.713  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       8846.072   ± 2484.696  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       4782.312    ± 371.954  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       6824.558    ± 166.970  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      33557.495    ± 362.300  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      32919.947    ± 519.877  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     680251.748  ± 37732.439  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     641078.973  ± 45121.542  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     737796.591  ± 36936.592  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     730501.350  ± 41182.855  ops/s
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
