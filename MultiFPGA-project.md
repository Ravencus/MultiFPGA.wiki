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

- [ ] Communication Interface between PL sides of boards `(Impl Due: February 17)`
  - [ ] Explore and document board specifications of ZCU102 and PYNQ-Z2
  - [ ] Instantiate ZCU102 PL-Based 1G/10G Ethernet with SPF+ module
    - [ ] On-board test with simplest data transfer task
    - [ ] Finalize the above design as a memory kernel module
  - [ ] Performance evaluation
  - [ ] (Optional) Build PYNQ image for ZCU102
  - [ ] (Optional) On-board test of PS-Based Ethernet

- [ ] Stage One Report Composition `(Report Due: February 20)`

- [ ] Dataflow across FPGAs `(Impl Due: February 21)`
  - [ ] Implement and test consecutive dataflow across boards.
  - [ ] Bottleneck analysis and performance estimation: should be documented.
  - [ ] Integrate layers implemented in Lab2 with the above dataflow.
    * Fixed weights and structures
  - [ ] Modify the design to support consecutive input data.
    * Fixed weights and structures
  - [ ] Performance evaluation
  - [ ] (Optional) Weight-loading strategy design.
  - [ ] (Optional) On-board performance evaluation module design.

- [ ] Stage Two Report Composition `(Report Due: February 27)`





## 