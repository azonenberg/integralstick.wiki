# Requirements

* Compatible with OSHPark 4-layer design rules
* Connection to host board via 2x QTH-060 connectors (240 total signal contacts, minus some for power)
* MCU: STM32F777NIH6 (2 MB flash, 512 KB RAM, 216 MHz Cortex-M7)
* FPGA: Artix-7 in FTG256 package (170 total I/O in 4 banks)
* Core power derived from single 5V supply w/ LTC3374 regulating down for internal rails. External VCCIO supplied for FPGA I/O banks
* Boot flash for FPGA on module
* KSZ9031RNX PHY attached to FPGA

# General architecture

* Single JTAG chain for both FPGA and MCU
* 1000base-T MDI link from FPGA PHY to host board
* 100 Mbps (R)MII link from FPGA to MCU

# Pinout

* Roughly: one QTH for FPGA to host, one for MCU to host
* Power, JTAG, and Ethernet split as needed

# Open questions

* External RAM for FPGA?
* Any other key components?
* What other links between FPGA and MCU?