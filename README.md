# Apache Spark Performance Lab

A hands-on performance analysis project exploring how Apache Spark executes data processing workloads and how execution configurations affect performance.

This project uses **PySpark 3.5.7** and a synthetic dataset containing one million records to investigate parallelism, input partitioning, shuffle operations, physical execution plans, and Adaptive Query Execution (AQE).

## Overview

The main objective is to understand Spark's execution behavior through practical experiments rather than only theoretical explanations.

Three execution configurations are benchmarked, with five repetitions per configuration:

| Configuration | Input Partitions | Repetitions |
|---|---:|---:|
| `local[1]` | 8 | 5 |
| `local[4]` | 8 | 5 |
| `local[4]` | 32 | 5 |

Each experiment performs a Group By aggregation and writes the resulting dataset to Parquet.

## Technologies

- Python 3.13
- Apache Spark 3.5.7
- PySpark 3.5.7
- Java 17
- Google Colab
- Pandas
- Matplotlib
- Parquet

## Dataset

A synthetic dataset of 1,000,000 records is generated using Spark's `range()` function.

Each record contains:

- `id`: A unique identifier.
- `group_key`: A grouping key calculated using `id % 100`.

This produces 100 distinct groups.

## Experiments

### 1. Parallelism

Compare `local[1]` and `local[4]` while keeping the input partition count fixed at 8.

### 2. Input Partitioning

Compare 8 and 32 input partitions while keeping the execution configuration at `local[4]`.

### 3. Execution Plan Analysis

Investigate the physical execution plan and examine:

- Range
- Project
- Partial and Final HashAggregate
- Exchange
- Shuffle
- AQEShuffleRead

### 4. Adaptive Query Execution

Explore how AQE uses runtime statistics and coalesces small shuffle partitions.

## Benchmark Results

The following results were obtained from five repetitions of each configuration.

| Configuration | Median (s) | Min (s) | Max (s) |
|---|---:|---:|---:|
| `local[1]` / 8 partitions | 1.553 | 1.263 | 4.079 |
| `local[4]` / 8 partitions | 0.963 | 0.697 | 1.027 |
| `local[4]` / 32 partitions | 1.590 | 1.492 | 2.700 |

### Key Observations

- Increasing execution parallelism from `local[1]` to `local[4]` reduced median runtime in this experiment.
- Increasing input partitions from 8 to 32 did not improve performance.
- More partitions do not necessarily mean faster execution.
- AQE coalescing was observed in the physical execution plan.
- Partial aggregation helps reduce the amount of data shuffled.

**Note:** These measurements were obtained in Google Colab Local Mode with two reported CPU cores. They should not be interpreted as distributed-cluster performance benchmarks.

## Project Structure

```text
apache-spark-performance-lab/
│
├── Spark_Lab_02.ipynb
└── README.md
```

## Running the Project

The experiments were developed in Google Colab.

1. Open the notebook in Google Colab.
2. Install Java 17 and PySpark 3.5.7 using the setup cells.
3. Run the notebook cells in order.
4. Execute each benchmark configuration.
5. Inspect the physical execution plans and compare results.

## Learning Outcomes

Through this project, I explored:

- Spark execution parallelism
- Input partitions vs. shuffle partitions
- Partial and final aggregation
- Shuffle mechanics and execution costs
- Physical execution plans
- Adaptive Query Execution
- Benchmarking and performance analysis
- The trade-offs between parallelism and task scheduling overhead

## Limitations

- Experiments were conducted in Local Mode rather than a distributed Spark cluster.
- Available CPU and memory resources were limited by Google Colab.
- Benchmark timings include aggregation and Parquet writing.
- Results can vary depending on runtime conditions.
- Further experiments are needed to identify bottlenecks through CPU, memory, and shuffle metrics.

## Author

**Nikan Mafakheri**

GitHub: [@nikanmafakheri](https://github.com/nikanmafakheri)

---

*An educational project focused on understanding Apache Spark's execution model and performance characteristics.*
