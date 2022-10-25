# 라즈베리 파이에서 Node Red를 이용하여 온습도값 가져오기 (5주차)

## Node Red란

_**-wikipedia-**_
Node-RED(노드 레드)는 NodeJs 기반으로 하드웨어 장치들, API, 온라인 서비스를 사물인터넷의 일부로 와이어링(배선화)시키기 위해 본래 IBM이 개발한 시각 프로그래밍을 위한 플로 기반 개발 도구이다. 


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

그러면 아래와 같은 창이 뜨며 다운로드를 진행한다.

<img width="842" alt="스크린샷 2022-10-05 오후 3 20 31" src="https://user-images.githubusercontent.com/63188145/194518452-907acaf6-831b-4f0e-9566-5111751379e1.png">

다운로드가 완료되면 `node-red` 명령어를 입력하여 Node Red를 실행한다.

<img width="857" alt="스크린샷 2022-10-07 오후 6 16 12" src="https://user-images.githubusercontent.com/63188145/194519109-637cbad4-eb43-45cf-8e71-7424e480face.png">

중간에 `[info] Server now running at http://127.0.0.1:1880/`라는 안내 메세지가 출력되는데 http://127.0.0.1:1880/으로 접속하는것은 라즈베리파이 내부 브라우저를 이용할 때 사용하는 주소이고, 이번 실습에서는 외부 컴퓨터에서 접속하므로 브라우저에 `http://라즈베리파이IP:1880`을 입력하여 라즈베리파이에서 동작하고있는 node red 플로우에 접속한다.

Ex: `http://1920.168.0.45:1880`

<img width="732" alt="스크린샷 2022-10-07 오후 6 20 00" src="https://user-images.githubusercontent.com/63188145/194519964-6da3854f-233d-4489-b5f0-ea8c1e16aa9d.png">


***

## Node Red에서 온습도값 출력하기

Node Red에서 DHT11의 온습도값을 가져오기 위해 DHT 팔랫트를 설치해야한다.

오른쪽 메뉴버튼을 클릭한후 팔랫트 관리를 누른다.

<img width="732" alt="스크린샷 2022-10-07 오후 6 23 08" src="https://user-images.githubusercontent.com/63188145/194520802-a3e9c7db-6fe3-442e-af06-4331230e55fd.png">

설치 가능한 노드에서 `node-red-contrib-dht-sensor` 설치한다.

<img width="732" alt="스크린샷 2022-10-07 오후 6 25 12" src="https://user-images.githubusercontent.com/63188145/194520990-3331caa8-76cc-447e-aedc-b478bfce299b.png">

메뉴버튼에서 가져오기를 누른다.

<img width="732" alt="스크린샷 2022-10-07 오후 6 28 35" src="https://user-images.githubusercontent.com/63188145/194521712-3f14573a-8215-411c-9dd5-d43754db55fc.png">

[Chapter 05의 flows1.json](https://github.com/Marvic1130/EmbeddedSystem_Class/blob/main/Chapter%2005/flows1.json)파일을 복사해서 붙여넣는다.

<img width="732" alt="스크린샷 2022-10-07 오후 6 31 20" src="https://user-images.githubusercontent.com/63188145/194522200-30339818-0b95-4764-9b61-55e7ad909830.png">

<img width="732" alt="스크린샷 2022-10-07 오후 6 32 07" src="https://user-images.githubusercontent.com/63188145/194522365-d3781375-5b84-4c42-b131-16c3be39259b.png">

배포하기 버튼을 누른다.

<img width="732" alt="스크린샷 2022-10-07 오후 6 32 44" src="https://user-images.githubusercontent.com/63188145/194522624-a6361185-2175-44eb-b1fb-0ce029de9fa8.png">

타임스탬프 옆에 있는 버튼을 누르고 오른쪽 배포하기 버튼 밑에 있는 디버그 탭을 누르면 결과값을 확인할 수 있다.

<img width="732" alt="스크린샷 2022-10-07 오후 6 35 12" src="https://user-images.githubusercontent.com/63188145/194523690-1ada601e-a226-4617-9cd5-e0a17165349c.png">

만약 값이 둘다 0으로 나온다면 문제는 2가지의 경우가 있다.
1. Pin numbering 오류
2. Pin number 오류

위의 문제는 rpi-dht 노드를 클릭해서 수정하면 된다.

<img width="710" alt="스크린샷 2022-10-07 오후 6 37 41" src="https://user-images.githubusercontent.com/63188145/194523706-f124b1f7-956a-4532-8289-cfdd6b5352f0.png">

현재 플로우에서는 타임스탬프 inject처리를 실행할때만 값을 가져오는데, 타임스탬프 노드를 클릭하여 반복처리를 하면 일정 시간마다 값을 가져올 수 있다.

<img width="732" alt="스크린샷 2022-10-07 오후 6 44 20" src="https://user-images.githubusercontent.com/63188145/194525135-92c8bd51-32cf-4ea2-9728-0de70641c9ce.png">

***

## 온도와 습도 따로 출력하기

위의 실습을 따라하면 아래와 같이 출력된다.

여기서 payload는 온도, humidity는 습도값인데 이것을 따로 출력해볼 예정이다.

먼저 왼쪽에 디버그 노드를 드래그 엔 드랍한다.


debug2 노드를 클릭한 후 대상에 msg.payload를 `msg.humidity`로 변경한다.
<img width="732" alt="스크린샷 2022-10-07 오후 7 25 47" src="https://user-images.githubusercontent.com/63188145/194532830-51fb64cc-65fb-4ed1-9e8f-dc74c69dcac6.png">

그리고 편의를 위해 노드의 이름을 변경한다. 
<img width="732" alt="스크린샷 2022-10-07 오후 7 24 07" src="https://user-images.githubusercontent.com/63188145/194532880-1df67041-ee72-44a3-8f1c-56ea9a6dde7a.png">

<img width="732" alt="스크린샷 2022-10-07 오후 7 24 18" src="https://user-images.githubusercontent.com/63188145/194532888-36e4c25a-82fa-41d3-9b2e-eea351f6b768.png">

그리고 노드를 연결한 후 배포하고 실행하면 다음과 같은 결과물을 확인할 수 있다.

<img width="732" alt="스크린샷 2022-10-07 오후 7 26 50" src="https://user-images.githubusercontent.com/63188145/194532945-302aa679-a79a-41c0-9722-e24361d011a3.png">

[라즈베리파이 온습도값 Node Red Dashboard에 출력하기](https://github.com/Marvic1130/EmbeddedSystem_Class/wiki/Chapter-3.1-라즈베리파이-온습도값-Node-Red-Dashboard에-출력하기)
