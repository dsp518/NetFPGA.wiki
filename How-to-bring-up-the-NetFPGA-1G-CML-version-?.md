## [NetFPGA 1G CML Getting Started Guide](https://github.com/NetFPGA/NetFPGA-public/wiki/NetFPGA-1G-CML-Getting-Started-Guide)

## Registration
* GitHub 저장소에 액세스 하기 위하여 등록 페이지를 방문하여 등록해야 함
* 이때, GitHub 계정이 있어야 하며, 1~2일 후에 이메일로 등록을 통보 함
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
### * Step 1: NetFPGA-1G-CML GitHub 저장소 복제(clone) - 다소 시간이 걸림
   * NetFPGA-10G-live 저장소의 [CML fork(CML 버전)](https://github.com/NetFPGA/NetFPGA-1G-CML-live) 복제
      * 아래의 명령어를 이용하여 작업 디렉토리로 저장소 복제
         * $ git clone https://github.com/NetFPGA/NetFPGA-1G-CML-live.git

             [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/CML%20fork.jpg | height = 180px | width = 700px ]]


      * 위의 작업동안 GitHub의 로그인 부분이 나타남 (계정과 패스워드 입력 후 진행)
      * 브랜치와 풀 업데이트 간의 검색이 용이하기 때문에 한 브랜치의 ZIP 파일을 다운로드 하는 것 보다는 저장소 복제를 권장 (무식해서... 무슨 소린지 모르겠음 ... ㅋ) 

### * Step 2: NetFPGA-1G-CML을 이용을 위한 환경 설정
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

### * Step 3: 하드웨어와 시뮬레이션을 위한 라이브러리들과 IP core 빌드
   *  1. 하드웨어와 시뮬레이션 테스트를 위한 하드웨어 테스트 라이브러리들은 다음과 같이 빌드 함
      * $ cd $NF_ROOT
      * $ make hwtestlib
   *  2. NF-1 CML 프로젝트에서 사용되는 IP 코어들은 다음과 같이 빌드 함
      * make cml_cores
      * 다소 시간이 걸리며, '//Xilinx PCIe core installed.' 메시지를 출력 함

           [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/make_cml_cores.jpg | height = 700px | width = 700px ]]

      * 만약, 위의 과정에서 문제가 발생하면 NetFPGA-1G-CML FAQ 에서 확인


### * Step 4: 프로젝트 빌드 및 비트 파일 다운로드
      * 1. 프로젝트 빌드는 해당 프로젝트의, 예를 들면 reference_nic_nf1_cml, 디렉토리로 이동하여 다음과 같이 빌드 함
         * $ cd $NF_DESIGN_DIR
         * $ make
         * 이 과정은 자일링스 디자인 툴인 ISE 14.6에서 synthesis, implementation, place and route, and bitfile generation을 수행 함
         * 다소 시간이 걸리며, 올바르게 수행되면 'make' 의 마지막 2줄인 다음과 같은 메시지를 출력하며 종료 함
            * mkdir -p bitfiles
            * cp hw/implementation/download.bit bitfiles/reference_nic_nf1_cml.bit

           [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/make.jpg | height = 150px | width = 700px ]]
 
         * 아래와 같이 타이밍 에러가 발생하게 되면, hw 디렉토리로 이동하여 system.xmp 파일의 내용 중 'EnableParTimingError: 1' 로 설정되어 있는 부분을, 아래와 같이 'EnableParTimingError: 0' 으로 변경
            * reference_nic_nf1_cml 의 타이밍 에러
               [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/make_error.jpg | height = 350px | width = 700px ]]

            * 수정 부분

               [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/ParTimingError.jpg | height = 450px | width = 400px ]]

            * 수정 후 make clean -> make 결과 

               [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/make_success.jpg | height = 200px | width = 600px ]]


   * 2. 위의 과정이 종료되면 또 다른 'make' 명령어를 이용하여 보드로 비트스트림 파일(reference_nic_nf1_cml/bitfiles에 위치)을 다운로드 할 수 있게 됨
      * $ make download
   * 3. 위의 과정은 J12인 USB_PROG 포트를 통하여 보내는 비트스트림 데이터에 의하여 FPGA의 회로를 구성 함
      * 정상적으로 수행이 되면 'make download' 의 마지막 4줄이 다음과 같이 출력 됨
          * INFO:iMPACT - '1': Checking done pin....done.
          * '1: Programmed successfully.
          * Elapsed time =     62 sec.
          * rm -f bitfiles/download.bit

### * Step 5: 시스템 장치로써의 NetFPGA-1G-CML 설치
   * FPGA의 회로가 구성된 후 시스템에게 NetFPGA-1G-CML 보드로 무엇을 할 지 알려주는 단계 임
   * 1. 우선, 시스템이 부팅하는 동안 PCIe 장치로써 NetFPGA-1G-CML 보드를 인식할 수 있도록 재부팅을 함
      * 시스템의 파워 유지: 시스템의 파워를 끄게되면 NetFPGA-1G-CML은 구성 된 FPGA의 회로가 초기화 되어 비트스트림 파일을 다시 다운로드 해줘야 함
   * 2. 시스템이 NetFPGA-1G-CML을 인식하였는지의 여부를 확인하기 위하여 재부팅 후에 다음의 명령을 수행하고 다음과 같이 출력이 되는지를 확인 함
      * $ lspci | grep Xilinx
      * 01:00.0 Ethernet controller: Xilinx Corporation Device 4244
   * 3. 비슷한 결과를 보인다면, NetFPGA-1G-CML 드라이버의 설치 준비가 된 것임
   * 4. step 2 ~ step 3.1 을 다시 수행 한 후 드라이버 소프트웨어가 있는 디렉토리로 이동 후 빌드를 수행
      * $ cd $NF_DESIGN_DIR/sw/host/driver
      * $ make
   * 5. 빌드가 완료되면 드라이버는 다음과 같은 명령을 이용하여 설치될 수 있음
      * $ sudo insmod nf10.ko

   * 6. 다음과 같이 NetFPGA-1G-CML의 이더넷 인터페이스의 초기화(사용 가능 상태로 만들기)를 수행
      * $ sudo ifconfig nf0 up
      * $ sudo ifconfig nf1 up
      * $ sudo ifconfig nf2 up
      * $ sudo ifconfig nf3 up

   * 7. 다음의 명령을 이용하여 이더넷 인터페이스의 초기화가 수행되었는지를 확인 함
      * $ ifconfig -a

   * 8. nf0~nf3 4포트 네트워크 인터페이스 카드로 동작하는 것을 확인 할 수 있음

### * Step 6: 테스트 인프라를 가지고 있는 하드웨어의 디자인 검증
   * 저장소의 각 레퍼런스 디자인은 하드웨어 또는 자일링스의 Isim을 사용하는 시뮬레이션을 이용하여 디자인을 검증하는 실험들의 셋을 가지고 있음
   * 본 단계에서는 하드웨어 테스트에 중점을 둠
   * $NF_ROOT/tools/bin/nf_test.py 에 위치한 파이썬 스크립트를 이용하여 테스트를 수행
   * 파이썬 스크립트는 테스트를 위해 하드웨어 테스트 라이브러리 뿐만 아니라 파라메터와 환경 변수를 이용함
   * 레퍼런스 디자인 디렉토리에서 테스트를 수행하기 위해 하드웨어 테스트인지 소프트웨어 테스트 인지 구분해줘야 함 ( hw  or  sim )
   *  그리고, 테스트의 'major'와 'minor' 명을 다음의 예와 같이 구분해줘야 함
      * 하드웨어 테스트의 예
         * 구문: ./nf_test.py hw --major <major_name> --minor <minor_name>
         * 실사용 예: "./nf_test.py hw --major   --minor 
   * 'major'와 'minor'에 사용 될 테스트 명은 타겟 레퍼런스 디자인에 따름 
   * An example: $NF_DESIGN_DIR/test 디렉토리에 있는 both_loopback_maxsize
      * 1. 테스트 전 예상 테스트 결과를 위한 포트의 연결이 되어있어야 함
         * $ cd $NF_ROOT/tools/bin
         * $ ./nf_test.py hw --major loopback --minor maxsize
      * 2. 테스트: 연결이 정상적으로 되어있으면 다음과 같이 마지막에 3줄의 메시지를 확인 할 수 있음
         * Running global setup...  PASS
         * Running test both_loopback_maxsize... PASS
         * Running global teardown...  PASS

   * 참고: 프로젝트에 따라 아래를 참고하여 'bashrc_addon_NetFPGA_10G'를 수정하고 적용하여야 함

       [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/test_env1.jpg | height = 170px | width = 600px ]]

### * extra: 시뮬레이션
   * $ ./nf_test.py sim --major loopback --minor maxsize
       [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/sim.jpg | height = 350px | width = 600px ]]


   * $ ./nf_test.py sim --major loopback --minor maxsize --gui
       [[ https://github.com/dsp518/NetFPGA/blob/gh-pages/images/sim_gui.jpg | height = 350px | width = 600px ]]

