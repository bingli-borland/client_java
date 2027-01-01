# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2027-01-01T10:49:21Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 75.59K | ± 1.62K | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.74K | ± 1.00K | ops/s | 1.1x slower |
| prometheusAdd | 62.01K | ± 1.71K | ops/s | 1.2x slower |
| codahaleIncNoLabels | 57.51K | ± 764.07 | ops/s | 1.3x slower |
| simpleclientInc | 7.70K | ± 58.66 | ops/s | 9.8x slower |
| simpleclientNoLabelsInc | 7.62K | ± 200.14 | ops/s | 9.9x slower |
| simpleclientAdd | 7.60K | ± 222.84 | ops/s | 9.9x slower |
| openTelemetryInc | 6.09K | ± 1.34K | ops/s | 12x slower |
| openTelemetryIncNoLabels | 5.96K | ± 607.27 | ops/s | 13x slower |
| openTelemetryAdd | 4.59K | ± 190.79 | ops/s | 16x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 7.14K | ± 1.29K | ops/s | **fastest** |
| simpleclient | 5.60K | ± 252.57 | ops/s | 1.3x slower |
| prometheusNative | 3.75K | ± 281.65 | ops/s | 1.9x slower |
| openTelemetryClassic | 959.59 | ± 11.36 | ops/s | 7.4x slower |
| openTelemetryExponential | 717.78 | ± 8.75 | ops/s | 9.9x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.90K | ± 376.97 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.55K | ± 199.82 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 686.94K | ± 7.05K | ops/s | **fastest** |
| prometheusWriteToByteArray | 673.21K | ± 8.07K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 632.07K | ± 10.32K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 620.07K | ± 11.77K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      57509.786    ± 764.071  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       4592.689    ± 190.785  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       6090.744   ± 1342.408  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5959.352    ± 607.267  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62007.492   ± 1714.696  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      75585.571   ± 1623.584  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66736.168   ± 1003.912  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7597.716    ± 222.835  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7695.150     ± 58.665  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7616.742    ± 200.143  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        959.594     ± 11.364  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        717.778      ± 8.755  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7137.637   ± 1286.511  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3753.850    ± 281.649  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5602.271    ± 252.572  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34551.221    ± 199.815  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34897.648    ± 376.969  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     620067.222  ± 11774.802  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     632071.958  ± 10316.145  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     673206.079   ± 8074.488  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     686940.610   ± 7054.342  ops/s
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
