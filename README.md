# UART-Communication-System
UART serial communication using Verilog HDL on Basys 3 FPGA
UART Communication System using Verilog and FPGA

1. Introduction

This project implements a Universal Asynchronous Receiver Transmitter (UART) communication system using Verilog HDL. It is designed and simulated using Xilinx Vivado and implemented on the Basys 3 FPGA development board.

UART is a serial communication protocol used to transmit and receive data between digital devices. It supports asynchronous communication without requiring a separate clock signal between communicating devices.

2. Objectives

- To design a UART transmitter and receiver using Verilog HDL.
- To implement serial data transmission and reception.
- To use FIFO buffers for temporary data storage.
- To simulate and verify UART operation.
- To implement the design on the Basys 3 FPGA board.

3. Tools and Hardware

- HDL: Verilog
- Design and Simulation: Xilinx Vivado
- FPGA Board: Basys 3
- FPGA Device: Artix-7 (XC7A35T)
- Serial Terminal: PuTTY

4. Main Modules

- uart_top: Top-level module that connects the UART components.
- baud_rate_generator: Generates timing ticks required for UART communication.
- uart_receiver: Receives serial data and converts it into parallel data.
- uart_transmitter: Converts parallel data into serial data for transmission.
- fifo: Stores received and transmitted data temporarily.
- uart_test: Integrates the design for FPGA testing and output demonstration.

5. Working Principle

The UART receiver accepts serial data through the RX input and converts it into parallel data. The received data is stored in the RX FIFO. The transmitter takes parallel data and sends it serially through the TX output. FIFO buffers help manage data transfer between the modules.

The system is tested through simulation and FPGA implementation. PuTTY can be used as a serial terminal for UART communication.

6. FPGA Implementation

The design is implemented on the Basys 3 FPGA board. Pin assignments are defined using an XDC constraints file. The FPGA is programmed with the generated bitstream for hardware testing.

7. Simulation and Results

The Verilog modules are simulated in Xilinx Vivado to verify the UART communication functionality. The design is also implemented on the FPGA board and tested using serial communication tools.

8. Conclusion

This project demonstrates the design and implementation of a UART communication system using Verilog HDL and FPGA technology. It provides practical understanding of serial communication, baud-rate generation, data transmission, data reception, and FIFO buffering.

9. Authors

- Dharamsoth Laxmikala
-M Pragna
10. Repository Contents

This repository contains the Verilog source files, simulation testbench, FPGA constraints file, and project documentation.
