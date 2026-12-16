# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-16T14:37:54Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 33.93K | ± 280.58 | ops/s | **fastest** |
| prometheusInc | 33.32K | ± 560.35 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 32.58K | ± 840.62 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.26K | ± 593.16 | ops/s | 1.1x slower |
| simpleclientInc | 7.49K | ± 65.32 | ops/s | 4.5x slower |
| simpleclientAdd | 7.46K | ± 35.18 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.43K | ± 90.26 | ops/s | 4.6x slower |
| openTelemetryIncNoLabels | 3.16K | ± 372.27 | ops/s | 11x slower |
| openTelemetryAdd | 2.83K | ± 414.54 | ops/s | 12x slower |
| openTelemetryInc | 2.51K | ± 246.51 | ops/s | 14x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.24K | ± 38.04 | ops/s | **fastest** |
| prometheusClassic | 2.44K | ± 811.04 | ops/s | 2.1x slower |
| prometheusNative | 2.41K | ± 217.53 | ops/s | 2.2x slower |
| openTelemetryClassic | 370.79 | ± 27.44 | ops/s | 14x slower |
| openTelemetryExponential | 310.73 | ± 13.24 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 23.94K | ± 67.77 | ops/s | **fastest** |
| prometheusWriteToNull | 23.91K | ± 54.99 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 422.45K | ± 1.34K | ops/s | **fastest** |
| prometheusWriteToNull | 421.96K | ± 2.57K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 394.12K | ± 2.66K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 392.66K | ± 1.87K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      32575.084    ± 840.621  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2826.071    ± 414.537  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2507.527    ± 246.510  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       3157.423    ± 372.275  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33930.104    ± 280.584  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33317.791    ± 560.348  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32255.571    ± 593.160  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7459.382     ± 35.183  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7487.452     ± 65.318  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7428.332     ± 90.255  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        370.791     ± 27.442  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        310.726     ± 13.244  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       2440.781    ± 811.042  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2408.178    ± 217.533  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5241.118     ± 38.036  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23944.427     ± 67.768  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23914.462     ± 54.986  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     394117.559   ± 2660.444  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     392660.542   ± 1872.815  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     422451.756   ± 1340.433  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     421961.553   ± 2567.289  ops/s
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
