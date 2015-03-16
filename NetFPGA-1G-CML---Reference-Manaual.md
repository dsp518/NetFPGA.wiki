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
     * Digilent의 Adept 와 Xilinx의 iMPACT 어플리케이션은 J12 또는 J15에 연결되는 몇몇 Digilent JTAG 프로그래밍 케이블을 또는 표준 J12에 연결되는 USB A to 마이크로 B 케이블을 이용하여 “download.bit”를 이용하여 직접 FPGA의 회로를 구성할 수 있음
  * 보드의 BPI 플래시는 유사 방법으로(via similar means) FPGA의 회로를 구성함 
     * BPI 프로그래밍 시, iMPACT는 "download.mcs" 형태의 bitstream을 플래시에 2단계 과정으로 걸쳐 전송함 
       * 1) iMPACT는 특정 목적의 BPI 플래시 인터페이스를 가진 FPGA에 직접적으로 FPGA의 회로를 구성함
       * 2) BPI 플래시 인터페이스를 통하여 "download.mcs" 형태의 bitstream을을 전송함
       * 위의 과정은 iMPACT에서 자동으로 됨. 그렇기 때문에, 디자이너는 오직 Xilinx의 설계 소프트웨어를 이용하여 "download.mcs" 파일 생성에만 신경쓰면 됨

**2. Power Supplies**
  * NetFPGA CML 버전은 12V, 5A 또는 그 이상의 전원을 필요로 함 (5A 이상)
  * 전원은 보드 후면부 J17 Molex 커넥터를 이용하여 공급됨 (PC에서 고성능 그래픽카드의 전원 공급을 위한 포트와 연결 가능) 
  * 메인보드의 PCIe 인터페이스를 통하여 전원 공급은 안됨 
  * 만약, PC의 Molex connector(PC에서 고성능 그래픽카드의 전원 공급을 위한 포트)의 사용이 여의치 않으면, 어댑터(Logisys AD201 or equivalent)를 이용하여 12V 6-pin 연결에 사용될 수 있음
  * 아날로그 디바이스 사의 전원 레귤레이터는 주 전원인 12V 공급을 받아 보드에서 사용할 수 있도록 함
  * 암호화 키(encryption key) 저장소와 실시간 시계의 지원을 위한 보드의 배터리는 보드에 전원 인가 시 충전됨 (보드의 라이프타임 동안에는 대체 필요 없음)
  * VADJ는 FMC 커넥터와  신호의 레벨들을 제어함 

VADJ controls the signal levels used between the FMC connector and two FPGA Select I/O banks and can be set to 1.2 V, 1.8 V, 2.5 V, or 3.3 V as needed.
     * The board is shipped with the VADJ supply turned off.
     * To turn on VADJ, jumper JP5 is installed and the FPGA is configured to drive the VADJ_EN pin (AD16) high.
     * The VADJ voltage is selected via the FPGA configuration using pins AF19 and AF20 as shown in Table 2.
  * When jumper JP4 is in place, the USB HID connector provides 5V at up to 0.5 A to external USB devices, including keyboards, mice, and thumb drives. An Analog Devices ADM1177 hot swap controller and power monitor is used to limit output current and allow safe device attachment and removal while the board is powered up. The PIC can also measure USB current and voltage by accessing the on-chip power monitor via the PIC I2C peripheral bus.