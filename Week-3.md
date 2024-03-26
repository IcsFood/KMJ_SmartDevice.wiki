# 3주차 : ESP32로 GPIO 입출력하기

> **2024/03/20**

***

## ⑴ GPIO 출력 알아보기

### ESP32 개발키트에서 디지털 및 아날로그 출력이 가능한 핀은 다음과 같습니다.

GPIO **1\~5**, GPIO **12\~19**, GPIO **21\~23**, GPIO **25\~27**, GPIO **32**, GPIO **33**

## ⑵ 아날로그 출력 알아보기

아날로그 출력의 경우 PWM ( Pulse Width Modulation ) 출력 및 DAC ( Digital To Analog Converter ) 를 지원합니다.



## ⑶ 실습 준비하기

### 준비물 : ESP32, ESP32 확장 실

1. ESP32에 ESP32 확장 실드를 연결합니다.

2. Arduino IDE 를 실행합니다.

## ⑷ 디지털 및 아날로그로 LED 출력하기

### 준비물 : 점퍼 케이블, LED 모듈

> **디지털로 LED 출력**

3. GPIO 4번 핀에 점퍼 케이블을 사용하여 LED 모듈을 연결합니다.

4. 아래 코드를 Arduino IDE 에 작성합니다.

<pre><code>const int ledPin = 4;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(1000);
}</code></pre>

5. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

6. 업로드가 완료되면 LED 모듈에 있는 LED가 1초 간격으로 깜빡입니다.

　　( 제가 가지고 있는 LED 모듈에 문제가 있는지 LED가 켜지지 않아 실습 영상이 없는 점 양해 부탁드립니다. )

> **아날로그로 LED 출력**

7. Arduino IDE 에서 [Ctrl] + [N] 키를 누르세요.

8. 아래 코드를 Arduino IDE 에 작성합니다.

<pre><code>const int ledPin = 4;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  for (int i = 0 ; i <= 255 ; i++) {
    analogWrite(ledPin, i);
    delay(15);
  }
  for (int i = 255 ; i >= 0 ; i--) {
    analogWrite(ledPin, i);
    delay(15);
  }
}</code></pre>

9. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

10. 업로드가 완료되면 LED 모듈에 있는 LED가 서서히 켜졌다가 서서히 꺼집니다.

　　( 제가 가지고 있는 LED 모듈에 문제가 있는지 LED가 켜지지 않아 실습 영상이 없는 점 양해 부탁드립니다. )

## ⑷ 디지털 및 아날로그 입력으로 LED 켜고 끄기


