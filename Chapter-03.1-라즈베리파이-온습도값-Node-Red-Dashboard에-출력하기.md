# 라즈베리파이 온습도값 Node Red Dashboard에 출력하기 (6주차)

## Node Red Dashboard

Node Red에서는 우리가 받아온 값을 보기 쉽게 GUI로 만들 수 있는데 Dashboard를 이용하여 만들 수 있다.

![](http://nodered.org/images/dashboarde.png)

[Node red dashboard Document](https://flows.nodered.org/node/node-red-dashboard)

***

## Node-red-dashboard

먼저 Node red dashboard를 설치하기위해 팔레트 관리에서 node-red-dashboard 를 검색한 후 설치한다.

![스크린샷 2022-10-25 오후 4 12 39](https://user-images.githubusercontent.com/63188145/197707227-7492d9a0-077e-43f8-b77f-ed28be550b34.png)

설치가 완료되면 왼쪽 아래에 Dashboard 팔레트가 생성된다.

![스크린샷 2022-10-25 오후 4 28 01](https://user-images.githubusercontent.com/63188145/197710560-cbbd1908-834c-4217-9763-877a16c5b297.png)

이전 실습과 동일하게 오른쪽 위에 매뉴창에서 가져오기를 누른 후 Chapter 06에 있는 [flow.json](https://github.com/Marvic1130/EmbeddedSystem_Class/blob/main/Chapter%2006/flows.json)파일을 복사 붙여넣기 한다.