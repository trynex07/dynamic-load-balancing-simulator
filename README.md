# Dynamic Load Balancing Simulator

A research project investigating dynamic resource management and load-balancing strategies in distributed and High-Performance Computing (HPC) systems.

## Research Direction

**Direction 1: Dynamic Resource Management in Distributed and HPC Systems**

The project focuses on understanding, implementing, simulating, and evaluating dynamic load-balancing strategies in heterogeneous computing environments.

The initial objective is to develop a reproducible simulation study comparing baseline scheduling policies under varying computational workloads.

## Research Objectives

- Study existing dynamic load-balancing strategies and scheduling algorithms.
- Develop a discrete-event simulator using Python and SimPy.
- Model heterogeneous computing nodes with configurable CPU speeds and memory capacities.
- Simulate independent computational tasks with variable sizes and arrival patterns.
- Implement and compare baseline scheduling policies.
- Evaluate scheduling performance under different workload configurations.

## Initial Scheduling Policies

1. **Static Round Robin:** Distributes incoming tasks sequentially across computing nodes.
2. **Dynamic Least Loaded:** Assigns incoming tasks to the currently least-loaded node or shortest queue.

## Experimental Setup

The initial simulation study will investigate:

| Parameter | Configuration |
|---|---|
| Number of nodes | 4, 8, 16, 32 |
| Node characteristics | Heterogeneous CPU speed and memory |
| Task characteristics | Independent tasks with variable sizes |
| Arrival processes | Poisson or trace-based |
| Simulation framework | Python + SimPy |

## Performance Metrics

The initial evaluation will consider:

- Makespan
- Average response time
- Load imbalance
- Throughput

## Repository Structure

- `literature/` — Research papers, reading lists and literature reviews.
- `fundamentals/` — Technical notes and foundational concepts.
- `src/` — Simulator and scheduling algorithm implementations.
- `experiments/` — Experimental configurations, results and visualizations.
- `reports/` — Progress reports and technical documentation.

## Research Methodology

The project will initially focus on reproducing and evaluating established baseline scheduling strategies.

Subsequent work will investigate their limitations and explore potential improvements based on observations from the literature review and experimental results.

## Current Status

**Phase 1: Literature Review and Research Preparation**

The initial focus is on understanding existing scheduling algorithms, distributed resource management, performance metrics and simulation methodologies.

## Technology Stack

- Python
- SimPy
- NumPy
- Pandas
- Matplotlib
- Git and GitHub

## Supervisor

**Prof. Sergey M. Avdoshin**  
HSE University, MIEM School of Computer Engineering  
Moscow, Russia

## Project Status

Research in progress.
