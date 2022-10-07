# 라즈베리 파이에서 Node Red를 이용하여 온습도값 가져오기

## Node Red란

Node-RED(노드 레드)는 NodeJs 기반으로 하드웨어 장치들, API, 온라인 서비스를 사물인터넷의 일부로 와이어링(배선화)시키기 위해 본래 IBM이 개발한 시각 프로그래밍을 위한 플로 기반 개발 도구이다. 

-wikipedia-

Node Red는 드래그엔 드롭 방식으로 간단하게 서버를 구현할 수 있다.

![KakaoTalk_Photo_2022-10-07-18-02-24](https://user-images.githubusercontent.com/63188145/194516493-e11bc586-1531-4e33-a3b8-c5cf1e82a46d.png)

[Node Red 사이트](https://nodered.org)


***

## Node Red 설치하기

Node Red를 설치하기 위해서 먼저 라즈베리파이 라이브러리를 최신화 해야한다.

`sudo apt update`

`sudo apt upgrade`

업데이트가 완료되면 아래의 명령어를 입력하여 Node Red를 설치한다.

이때 Node js도 같이 설치가 된다.

`bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)`

명령어를 실행하면 아래와 같은 질문이 두번 나오는데 모두 'y'를 입력한다.

`Are you really sure you want to do this ? [y/N] ?`

`Would you like to install the Pi-specific nodes ? [y/N] ?`

