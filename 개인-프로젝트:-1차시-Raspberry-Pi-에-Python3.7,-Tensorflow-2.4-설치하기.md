#  Raspberry Pi 에 Python3.7, Tensorflow 2.4 설치하기

## 1. 빌드에 필요한 툴 설치하기

### 1-1 apt-get update
`sudo apt-get update -y`

### 1-2 툴 설치
`sudo apt-get install build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev -y`

패키지 중 하나를 찾을 수 없는 경우 최신 버전 번호(eg. libdb5.3-dev 대신 libdb5.4-dev)를 사용하면 된다.

## 2. Python 3.7 설치

### 2-1 Python 3.7 다운로드

`wget https://www.python.org/ftp/python/3.7.6/Python-3.7.6.tar.xz`

<img width="755" alt="스크린샷 2022-12-19 오후 4 58 41" src="https://user-images.githubusercontent.com/63188145/208375630-dc7355da-60f7-41b4-9aae-96fd68c3933a.png">

### 2-2 압축 해제 및 이동

`tar xf Python-3.7.6.tar.xz`

`cd Python-3.7.6`

<img width="664" alt="스크린샷 2022-12-19 오후 5 02 51" src="https://user-images.githubusercontent.com/63188145/208376460-4a917dc4-99f9-4270-8e35-ce5921ccf82f.png">

### 2-3 컴파일

`./configure`

<img width="632" alt="스크린샷 2022-12-19 오후 5 04 32" src="https://user-images.githubusercontent.com/63188145/208376755-5e16bea5-c0c8-43f0-bd66-2c46443e3fa2.png">

`make -j 4`

<img width="779" alt="스크린샷 2022-12-19 오후 5 06 16" src="https://user-images.githubusercontent.com/63188145/208377016-6e95eda8-1d36-41f8-9293-1ead0bcd3850.png">

이 과정에서 약 1시간정도 소요된다.

<img width="760" alt="스크린샷 2022-12-19 오후 5 35 41" src="https://user-images.githubusercontent.com/63188145/208382524-8054ab2b-e06e-4d5a-a392-fc02dba8dd2b.png">

위와같은 메세지가 출력되면 설치 완료

### 2-4 설치

`sudo make altinstall`

### 2-5 python 3.9 삭제

`sudo apt auto remove python3`


## 3. TensorFlow 2.4 설치

### 3-1 wheel 업그레이드

`sudo pip install --upgrade pip setuptools wheel`

<img width="786" alt="스크린샷 2022-12-19 오후 6 01 12" src="https://user-images.githubusercontent.com/63188145/208387623-c95ab358-6d3a-4f07-91bf-c92d425e5c1a.png">

### 3-2 설치

`pip3 install https://github.com/lhelontra/tensorflow-on-arm/releases/download/v2.4.0/tensorflow-2.4.0-cp37-none-linux_aarch64.whl`

<img width="789" alt="스크린샷 2022-12-19 오후 6 06 12" src="https://user-images.githubusercontent.com/63188145/208388568-df66a9d0-9531-4931-8016-1a35e228f3a5.png">

만약 에러가 발생한다면 아래의 명령어를 실행한 후 다시 설치한다.

`sudo apt-get install libatlas-base-dev`

`sudo apt-get install libhdf5-dev`

### 3-3 설치확인

아래 코드를 입력하여 설치가 잘 되었는지 확인한다.

```python

import tensorflow as tf

print(tf.__version__)

```
<img width="682" alt="스크린샷 2022-12-19 오후 6 10 09" src="https://user-images.githubusercontent.com/63188145/208389345-3feb11d8-542d-407e-8276-87b8ef5b1632.png">

***

> 이전: [개인 프로젝트: 0차시 개요 Ai 출입 관리 시스템](https://github.com/Marvic1130/EmbeddedSystem_Class/wiki/개인-프로젝트:-0차시-개요-Ai-출입-관리-시스템)  

> 다음: [개인 프로젝트: 2차시 Raspberry Pi 에 OpenCv 설치하기](https://github.com/Marvic1130/EmbeddedSystem_Class/wiki/개인-프로젝트:-2차시-Raspberry-Pi-에-OpenCv-설치하기)