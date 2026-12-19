# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-19T08:56:42Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 77.86K | ± 1.85K | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.87K | ± 896.16 | ops/s | 1.2x slower |
| prometheusAdd | 63.41K | ± 923.09 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 52.48K | ± 7.83K | ops/s | 1.5x slower |
| simpleclientInc | 7.87K | ± 3.48 | ops/s | 9.9x slower |
| simpleclientAdd | 7.78K | ± 70.09 | ops/s | 10x slower |
| simpleclientNoLabelsInc | 7.50K | ± 11.16 | ops/s | 10x slower |
| openTelemetryInc | 6.98K | ± 1.45K | ops/s | 11x slower |
| openTelemetryIncNoLabels | 5.22K | ± 26.54 | ops/s | 15x slower |
| openTelemetryAdd | 4.98K | ± 1.10K | ops/s | 16x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 6.85K | ± 1.97K | ops/s | **fastest** |
| simpleclient | 5.33K | ± 136.08 | ops/s | 1.3x slower |
| prometheusNative | 3.79K | ± 321.99 | ops/s | 1.8x slower |
| openTelemetryClassic | 976.66 | ± 33.72 | ops/s | 7.0x slower |
| openTelemetryExponential | 685.87 | ± 10.89 | ops/s | 10.0x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.87K | ± 254.30 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.55K | ± 173.02 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 687.78K | ± 3.58K | ops/s | **fastest** |
| prometheusWriteToByteArray | 672.07K | ± 4.61K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 639.94K | ± 4.70K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 622.69K | ± 12.99K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      52483.151   ± 7832.872  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       4976.391   ± 1097.034  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       6976.880   ± 1450.356  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5216.098     ± 26.537  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      63413.202    ± 923.086  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      77860.796   ± 1854.353  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66867.860    ± 896.159  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7781.614     ± 70.085  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7866.389      ± 3.483  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7504.454     ± 11.164  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        976.658     ± 33.720  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        685.867     ± 10.887  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       6849.640   ± 1968.447  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3788.654    ± 321.994  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5332.932    ± 136.082  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34545.038    ± 173.015  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34872.667    ± 254.297  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     622692.033  ± 12993.899  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     639937.808   ± 4703.801  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     672065.017   ± 4609.743  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     687784.651   ± 3576.868  ops/s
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
