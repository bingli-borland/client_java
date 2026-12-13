# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-13T17:04:43Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 7763 64-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 64.47K | ± 616.09 | ops/s | **fastest** |
| prometheusNoLabelsInc | 57.02K | ± 113.23 | ops/s | 1.1x slower |
| prometheusAdd | 51.34K | ± 279.24 | ops/s | 1.3x slower |
| codahaleIncNoLabels | 49.14K | ± 1.62K | ops/s | 1.3x slower |
| simpleclientInc | 6.50K | ± 15.96 | ops/s | 9.9x slower |
| simpleclientNoLabelsInc | 6.30K | ± 173.33 | ops/s | 10x slower |
| simpleclientAdd | 6.24K | ± 252.24 | ops/s | 10x slower |
| openTelemetryInc | 3.48K | ± 434.59 | ops/s | 19x slower |
| openTelemetryIncNoLabels | 3.40K | ± 157.51 | ops/s | 19x slower |
| openTelemetryAdd | 3.21K | ± 156.63 | ops/s | 20x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 4.45K | ± 956.71 | ops/s | **fastest** |
| simpleclient | 4.37K | ± 82.24 | ops/s | 1.0x slower |
| prometheusNative | 3.00K | ± 173.97 | ops/s | 1.5x slower |
| openTelemetryClassic | 826.30 | ± 8.48 | ops/s | 5.4x slower |
| openTelemetryExponential | 655.71 | ± 105.01 | ops/s | 6.8x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 24.23K | ± 690.58 | ops/s | **fastest** |
| openMetricsWriteToNull | 23.50K | ± 392.08 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 465.16K | ± 1.33K | ops/s | **fastest** |
| prometheusWriteToByteArray | 459.73K | ± 2.78K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 445.76K | ± 5.19K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 435.86K | ± 3.94K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      49135.759   ± 1615.208  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       3211.759    ± 156.634  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       3483.693    ± 434.588  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       3396.653    ± 157.511  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      51335.363    ± 279.239  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      64470.946    ± 616.086  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      57020.703    ± 113.230  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       6237.537    ± 252.243  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       6500.131     ± 15.964  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       6300.973    ± 173.326  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        826.304      ± 8.482  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        655.711    ± 105.006  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       4448.761    ± 956.714  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2997.703    ± 173.971  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       4374.931     ± 82.243  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23496.117    ± 392.082  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      24233.799    ± 690.575  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     435857.680   ± 3939.588  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     445757.981   ± 5189.315  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     459727.603   ± 2783.812  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     465156.899   ± 1334.849  ops/s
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
