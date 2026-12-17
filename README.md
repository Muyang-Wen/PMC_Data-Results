# Benchmark Data and Computational Results for Backward ZDD-Based Branch-Price-and-Cut

This repository contains the literature-based benchmark instances, conflict graphs, mathematical formulations, and computational results used in the manuscript:

> **A Representative-Based Branch-Price-and-Cut Algorithm Using Backward Zero-Suppressed Decision Diagrams for Parallel Machine Scheduling with Conflicts**

The manuscript is being prepared for submission to *INFORMS Journal on Computing* (IJOC).

The study considers parallel machine scheduling with conflicts to minimize the total weighted completion time ($P_m \mid \mathrm{conflicts} \mid \sum w_j C_j$). An instance consists of a set $V$ of $n$ jobs to be scheduled without preemption on a set $M$ of $m$ identical parallel machines, subject to an undirected conflict graph $G=(V, E)$ where edges represent mutually incompatible jobs that cannot be assigned to the same machine. The objective is to minimize the total weighted completion time.

## Problem setting

Let $m$ be the number of identical parallel machines and $n$ the number of jobs. Each job $j \in V$ has a positive processing time $p_j > 0$ and a positive weight $w_j > 0$. Preemption is not allowed, and each machine processes at most one job at a time.

A conflict graph $G=(V,E)$ is given, where an edge $\{i,j\} \in E$ indicates that jobs $i$ and $j$ cannot be scheduled on the same machine. Let $C_j$ denote the completion time of job $j \in V$ in a feasible schedule. Under Smith's rule, jobs assigned to each machine are sequenced in non-increasing order of their weight-to-processing-time ratios $w_j/p_j$. The problem is denoted by

$$
P_m \mid \mathrm{conflicts} \mid \sum_{j \in V} w_j C_j.
$$

Determining whether jobs can be feasibly assigned to $m$ machines without violating conflict constraints is $\mathcal{NP}$-complete for any $m \ge 3$ as it generalizes Graph $m$-Colorability; furthermore, $P_m \mid \mathrm{conflicts} \mid \sum w_j C_j$ is strongly $\mathcal{NP}$-hard. When the conflict graph is empty ($E = \emptyset$), the problem reduces to the classical parallel machine scheduling problem $P_m \parallel \sum w_j C_j$.

