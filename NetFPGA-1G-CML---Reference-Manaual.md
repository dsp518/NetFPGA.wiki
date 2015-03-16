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

|![][(https://github.com/cmlab/NetFPGA-1G-CML/blob/master/images/NetFPGA-1G-CML-power-connector.png)  | height = 180px | width = 700px|]
|------------------------|
|Figure 1. Power Adapter for Digilent SWPS-60W (connector end view).|
 
  * 메인보드의 PCIe 인터페이스를 통하여 전원 공급은 안됨 
  * 만약, PC의 Molex connector(PC에서 고성능 그래픽카드의 전원 공급을 위한 포트)의 사용이 여의치 않으면, 어댑터(Logisys AD201 or equivalent)를 이용하여 12V 6-pin 연결에 사용될 수 있음
  * 아날로그 디바이스 사의 전원 레귤레이터는 주 전원인 12V 공급을 받아 보드에서 사용할 수 있도록 함
  * 암호화 키(encryption key) 저장소와 실시간 시계의 지원을 위한 보드의 배터리는 보드에 전원 인가 시 충전됨 (보드의 라이프타임 동안에는 대체 필요 없음)
  * VADJ는 FMC 커넥터와 두 개의 FPGA 선택 I/O 뱅크들 사이 신호의 레벨들을 제어하고 필요에 따라 1.2 V, 1.8 V, 2.5 V, 또는 3.3 V 로 설정할 수 있음
     * 보드는 VADJ supply 가 꺼진 상태로 출하됨 (JP5: VADJ가 오픈 ???)
     * VADJ를 켜기위해서는 JP5에 점퍼 스틱을 이용하여 쇼트 시키고 FPGA는  VADJ_En(AD16)핀을 high 로 드라이빙 하도록 설정 되어 있어야 함
     * VADJ의 전압은 표2에서 처럼 AF19 핀과 AF20 핀을 사용하는 FPGA 회로 구성(FPGA Configuration)을 통하여 선택 됨
  * JP4가 점퍼 스틱을 이용하여 쇼트가 되었을 때, USB HID 커넥터는 connector는 외부 USB 장치들에게 5V로 0.5A 까지 공급함(including keyboards, mice, and thumb drives)
  * 아날로그 디바이스 사의 ADM1177 hot swap controller와 power monitor는 보드의 전원이 인가되는 동안 출력 전류 제한에 사용되고 안정적인 장치 추가와 제거를 허용함(allow)
  * PIC 또한 PIC의 I2C 인터페이스(peripheral bus)를 이용한 온-칩 파워 모니터에 접속을 통하여 USB 전류와 전압을 측정할 수 있음
