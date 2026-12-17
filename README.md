# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-17T09:32:59Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** INTEL(R) XEON(R) PLATINUM 8573C, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 26.63K | ± 1.27K | ops/s | **fastest** |
| prometheusNoLabelsInc | 26.52K | ± 246.94 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 26.35K | ± 789.37 | ops/s | 1.0x slower |
| prometheusAdd | 25.73K | ± 212.45 | ops/s | 1.0x slower |
| simpleclientInc | 6.58K | ± 72.95 | ops/s | 4.0x slower |
| simpleclientNoLabelsInc | 6.53K | ± 91.99 | ops/s | 4.1x slower |
| simpleclientAdd | 6.40K | ± 75.76 | ops/s | 4.2x slower |
| openTelemetryIncNoLabels | 2.21K | ± 312.33 | ops/s | 12x slower |
| openTelemetryAdd | 2.17K | ± 263.12 | ops/s | 12x slower |
| openTelemetryInc | 2.16K | ± 224.42 | ops/s | 12x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 4.22K | ± 74.16 | ops/s | **fastest** |
| prometheusClassic | 2.48K | ± 995.57 | ops/s | 1.7x slower |
| prometheusNative | 2.19K | ± 115.77 | ops/s | 1.9x slower |
| openTelemetryClassic | 504.14 | ± 11.67 | ops/s | 8.4x slower |
| openTelemetryExponential | 376.09 | ± 23.49 | ops/s | 11x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 17.90K | ± 54.06 | ops/s | **fastest** |
| openMetricsWriteToNull | 17.86K | ± 47.33 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 298.44K | ± 2.70K | ops/s | **fastest** |
| prometheusWriteToByteArray | 294.82K | ± 2.22K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 280.43K | ± 2.08K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 278.35K | ± 1.55K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      26347.392    ± 789.374  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2167.095    ± 263.124  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2161.409    ± 224.425  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2205.163    ± 312.328  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      25725.597    ± 212.452  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      26631.216   ± 1266.070  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      26518.479    ± 246.944  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6396.023     ± 75.765  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6582.225     ± 72.954  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6527.451     ± 91.993  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        504.142     ± 11.669  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        376.088     ± 23.488  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2483.742    ± 995.571  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2188.711    ± 115.772  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4220.736     ± 74.165  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      17860.186     ± 47.328  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      17896.286     ± 54.060  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     278353.867   ± 1549.645  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     280434.563   ± 2078.030  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     294821.674   ± 2222.343  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     298443.380   ± 2695.094  ops/s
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
