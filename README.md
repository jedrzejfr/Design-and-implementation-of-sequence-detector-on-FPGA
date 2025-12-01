# Design-and-implementation-of-sequence-detector-on-FPGA
Implementing a sequence detector for the NEXYS FPGA board. The
code will be written in VHDL and using Vivado xilinx. Synthetisation, implementation and bit
generation will all be made using the Vivado software. The main objectives to be implemented
are mapping binary values for numbers one through four onto the FPGA buttons, creating a
sequence detection mechanism to compare a string of five consecutive button presses with the
desired sequence and implementing a counter to track when the limit of ten button presses has
been reached and the locked state needs to be initiated. The three main algorithms used in order
implement all the desired functions are: “Finite State Machine (FSM)”, “Shift Register
Algorithm” used for sequence detection and a counting algorithm used for monitoring the
number of valid user inputs.
