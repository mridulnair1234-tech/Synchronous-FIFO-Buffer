# Synchronous FIFO Buffer

A parameterized **Synchronous First-In First-Out (FIFO)** memory buffer implemented in **SystemVerilog / Verilog** for single-clock-domain data buffering.

## Key Features
- Configurable **Data Width** and **FIFO Depth**.
- Circular **Read & Write Pointers** with wrap-around detection.
- **Full** and **Empty** status flag logic to prevent overflow and underflow.
- Verified with directed/self-checking simulation testbenches.
