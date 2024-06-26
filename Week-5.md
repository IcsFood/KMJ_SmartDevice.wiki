# 5주차 : ESP32로 웹서버 만들기

> ### 2024/04/10

***

## ⑴ 웹 구조 및 IP 주소에 대해 알아보기

**웹 구조** : 

┖　웹서버 ( HTTP로 HTML 전송 ) <HTML---HTTP---HTML> 웹브라우저 ( HTML을 읽어 웹페이지를 표시 )

**IP 주소** : 

┖　인터넷 프로토콜 주소로, 인터넷에 연결된 기기의 고유한 식별자 / 주소를 말합니다.

┖　( 전화기로 비유하면 특정 상대에게 연락하기 위한 전화번호로 말할 수 있습니다. )

**ESP32의 Wi-FI API** : 

┖　Station 모드(Client로 연결) 및 AP 모드(액세스 포인트로 사용)를 지원하며, 다양한 보안 모드와 액세스 포인트 스캔 기능이 있습니다.

***

## ⑵ 실습 준비하기

**준비물 : ESP32, 인터넷 무선 공유기**

1. PC를 무선 공유기에 연결하고, Wi-Fi SSID와 비밀번호를 미리 확인합니다.

　 ※ ESP32는 2.4Ghz 대역 Wi-Fi만 지원합니다.

2. Arduino IDE 를 실행합니다. 

　 ※ ESP32 실습 설정 방법은 [2주차 : ESP32 개발환경 설정하기](https://github.com/IcsFood/KMJ_SmartDevice/wiki/Week-2) 를 참고하십시오.

## ⑶ 간단한 웹서버 만들고 접속하기

1. 아래 코드를 Arduino IDE 에 작성합니다.

※ 단, 4~5번째 줄은 Wi-Fi SSID, PW 입력

```
#include <WiFi.h>        // WiFi 라이브러리를 포함합니다.
#include <WebServer.h>   // WebServer 라이브러리를 포함합니다.

const char* ssid = "";             // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = "";     // Wi-Fi의 비밀번호를 입력합니다.

WebServer server(80);                          // 포트 번호 80을 사용하여 WebServer 객체를 생성합니다.

void handleRoot() {
  server.send(200, "text/plain", "Hello from ESP32!");   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}

void setup() {
  Serial.begin(115200);                         // 시리얼 통신을 초기화합니다.

  WiFi.begin(ssid, password);                    // Wi-Fi에 연결합니다.
  Serial.println("Connected to WiFi");           
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.print(".");
  }

  server.on("/", handleRoot);                    // "/" 경로에 대한 요청을 handleRoot() 함수로 처리합니다.

  while (WiFi.status() != WL_CONNECTED) {        // Wi-Fi 연결이 완료될 때까지 대기합니다.
      delay(500);
      Serial.print(".");
  }

  Serial.println("");
  Serial.println("WiFi connected.");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());                // Wi-Fi의 로컬 IP 주소를 출력합니다.

  server.begin();                                // 서버를 시작합니다.
}

void loop() {
  server.handleClient();                         // 클라이언트의 요청을 처리합니다.
}
```

2. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

3. {도구} -> {시리얼 모니터} 를 클릭하세요.

4. ESP32가 Wi-Fi에 연결됬다면, IP 주소가 표시됩니다.

![image](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/5e580d2b-03e0-4892-a7b9-4b8be01ff19b)

5. 웹브라우저에 해당 IP 주소를 입력하면, ESP32 웹서버에 접속됩니다.

![image](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/466451cc-74ce-4edd-abab-187f53d791fa)


## ⑷ HTML을 활용하여 글자 설정을 변경하고 접속하기

1. 위의 코드 중 9 ~ 11줄을 아래와 같이 수정합니다.

```
void handleRoot() {
  String htmlResponse = // 클라이언트에게 보낼 응답을 작성
  "<html><body><h1 style='color:blue;font-size:24px;'>Hello, World!</h1><h1 style='color:green;font-size:20px;'>from ESP32</h1></body></html>";
  server.send(200, "text/html", htmlResponse);   // "/" 경로에 대한 요청을 처리하는 핸들러 함수입니다.
}
```

2. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

3. ESP32가 Wi-Fi에 연결됬다면, IP 주소가 표시됩니다.

4. 웹브라우저에 해당 IP 주소를 입력하면, ESP32 웹서버에 접속됩니다. 글자 스타일이 변경된 것을 확인할 수 있습니다.

![image](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/6d1f10d0-97fe-4c37-96e7-4844f4dfbec8)

# ★ 5주차 후기

ECP32 보드에 있는 Wi-Fi API를 사용하여 웹서버를 만들어 업로드했다. 스마트디바이스를 웹서버로 사용할 수 있어서 신기했던 것 같다.

HTML을 활용하여 글자 스타일를 변경했던 과정이 이번 실습에서 가장 기억이 남는다.