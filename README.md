# UART Receiver using Verilog HDL

![Language](https://img.shields.io/badge/HDL-Verilog-blue)
![Protocol](https://img.shields.io/badge/Protocol-UART-green)
![Clock](https://img.shields.io/badge/Clock-25%20MHz-orange)
![Baud Rate](https://img.shields.io/badge/Baud%20Rate-115200-blueviolet)

## Overview

This project implements a synthesizable **Universal Asynchronous Receiver Transmitter (UART) receiver** using Verilog HDL. The receiver converts an asynchronous serial bitstream into 8-bit parallel data using a four-state Finite State Machine (FSM).

The design operates at a nominal baud rate of **115200 bps** with a **25 MHz system clock** and supports the standard **8N1** frame format (8 data bits, no parity, one stop bit). A two-stage input synchronizer reduces metastability risk, while midpoint sampling improves reception reliability.

## Key Features

- Synthesizable RTL implementation in Verilog HDL.
- Four-state FSM: `IDLE`, `START`, `RECV`, and `STOP`.
- Two-flip-flop synchronizer for asynchronous serial input.
- Midpoint start-bit validation and periodic data-bit sampling.
- LSB-first serial-to-parallel conversion.
- Configurable `CLKS_PER_BIT` parameter within the counter's supported range.
- Active-low synchronous reset for the receiver FSM.
- Single-clock-cycle `data_ready` pulse upon frame completion.
- Testbench for consecutive UART frame reception and VCD waveform generation.

## Design Specifications

| Parameter | Value |
|---|---|
| System clock frequency | 25 MHz |
| Clock period | 40 ns |
| Nominal baud rate | 115200 bps |
| Clock cycles per bit | 217 |
| Implemented bit duration | 8.68 µs |
| Data width | 8 bits |
| Frame format | 8N1 |
| Transmission order | LSB first |
| Frame duration | 86.8 µs |
| FSM states | 4 |

## UART Frame Format

The serial line remains HIGH when idle. A LOW start bit indicates the beginning of a frame, followed by eight data bits and a HIGH stop bit.

```text
Idle | Start | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 | Stop | Idle
  1  |   0   |         8 data bits (LSB first)        |  1   |  1
```

For example, transmitting `0x3C` (binary `00111100`) produces the following frame:

```text
Field:  Idle Start D0 D1 D2 D3 D4 D5 D6 D7 Stop Idle
Value:    1    0    0  0  1  1  1  1  0  0   1    1
```

## RTL Architecture

```mermaid
flowchart LR
    RX[serial_in] --> M[rx_meta]
    M --> S[rx_sync]
    S --> FSM[UART Receiver FSM]
    S --> BUF[8-bit data_buf]
    CNT[Clock counter] <--> FSM
    IDX[Bit index counter] <--> FSM
    FSM -->|Sampling control| BUF
    BUF --> OUT[8-bit data_out]
    FSM -->|Frame completion| OUT
    FSM --> READY[data_ready]
```

All registers operate on the rising edge of `clk`. The FSM uses `rst_n` as an active-low synchronous reset; the two synchronizer registers are not explicitly reset in the current RTL.

### Module Interface

| Signal | Direction | Width | Description |
|---|---|---|---|
| `clk` | Input | 1 | System clock |
| `rst_n` | Input | 1 | Active-low synchronous FSM reset |
| `serial_in` | Input | 1 | Asynchronous UART serial input |
| `data_out` | Output | 8 | Received parallel byte |
| `data_ready` | Output | 1 | One-clock-cycle frame completion pulse |

### Internal Registers

| Register | Width | Function |
|---|---|---|
| `state` | 2 bits | Current FSM state |
| `clk_count` | 8 bits | Counts system clocks within a bit interval |
| `bit_index` | 3 bits | Tracks data bits D0–D7 |
| `data_buf` | 8 bits | Stores incoming data bits |
| `rx_meta`, `rx_sync` | 1 bit each | Two-stage input synchronizer |

## Finite State Machine

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> IDLE: RX high
    IDLE --> START: RX low
    START --> START: Wait half-bit interval
    START --> IDLE: RX high at validation
    START --> RECV: RX low at validation
    RECV --> RECV: Wait or sample D0-D6
    RECV --> STOP: Sample D7
    STOP --> STOP: Wait one bit interval
    STOP --> IDLE: Update output and pulse data_ready
```

| State | Operation | Transition |
|---|---|---|
| `IDLE` | Waits for synchronized RX to go LOW; clears counters. | LOW → `START` |
| `START` | Waits approximately half a bit period and validates the start bit. | LOW → `RECV`; HIGH → `IDLE` |
| `RECV` | Samples one data bit every 217 clock cycles and stores it in `data_buf[bit_index]`. | After D7 → `STOP` |
| `STOP` | Waits one bit interval, transfers `data_buf` to `data_out`, and asserts `data_ready`. | → `IDLE` |

## Baud Rate and Timing Calculations

The number of system clock cycles required per UART bit is:

$$N = \frac{f_{clk}}{Baud\ Rate} = \frac{25\times10^6}{115200} \approx 217.014$$

Therefore, `CLKS_PER_BIT = 217`.

$$T_{clk}=\frac{1}{25\times10^6}=40\ ns$$

$$T_{bit}=217\times40\ ns=8.68\ \mu s$$

The implemented baud rate is approximately 115207.37 bps, corresponding to a +0.0064% deviation from the nominal baud rate.

The receiver validates the start bit near its midpoint (approximately 4.34 µs) and then samples successive data bits at full-bit intervals. Synchronizer latency and counter quantization introduce small clock-cycle offsets.

## Repository Structure

```text
.
├── uart_rx.v       # Synthesizable UART receiver RTL
├── uart_rx_tb.v    # UART receiver testbench
└── README.md       # Project documentation
```

## Functional Verification

The testbench generates a 25 MHz clock, applies reset, and uses the `send_uart_frame` task to transmit two UART frames with a one-bit idle gap between them. Each frame contains a start bit, eight LSB-first data bits, and a stop bit.

| Test | Transmitted byte | Binary representation | Expected output |
|---|---|---|---|
| 1 | `0x3C` | `00111100` | `0x3C` |
| 2 | `0x2F` | `00101111` | `0x2F` |

The monitor prints each received byte when `data_ready` is asserted. The existing testbench reports PASS if exactly two bytes are received; the printed values must be inspected separately for payload correctness.

### Run Simulation using Icarus Verilog

```bash
iverilog -g2012 -s uart_rx_tb -o uart_sim uart_rx.v uart_rx_tb.v
vvp uart_sim
gtkwave uart_rx_tb.vcd
```

### Alternative: Verilator

With a recent Verilator release and a compatible C++ toolchain:

```bash
verilator --binary --timing --trace -Wno-fatal \
  --top-module uart_rx_tb uart_rx.v uart_rx_tb.v
./obj_dir/Vuart_rx_tb
gtkwave uart_rx_tb.vcd
```

### Expected Simulation Output

Timestamps omitted for clarity:

```text
RX[1] ... = 3c
RX[2] ... = 2f
Final data_out = 2f
PASS: Two bytes received successfully
```

The supplied lab reference reports successful reception of these two bytes. The uploaded RTL and testbench have been reviewed, but this README does not claim an independent simulation run.

### Waveform Analysis

Inspect the following signals in GTKWave or an HDL simulator:

- `clk`, `rst_n`, and `serial_in` for stimulus timing.
- `dut.rx_sync` for synchronized input.
- `dut.state`, `dut.clk_count`, and `dut.bit_index` for FSM operation.
- `dut.data_buf` for progressive byte assembly.
- `data_out` and `data_ready` for received data and frame completion.

The expected behavior is that `data_out` updates to `0x3C` and subsequently `0x2F`, with a 40 ns `data_ready` pulse for each frame.

<!-- Optional: Add your actual simulation screenshot to the repository and uncomment:
![UART Receiver Simulation Waveform](docs/uart_rx_waveform.png)
-->

## Applications

- FPGA-to-microcontroller serial communication.
- Embedded system debugging and diagnostic interfaces.
- Sensor and peripheral interfacing.
- Serial communication subsystems in FPGA and SoC designs.

## Current Limitations and Future Enhancements

- **Framing error detection:** The current STOP state waits for the stop-bit interval but does not verify that `rx_sync` is HIGH. Add stop-bit validation and a framing-error output.
- **Parameterization:** The fixed 8-bit clock counter supports at most 256 clocks per bit. Derive its width from `CLKS_PER_BIT` for wider baud-rate support.
- **Verification:** Add automatic payload comparisons, randomized frames, false-start tests, invalid stop bits, and back-to-back frames without an extra idle gap.
- **Robustness:** Add oversampling and majority voting for noisy serial inputs.
- **Integration:** Add parity support, a receive FIFO, and an AXI-Lite interface for SoC integration.

## Tools

Verilog HDL, Icarus Verilog or Verilator, and GTKWave. The RTL can also be imported into FPGA design tools such as AMD Vivado for simulation and synthesis; no board-specific implementation or synthesis results are claimed here.

## Reference

NIELIT / MeitY / SoCTeamup, *UART Receiver* laboratory reference material (supplied with the project). The implementation and documentation follow the reference's FSM-based receiver architecture.
