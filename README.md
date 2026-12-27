# AXI_IP-controls-LEDs

Architecture Overview

• Processing System (PS): Runs bare-metal C code in Vitis, acting as the AXI Master. It sends 32-bit write transactions over the M_AXI_GP0 interface.
• AXI Interconnect: Routes the AXI transactions from the PS to your custom peripheral.
• Custom AXI-Lite IP (PL): Acts as the AXI Slave. It decodes a 32-bit memory-mapped register (slv_reg0) and routes the lowest 4 bits directly to the Zybo Z7-10 LEDs.

Step 1: Create the Vivado Project & Custom AXI IP

1. Create Project:
	• Open Vivado and create a new RTL project targeting the Zybo Z7-10 board (Part: xc7z010clg400-1). Ensure you have the Digilent board files installed.
2. Generate Custom AXI Peripheral:
	• Go to Tools -> Create and Package New IP.
	• Select Create a new AXI4 peripheral and click Next.
	• Name it axi_led_controller.
	• Under Interfaces, keep the defaults:
		• Interface Type: Lite
		• Interface Mode: Slave
		• Data Width: 32
		• Number of Registers: 4
	• Select Edit IP and click Finish. A new Vivado window will open with the generated Verilog/VHDL wrapper.

Step 2: Modify the Custom AXI Verilog Code

In the newly opened IP editing window, open axi_led_controller_v1_0_S00_AXI.v (and its top-level wrapper axi_led_controller_v1_0.v).
1. Add the LED output port to both modules:verilog
// In user ports section of both files:
output wire [3:0] leds
Verwende Code mit Vorsicht.
(Make sure to connect .leds(leds) when S00_AXI is instantiated inside axi_led_controller_v1_0.v.)
2. Connect the AXI Slave Register to the LEDs:
Scroll to the bottom of axi_led_controller_v1_0_S00_AXI.v (// Add user logic here) and assign the lower 4 bits of slv_reg0 to the LEDs:verilog
// User logic ends / Add user logic here
assign leds = slv_reg0[3:0];
Verwende Code mit Vorsicht.
Note: Above this section, you can inspect the generated AXI4-Lite state machine (axi_awready, axi_wready, axi_bvalid) to see how slv_reg0 gets latched when the master asserts valid write addresses and data.
3. Repackage the IP:
	• Open the Package IP tab in the Project Manager.
	• Click through any sections with a warning icon (like File Groups and Customization Parameters) and click Merge changes.
	• Go to Review and Package and click Re-Package IP. Close the IP editing window.

Step 3: Build the Block Design & Constraints

1. Create Block Design:
	• In your main project, click Create Block Design.
	• Add the ZYNQ7 Processing System IP and click Run Block Automation (this configures DDR3, UART, and clock frequencies for the Zybo Z7-10).
	• Add your custom axi_led_controller_v1_0 IP.
	• Click Run Connection Automation to automatically connect S00_AXI to M_AXI_GP0 via an AXI Interconnect and Processor System Reset.
2. Expose the LED Port:
	• Right-click the leds[3:0] pin on your custom IP block and select Make External (rename it to leds if needed).
3. Note the Base Address:
	• Open the Address Editor tab at the top of the diagram. Note the Offset Address assigned to your IP (usually 0x43C00000).
4. Add Pin Constraints (.xdc):
	• Create a new constraints file (zybo_z7.xdc) and map leds[3:0] to the Zybo Z7-10 physical pins.
5. Generate Bitstream & Export Hardware:
	• Right-click your Block Design in the Sources pane -> Create HDL Wrapper (let Vivado manage it).
	• Click Generate Bitstream.
	• Once finished, go to File -> Export -> Export Hardware, check Include bitstream, and save the .xsa file.
