# 라즈베리파이 Adafruit DHT

## Adafruit DHT란?

Adafruit DHT 는 라즈베리파이에서 DHT 온습도 센서를 제어할 수 있게하는 Python 라이브러리 이다.


***

## Adafruit DHT 설치하기

Adafruit DHT를 사용하려면 먼저 라즈베리파이에 파이썬을 설치해야한다.

먼저 아래의 명령어로 apt를 업데이트 한다.

`sudo apt-get update`

그다음 파이썬3를 설치한다.

`sudo apt-get install python3-pip`

기존에 사용하던 Adafruit_DHT 라이브러리는 오래되어 라즈베리4 칩셋이 업데이트가 되어있지 않다.

따라서 라즈베리4 이상의 기기는 `sudo pip3 install Adafruit_DHT` 명령어로 설치를 진행하면 DHT를 사용할 수 없게되고 adafruit-circuitypython-dht를 설치한다.

`sudo pip3 install adafruit-circuitypython-dht`

위에 명령어로 설치하면 아래 pakage가 설치된다.

> Adafruit-Blinka

>adafruit-circuitpython-busdevice

>adafruit-circuitpython-dht

>adafruit-circuitpython-requests

>adafruit-circuitpython-typing

>Adafruit-PlatformDetect

>Adafruit-PureIO

아래 명령어를 사용하면 현재 설치되어있는 Pakage를 볼 수 있다

`pip3 list`

![스크린샷 2022-10-07 오후 3 43 20](https://user-images.githubusercontent.com/63188145/194484353-7d49f0f9-110a-42ba-b7e2-357c55344280.png)


***

## VSCode를 이용하여 라즈베리파이에 SSH로 연결하기

### VSCode에서 SSH를 연결하는 이유

Reason1
> 라즈베리파이 내부에서 파이썬 파일을 실행하면 Thonny Python IDE를 사용하여 파일을 열게되는데
Thonny Python IDE를 사용할 때 많은 불편함을 느꼈다.

Reason2
> 라즈베리파이 내부에서 VSCode를 설치가 가능하지만 Latency가 길어서 사용시에 많은 불편함을 느꼈다.
