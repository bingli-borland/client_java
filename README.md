# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-11-23T11:49:55Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1014-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 33.90K | ± 107.82 | ops/s | **fastest** |
| prometheusInc | 32.98K | ± 157.73 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 32.38K | ± 839.01 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.01K | ± 72.18 | ops/s | 1.1x slower |
| simpleclientNoLabelsInc | 7.54K | ± 46.53 | ops/s | 4.5x slower |
| simpleclientInc | 7.51K | ± 100.20 | ops/s | 4.5x slower |
| simpleclientAdd | 7.41K | ± 39.73 | ops/s | 4.6x slower |
| openTelemetryInc | 2.88K | ± 74.93 | ops/s | 12x slower |
| openTelemetryAdd | 2.78K | ± 278.39 | ops/s | 12x slower |
| openTelemetryIncNoLabels | 2.59K | ± 371.13 | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.26K | ± 43.19 | ops/s | **fastest** |
| prometheusClassic | 3.07K | ± 148.44 | ops/s | 1.7x slower |
| prometheusNative | 2.29K | ± 526.66 | ops/s | 2.3x slower |
| openTelemetryClassic | 389.14 | ± 25.16 | ops/s | 14x slower |
| openTelemetryExponential | 318.39 | ± 11.60 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 23.89K | ± 82.69 | ops/s | **fastest** |
| prometheusWriteToNull | 23.84K | ± 64.43 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 421.40K | ± 2.28K | ops/s | **fastest** |
| prometheusWriteToByteArray | 419.72K | ± 1.19K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 401.77K | ± 5.64K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 392.43K | ± 1.67K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32375.975    ± 839.007  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2779.203    ± 278.390  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2877.960     ± 74.927  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2586.654    ± 371.133  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33896.721    ± 107.820  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      32979.805    ± 157.727  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32012.394     ± 72.177  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7408.444     ± 39.730  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7506.642    ± 100.203  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7541.667     ± 46.531  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        389.143     ± 25.161  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        318.392     ± 11.599  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3070.217    ± 148.442  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2287.639    ± 526.660  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5258.170     ± 43.188  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23891.606     ± 82.685  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23840.021     ± 64.426  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     392434.393   ± 1666.932  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     401771.114   ± 5644.040  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     419722.001   ± 1187.314  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     421395.696   ± 2278.751  ops/s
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
