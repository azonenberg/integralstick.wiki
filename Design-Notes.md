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

* Any other key components?
* What other links between FPGA and MCU?

# Power budgeting
* MCU: 275 mA @ 3.3V
* Flash: 40 mA @ 3.3V
* Ethernet: 225 mA @ 1.2V, 50+75 = 125 mA @ 3.3V
* RAM: 2*60 = 120 mA @ 1.8V
* FPGA: 1.1A @ 1.0V, 50 mA @ 1.8V, 125 mA @ 2.5V assuming LVDS I/O

Total demand / LTC3374 channel count:
* 3.3V: 440 mA (2 ch)
* 2.5V: 125 mA (1 ch)
* 1.8V: 170 mA (1 ch)
* 1.2V: 125 mA (1 ch)
* 1.0V: 1100 mA (3 ch)

# FPGA pin assignments

## Required interfaces
* Gigabit PHY: 2x (txd[3:0], txclk, txen) = 12, plus rst/mdio is 15 pins. 3.3V
* SPI flash: DQ[3:0], CS#  = 5 pins, 3.3V, must be in bank 14
* RMII to MCU: clk, TXD[1:0], TX_EN, RXD[1:0], CRS/DV, RX_ER, MDIO, MDC = 10 pins, 3.3V
* DCMI to MCU: CLK, HSYNC, VSYNC, D[7:0] = 11 pins, 3.3V
* HyperRAM: 13 pins * 2 chips = 26, 1.8V

## I/O banks
* Bank 14: 41/50 pins used (flash, RGMII, RMII, DCMI), 3.3V
* Bank 15: 0/50 pins used. Use free pins as single ended 3.3V I/O expansion
* Bank 34: 18/20 pins (LVDS expansion to host - 9 uncommitted pairs)
* Bank 35: 26/50 pins (RAM, 1.8V). Use free pins as single ended 1.8V I/O expansion