# 라즈베리파이에 MariaDB 설치하고 사용하기

## MariaDB란?

**_[-wikipedia-](https://ko.wikipedia.org/wiki/MariaDB)_** MariaDB는 오픈 소스의 관계형 데이터베이스 관리 시스템(RDBMS)이다. MySQL과 동일한 소스 코드를 기반으로 하며, 오라클 소유의 현재 불확실한 MySQL의 라이선스 상태에 반발하여 만들어졌다.

![스크린샷 2022-10-25 오후 6 16 15](https://user-images.githubusercontent.com/63188145/197734867-328480b1-5f41-49b8-b695-0164ae12ee46.png)

## 라즈베리파이에 MariaDB 설치하기

먼저 설치된 패키지의 최신화를 위해 update와 upgrade를 해준다.

`sudo apt-get update`

`sudo apt-get upgrade`

아래 명령어를 이용하여 MariaDB를 설치한다.

`sudo apt-get install mariadb-server`

![스크린샷 2022-10-25 오후 6 10 46](https://user-images.githubusercontent.com/63188145/197735769-ee431152-380d-43a8-b389-12ae57dcd74d.png)

설치가 완료되면 아래의 명령어로 설치된 MariaBD를 확인한다.

`systemctl status mysql`

![스크린샷 2022-10-25 오후 6 26 43](https://user-images.githubusercontent.com/63188145/197737128-f1f05493-0be0-4115-a9fb-f1e89098509f.png)

아래 명령어를 입력하여 루트 계정으로 접속한다.

`sudo mysql -u root`

![스크린샷 2022-10-25 오후 6 33 13](https://user-images.githubusercontent.com/63188145/197738625-8f90ef7a-64f2-4a46-861e-a2be8afa918e.png)


만약 루트 계정으로 접속하지 않고 접속하면 아래와 같이 권한 오류가 뜬다.

`mysql`

![스크린샷 2022-10-25 오후 6 32 51](https://user-images.githubusercontent.com/63188145/197738559-572f5e8d-0747-40eb-844c-5a8b5ff067df.png)

아래 명령어를 사용하여 root의 비밀번호를 설정한다.

`set password for 'root'@'localhost'=password('<PassWord>');`

![스크린샷 2022-10-25 오후 6 37 45](https://user-images.githubusercontent.com/63188145/197739905-6406b925-d69e-4324-8a68-592d3a0867cb.png)

아래 명령어로 pi라는 계정을 생성한다.

`CREATE user 'pi'@'localhost' IDENTIFIED BY '<PassWord>';`

![스크린샷 2022-10-25 오후 6 45 23](https://user-images.githubusercontent.com/63188145/197741551-2acf7dc8-ee82-49fe-a067-2bd9d4ac1776.png)

## DB생성하고 사용하기

아래 명령어로 dht11이라는 DB를 utf8로 인코딩하여 생성

`CREATE DATABASE <DB name> CHARACTER SET utf8 collate utf8_general_ci;`
`CREATE DATABASE dht11 CHARACTER SET utf8 collate utf8_general_ci;`

![스크린샷 2022-10-25 오후 7 11 30](https://user-images.githubusercontent.com/63188145/197746670-faf89e1c-28c2-4672-9894-3d5454c357f6.png)

위에서 생성한 계정에 권한을 부여한다.

`grant all privileges on <DB name>.* to <user name>;`

`grant all privileges on dht11.* to 'pi'@'localhost';`

![스크린샷 2022-10-25 오후 7 23 52](https://user-images.githubusercontent.com/63188145/197749259-3bc96bbc-df81-4196-b6da-e3115ae5d6ce.png)

권한 즉시 활성화

`flush privileges`

위에서 생성한 계정으로 DB에 접속하기위해 root접속을 종료하고 재접속한다.

접속 종료:
`exit;`

`sudo mysql -u pi -p`

![스크린샷 2022-10-25 오후 7 34 57](https://user-images.githubusercontent.com/63188145/197751670-2df403fe-864d-4b91-afb3-8443ede21a39.png)

위에서 만든 DB에 접속

DB 검색:`show databases;`

![스크린샷 2022-10-25 오후 7 48 44](https://user-images.githubusercontent.com/63188145/197754158-cabf0cc9-553d-4f4d-b41d-e175157d311f.png)

dht11에 접속: `use dht11;`

![스크린샷 2022-10-25 오후 7 50 05](https://user-images.githubusercontent.com/63188145/197754370-3ac93bfd-60bc-4600-83b5-5f46c9289e78.png)

테이블 생성

`CREATE TABLE <tablename>(<field>);

`CREATE TABLE collect_data(sensor varchar(30) not null, collect_time datetime not null, temp_c float, temp_f float, humidity float);`

![스크린샷 2022-10-25 오후 8 00 09](https://user-images.githubusercontent.com/63188145/197756242-f32fc0d1-2fc0-49c0-84a6-55ef463b6671.png)

***

## Node-red와 MariaDB 연결하기

먼저 Node-red에서 mysql 팔랫트를 다운받는다.

<img width="732" alt="스크린샷 2022-10-25 오후 8 11 52" src="https://user-images.githubusercontent.com/63188145/197758333-447a2cb6-df82-40ac-80f9-8128cc10c1d2.png">

오른쪽 매뉴에서 가져오기를 누른 후Chapter 06의 [flows-2.json](https://github.com/Marvic1130/EmbeddedSystem_Class/blob/main/Chapter%2006/flows-2.json) 파일을 붙여넣는다.

![스크린샷 2022-10-25 오후 8 23 49](https://user-images.githubusercontent.com/63188145/197760386-7eba477a-26ff-4f7d-a15c-75597a8fcd72.png)

그 후 배포 한 후 아래 명령어를 통해 BD 에서 확인 할 수 있다.

`select * from collect_data;`

![스크린샷 2022-10-25 오후 8 09 04](https://user-images.githubusercontent.com/63188145/197757977-f42b6cb5-894b-49ab-9554-7477745e8295.png)


