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

# Logic Analyzer
To capture live AXI4-Lite transactions on your Zybo Z7-10, insert a System ILA on the S00_AXI bus in your Block Design, rebuild the bitstream, and trigger on AWVALID == 1 in Vivado Hardware Manager while your Vitis loop runs. Because the System ILA sits in programmable logic (PL) fabric, it samples every AXI channel on the rising edge of FCLK_CLK0 without changing how the bus behaves.

1. Insert and Configure the System ILA

1. Open your Block Design in Vivado.
2. Right-click the S00_AXI interface wire connecting the AXI Interconnect to your axi_led_controller_v1_0 block and choose Debug. A small bug icon appears on the wire.
3. Click Run Connection Automation in the green banner at the top, check the box for S00_AXI, and click OK. Vivado drops a system_ila_0 block wired to S00_AXI, clk, and resetn.
4. Double-click system_ila_0 to check its settings:
	• Monitor Type: Interface
	• Number of Interface Nets: 1
	• Slot 0 Protocol: AXI4LITE
	• Sample Data Depth: 1024 (plenty to hold both the Xil_Out32 write and the Xil_In32 readback that immediately follows it)
	• Input Pipe Stages: 0 (keeps cycle timing exact)
5. Validate the Block Design (F6), click Generate Bitstream, and then run File -> Export -> Export Hardware with Include bitstream checked so Vitis picks up the updated hardware file (which now includes the .ltx debug probes file alongside the .bit file).

2. Run Vitis and Open Hardware Manager Together

1. Update the hardware specification in your Vitis Platform Project (or recreate the platform from the new .xsa), rebuild the application, and launch it on the Zybo Z7-10 so the while (1) loop is firing every 500 ms.
2. Switch back to Vivado and open Flow -> Open Hardware Manager -> Open Target -> Auto Connect.
3. Do not re-program the FPGA from Vivado if Vitis already programmed it and started the ARM core—instead, right-click the xc7z010_1 device in the Hardware pane and select Refresh Device.
4. Confirm Vivado automatically loads the .ltx probes file (if the ILA dashboard doesn't open, select xc7z010_1, open Hardware Device Properties, and point Probes file to <project>.runs/impl_1/debug_nets.ltx).

3. Arm the Trigger and Capture a Transaction

1. In the Trigger Setup window of hw_ila_1, click the + button and add slot_0 : axi_led_controller_v1_0_S00_AXI : AWVALID.
2. Set its Compare Value to 1 (logical one) (or R for rising edge).
3. In Settings - hw_ila_1, set Trigger position in window to 128 so you see idle cycles before the write starts and all remaining cycles through the readback.
4. Click Run Trigger (the play icon on the ILA toolbar). Within 500 ms, the next Xil_Out32 fires and fills the waveform viewer.

4. What to Verify in the Captured Waveform

Expand the slot_0 signal group in the waveform window and trace the handshake in order—remember the core AXI rule that a transfer happens only on a rising clock edge where both VALID and READY are 1:
1. Write Address (AW) channel: AWADDR holds 0x43C00000 (or offset 0x00000000), and AWVALID meets AWREADY = 1.
2. Write Data (W) channel: WDATA carries the current loop value (0x00000000–0x0000000F), WSTRB is 0xF (all 4 byte lanes enabled for a 32-bit write), and WVALID meets WREADY = 1.
3. Write Response (B) channel: A cycle or two later, your slave asserts BVALID = 1 with BRESP = 00 (OKAY) while the master holds BREADY = 1.
4. Follow-up Read (AR and R) channels: Scroll slightly to the right in the same 1024-sample window to spot Xil_In32—ARVALID/ARREADY latch 0x00, and RVALID/RREADY return the same value on RDATA with RRESP = 00.
