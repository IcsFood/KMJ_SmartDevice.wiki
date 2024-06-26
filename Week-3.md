# 3주차 : ESP32로 GPIO 입출력하기

> ### 2024/03/20

***

## ⑴ GPIO 출력 알아보기

**ESP32 개발키트에서 디지털 및 아날로그 출력이 가능한 핀은 다음과 같습니다.**

┖　GPIO **1\~5**, GPIO **12\~19**, GPIO **21\~23**, GPIO **25\~27**, GPIO **32**, GPIO **33**

※ 디지털 출력은 **HIGH** ( 1 ) , **LOW** ( 0 ) (으)로 사용 가능

> 아날로그 출력 자세히 알아보기

아날로그 출력의 경우 PWM ( Pulse Width Modulation ) 출력 및 DAC ( Digital To Analog Converter ) 를 지원합니다.

※ 아날로그 출력은 **0 ~ 255 값**을 입력하여 사용 가능

## ⑵ GPIO 입력 알아보기

> 디지털 입력 알아보기

**ESP32 개발키트에서 디지털 입력이 가능한 핀은 다음과 같습니다.**

┖　디지털 출력이 가능한 모든 핀 및 GPIO **34\~36**, GPIO **39**

※ 디지털 입력은 **HIGH** ( 1 ) , **LOW** ( 0 ) (으)로 Return 됨

> 아날로그 입력 알아보기

※ 아날로그 입력은 **0 ~ 4096 값**으로 Return 됨

※ Wi-Fi 를 사용하고 있으면 ADC2 채널 사용이 불가능합니다.

***

## ⑶ 실습 준비하기

**준비물 : ESP32, ESP32 확장 실**

1. ESP32에 ESP32 확장 실드를 연결합니다.

2. Arduino IDE 를 실행합니다. 

　 ※ ESP32 실습 설정 방법은 [2주차 : ESP32 개발환경 설정하기](https://github.com/IcsFood/KMJ_SmartDevice/wiki/Week-2) 를 참고하십시오.

## ⑷ 디지털 및 아날로그로 LED 켜고 끄기

**준비물 : 점퍼 케이블, LED 모듈**

> 디지털로 LED 출력

3. GPIO 4번 핀에 점퍼 케이블을 사용하여 LED 모듈을 연결합니다.

4. 아래 코드를 Arduino IDE 에 작성합니다.

```
const int ledPin = 4;

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  digitalWrite(ledPin, HIGH);
  delay(1000);
  digitalWrite(ledPin, LOW);
  delay(1000);
}
```

5. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

6. 업로드가 완료되면 LED 모듈에 있는 LED가 1초 간격으로 깜빡입니다.

> 아날로그로 LED 출력

7. Arduino IDE 에서 [Ctrl] + [N] 키를 누르세요.

8. 아래 코드를 Arduino IDE 에 작성합니다.

```
const int ledPin = 4;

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
}
```

9. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

10. 업로드가 완료되면 LED 모듈에 있는 LED가 서서히 켜졌다가 서서히 꺼집니다.

## ⑸ 디지털 및 아날로그 입력으로 LED 조작하기

> 디지털 ( 버튼 모듈 ) 로 LED ON/OFF

11. GPIO 33번 핀에 점퍼 케이블을 사용하여 버튼 모듈을 연결합니다.

12. Arduino IDE 에서 [Ctrl] + [N] 키를 누르세요.

13. 아래 코드를 Arduino IDE 에 작성합니다.

```
const int buttonPin = 33;
const int ledPin = 4;
int buttonState = 0;

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT);
}

void loop() {
  buttonState = digitalRead(buttonPin);

  if (buttonState == LOW) {
    digitalWrite(ledPin, HIGH);
    delay(500);
  } else {
    digitalWrite(ledPin, LOW);
    delay(500);
  }
}
```

14. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

15. 업로드가 완료되면 버튼 모듈의 버튼을 눌러보세요. LED 모듈이 켜지거나 꺼집니다.

![Honeycam 2024-06-26 23-55-39](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/9ab3de6f-751c-4ec8-8c93-efc2e8a1c49e)

> 아날로그 ( 가변 저항 모듈 ) 로 LED 밝기 조절

16. GPIO 33번 핀에 점퍼 케이블로 연결되어 있는 버튼 모듈의 연결을 해제합니다.

17. GPIO 34번 핀에 점퍼 케이블을 사용하여 가변 저항 모듈을 연결합니다.

18. Arduino IDE 에서 [Ctrl] + [N] 키를 누르세요.

19. 아래 코드를 Arduino IDE 에 작성합니다.

```
const int potPin = 34;
const int ledPin = 4;
int potValue = 0;

void setup() {
  pinMode(potPin, INPUT);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  potValue = analogRead(potPin);
  analogWrite(ledPin, map(potValue, 0, 4095, 0, 255));
  delay(500);
}
```

20. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

21. 업로드가 완료되면 가변 저항 모듈을 돌려보세요. LED 모듈의 밝기가 조절됩니다.

[Honeycam 2024-06-26 23-56-47.webm](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/aa97b2fe-0bc9-447c-a77f-139e4e3d0495)

# ★ 3주차 후기

이번 주는 ECP32 보드에 LED 모듈을 연결해서 작동하는 프로그램을 업로드했다. 세팅하는 데에 LED 모듈 작동이 잘 안되어 힘들었다.

하지만 버튼이랑 저항 모듈로 LED 모듈을 컨트롤하는 것은 재밌었다고 생각한다.
