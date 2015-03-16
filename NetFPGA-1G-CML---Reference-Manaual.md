[NetFPGA 1G CML - Reference Manual](https://github.com/NetFPGA/NetFPGA-public/wiki/NetFPGA-1G-CML-Reference-Manual#fpga-configuration)

**1. FPGA Configuration**
  * NetFPGA의 FPGA는 다음의 3가지 방법으로 디지털 회로 구성을 할 수 있음 
     * 보드의 BPI 플래시 이용
     * 별도의 USB 플래시 드라이브 이용
     * PC 이용 
  * power-on programming sequence
     * NetFPGA CML 버전은 전원 인가 시와 리셋 시에 특정 회로 구성 순서를 따름
     * 1) USB 플래시 드라이브가 보드에 장착되어있고 장착 된 USB 플래시 드라이브에서 “download.bit” 파일이 탐색되면, 해당 파일을 통하여 FPGA의 회로를 구성 함 
        * USB 플래시 드라이브는 FAT 형태로 포맷팅 되어 있어야 함
        * 하나의 “download.bit” 파일만이 저장되어 있어야 함
        * JP4 핀 헤더는 점퍼 스틱을 이용하여 쇼트되어 있어야 함
        * USB 플래시 드라이브는 USB-HOST port (J13)에 연결되어 있어야 함
     * 2) 위의 1)의 과정에서 FPGA 회로가 구성이 되지 않을 시, 보드에 장착 된 BPI 플래시(address 0x0)에서 FPGA 회로 구성을 시도함 
     * 3) 위의 2)의 과정에서 FPGA 회로가 구성이 되지 않을 시, 보드는 PC를 통하여 FPGA의 회로가 구성 될 때 까지 대기함
        * USB PROG 포트(J12)를 이용하는 USB 케이블 또는 Xilinx PROG 케이블 포트(J15)를 이용하는 JTAG 프로그래밍 케이블을 통하여 PC에서 FPGA의 회로를 구성할 수 있음 
     * 타겟 디바이스가 Xilinx XC7K325T FPGA가 아닌 모든 플래시 드라이브의 비트스트림은 FPGA의 회로 구성 시 무시 됨
     * This power-on programming sequence can be re-initiated at any time after power is applied by depressing power-on programming sequence는 붉은 색 PROG button(BTN5)를 이용하여 보드에 전원 인가 이후 언제나 다시 할 수 있음
  * Digilent 와 Xilinx는 비트스트림 파일을 생성하여 플래시 드라이브에 적재할 수 있을 뿐만 아니라 PC에서 FPGA로 비트스트림을 전송할 수 있는 무료 소프트웨어를 배포하고 있음
     * Digilent’s Adept and Xilinx’s iMPACT applications can directly program the FPGA using a .bit file via a standard USB A to Micro B cable connected to J12 or through any of several Digilent JTAG programming cables connected to J15.
  * The on-board BPI flash is programmed via similar means. 
     * When programming the BPI, iMPACT transfers a .mcs format bitstream to the flash in a two-step process. 
       * iMPACT first programs the FPGA directly with a special purpose BPI flash interface. 
       * It will then transfer the .mcs bitstream to the flash through that interface. 
     * This process is fully automated by the iMPACT program, so a designer only needs to be concerned with the creation of the .mcs file using Xilinx’s design software.

**2. Power Supplies**
  * The NetFPGA-1G-CML requires a 12V, 5A, or greater power source.
  * Power is supplied via the J17 Molex connector at the rear of the PCB, as is often done with high performance PC graphics cards. 
  * No power is supplied via the PCIe motherboard bus connector. 
  * If a PCIe Molex connector is not available, an adapter (Logisys AD201 or equivalent) can be used to convert the more common 12V 6-pin connections to the required PCIe Molex
  * Analog Devices voltage regulators provide a number of on-board power and reference voltages that are derived from the main 12V supply
  * The on-board battery that supports encryption key storage and the real-time clock is charged when the PCB is powered on and should not need to be replaced during the lifetime of the board.
  * VADJ controls the signal levels used between the FMC connector and two FPGA Select I/O banks and can be set to 1.2 V, 1.8 V, 2.5 V, or 3.3 V as needed.
     * The board is shipped with the VADJ supply turned off.
     * To turn on VADJ, jumper JP5 is installed and the FPGA is configured to drive the VADJ_EN pin (AD16) high.
     * The VADJ voltage is selected via the FPGA configuration using pins AF19 and AF20 as shown in Table 2.
  * When jumper JP4 is in place, the USB HID connector provides 5V at up to 0.5 A to external USB devices, including keyboards, mice, and thumb drives. An Analog Devices ADM1177 hot swap controller and power monitor is used to limit output current and allow safe device attachment and removal while the board is powered up. The PIC can also measure USB current and voltage by accessing the on-chip power monitor via the PIC I2C peripheral bus.