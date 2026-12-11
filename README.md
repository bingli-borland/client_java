# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-11T19:11:31Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** Intel(R) Xeon(R) 6975P-C, 4 cores, 15 GB RAM
- **OS:** Linux 7.0.0-1018-aws

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusAdd | 33.81K | ± 198.10 | ops/s | **fastest** |
| prometheusInc | 33.10K | ± 259.36 | ops/s | 1.0x slower |
| prometheusNoLabelsInc | 32.91K | ± 766.57 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 31.80K | ± 235.98 | ops/s | 1.1x slower |
| simpleclientInc | 7.54K | ± 51.23 | ops/s | 4.5x slower |
| simpleclientNoLabelsInc | 7.53K | ± 22.62 | ops/s | 4.5x slower |
| simpleclientAdd | 7.47K | ± 40.76 | ops/s | 4.5x slower |
| openTelemetryInc | 2.65K | ± 473.10 | ops/s | 13x slower |
| openTelemetryAdd | 2.40K | ± 273.49 | ops/s | 14x slower |
| openTelemetryIncNoLabels | 2.35K | ± 179.12 | ops/s | 14x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| simpleclient | 5.25K | ± 85.49 | ops/s | **fastest** |
| prometheusClassic | 3.21K | ± 230.20 | ops/s | 1.6x slower |
| prometheusNative | 2.11K | ± 185.25 | ops/s | 2.5x slower |
| openTelemetryClassic | 405.27 | ± 25.07 | ops/s | 13x slower |
| openTelemetryExponential | 309.70 | ± 13.04 | ops/s | 17x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 23.90K | ± 51.50 | ops/s | **fastest** |
| prometheusWriteToNull | 23.80K | ± 37.13 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 421.94K | ± 2.30K | ops/s | **fastest** |
| prometheusWriteToByteArray | 420.55K | ± 1.47K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 397.43K | ± 1.78K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 395.40K | ± 1.73K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      31803.504    ± 235.982  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       2398.325    ± 273.489  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       2645.849    ± 473.096  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       2349.542    ± 179.123  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      33813.068    ± 198.102  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      33099.695    ± 259.360  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      32906.131    ± 766.567  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7469.545     ± 40.759  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7543.216     ± 51.225  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7530.305     ± 22.624  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        405.267     ± 25.067  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        309.701     ± 13.042  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       3214.845    ± 230.198  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       2112.221    ± 185.250  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5245.351     ± 85.487  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      23895.996     ± 51.498  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      23799.317     ± 37.130  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     397427.635   ± 1777.058  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     395396.477   ± 1726.646  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     420547.362   ± 1470.132  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     421936.535   ± 2303.400  ops/s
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
