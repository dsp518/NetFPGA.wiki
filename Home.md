
### Seokhong Min's NetFPGA Repository !!!
***

# NetFPGA Old (TBD)
 * NetFPGA Papers (International Conference)
    * Seok Hong Min, Jae Young Lee, Byung Chul Kim, 'A Network Emulator on the NetFPGA Platform', 1st Asia NetFPGA Developers Workshop, Daejeon, Korea, June 14, 2010.
    * Seok Hong Min, Yoon Cheol Choi, Namgon Kim, Wan Kim, Oh Chan Kwon, Byung Chul Kim, Jae Yong Lee, Dae Yong Kim, Jongwon Kim, Hwangjun Song, 'Implementation of a Programmable Service Composition Network using NetFPGA-based OpenFlow Switches,' 1st Asia NetFPGA Developers Workshop, Daejeon, Korea, June 14, 2010.
    * Seok Hong Min; Byung Chul Kim; Jae Yong Lee; , 'NetFPGA-based scheduler implementation for resource virtualization of Future Internet testbed,' ICT Convergence (ICTC), 2011 International Conference on , vol., no., pp.597-602, 28-30 Sept. 2011.
    * Seokhong Min; Seungju Kim ; Jaeyong Lee ; Byungchul Kim ; Wontaek Hong ; Jonguk Kong;, 'Implementation of an OpenFlow network virtualization for multi-controller environment,' Advanced Communication Technology (ICACT), 2012 14th International Conference on, pp. 589-592, 19-22 Feb. 2012. 
    * NetFPGA-based OpenFlow Switch Extension for OpenFlow Testbed, ICEIC.
    * Network Virtualization and QoS control Scheme for NetFPGA-based  OpenFlow Networks, ICEIC


# NetFPGA CML
([NetFPGA 1G CML Reference Manual](https://github.com/NetFPGA/NetFPGA-public/wiki/NetFPGA-1G-CML-Reference-Manual#fpga-configuration))

## Registration
* GitHub 저장소에 액세스 하기 위하여 등록 페이지를 방문하여 등록해야 함 (이때, GitHub 계정이 있어야 함)
   * [Registration page](http://netfpga.org/2014/#/CML_reg_form/)

## System Requirements
* OS: Fedora 20 64-bit (kernel version 3.14.7 at the time of writing)
* Xilinx Tools - ISE Design Suite 14.6

## Operating System Setup
* Fedora의 패키지 관리자인 yum을 이용하여 필요 패키지 설치 
   * $ sudo yum groups mark convert
   * $ sudo yum group install "Fedora Eclipse"
   * $ sudo yum install make git minicom
* 필요자료의 저장소를 검색하기 위한 qgit 과 wireshark 설치
   * $ sudo yum install qgit wireshark wireshark-gnome

## NetFPGA Setup
* Step 1: NetFPGA-1G-CML GitHub 저장소 복제(clone) - 다소 시간이 걸림
   * NetFPGA-10G-live 저장소의 [CML fork(CML 버전)](https://github.com/NetFPGA/NetFPGA-1G-CML-live) 복제
      * 아래의 명령어를 이용하여 작업 디렉토리로 저장소 복제
         * $ git clone https://github.com/NetFPGA/NetFPGA-1G-CML-live.git
      * 위의 작업동안 GitHub의 로그인 부분이 나타남 (계정과 패스워드 입력 후 진행)
      * 브랜치와 풀 업데이트 간의 검색이 용이하기 때문에 한 브랜치의 ZIP 파일을 다운로드 하는 것 보다는 저장소 복제를 권장

* Step 2: NetFPGA-1G-CML을 이용을 위한 환경 설정
   * 1. 자일링스 툴 설치 디렉토리에 있는 'settings64.sh' 스크립트를 실행하여 환경 PATH에 자일링스 툴 등록
      * By default, the command is:
          * $ source /opt/Xilinx/14.6/ISE_DS/settings64.sh
   * 2. NetFPGA-10G-live 빌드 시스템이 필요로 하는 경로 설정
      * 저장소 루트 디렉토리의 'bashrc_addon_NetFPGA_10G' 파일을 이용하여 다음과 같이 설정
          * NF_ROOT는 저장소의 기본(base) 디렉토리를 지시해야 함
          * NF_DESIGN_DIR 는 프로젝트가 실행되기를 원하는 디렉토리를 지시해야 함
          * 예제) reference_nic_nf1_cml -> NF_DESIGN_DIR=${NF_ROOT}/projects/reference_nic_nf1_cml
      * 환경 변수와 설정을 업데이트하고 적용
          * $ source bashrc_addon_NetFPGA_10G
      * 저장소의 루트 디렉토리로의 경로가 설정대로 표시되는지를 확인하여 설정 검증
          * $ echo $NF_ROOT  ->  /root/NetFPGA-10G-live (expected output)

* Step 3: 하드웨어와 시뮬레이션을 위한 라이브러리들과 IP core 빌드
* Step 4: 프로젝트 빌드 및 비트 파일 다운로드
* Step 5: 시스템 장치로써의 NetFPGA-1G-CML 설치
* Step 6: 테스트 인프라를 가지고 있는 하드웨어의 디자인 검증



**1. FPGA Configuration**
  * The FPGA may be configured from three different sources. 
     * an on-board BPI flash
     * an off-board USB flash drive
     * via a PC. 
  * The NetFPGA-1G-CML follows a specific configuration sequence when it powers up and comes out of reset.
     * If a valid “download.bit” file is detected on an attached USB flash drive, that bitstream will be used to program the FPGA. 
     * The flash drive must be FAT formatted, contain a single “download.bit” file, and be attached to the USB-HOST port (J13) with jumper JP4 in place. 
     * If no flash drive bitstream is detected, an attempt will be made to configure the device from the on-board BPI flash address 0x0. 
     * If no flash bitstream is available, the board idles until it is programmed from a PC.
PC programming can be done either via a USB cable connected to the USB PROG port (J12), or a JTAG programming cable connected to the XILINX PROG CABLE port (J15). 
     * Any flash drive bitstreams that are not built for the Xilinx XC7K325T FPGA will be ignored. 
     * This power-on programming sequence can be re-initiated at any time after power is applied by depressing the red PROG button (BTN5).
  * Both Digilent and Xilinx distribute free software that can be used to transfer bitstreams from a PC as well as create bitstream files to load via a flash drive.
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