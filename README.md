# Prometheus Java Client Benchmarks

## Run Information

- **Date:** 2026-12-04T04:17:22Z
- **Commit:** [`ba6b0b5`](https://github.com/bingli-borland/client_java/commit/ba6b0b5a95b98ad40d2b513f3e446fdfbf94d0ab)
- **JDK:** 25.0.3 (OpenJDK 64-Bit Server VM)
- **Benchmark config:** 3 fork(s), 3 warmup, 5 measurement, 4 threads
- **Hardware:** AMD EPYC 9V45 96-Core Processor, 4 cores, 16 GB RAM
- **OS:** Linux 7.0.0-1020-azure

## Results

### CounterBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusInc | 70.02K | ± 395.03 | ops/s | **fastest** |
| prometheusNoLabelsInc | 67.99K | ± 507.65 | ops/s | 1.0x slower |
| codahaleIncNoLabels | 65.19K | ± 2.76K | ops/s | 1.1x slower |
| prometheusAdd | 58.31K | ± 128.03 | ops/s | 1.2x slower |
| simpleclientInc | 11.07K | ± 80.79 | ops/s | 6.3x slower |
| simpleclientNoLabelsInc | 10.83K | ± 374.08 | ops/s | 6.5x slower |
| simpleclientAdd | 10.83K | ± 178.49 | ops/s | 6.5x slower |
| openTelemetryIncNoLabels | 5.81K | ± 739.20 | ops/s | 12x slower |
| openTelemetryAdd | 5.65K | ± 1.22K | ops/s | 12x slower |
| openTelemetryInc | 5.54K | ± 73.89 | ops/s | 13x slower |

### HistogramBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusClassic | 7.12K | ± 888.66 | ops/s | **fastest** |
| simpleclient | 7.03K | ± 44.10 | ops/s | 1.0x slower |
| prometheusNative | 5.31K | ± 310.08 | ops/s | 1.3x slower |
| openTelemetryClassic | 1.04K | ± 18.27 | ops/s | 6.9x slower |
| openTelemetryExponential | 800.63 | ± 16.51 | ops/s | 8.9x slower |

### HistogramTextFormatBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| openMetricsWriteToNull | 34.27K | ± 245.06 | ops/s | **fastest** |
| prometheusWriteToNull | 34.21K | ± 347.21 | ops/s | 1.0x slower |

### TextFormatUtilBenchmark

| Benchmark | Score | Error | Units | |
|:----------|------:|------:|:------|:---|
| prometheusWriteToByteArray | 759.00K | ± 72.26K | ops/s | **fastest** |
| prometheusWriteToNull | 757.55K | ± 38.49K | ops/s | 1.0x slower |
| openMetricsWriteToByteArray | 716.21K | ± 33.30K | ops/s | 1.1x slower |
| openMetricsWriteToNull | 678.86K | ± 18.22K | ops/s | 1.1x slower |

### Raw Results

```
Benchmark                                            Mode  Cnt          Score        Error  Units
CounterBenchmark.codahaleIncNoLabels                thrpt   15      65188.875   ± 2755.334  ops/s
CounterBenchmark.openTelemetryAdd                   thrpt   15       5649.400   ± 1221.746  ops/s
CounterBenchmark.openTelemetryInc                   thrpt   15       5542.347     ± 73.889  ops/s
CounterBenchmark.openTelemetryIncNoLabels           thrpt   15       5805.661    ± 739.201  ops/s
CounterBenchmark.prometheusAdd                      thrpt   15      58308.576    ± 128.032  ops/s
CounterBenchmark.prometheusInc                      thrpt   15      70015.168    ± 395.032  ops/s
CounterBenchmark.prometheusNoLabelsInc              thrpt   15      67993.229    ± 507.654  ops/s
CounterBenchmark.simpleclientAdd                    thrpt   15      10828.191    ± 178.488  ops/s
CounterBenchmark.simpleclientInc                    thrpt   15      11066.060     ± 80.788  ops/s
CounterBenchmark.simpleclientNoLabelsInc            thrpt   15      10832.168    ± 374.083  ops/s
HistogramBenchmark.openTelemetryClassic             thrpt   15       1038.508     ± 18.266  ops/s
HistogramBenchmark.openTelemetryExponential         thrpt   15        800.631     ± 16.513  ops/s
HistogramBenchmark.prometheusClassic                thrpt   15       7124.941    ± 888.664  ops/s
HistogramBenchmark.prometheusNative                 thrpt   15       5313.658    ± 310.083  ops/s
HistogramBenchmark.simpleclient                     thrpt   15       7030.210     ± 44.097  ops/s
HistogramTextFormatBenchmark.openMetricsWriteToNull  thrpt   15      34268.489    ± 245.055  ops/s
HistogramTextFormatBenchmark.prometheusWriteToNull  thrpt   15      34206.297    ± 347.214  ops/s
TextFormatUtilBenchmark.openMetricsWriteToByteArray  thrpt   15     716207.259  ± 33295.307  ops/s
TextFormatUtilBenchmark.openMetricsWriteToNull      thrpt   15     678860.182  ± 18217.889  ops/s
TextFormatUtilBenchmark.prometheusWriteToByteArray  thrpt   15     759002.662  ± 72256.483  ops/s
TextFormatUtilBenchmark.prometheusWriteToNull       thrpt   15     757548.794  ± 38486.304  ops/s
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
