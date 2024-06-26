# 4주차 : ESP32로 Bluetooth 통신하기

> ### 2024/04/03

***

## ⑴ 블루투스에 대해 알아보기

**블루투스** : 

┖　개인용 근거리 무선 통신 기술로, 짧은 거리에서 디지털 기기들이 서로 통신할 수 있게 해주는 기술입니다.

┖　표준 기술로 대부분의 디지털 기기에서 지원합니다.

**IoT 시스템에서의 블루투스** : 

┖　IoT 장치들 간의 통신, 데이터 전송, 게이트웨어 연결 등 다양한 역할을 수행하여 효율성과 편의성을 증진시키는 기술입니다.

**BLE** : 

┖　Bluetooth Low Energy의 약자로, 저전력으로 동작하기 때문에 IoT 장치에 사용하기 좋습니다.

┖　하지만 연결 범위도 짧고 데이터 전송속도도 느립니다.

***

## ⑵ 실습 준비하기

**준비물 : ESP32, 스마트폰 **

1. 스마트폰을 인터넷에 연결합니다.

2. 스마트폰에 아래의 앱을 설치합니다.

　 ※ 블루투스 ( 클래식 ) 연결 : [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal&pcampaignid=web_share) 앱

　 ※ BLE 연결 : [nRF Connect for Mobile](https://play.google.com/store/apps/details?id=no.nordicsemi.android.mcp&pcampaignid=web_share) 앱

1. Arduino IDE 를 실행합니다. 

　 ※ ESP32 실습 설정 방법은 [2주차 : ESP32 개발환경 설정하기](https://github.com/IcsFood/KMJ_SmartDevice/wiki/Week-2) 를 참고하십시오.

## ⑶ 블루투스 ( 클래식 )으로 스마트폰과 통신하기

1. {파일} -> {예제} ->{BluetoothSerial} -> [SerialToSerialBT] 를 클릭하세요. 

2. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

3. 업로드가 완료되면 스마트폰을 블루투스를 통해 ESP32에 연결하세요.

4. Serial Bluetooth Terminal 앱을 실행한 후 ESP32에 연결하세요.

5. {도구} -> {시리얼 모니터} 를 클릭하세요.

6. 터미널을 통해 ESP32와 스마트폰에 메시지를 보낼 수 있습니다.

![20240619_134333](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/8f01bf30-208b-4b14-943a-e060136d6930)

## ⑷ BLE로 스마트폰을 통해 REG LED 색상 변경하기

**준비물 : ESP32 확장실드, 점퍼 케이블, RGB LED 모듈 **

1. GPIO 4번 핀에 점퍼 케이블을 사용하여 RGB LED 모듈을 연결합니다.

2. Arduino IDE 에서 [Ctrl] + [N] 키를 누르세요.

3. 아래 코드를 Arduino IDE 에 작성합니다.

```
//라이브러리를 가져옵니다.
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>
//서비스와 특성에 대한 UUID를 정의합니다.
#define SERVICE_UUID        "4fafc201-1fb5-459e-8fcc-c5c9c331914b"
#define RGB_CHARACTERISTIC_UUID "beb5483e-36e1-4688-b7f5-ea07361b26a8"
#define NOTYFY_CHARACTERISTIC_UUID "d501d731-f0f9-4121-a7f6-2c0f959f1583"
//RGB LED에 사용될 핀 번호를 정의합니다
#define RED_PIN   4
#define GREEN_PIN 15
#define BLUE_PIN  2
//BLE 관련 객체를 선언합니다.
BLEServer *pServer; //BLE 서버 객체
BLEService *pService; // BLE 서비스 객체
BLECharacteristic *pRGBCharacteristic = NULL; //BLE 특성 객체
BLECharacteristic* pCharacteristic = NULL; //BLE 특성 객체
//RGB 값을 저장할 변수들을 초기화합니
int redValue = 0;
int greenValue = 0;
int blueValue = 0;
//BLE 특성에 대한 콜백 클래스를 정의합니다.
class MyCallbacks : public BLECharacteristicCallbacks {
  //특성의 값을 읽어와 RGB 값을 파싱하고 LED를 제어합니다.
  void onWrite(BLECharacteristic *pCharacteristic) {
    String value = pCharacteristic->getValue().c_str(); //특성의 값을 문자열로 읽어옵니다.

    // 값이 유효한 경우에만 처리
    if (value.length() > 0) {
      // RGB 값을 파싱하여 각각의 변수에 저장
      int delimiterPos1 = value.indexOf(',');
      int delimiterPos2 = value.lastIndexOf(',');

      if (delimiterPos1 != -1 && delimiterPos2 != -1 \
             && delimiterPos2 < value.length() - 1) {
        redValue = value.substring(0, delimiterPos1).toInt();
        greenValue = value.substring(delimiterPos1 + 1, delimiterPos2).toInt();
        blueValue = value.substring(delimiterPos2 + 1).toInt();

        // RGB 값을 LED의 밝기로 변환하여 제어합니다.
        analogWrite(RED_PIN, 255 - redValue);
        analogWrite(GREEN_PIN, 255 - greenValue);
        analogWrite(BLUE_PIN, 255 - blueValue);
      }
    }
  }
};

void setup() {
  // BLE 초기화하고 이름을 "RGB LED Control"로 설정합니다
  BLEDevice::init("RGB LED Control_MJ");
  pServer = BLEDevice::createServer();
  pService = pServer->createService(SERVICE_UUID);
  
  // RGB 특성 생성 및 설정
  pRGBCharacteristic = pService->createCharacteristic(
    RGB_CHARACTERISTIC_UUID,
    BLECharacteristic::PROPERTY_WRITE
  );  
  pRGBCharacteristic->setCallbacks(new MyCallbacks());

  // Notify/Indicate 특성 생성 및 설정
  pCharacteristic = pService->createCharacteristic(
                      NOTYFY_CHARACTERISTIC_UUID,
                      BLECharacteristic::PROPERTY_NOTIFY |
                      BLECharacteristic::PROPERTY_INDICATE
                    );
    // Create a BLE Descriptor
  pCharacteristic->addDescriptor(new BLE2902());

  // 서비스를 서버에 추가
  pService->start();

  // BLE 광고 시작
  BLEAdvertising *pAdvertising = pServer->getAdvertising();
  pAdvertising->start();

    // 모든 핀을 HIGH로 설정하여 LED를 꺼진 상태로 초기화합니다.
  digitalWrite(RED_PIN, HIGH);
  digitalWrite(GREEN_PIN, HIGH);
  digitalWrite(BLUE_PIN, HIGH);
}

void loop() {
  // RGB 값을 16진수 형태로 변환하여 Notify
  char hexValue[8]; 
  sprintf(hexValue, "#%02X%02X%02X", redValue, greenValue, blueValue);
  //Notify 특성의 값을 hexValue로 설정합니다.
  pCharacteristic->setValue(hexValue); 
  pCharacteristic->notify(); //Notify를 통해 값을 전달합니다.

  delay(100);  // 알림 간격을 조절할 수 있습니다.
}
```

4. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

5. 업로드가 완료되면 스마트폰을 블루투스를 통해 ESP32에 연결하세요.

6. nRF Connect for Mobile 앱을 실행한 후 ESP32에 연결하세요.

7. RGB 값을 전송해서 RGB LED 모듈의 색을 변경할 수 있습니다.

[Honeycam 2024-06-27 00-00-27.webm](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/9b09f968-8c5a-4460-9120-67ccd46c7758)

# ◆ 문제 해결

1. 시리얼 모니터에 정보가 제대로 표시되지 않을 경우

┖　메시지 입력창 오른쪽에 있는 baud를 115200으로 설정하세요.

2. 확장 실드에 연결되어 있는 모듈이 제대로 동작하지 않을 경우

┖　확장 실드에 있는 JUMP 3.3V - V 에 연결된 노란색 JUMPER를 제대로 연결하세요.

# ★ 4주차 후기

이번 주는 ECP32 보드와 스마트폰을 블루투스로 연결해서 통신하는 프로그램을 업로드했다. 

스마트폰으로 디바이스와 통신하는 것은 처음이라 흥미롭게 진행한 실습이라고 생각한다.