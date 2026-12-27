# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-27T09:49:09Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 75.56K | ± 1.60K | ops/s | **fastest** |
| prometheusNoLabelsInc | 67.16K | ± 657.09 | ops/s | 1.1x slower |
| prometheusAdd | 62.55K | ± 1.19K | ops/s | 1.2x slower |
| codahaleIncNoLabels | 56.70K | ± 152.53 | ops/s | 1.3x slower |
| simpleclientInc | 7.79K | ± 89.23 | ops/s | 9.7x slower |
| simpleclientAdd | 7.54K | ± 479.79 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 7.49K | ± 11.78 | ops/s | 10x slower |
| openTelemetryIncNoLabels | 6.80K | ± 1.03K | ops/s | 11x slower |
| openTelemetryInc | 5.92K | ± 1.36K | ops/s | 13x slower |
| openTelemetryAdd | 5.81K | ± 1.10K | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.75K | ± 1.96K | ops/s | **fastest** |
| simpleclient | 5.58K | ± 125.96 | ops/s | 1.2x slower |
| prometheusNative | 3.69K | ± 271.46 | ops/s | 1.8x slower |
| openTelemetryClassic | 932.78 | ± 13.45 | ops/s | 7.2x slower |
| openTelemetryExponential | 689.84 | ± 16.78 | ops/s | 9.8x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.80K | ± 367.13 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.16K | ± 438.18 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 682.61K | ± 13.35K | ops/s | **fastest** |
| prometheusWriteToByteArray | 651.89K | ± 3.89K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 635.65K | ± 10.24K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 616.05K | ± 9.23K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      56699.757    ± 152.535  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       5812.791   ± 1100.476  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5917.277   ± 1363.316  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       6796.857   ± 1032.093  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      62545.448   ± 1191.621  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      75564.712   ± 1598.692  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      67162.453    ± 657.089  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7537.210    ± 479.788  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7793.383     ± 89.233  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7493.299     ± 11.780  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        932.777     ± 13.452  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        689.838     ± 16.780  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6750.021   ± 1957.245  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3689.453    ± 271.461  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5583.468    ± 125.956  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34161.412    ± 438.177  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34801.538    ± 367.130  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     616053.308   ± 9233.007  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     635654.052  ± 10238.976  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     651887.086   ± 3886.167  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     682608.457  ± 13348.834  ops/s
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
