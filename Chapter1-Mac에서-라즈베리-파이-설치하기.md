# Chapter 1 Mac에서 라즈베리 파이 설치하기


## 라즈베리 파이란?

영국의 라즈베리 파이(Raspberry Pi) 재단에서 만든 초소형/초저가의 컴퓨터다.

라즈베리 파이는 리눅스 기반의 라즈베리OS(라즈비안)을 기반으로 구동된다.

***

## 라즈베리 파이 시작하기

### sd 카드에 라즈베리OS 설치하기

라즈베리파이에 라즈베리OS를 설치하려면 micro sd카드가 필요하다(최소 16GB 이상)

sd카드에 라즈베리OS를 설치하기 위해 아래 링크에서 Raspberry Pi Imager를 다운받는다.

https://www.raspberrypi.com/software/

Raspberry Pi Imager를 다운받았으면 sd카드를 MAC에 삽입한 후 Imager에서 라즈베리OS 운영체제와 저장소를 선택한다.

<img width="792" alt="스크린샷 2022-09-21 오후 4 12 24" src="https://user-images.githubusercontent.com/63188145/191438538-3ba98394-df46-4ef1-bf94-1a5204356801.png">

그 다음 오른쪽 아래에 있는 설정버튼을 누른다.

<img width="792" alt="스크린샷 2022-09-21 오후 4 12 36" src="https://user-images.githubusercontent.com/63188145/191438580-d8562de2-318d-42ed-91e8-69d8b47edbde.png">

여기서 hostname, SSH사용, 사용자 이름 및 비밀번호, 무선 LAN설정을 해준다 (*편의를 위해 hostname은 'raspberrypi'로 설정*)

이때 hostname과 사용자 비밀번호는 터미널에서 라즈베리파이에 SSH연결할때 필요하다.

그리고 무선 LAN국가는 GB(영국)으로 설정하고 로케일은 아시아/서울, 키보드는 us로 설정하고 저장한 후 쓰기

<img width="792" alt="스크린샷 2022-09-21 오후 4 19 03" src="https://user-images.githubusercontent.com/63188145/191439976-fa7f7d30-cefa-4bf7-a8b1-ac4e44435025.png">


***


### 라즈베리 파이 설정

위의 과정이 완료되었다면 sd카드를 라즈베리 파이에 삽입한 후 라즈베리에 전원을 연결한다.

윈도우에서는 라즈베리 파이에 원격 접속하기 위해 putty라는 프로그램을 사용하지만 putty는 윈도우 기반 프로그램이고 mac에서는 기본 terminal을 사용하여 설정 할 수 있다.

라즈베리 파이에서 sd카드를 삽입하면 초록색 불빛과 빨간색 불빛이 깜빡이는데 부팅이 끝나면 빨간색 led만 켜져있게 된다.

부팅이 끝나면 네트워크 연결을 확인하기 위해 아래 명령어를 터미널에 입력한다

`ping raspberry.local`

만약 네트워크 연결 준비가 끝났다면 ping을 확인할 수 있다.

이때 `ping: cannot resolve raspberry.local: Unknown host` 이라는 메세지가 뜬다면 `pi@raspberrypi.local`을 라즈베리 파이의 ip로 입력한다.
ex `ping 192.168.0.xx`

![스크린샷 2022-09-27 오후 1 37 15](https://user-images.githubusercontent.com/63188145/192434545-a3681771-7eb5-4f1d-8c63-491673f5bc35.png)

아래 명령어를 입력하여 ssh연결을 실행한다.

`ssh pi@raspberrypi.local`

Are you sure you want to continue connecting(yes/no/[fingerprint])를 물으면 yes를 입력한다.

![스크린샷 2022-09-27 오후 1 44 03](https://user-images.githubusercontent.com/63188145/192434624-47eeb526-d5d2-4ccc-ad34-a191456afcbf.png)

만약 WARNING이 뜬다면 아래 명령어를 입력한다

`ssh-keygen -R raspberry.local`

그 다음 다시 `ssh pi@raspberrypi.local` 를 입력하여 접속을 시도한다.

비밀번호는 앞에서 설정한 비밀번호를 입력하면 접속이 된다.

![스크린샷 2022-09-27 오후 1 46 02](https://user-images.githubusercontent.com/63188145/192434670-e155e90a-083c-415b-9219-9cd6f8aef6bb.png)

***

### VNC 활성화

라즈베리 터미널에 `sudo raspi-config` 를 입력한다.

![스크린샷 2022-09-27 오후 4 58 20](https://user-images.githubusercontent.com/63188145/192469933-c102e4db-07f4-42b2-af94-809e80e878f3.png)

3번째 Interface Option을 선택한다.

![스크린샷 2022-09-27 오후 4 59 24](https://user-images.githubusercontent.com/63188145/192470352-840760ca-09d3-43f5-bb65-592baf401ee4.png)

VNC 선택

![스크린샷 2022-09-27 오후 4 59 29](https://user-images.githubusercontent.com/63188145/192470502-c85294e9-d288-4cf9-a559-72c17f7e1ec6.png)

Yes 선택

![스크린샷 2022-09-27 오후 4 59 33](https://user-images.githubusercontent.com/63188145/192470593-75b1683b-7c7f-4c2a-af3a-06730410139b.png)

완료후 finish를 누르면 재부팅을 하게된다.


***
### VNC Veiwer연결

먼저 아래 링크에서 VNC Veiwer를 다운받는다.

https://www.realvnc.com/en/connect/download/viewer/

VNC Veiwer를 실행시킨 후 위에 검색창에 Raspberry pi의 ip를 입력한다.

![스크린샷 2022-09-27 오후 5 13 51](https://user-images.githubusercontent.com/63188145/192471790-2fd5009c-5bbd-4bdc-9304-cf5b04472335.png)

Connect to address or hostname을 클릭하면 VNC연결 password를 입력창이 뜬다.
(이때 password는 VNC활성화 할 때 입력한 암호를 입력하면 된다.)

![스크린샷 2022-09-27 오후 5 14 00](https://user-images.githubusercontent.com/63188145/192472123-4b943097-20b9-47cf-9f5d-fdb4a5dd3268.png)

password를 입력하면 정상적으로 라즈베리파이에 연결된걸 볼 수 있다.

![스크린샷 2022-09-27 오후 5 14 50](https://user-images.githubusercontent.com/63188145/192472338-1adfd4eb-6030-486f-a17a-8eb899c0c108.png)



