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
  * power-on programming sequence는 붉은 색 PROG button(BTN5)를 이용하여 보드에 전원 인가 이후 언제나 다시 할 수 있음
  * Digilent 와 Xilinx는 비트스트림 파일을 생성하여 플래시 드라이브에 적재할 수 있을 뿐만 아니라 PC에서 FPGA로 비트스트림을 전송할 수 있는 무료 소프트웨어를 배포하고 있음
     * Digilent의 Adept 와 Xilinx의 iMPACT 어플리케이션은 J12 또는 J15에 연결되는 몇몇 Digilent JTAG 프로그래밍 케이블을 또는 표준 J12에 연결되는 USB A to 마이크로 B 케이블을 이용하여 “download.bit”를 이용하여 직접 FPGA의 회로를 구성할 수 있음
  * 보드의 BPI 플래시는 유사 방법으로(via similar means) FPGA의 회로를 구성함 
     * BPI 프로그래밍 시, iMPACT는 "download.mcs" 형태의 bitstream을 플래시에 2단계 과정으로 걸쳐 전송함 
       * 1) iMPACT는 특정 목적의 BPI 플래시 인터페이스를 가진 FPGA에 직접적으로 FPGA의 회로를 구성함
       * 2) BPI 플래시 인터페이스를 통하여 "download.mcs" 형태의 bitstream을을 전송함
       * 위의 과정은 iMPACT에서 자동으로 됨. 그렇기 때문에, 디자이너는 오직 Xilinx의 설계 소프트웨어를 이용하여 "download.mcs" 파일 생성에만 신경쓰면 됨

**2. Power Supplies**
  * NetFPGA CML 버전은 12V, 5A 또는 그 이상의 전원을 필요로 함 (5A 이상)
  * 전원은 보드 후면부 J17 Molex 커넥터를 이용하여 공급됨 (PC에서 고성능 그래픽카드의 전원 공급을 위한 포트와 연결 가능)

       [[ https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/NetFPGA-1G-CML-power-connector.png | height = 180px | width = 700px ]]
Figure 1. Power Adapter for Digilent SWPS-60W (connector end view).
 
  * 메인보드의 PCIe 인터페이스를 통하여 전원 공급은 안됨 
  * 만약, PC의 Molex connector(PC에서 고성능 그래픽카드의 전원 공급을 위한 포트)의 사용이 여의치 않으면, 어댑터(Logisys AD201 or equivalent)를 이용하여 12V 6-pin 연결에 사용될 수 있음
  * 아날로그 디바이스 사의 전원 레귤레이터는 표 1과 같이 주 전원인 12V 공급을 받아 보드에서 사용할 수 있도록 함
  * 암호화 키(encryption key) 저장소와 실시간 시계의 지원을 위한 보드의 배터리는 보드에 전원 인가 시 충전됨 (보드의 라이프타임 동안에는 대체 필요 없음)
  * VADJ는 FMC 커넥터와 두 개의 FPGA 선택 I/O 뱅크들 사이 신호의 레벨들을 제어하고 필요에 따라 1.2 V, 1.8 V, 2.5 V, 또는 3.3 V 로 설정할 수 있음
     * 보드는 VADJ supply 가 꺼진 상태로 출하됨 (JP5: VADJ가 오픈 ???)
     * VADJ를 켜기위해서는 JP5에 점퍼 스틱을 이용하여 쇼트 시키고 FPGA는  VADJ_En(AD16)핀을 high 로 드라이빙 하도록 설정 되어 있어야 함
     * VADJ의 전압은 표2에서 처럼 AF19 핀과 AF20 핀을 사용하는 FPGA 회로 구성(FPGA Configuration)을 통하여 선택 됨
  * JP4가 점퍼 스틱을 이용하여 쇼트가 되었을 때, USB HID 커넥터는 connector는 외부 USB 장치들에게 5V로 0.5A 까지 공급함(including keyboards, mice, and thumb drives)
  * 아날로그 디바이스 사의 ADM1177 hot swap controller와 power monitor는 보드의 전원이 인가되는 동안 출력 전류 제한에 사용되고 안정적인 장치 추가와 제거를 허용함(allow)
  * PIC 또한 PIC의 I2C 인터페이스(peripheral bus)를 이용한 온-칩 파워 모니터에 접속을 통하여 USB 전류와 전압을 측정할 수 있음



Supply | Derived From | Application
------ |--------------|------------
5.0 V  | 12.0 V       | USB HID; FMC
3.3 V  | 12.0 V       | SD Card; Ethernet PHYs; Cypress FX2LP; Microchip PIC; BPI Flash; FPGA I/O Banks 14,15; FMC; PMODs 
2.0 V  | 5.0 V        | FPGA auxiliary supply, VCCBAT; Backup battery; Real-time clock backup.
1.8 V  | 12.0 V       | QDRII+ supply
1.8 V  | 3.3 V        | FPGA GTX transceiver Quad PLL
1.5 V  | 12.0 V       | DDR3; FPGA I/O Bank 34
1.2 V  | 12.0 V       | FPGA GTX transceiver termination
1.0 V  | 12.0 V       | FPGA GTX analog supply
1.0 V  | 3.3 V        | FPGA Core
0.9 V  | 3.3 V        | QDRII+ reference
0.75 V | 3.3 V        | DDR3 reference
VADJ   | 12.0 V       | FPGA I/O Banks 12, 13; FMC; Configurable.
Table 1. On-board Power Supplies


SET_VADJ2 (FPGA AF20) | SET_VADJ1 (FPGA AF19) | VADJ
----------------------|-----------------------|-----
0                     | 0                     | 1.2 V
0                     | 1                     | 1.8 V
1                     | 0                     | 2.5 V
1                     | 1                     | 3.3 V
Table 2. VADJ Settings
###### [Back to Top](#Top)


## Oscillators and Clocks
On-board oscillators support various board subsystems. A low-jitter 125 MHz
oscillator is provided for the Ethernet PHYs and a 50 MHz oscillator drives the
FPGA master configuration clock. The Cypress FX2LP and Microchip PIC
microcontrollers each contain on-chip oscillators running at 24 MHz and 8 MHz,
respectively. 

The main FPGA system clock is provided by an ultra-low-jitter 200 MHz
differential oscillator connected to pins AA2 and AA3 in I/O bank 34. This can
drive up to ten internal PLLs (Phase Locked Loops) and MMCMs (Mixed-Mode Clock
Managers) on the FPGA for high-performance multi-clock-domain designs. Please
refer to the *Xilinx 7-series Clock Resources User Guide* (UG472) for more
details on FPGA internal clocking resources.
###### [Back to Top](#Top)


## FPGA Memory
The XC7K325T FPGA includes 445 on-chip Block RAMs (BRAMs) of 36Kb, or 4096
bytes with two-bit error correction, which amounts to a total of 1.78 MB of
on-chip, error-corrected static RAM that can be used for a variety of purposes
ranging from program storage for deeply embedded “bare metal” applications to
data buffering and table lookup. Each 36Kb BRAM can be partitioned into two
completely independent 18Kb RAMs to help facilitate more efficient hardware
utilization. Furthermore, each BRAM can be configured for dual-port operation
and includes register infrastructure to support FIFO functionality. These BRAM
ports can be organized in either single or dual-clock configurations. The
Xilinx tool chain includes a rich selection of resources for on-chip BRAM
configuration and initialization. Further information is provided in the
*Xilinx 7 Series FPGAs Memory Resources User Guide* (UG473).
###### [Back to Top](#Top)


## DDR3 Memory
The NetFPGA-1G-CML includes a Micron MT41K512M8 512 MB DDR3 SDRAM which employs
an 800 MHz byte-wide data bus capable of operating at a data rate of 1600 MT/s.
Project development with the SDRAM involves using the Xilinx Memory Interface
Generator (MIG) in either the XPS design tool or the Vivado Design Suite. The
MIG is an interface generation wizard for selecting part types and configuring
FPGA Select I/O resources for the memory hardware interface. The interface is
automatically configured by the MIG for use with the AXI4 system bus and
provides options for 2:1 or 4:1 memory-to-bus clock ratios. The NetFPGA-1G-CML
uses a VCCAUX-IO of 2.0V to support high performance DDR3 frequency settings.
Please see the *Xilinx 7 Series FPGAs Memory Interface Solutions User Guide*
(UG586) and the Micron 4Gb:x4,x8,x16 DDR3L SDRAM data sheet for more details.
###### [Back to Top](#Top)


## QDRII+ Memory
A 4.5 MB Cypress CY7C2263KV18 QDRII+ Quad Data Rate SRAM is provided for
applications that require high speed, low-latency memory. Common applications
include FIFO buffers and table lookups. The notion of “Quad” data rate comes
from the ability to simultaneously read from a unidirectional read port and
write to a unidirectional write port on both clock edges. The NetFPGA-1G-CML
QDRII+ is capable of operating at up to 450MHz to yield data transfer rates of
up to 900 MT/s per 2-byte port. This yields a peak bandwidth of up to 3.6 GB/s.
The Xilinx CORE Generator is able to generate and configure a physical layer
interface into the QDRII+ via the user friendly Memory Interface Generator
(MIG) wizard. More information regarding the QDRII+ memory part and the Xilinx
MIG tool can be found in the Cypress CY7C2263KV18/CY7C2265KV18 data sheet, the
*Cypress Application Note QDR-II, QDR-II+, DDR-II, DDR-II+ Design Guide*
(AN4065), and the *Xilinx 7 Series FPGAs Memory Interface Solutions User Guide*
(UG586).
###### [Back to Top](#Top)


## BPI Flash Memory
A 1-Gbit Micron BPI (Byte Peripheral Interface) flash memory in a 128 MB x16
configuration is provided to support high-speed FPGA configuration after board
reset. High-speed single-step configuration enables enumeration via the PCIe
interface within 100 mS, as required by the PCI specification. In BPI
configuration mode, the FPGA acts as the bus master, driving the flash address
and control signals to transfer previously stored bitstream data into the
configuration SRAM.

The BPI flash has enough capacity to store multiple device configurations. This
facilitates multi-stage configuration boot as well as applications that utilize
dynamic reconfiguration. Configuration bitstreams are not the only data which
can be stored in the BPI flash. After configuration is complete, the BPI
programming pins may be used as normal Select I/O within the design. As a
result, non-volatile data of any type can also be stored to and retrieved from
the BPI after device configuration is complete. More information regarding BPI
based device configuration is available in the *Xilinx 7 Series FPGAs
Configuration User Guide* (UG470) and application note XAPP587 *BPI Fast
Configuration and iMPACT Flash Programming with 7 Series FPGAs*. Please also
refer to the Micron P30-65nm Flash Memory data sheet for more specifics
regarding device operation.
###### [Back to Top](#Top)


## SD Card
The NetFPGA-1G-CML SD card connector supports a second non-volatile storage
resource which is also removable. This connector supports a standard size SD
memory card and meets all physical layer requirements of both SPI and SD bus
protocols. It supports the UHS-I pin assignment standard (but not UHS-II) and
provides high speed signaling at 3.3V to support SC, HC, and XC class SD cards.
Please see *SD Specifications Part 1 Physical Layer Simplified Specification*
by the Technical Committee of the SD Card Association for more details
regarding the use of SD memory cards with this connector. 
###### [Back to Top](#Top)


## PCIe Interface
The NetFPGA-1G-CML is designed with a PCI-Express form factor to support
interconnection with common processor motherboards. Four of the FPGA’s eight
high speed serial GTX transceivers are dedicated to implementing up to
four-lanes of Gen. 2.0 (5 GB/s) PCIe communications with a host processing
system. These transceivers work in conjunction with the on-chip 7 Series
Integrated PCI Express Block and synthesizable on-chip logic to provide a
scalable, high performance PCI Express I/O core.

This core is configured and incorporated into designs using either the Xilinx
ISE Coregen tool or via instantiation and customization from the Vivado Design
Suite IP catalog. Please refer to the *Xilinx 7 Series FPGAs Integrated Block
for PCI Express V2.0* (PG054) product guide and *7 Series FPGAs GTX/GTH
Transceivers* (UG476) user guide for more information.
###### [Back to Top](#Top)


## Ethernet PHYs
Four Realtek RTL8211 Ethernet transceivers (PHYs) are provided to interface to
network connections via on-board RJ-45 connectors. Each RJ-45 has two LEDs to
indicate link status and activity. Each PHY controls three LEDs: two on an
associated RJ-45 and a third on-board (LD5 –LD8.) The PHYs are programmed via a
shared MDIO bus and are accessed via MDIO addresses 1 through 4: corresponding
to connectors ETH1 through ETH4 on the PCB. At reset, each PHY defaults to
1Gbps with the LED configuration shown in Table 3.   

On each RJ45, the bottom LED is the one that is closest to the PCIe connector.
The default behavior of the on-board LED is to mimic that of the top RJ45 LED.
The default auto-negotiation behavior allows each PHY to independently adjust
its data rate to 10/100 Mbps or 1Gbps as needed.

Data is transferred to and from the PHYs via a Reduced Gigabit Media
Independent Interface (RGMII). This is similar to the Gigabit Media Independent
Interface (GMII), which uses eight bits for both transmit and receive data.
RGMII achieves the same data rate with half the number of data bits and
double-data-rate clocking. 1 Gbps data transfers are thereby achieved using a
125MHz clock with four bits transferred on each clock edge for both send and
receive. This provides a significant reduction in the number of FPGA I/O pins
required to support the four Ethernet interfaces.

Xilinx provides Ethernet MAC IP that will support 10/100/1000 Mb/s via the ISE
Design Suite Coregen tool and the Vivado design suite. Please refer to Xilinx
Product Guide PG051 *LogiCORE IP Tri-Mode Ethernet MAC* for more information.


LED         | Action     | Meaning
------------|------------|--------
RJ45 Top    | Slow blink | Connection Negotiation Complete
            | On         | Link activity present
RJ45 Bottom | Off        | No link activity
            | Fast blink | Link activity present
Table 3. RJ-45 Ethernet Connector LED Function.
###### [Back to Top](#Top)


## PIC Subsystem
NetFPGA-1G-CML includes a 32-bit PIC microcontroller for managing USB OTG,
real-time clock, and secure storage interfacing. The PIC is pre-programmed with
manufacturing test code and an ability to load FPGA bitstreams from a USB
memory stick. It is possible to re-program the PIC to support end-user
applications that make use of various other PIC subsystem features. This may be
done via J14 using a PICKit 3 In-Circuit Debugger (Digilent p/n PG164130). If
you choose to reprogram the PIC subsystem, it is recommended that you carefully
study the board schematic to avoid issues that may arise with conflicting
signal levels.

To run the pre-programmed manufacturing test, first set up the NetFPGA-1G-CML
and host PC as described in Appendix A: Manufacturing Test. When the board is
powered on, the factory-loaded PIC firmware will search for the bitstream
“mfg_test.bit” on the USB flash drive and use it to configure the FPGA in slave
serial mode. After the FPGA has been configured, a test menu will be displayed
on the terminal emulator window connected to the PmodUSBUART, and the user can
run the tests by following the menu prompts. If the board is set up as
described in Appendix A, all tests should pass.

The address map of the PIC I2C peripherals is shown in Table 4. The PIC is also
connected to an MX25L12835E SPI Serial Flash using general-purpose I/O ports
for increased data storage. The flash's pins are connected to the PIC ports as
shown in Table 5.

To program the PIC device, connect a PICkit 3 to the NetFPGA-1G-CML by placing
a 1x6 pin header in the zig-zag connector J14 and connect it to the PICkit 3
using a 6-pin cable. If Digilent's 6-pin Pmod cable is used, the white
indicator dot on the NetFPGA-1G-CML side should be above pin 6, and the dot on
the PICkit 3 side will be face-up and opposite the white arrow on the PICkit 3.
The PIC can then be programmed from Microchip's MPLAB X or MPLAB IPE by
selecting the PICkit 3 as the programming tool.



Component Name                | PIC I2C Controller | I2C 7-bit Address
------------------------------|--------------------|------------------
AD5274 Digital Rheostat       | I2C2               | 0101110
ADM1177 Hot Swap Controller   | I2C2               | 1011011
ATSHA204 CryptoAuthentication | I2C2               | 1100100
M41T62 Real-Time Clock        | I2C2               | 1101000
24LC128 Serial EEPROM         | I2C1               | 1010001
Table 4. PIC I2C Peripheral Address Map.

Flash Pin | PIC Port
----------|---------
CS        | RB10
SCLK      | RB11
SI        | RB12
SO        | RB13
WP        | RB14
HOLD      | RB15
Table 5. PIC Flash Connections. 
###### [Back to Top](#Top)


## On-Board I/O
Built-in on-board I/O includes four LEDs and six buttons. Four of the buttons
are general-purpose and two are set aside for special functions. The red
special function buttons are reserved for use as an on-chip reset (BTN4 -
RESET) to reset the design logic and a configuration reset (BTN5 – PROG) which
initiates a new FPGA configuration sequence like that which occurs at power-on.
It is important to note that the buttons and LEDs are not all constrained to
the same IOSTANDARD on their associated ports, since they are connected to
otherwise un-allocated ports in different FPGA IO banks. Please refer to
Appendix B for specific details regarding the button and LED IO port
constraints.
###### [Back to Top](#Top)


## PMOD Expansion Connectors
The NetFPGA-1G-CML has two 12-pin connectors to support I/O expansion via
Digilent Pmods. Digilent manufactures Pmod accessories that support a large
variety of external interfaces that increase system flexibility. The Pmod
connectors are 2x6 right-angle 100-mil female connectors that work with the
standard 2x6 headers available from a variety of distributors. On the
NetFPGA-1G-CML, each 12-pin Pmod connector provides two 3.3V VCC supply
connections (pins 6 and 12), two Ground connections (pins 5 and 11), and eight
logic signals (Fig. 2). The supply pins can provide up to 1A of current to
connected Pmod devices. The logic signals are not matched pairs. They are
routed without impedance control or delay matching. Note also that the
connectors are not keyed, so care should be taken to verify that any connected
devices have Pin 1 aligned with Pin 1 on the connector. Pin1, VCC and GND are
clearly labeled on the PCB to help simplify proper connection.

|![](https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/NetFPGA-1G-CML-pmod.png)|
|-------------|
|Figure 2. Pmod Connectors, End View.|
###### [Back to Top](#Top)


## FMC Expansion Connector
The NetFPGA-1G-CML includes a VITA-57 compatible FMC (FPGA Mezzanine Card)
carrier connector. A High Pin Count (HPC) connector is used to provide the
maximum possible compatibility with a variety of commercially available
mezzanine cards. Select I/O ports on the XC7K325T are connected to all of the
standard Low Pin Count (LPC) signals on the connector, but only 22 of the HPC
signals are supported due to the limitations of the FF676 package. Up to four
differential send/receive pairs for GTX transceivers are also supported.

The FMC interface signals are driven by two Select I/O banks within the FPGA.
Signal drive voltages within these banks are configured together to match the
various requirements of different mezzanine cards. These banks are disabled on
the board when shipped, but jumper JP5 (VADJ ENABLE) can be installed to
prepare these I/O banks for use with the FMC connector. Three control outputs
are then included in the FPGA design configuration to set the FMC signaling
voltage and enable it. Those signals are VADJ_EN, SET_VADJ1, SET VADJ2, and are
set according to Table 2. Keep in mind that the IOSTANDARD required by the pin
constraints associated with the FMC interface will depend upon the VADJ
selected, and that these VADJ programming signals should be set to constants
within the design.

Please refer to the American National Standards Institute ANSI/VITA 57.1 FPGA
Mezzanine Card (FMC) Standard for additional detail regarding standard FMC
module and carrier requirements. Refer to Appendix B for specific I/O
constraints relating FPGA pins to their associated FMC control and connector
pins.

Figure 3 shows the signals that are connected on the FMC connector using the
FMC standard signal names. No signals in the shaded areas are connected except
for the GNDs.

|[![](https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/NetFPGA-1G-CML-FMC-signal-population.jpg)](https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/NetFPGA-1G-CML-FMC-signal-population.jpg) |
|--------------------------------|
|Figure 3. FMC Signal Population |
