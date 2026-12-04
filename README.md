
# Physical Design Implementation of CORE-V Wally

A study of the CORE-V Wally RISC-V SoC architecture and its key design considerations, including bus connectivity, memory, peripherals, power intent, clocking, PVT corners, synthesis, and top-level integration.

## Objective

The objective of this project is to study the CORE-V Wally RISC-V system and understand the major components and design considerations involved in integrating the processor core into a complete System-on-Chip (SoC).

## Project Overview

RISC-V is an open-source instruction set architecture (ISA) based on Reduced Instruction Set Computing (RISC) principles. CORE-V is a family of open-source RISC-V cores curated within the OpenHW Foundation ecosystem.

This project explores the CORE-V Wally architecture and its supporting SoC components, with emphasis on interconnection architecture, memory, peripheral interfaces, power management, clock specifications, PVT corners, synthesis, and design hierarchy.

## Architecture and Design Components

### 1. RISC-V and CORE-V

- **RISC-V:** An open-source ISA that supports flexible processor design.
- **CORE-V:** A family of open-source RISC-V cores developed within the OpenHW Foundation ecosystem.

### 2. Bus Architecture

The SoC uses two main bus interfaces:

| Bus / Component | Purpose |
|---|---|
| AHB | Used mainly for core connections. |
| APB | Used mainly for peripheral connections. |
| AHB-to-APB Bridge | Supports communication between core-side and peripheral-side buses. |
| System Controller | Manages the interconnections. |

### 3. Memory Components

- **RAM:** Provides fast access to data during processor operation. RAM is volatile and requires power to retain its contents.
- **EEPROM:** Provides non-volatile storage and retains data without power. EEPROM may be shut down when it is not required.

### 4. Peripheral Interfaces and Signals

The following GPIO signal allocations are covered:

| GPIO Range | Interface / Function | Signals |
|---|---|---|
| GPIO[31:30] | UART | 2 |
| GPIO[29:22] | SPI | 8 |
| GPIO[21:0] | General I/O | 8-bit signals|

### 6. Clock Specifications

| Clock | Domain / Connection | Period | Bus |
|---|---|---|---|
| EDGE_CLK | Core | 4 ns | AHB |
| T_clk | Uncore | 6 ns | APB |

### 7. Design Errors

There are some list of errors which i have faced during the synthesis of different submodules.
####Inverter error
This problem is ocuur due to absence of the library for the specification.By inserting correct library the error is resolved.
![Inverter](Error_snippet/ES1.jpg)
####Multiple port errors
This error occur dur to overwrite of port. By properly defining the port the error is resolved.
![multiple_ports](Error_snippet/ES2.jpg)
####Multiple driver errors
This error is occur due to inappropriate selection of primary net. By selecting proper primary net for supply and ground the error disappear
![multiple_drivers](Error_snippet/ES3.jpg)


## Author

**Debasish Ghosh**

- **Email:** your-ghosh2001debasish@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/debasish-ghosh-410537263/

