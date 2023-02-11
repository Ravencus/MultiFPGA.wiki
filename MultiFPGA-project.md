## Overview

The MultiFPGA project aims to develop:

    1. Design Methodology
    2. Low Latency & High Bandwidth Interface
    3. Neural Network Layers
    4. Communication Patterns

for efficiently deploying neural networks on a multi-FPGA system with minimal performance loss.

We will be working with PYNQ-Z2 and ZCU102 boards mainly, with Vitis-HLS and Vivado tools from Xilinx, AMD.

The project is being completed as part of a course project for ECE8893 at Georgia Tech, directed by Prof. Hao from SHARC LAB.

## Roadmap

* BRAM-to-BRAM communication interface
* Dataflow across FPGAs
* Serial partition and deployment of NN on multi-FPGA system
* NoC and network topology design
* Network profiling and task-level partition of NN

## Timeline

- [ ] Communication Interface between PL sides of boards `(Due: February 17)`
  - [ ] Explore and document board specifications of ZCU102 and PYNQ-Z2
  - [ ] Instantiate ZCU102 PL-Based 1G/10G Ethernet with SPF+ module
    - [ ] On-board test with simplest data transfer task
    - [ ] Finalize the above design as a memory kernel module
  - [ ] Performance evaluation
  - [ ] (Optional) Build PYNQ image for ZCU102




## 