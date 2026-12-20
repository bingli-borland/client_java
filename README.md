# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-20T09:06:07Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V74 80-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 75.14K | ± 3.22K | ops/s | **fastest** |
| prometheusNoLabelsInc | 66.86K | ± 1.02K | ops/s | 1.1x slower |
| prometheusAdd | 61.77K | ± 662.86 | ops/s | 1.2x slower |
| codahaleIncNoLabels | 57.43K | ± 1.28K | ops/s | 1.3x slower |
| simpleclientInc | 7.73K | ± 81.12 | ops/s | 9.7x slower |
| simpleclientNoLabelsInc | 7.49K | ± 19.52 | ops/s | 10x slower |
| simpleclientAdd | 7.44K | ± 356.25 | ops/s | 10x slower |
| openTelemetryInc | 5.64K | ± 1.35K | ops/s | 13x slower |
| openTelemetryIncNoLabels | 5.31K | ± 408.56 | ops/s | 14x slower |
| openTelemetryAdd | 4.95K | ± 977.97 | ops/s | 15x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 5.87K | ± 1.48K | ops/s | **fastest** |
| simpleclient | 5.81K | ± 92.70 | ops/s | 1.0x slower |
| prometheusNative | 3.79K | ± 325.20 | ops/s | 1.5x slower |
| openTelemetryClassic | 918.60 | ± 26.34 | ops/s | 6.4x slower |
| openTelemetryExponential | 668.50 | ± 16.06 | ops/s | 8.8x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 34.86K | ± 271.90 | ops/s | **fastest** |
| openMetricsWriteToNull | 34.44K | ± 266.10 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToNull | 691.31K | ± 8.88K | ops/s | **fastest** |
| prometheusWriteToByteArray | 668.10K | ± 10.12K | ops/s | 1.0x slower |
| openMetricsWriteToNull | 632.33K | ± 7.28K | ops/s | 1.1x slower |
| openMetricsWriteToByteArray | 628.02K | ± 5.52K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      57427.486   ± 1275.335  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       4945.102    ± 977.966  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5638.622   ± 1354.686  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5309.628    ± 408.562  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      61765.647    ± 662.865  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      75141.080   ± 3218.470  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      66864.251   ± 1024.146  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15       7440.461    ± 356.246  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15       7732.079     ± 81.119  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15       7492.717     ± 19.520  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15        918.601     ± 26.339  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        668.500     ± 16.058  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       5866.492   ± 1475.778  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       3793.961    ± 325.202  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       5810.769     ± 92.698  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34444.166    ± 266.098  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34863.927    ± 271.899  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     628017.390   ± 5515.858  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     632329.799   ± 7282.623  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     668103.936  ± 10117.421  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     691307.924   ± 8881.518  ops/s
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
