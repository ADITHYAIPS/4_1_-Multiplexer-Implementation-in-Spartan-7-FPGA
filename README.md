# 4:1 Multiplexer Implementation in Spartan-7 FPGA

## EXP NO: 1.B – 4:1 MULTIPLEXER IMPLEMENTATION IN SPARTAN-7 FPGA

### AIM

To design, synthesize, and implement a 4:1 Multiplexer using Verilog HDL on a Spartan-7 FPGA using Xilinx Vivado Design Suite.

### APPARATUS REQUIRED

| S.No | Component | Description |
|:---:|---|---|
| 1 | FPGA Board | Xilinx Spartan-7 Development Board |
| 2 | Software | Xilinx Vivado Design Suite |
| 3 | Cable | USB Programming Cable (JTAG/USB-JTAG) |

### THEORY

A 4:1 Multiplexer selects one of four data inputs (`i0` to `i3`) and routes it to a single output (`y`), based on two select lines (`sel[1:0]`).

### TRUTH TABLE

| S1 | S0 | Output (Y) |
|:---:|:---:|:---:|
| 0 | 0 | D0 |
| 0 | 1 | D1 |
| 1 | 0 | D2 |
| 1 | 1 | D3 |

---

### PROCEDURE (VIVADO DESIGN SUITE)

**1. Create Project**

- Open Vivado → Create New Project.
- Name the project `MUX_4to1_Spartan7`.
- Select RTL Project and enable **Do not specify sources at this time** (or add sources immediately).
- Choose the correct Spartan-7 device/board for your hardware.

**2. Create Design Source**

- Navigate to Flow Navigator → Add Sources → Add or Create Design Sources.
- Create a Verilog file named `mux4to1.v`.
- Enter the Verilog code.

**3. Add Constraints**

- Add an XDC file named `mux4to1.xdc`.
- Map the inputs and outputs to the appropriate FPGA board pins.

**4. Synthesize and Implement**

- Run Synthesis and inspect warnings/errors.
- Run Implementation.
- Review timing and resource utilization.

**5. Generate Bitstream and Program FPGA**

- Generate the Bitstream.
- Open Hardware Manager.
- Connect to the target FPGA.
- Program the device using the generated `.bit` file.
- Verify the outputs using LEDs or an oscilloscope.

---

## VERILOG PROGRAM (`mux4to1.v`)

```verilog
`timescale 1ns / 1ps

module mux4to1 (
    input  wire i0,
    input  wire i1,
    input  wire i2,
    input  wire i3,
    input  wire [1:0] sel,
    output wire y
);

    assign y = (sel == 2'b00) ? i0 :
               (sel == 2'b01) ? i1 :
               (sel == 2'b10) ? i2 :
                                i3;

endmodule
```

## TESTBENCH (`mux4to1_tb.v`)

```verilog
`timescale 1ns / 1ps

module mux4to1_tb;

    reg i0, i1, i2, i3;
    reg [1:0] sel;
    wire y;

    // Instantiate DUT
    mux4to1 uut (
        .i0(i0),
        .i1(i1),
        .i2(i2),
        .i3(i3),
        .sel(sel),
        .y(y)
    );

    initial begin

        // Initialize inputs
        i0 = 0;
        i1 = 0;
        i2 = 0;
        i3 = 0;
        sel = 2'b00;

        // Test 1: sel = 00 -> i0
        i0 = 1;
        i1 = 0;
        i2 = 0;
        i3 = 0;
        sel = 2'b00;
        #10;

        // Test 2: sel = 01 -> i1
        i0 = 0;
        i1 = 1;
        i2 = 0;
        i3 = 0;
        sel = 2'b01;
        #10;

        // Test 3: sel = 10 -> i2
        i0 = 0;
        i1 = 0;
        i2 = 1;
        i3 = 0;
        sel = 2'b10;
        #10;

        // Test 4: sel = 11 -> i3
        i0 = 0;
        i1 = 0;
        i2 = 0;
        i3 = 1;
        sel = 2'b11;
        #10;

        $display("Simulation completed!");

        $finish;
    end

endmodule
```

---

## CONSTRAINT FILE (`mux4to1.xdc`)

```tcl
# Input pin assignments
set_property -dict {PACKAGE_PIN V2 IOSTANDARD LVCMOS33} [get_ports {i0}]
set_property -dict {PACKAGE_PIN U2 IOSTANDARD LVCMOS33} [get_ports {i1}]
set_property -dict {PACKAGE_PIN U1 IOSTANDARD LVCMOS33} [get_ports {i2}]
set_property -dict {PACKAGE_PIN T2 IOSTANDARD LVCMOS33} [get_ports {i3}]

# Select line pin assignments
set_property -dict {PACKAGE_PIN K2 IOSTANDARD LVCMOS33} [get_ports {sel[0]}]
set_property -dict {PACKAGE_PIN K1 IOSTANDARD LVCMOS33} [get_ports {sel[1]}]

# Output pin assignment
set_property -dict {PACKAGE_PIN G1 IOSTANDARD LVCMOS33} [get_ports {y}]
```

---

## FPGA IMPLEMENTATION OUTPUT

<img width="1920" height="1080" alt="FPGA Implementation Output" src="https://github.com/user-attachments/assets/e5cdda45-95ae-45ae-9423-7d4d3e4cf810" />

![4:1 Multiplexer FPGA Implementation](https://github.com/user-attachments/assets/26aa6934-474e-43f7-9b2b-49d4d11f18fe)

---

## CONCLUSION

The 4:1 Multiplexer was successfully designed, synthesized, and implemented (bitstream generated) on the Spartan-7 FPGA. The output matches the expected truth table.
