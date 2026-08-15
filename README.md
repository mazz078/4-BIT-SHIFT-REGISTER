# 4-Bit Shift Register using Verilog

## 📌 Project Overview

This project implements a **4-bit Serial-In Serial-Out (SISO) Shift Register** using Verilog HDL.

A shift register is a sequential digital circuit used to store and move binary data.

The register shifts its contents by one position on every rising edge of the clock.

---

## 🎯 Objective

The objective of this project is to design and verify a 4-bit shift register.

The project demonstrates:

* Sequential logic
* Clocked operation
* Reset operation
* Data shifting
* Non-blocking assignments
* Testbench-based verification

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog
* ModelSim / QuestaSim
* GTKWave (optional)
* GitHub

---

## 📂 Project Structure

```text
4-Bit-Shift-Register/
│
├── README.md
├── src/
│   └── shift_register_4bit.v
│
├── testbench/
│   └── tb_shift_register_4bit.v
│
└── simulation/
    └── simulation_results.txt
```

---

## 🔢 Inputs and Outputs

| Signal    | Width | Description           |
| --------- | ----: | --------------------- |
| CLK       | 1-bit | Clock signal          |
| RESET     | 1-bit | Asynchronous reset    |
| SERIAL_IN | 1-bit | Serial data input     |
| Q         | 4-bit | Shift register output |

---

## ⚙️ Working Principle

The register contains four flip-flop positions:

```text
Q3  Q2  Q1  Q0
```

On every rising edge of the clock:

```text
Q3 ← SERIAL_IN
Q2 ← Q3
Q1 ← Q2
Q0 ← Q1
```

Therefore:

```text
Q(next) = {SERIAL_IN, Q3, Q2, Q1}
```

---

## 🧠 Example

Initially:

```text
Q = 0000
```

Send:

```text
SERIAL_IN = 1
```

After one clock:

```text
Q = 1000
```

Next send:

```text
SERIAL_IN = 0
```

The register becomes:

```text
Q = 0100
```

Next:

```text
SERIAL_IN = 1
```

The register becomes:

```text
Q = 1010
```

---

## 🔄 Shift Sequence

For the input sequence:

```text
1 0 1 1 0 1
```

the register contents become:

```text
0000
1000
0100
1010
1101
0110
1011
```

---

## 🔄 Reset Operation

When:

```text
RESET = 1
```

the register is immediately cleared:

```text
Q = 0000
```

The reset is asynchronous because the sensitivity list contains:

```verilog
posedge reset
```

---

## 🧪 Testbench

The testbench verifies:

* Reset operation
* Clock operation
* Serial data input
* Multiple shifting operations
* Register contents after every clock

---

## ▶️ Simulation Using Icarus Verilog

Open the terminal inside the project directory.

### Compile

```bash
iverilog -o shift_sim src/shift_register_4bit.v testbench/tb_shift_register_4bit.v
```

### Run

```bash
vvp shift_sim
```

---

## 📋 Expected Register Sequence

```text
RESET       → 0000

SERIAL_IN=1 → 1000
SERIAL_IN=0 → 0100
SERIAL_IN=1 → 1010
SERIAL_IN=1 → 1101
SERIAL_IN=0 → 0110
SERIAL_IN=1 → 1011
```

---

## 📚 Concepts Demonstrated

* Sequential circuits
* Shift registers
* Flip-flops
* Clock signals
* Rising-edge triggering
* Asynchronous reset
* Non-blocking assignment
* Serial data transfer
* Testbench development
* Functional verification

---

## 🚀 Applications

Shift registers are used in:

* Serial-to-parallel conversion
* Parallel-to-serial conversion
* Data storage
* Digital communication
* Data transfer
* Delay circuits
* LED control
* Digital signal processing

---

## 🚀 Future Improvements

This project can be extended to:

* 8-bit shift register
* SIPO shift register
* PISO shift register
* PIPO register
* Bidirectional shift register
* Universal shift register
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog
`timescale 1ns/1ps

module shift_register_4bit (
    input  wire       clk,
    input  wire       reset,
    input  wire       serial_in,
    output reg  [3:0] q
);

    always @(posedge clk or posedge reset) begin

        if (reset)
            q <= 4'b0000;

        else
            q <= {serial_in, q[3:1]};

    end

endmodule
```
```verilog
`timescale 1ns/1ps

module tb_shift_register_4bit;

    reg clk;
    reg reset;
    reg serial_in;

    wire [3:0] q;

    shift_register_4bit DUT (
        .clk(clk),
        .reset(reset),
        .serial_in(serial_in),
        .q(q)
    );

    // Clock generation
    always #5 clk = ~clk;

    task send_bit;
        input test_bit;

        begin
            serial_in = test_bit;

            @(posedge clk);
            #1;

            $display(
                "TIME=%0t | SERIAL_IN=%b | REGISTER=%b",
                $time, serial_in, q
            );
        end
    endtask

    initial begin

        clk       = 1'b0;
        reset     = 1'b1;
        serial_in = 1'b0;

        $display("================================================");
        $display("           4-BIT SHIFT REGISTER TEST");
        $display("================================================");

        // Reset
        #10;
        reset = 1'b0;

        $display(
            "TIME=%0t | RESET RELEASED | REGISTER=%b",
            $time, q
        );

        // Shift in 1
        send_bit(1'b1);

        // Shift in 0
        send_bit(1'b0);

        // Shift in 1
        send_bit(1'b1);

        // Shift in 1
        send_bit(1'b1);

        // Continue shifting
        send_bit(1'b0);
        send_bit(1'b1);

        $display("================================================");

        $finish;

    end

endmodule
```
# 4-BIT SHIFT REGISTER SIMULATION RESULTS

RESET = 1
REGISTER = 0000

RESET RELEASED
REGISTER = 0000

SERIAL_IN = 1
REGISTER = 1000

SERIAL_IN = 0
REGISTER = 0100

SERIAL_IN = 1
REGISTER = 1010

SERIAL_IN = 1
REGISTER = 1101

SERIAL_IN = 0
REGISTER = 0110

SERIAL_IN = 1
REGISTER = 1011

================================================
Simulation completed successfully.
==================================
