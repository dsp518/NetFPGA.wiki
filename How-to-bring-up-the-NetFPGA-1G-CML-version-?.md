## [NetFPGA 1G CML Getting Started Guide](https://github.com/NetFPGA/NetFPGA-public/wiki/NetFPGA-1G-CML-Getting-Started-Guide)

## Registration
* GitHub 저장소에 액세스 하기 위하여 등록 페이지를 방문하여 등록해야 함
* 이때, GitHub 계정이 있어야 함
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
* SSH -X 사용
   * vi로 /etc/ssh/ssh_config 파일을 열어 ForwardX11 yes 로 수정 (#은 놔두고 no에서 yes로만)

## NetFPGA Setup
* Step 1: NetFPGA-1G-CML GitHub 저장소 복제(clone) - 다소 시간이 걸림
   * NetFPGA-10G-live 저장소의 [CML fork(CML 버전)](https://github.com/NetFPGA/NetFPGA-1G-CML-live) 복제
      * 아래의 명령어를 이용하여 작업 디렉토리로 저장소 복제
         * $ git clone https://github.com/NetFPGA/NetFPGA-1G-CML-live.git

             [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/CML%20fork.jpg | height = 200px ]]


      * 위의 작업동안 GitHub의 로그인 부분이 나타남 (계정과 패스워드 입력 후 진행)
      * 브랜치와 풀 업데이트 간의 검색이 용이하기 때문에 한 브랜치의 ZIP 파일을 다운로드 하는 것 보다는 저장소 복제를 권장 (무식해서... 무슨 소린지 모르겠음 ... ㅋ) 

* Step 2: NetFPGA-1G-CML을 이용을 위한 환경 설정
   * 1. 자일링스 툴 설치 디렉토리에 있는 'settings64.sh' 스크립트를 실행하여 환경 PATH에 자일링스 툴 등록
      * By default, the command is:
          * $ source /opt/Xilinx/14.6/ISE_DS/settings64.sh
   * 2. NetFPGA-10G-live 빌드 시스템이 필요로 하는 경로 설정
      * 저장소 루트 디렉토리의 'bashrc_addon_NetFPGA_10G' 파일을 이용하여 다음과 같이 설정
          * NF_ROOT는 저장소의 기본(base) 디렉토리를 지시해야 함
          * NF_DESIGN_DIR 는 프로젝트가 실행되기를 원하는 디렉토리를 지시해야 함
          * 예제) reference_nic_nf1_cml 
                  ->  NF_DESIGN_DIR=${NF_ROOT}/projects/reference_nic_nf1_cml
      * 환경 변수와 설정을 업데이트하고 적용
          * $ source bashrc_addon_NetFPGA_10G
      * 저장소의 루트 디렉토리로의 경로가 설정대로 표시되는지를 확인하여 설정 검증
          * $ echo $NF_ROOT
            ->  /root/NetFPGA-10G-live (expected output)

* Step 3: 하드웨어와 시뮬레이션을 위한 라이브러리들과 IP core 빌드
   * 1. 하드웨어와 시뮬레이션 테스트를 위한 하드웨어 테스트 라이브러리들은 다음과 같이 빌드 함
      * $ cd $NF_ROOT
      * $ make hwtestlib
   * 2. NF-1 CML 프로젝트에서 사용되는 IP 코어들은 다음과 같이 빌드 함
      * make cml_cores
   * 다소 시간이 걸리며, '//Xilinx PCIe core installed.' 메시지를 출력 함
   * 만약, 위의 과정에서 문제가 발생하면 NetFPGA-1G-CML FAQ 에서 확인

* Step 4: 프로젝트 빌드 및 비트 파일 다운로드
   * 1. 프로젝트 빌드는 해당 프로젝트의, 예를 들면 reference_nic_nf1_cml, 디렉토리로 이동하여 다음과 같이 빌드 함
      * $ cd $NF_DESIGN_DIR
      * $ make
      * 이 과정은 자일링스 디자인 툴인 ISE 14.6에서 synthesis, implementation, place and route, and bitfile generation을 수행 함
      * 다소 시간이 걸리며, 올바르게 수행되면 'make' 의 마지막 2줄인 다음과 같은 메시지를 출력하며 종료 함
         * mkdir -p bitfiles
         * cp hw/implementation/download.bit bitfiles/reference_nic_nf1_cml.bit
   * 2. 위의 과정이 종료되면 또 다른 'make' 명령어를 이용하여 보드로 비트스트림 파일(reference_nic_nf1_cml/bitfiles에 위치)을 다운로드 할 수 있게 됨
      * $ make download
   * 3. 위의 과정은 J12인 USB_PROG 포트를 통하여 보내는 비트스트림 데이터에 의하여 FPGA의 회로를 구성 함
      * 정상적으로 수행이 되면 'make download' 의 마지막 4줄이 다음과 같이 출력 됨
          * INFO:iMPACT - '1': Checking done pin....done.
          * '1: Programmed successfully.
          * Elapsed time =     62 sec.
          * rm -f bitfiles/download.bit

* Step 5: 시스템 장치로써의 NetFPGA-1G-CML 설치
* Step 6: 테스트 인프라를 가지고 있는 하드웨어의 디자인 검증
