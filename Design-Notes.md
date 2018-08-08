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

# Power budgeting
* MCU: 275 mA @ 3.3V
* Flash: 100 mA @ 1.8V
* Ethernet: 225 mA @ 1.2V, 25 mA @ 1.8V, 60 mA @ 2.5V (or 75 mA @ 3.3V)
* RAM: 2*60 = 120 mA @ 1.8V
* FPGA: 1.1A @ 1.0V, 50 mA @ 1.8V, 125 mA @ 2.5V assuming LVDS I/O

# FPGA pin assignments

## Required interfaces
* Gigabit PHY: 2x (txd[3:0], txclk, txen) = 12, plus rst/mdio is 15 pins. 1.8V
* SPI flash: DQ[3:0], CS#  = 5 pins, 1.8V, must be in bank 14
* RMII to MCU: clk, TXD[1:0], TX_EN, RXD[1:0], CRS/DV, RX_ER, MDIO, MDC = 10 pins, 3.3V
* DCMI to MCU: CLK, HSYNC, VSYNC, D[7:0] = 11 pins, 3.3V
* HyperRAM: 13 pins * 2 chips = 26, 1.8V

## I/O banks
* Bank 14: 46/50 pins used, 1.8V (RGMII, SPI, RAM).
* Bank 15: 21/50 pins used, 3.3V (DCMI, RMII)
* Bank 34: 18/20 pins (LVDS expansion to host - clock + 8 data bits each way)
* Bank 35: 50 pins (single ended expansion to host, host supplies VCCO)

FIXME: Move bank 14 to 3.3V, run RGMII at 3.3V, switch to a 3.3V flash chip, move RAM to another bank