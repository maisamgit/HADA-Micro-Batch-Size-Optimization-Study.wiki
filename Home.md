Welcome to the HADA-Micro-Batch-Size-Optimization-Study Experiment Design and Comparative Analysis:
Project Title: HADA Micro-Batch Optimization Experiment
Problem Statement
Training Large Language Models (LLMs) on constrained hardware (such as single-node GPUs with limited VRAM) presents a critical bottleneck known as the "Memory Wall." As model depth and batch sizes increase, standard training procedures consume GPU memory exponentially, leading to unavoidable Out-Of-Memory (OOM) failures. Furthermore, manually balancing the trade-off between computational throughput (training speed) and memory footprint is inefficient, often resulting in suboptimal hardware utilization.





Proposed Solutions & Comparative Analysis
To address the Memory Wall, this project empirically analyzes two distinct execution strategies on a Tesla T4 GPU, validating the core theory of the HADA (High-performance Adaptive Distributed Architecture) framework.


1. Strategy A: Standard Execution (Baseline)

Approach: A naive execution strategy that prioritizes computational speed by storing all intermediate activations during the forward pass.

Outcome: Achieved peak throughput of ~27 samples/second. However, memory usage grew exponentially, resulting in a system crash (OOM) at a Batch Size of 128.


Verdict: Optimal for small models or low batch sizes where speed is the only priority, but fails at scale.

2. Strategy B: HADA Optimization (Activation Checkpointing)


Approach: Implements Activation Checkpointing, a memory-efficient technique that selectively discards intermediate activations and re-computes them during the backward pass to save VRAM.


Outcome: Successfully handled Batch Size 128 (where the baseline failed) by keeping memory growth linear.


Trade-off: Incurred a computed throughput penalty of ~18.4% (dropping to ~22 s/s) due to the re-computation overhead.



Verdict: The necessary solution for training larger models on constrained hardware, effectively trading a small amount of speed for the ability to bypass the Memory Wall.
