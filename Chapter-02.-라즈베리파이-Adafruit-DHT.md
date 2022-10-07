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

