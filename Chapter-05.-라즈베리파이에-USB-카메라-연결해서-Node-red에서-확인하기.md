# 라즈베리파이에 USB 카메라 연결해서 Node-red에서 확인하기

먼저 Node-red에서 아래 팔랫트를 설치한다.

`node-red-node-base64`

![스크린샷 2022-10-25 오후 10 40 21](https://user-images.githubusercontent.com/63188145/197788995-4aaf4ef0-7424-44a8-9375-aae362bf39a4.png)

`node-red-contrib-usbcamera`
![스크린샷 2022-10-25 오후 10 40 36](https://user-images.githubusercontent.com/63188145/197789052-f4049fce-1978-4377-8789-7476bd76fdf0.png)

먼저 패키지를 업데이트한다.
`sudo apt-get update`

`sudo apt-get upgrade`

그 다음 라즈베리파이에 아래 패키지를 설치한다.

`sudo apt install fswebcam`

![스크린샷 2022-10-25 오후 8 47 59](https://user-images.githubusercontent.com/63188145/197793181-9b9ea714-20b2-4775-b433-a0ff2a457fe9.png)

 Node-red 오른쪽 위에 가져오기 버튼을 누른 후, Chapter 07의 [flows.json](https://github.com/Marvic1130/EmbeddedSystem_Class/blob/main/Chapter%2007/flows.json) 파일을 붙여넣는다.

![스크린샷 2022-10-25 오후 10 55 27](https://user-images.githubusercontent.com/63188145/197792849-e3a0f1c7-0aa0-4a0f-9d5c-82e0098f5c19.png)

## 결과화면

위의 json파일을 정상적으로 넣은 후 배포를 눌렀다면 image preveiw 밑에 이미지가 출력된다.

![스크린샷 2022-10-25 오후 10 59 08](https://user-images.githubusercontent.com/63188145/197793816-fca178de-a4c5-4f79-ab2b-cf01f9f96b6e.png)

dashboard에 들어가면 다음과 같은 화면이 출력된다.

![스크린샷 2022-10-25 오후 11 01 06](https://user-images.githubusercontent.com/63188145/197794307-e79625ff-b1c8-4a20-9005-c4b4b481438b.png)
