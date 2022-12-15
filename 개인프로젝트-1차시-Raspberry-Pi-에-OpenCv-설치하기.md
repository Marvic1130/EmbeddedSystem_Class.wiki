# Raspberry Pi 에 OpenCv 설치하기

## OpenCv
<img width="195" alt="스크린샷 2022-12-15 오후 3 15 55" src="https://user-images.githubusercontent.com/63188145/207786632-61e30380-3212-4a99-b902-97e2f81f35b7.png">

### OpenCv란?

OpenCv 는 Open Source Computer Vision Library로 크로스플랫폼과 실시간 이미지 프로세싱에 중점을 둔 라이브러리이다.

영상 관련 라이브러리로서 사실상 표준의 지위를 가지고 있다. 조금이라도 영상처리가 들어간다면 필수적으로 사용하게 되는 라이브러리이다.

OpenCv는 C++을 공식으로 채택하고 있지만 Python을 지원하여 관련 라이브러리를 검색하면 C++보다 Python이 먼저 나올정도로  Python과 호환이 매우 좋고 Python에서 많이 사용한다.

### OpenCv와 Python

OpenCv는 C++을 직접 활용하기보다 파이썬으로 랩핑하여 사용하는 추세인데, 딥러닝 관련 연구에 OpenCv가 많이 쓰인다. 

이미지나 영상을 픽셀단위로 접근해야할 경우 C++을 써야겠지만, 단순 매트릭스 연산을 한다고하면 Python의 numpy와 cv2(OpenCv)의 궁합이 C++에비해 훨씬 편리하다.

일반적인 PC에서 OpenCv를 설치하는 방법은 아래 명령어를 입력하면 된다.

``` pip install opencv-python ```

``` pip install opencv-contrib-python ```

## Raspberry Pi 에 OpenCv 설치하기

Raspberry Pi에 OpenCv 를 pip install opencv-python으로 설치를 하면 import Error를 띄운다.

그렇기 때문에 Raspberry Pi에서는 Opencv를 직접 빌드, 컴파일을 해서 사용해야한다.

### 1. apt-get 패치

``` sudo apt-get update ```

``` sudo apt-get upgrade ```

### 2. 컴파일링을 위한 패키지 설치

``` sudo apt-get install -y build-essential cmake ```

``` sudo apt-get install -y libjpeg-dev libtiff5-dev libjasper-dev libpng12-dev	```

``` sudo apt-get install -y libavcodec-dev libavformat-dev libswscale-dev libxvidcore-dev libx264-dev libxine2-dev ```	

``` sudo apt-get install -y libv4l-dev v4l-utils ```										

``` sudo apt-get install -y libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev ```
