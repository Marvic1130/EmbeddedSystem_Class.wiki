# Raspberry Pi 로 사람 판별하기 

## 얼굴 학습하기

### 개요

이 프로젝트에서는 마스크를 쓴 상태에서 사람을 판별해야 하므로 얼굴의 하관을 제외한 눈 부분만 이미지를 크롭하여 학습한다.

학습 머신러닝 알고리즘은 CNN을 사용한다.

### CNN(Convolutional Neural Networks)란?

CNN(Convolutional Neural Networks)이란 우리말로 번역하면 합성곱 신경망으로, 이름 그대로 Convolution(합성곱) 전처리를 이용하여 학습을 하는 머신러닝 기법이다.

CNN은 딥러닝에서 이미지나 영상 데이터를 처리할 때 쓰인다.

***

신경망은 기본적으로 Layer를 연결하는 방식으로 이루어지는데, CNN에서는 Convolution layer와 pooling layer가 사용된다. 

![img](https://user-images.githubusercontent.com/63188145/196637629-ee58774d-77ba-4e7b-84fb-d67e32de2188.png)

***

Convolution layer는 이미지의 특징을 판단하는 layer이다.
컴퓨터는 이미지에서 물체를 판별할 때, 다른 위치에 있는 같은 물체를 다른 물체라고 판단하는데, 이러한 문제를 해결해 주는것이 Convolution layer이다.

![R1280x0-2](https://user-images.githubusercontent.com/63188145/196662113-37b7a272-ec64-487f-9e98-110960b0ac1f.png)

![R1280x0](https://user-images.githubusercontent.com/63188145/196661735-357f478b-b4d6-4969-a50d-6201166bb74e.png)

***

pooling layer는 특징을 강화하는 layer이다.

pooling layer는 특정값을 제외하고 나머지 값들은 버린다고 생각하면 된다.

Pooling layer의 종류에는 max pooling, average pooling, overlapping Pooling이 있다.

![1*8DRW7Uw6lHfAdPdXrHiY9w](https://user-images.githubusercontent.com/63188145/196664931-d1207229-a50c-44d7-b2e7-ec834e54fec2.png)