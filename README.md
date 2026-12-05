# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-05T11:44:06Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 77.84K | ± 875.50 | ops/s | **fastest** |
| prometheusNoLabelsInc | 67.10K | ± 546.97 | ops/s | 1.2x slower |
| prometheusAdd | 62.70K | ± 914.81 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 47.28K | ± 14.69K | ops/s | 1.6x slower |
| simpleclientInc | 7.91K | ± 122.36 | ops/s | 9.8x slower |
| simpleclientNoLabelsInc | 7.58K | ± 132.65 | ops/s | 10x slower |
| simpleclientAdd | 7.07K | ± 193.97 | ops/s | 11x slower |
| openTelemetryInc | 6.16K | ± 1.56K | ops/s | 13x slower |
| openTelemetryIncNoLabels | 5.48K | ± 107.64 | ops/s | 14x slower |
| openTelemetryAdd | 4.53K | ± 112.88 | ops/s | 17x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 7.18K | ± 958.76 | ops/s | **fastest** |
| simpleclient | 5.76K | ± 208.05 | ops/s | 1.2x slower |
| prometheusNative | 3.54K | ± 226.08 | ops/s | 2.0x slower |
| openTelemetryClassic | 989.44 | ± 32.76 | ops/s | 7.3x slower |
| openTelemetryExponential | 722.19 | ± 19.49 | ops/s | 9.9x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.62K | ± 491.25 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.03K | ± 252.43 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 676.15K | ± 7.54K | ops/s | **fastest** |
| prometheusWriteToByteArray | 656.88K | ± 12.69K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 640.24K | ± 8.17K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 618.01K | ± 7.27K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      47277.013  ± 14688.350  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       4525.221    ± 112.875  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       6159.905   ± 1561.159  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5481.294    ± 107.640  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62698.273    ± 914.811  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      77838.819    ± 875.501  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      67096.452    ± 546.966  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7066.598    ± 193.967  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7908.920    ± 122.362  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7582.406    ± 132.653  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        989.439     ± 32.760  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        722.194     ± 19.487  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7179.004    ± 958.756  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3543.613    ± 226.075  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5756.255    ± 208.054  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34026.809    ± 252.427  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34617.200    ± 491.245  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     618006.457   ± 7271.162  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     640241.678   ± 8165.923  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     656880.708  ± 12693.422  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     676148.066   ± 7543.779  ops/s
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
