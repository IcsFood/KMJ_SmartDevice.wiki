# 7주차 : 웹서버로 ESP32 센서 제어하기

> ### 2024/04/24

***

## ⑴ IP 주소 종류 및 포트, 포트포워딩에 대해 알아보기

**공인 IP** : 

┖　통신사가 제공한 IP로 인터넷에 직접 연결되어 있습니다.

**사설 IP** : 

┖　공유기를 통해 인터넷을 사용하게 될 때 사용하게 되는 방식으로, 공유기 내부에서 사용되는 IP 입니다.

┖　보통 192.168.x.x 같은 방식으로 IP 주소가 할당됩니다.

--

**고정 IP** : 

┖　고정된 IP로 특별한 경우가 아니라면 IP 주소가 바뀌지 않습니다.

**유동 IP** : 

┖　동적인 IP로 통신사가 보유하고 있는 IP는 한정적이기 때문에 필요하지 않으면 통신사가 회수하고 필요한 이용자에게 제공합니다.

┖　이러한 이유로 인해 대부분의 일반 사용자는 IP가 변하게 됩니다.

--

**포트** : 

┖　다양한 소프트웨어들을 구별하여 연결할 수 있도록 하기 위한 방과 같은 것으로, 총 65,000개가 있습니다. 

┖　웹서버의 기본 포트는 80입니다. 

**포트포워딩** : 

┖　공유기가 연결된 공인 IP로 접속을 요청했을 때 공유기가 그 안에 연결된 사설 IP로 연결해 주는 것입니다.

## ⑵ 실습 준비하기

**준비물 : ESP32, 인터넷 무선 공유기 **

1. PC를 무선 공유기에 연결하고, Wi-Fi SSID와 비밀번호를 미리 확인합니다.

　 ※ ESP32는 2.4Ghz 대역 Wi-Fi만 지원합니다.

2. Arduino IDE 를 실행합니다. 

　 ※ ESP32 실습 설정 방법은 [2주차 : ESP32 개발환경 설정하기](https://github.com/IcsFood/KMJ_SmartDevice/wiki/Week-2) 를 참고하십시오.

## ⑶ LED 센서 제어 웹서버 만들고 접속하기

1. 아래 코드를 Arduino IDE 에 작성합니다.

※ 단, 7~8번째 줄은 Wi-Fi SSID, PW 입력

```
// Import required libraries
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>

// Replace with your network credentials
const char* ssid = ""; // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = ""; // 연결할 Wi-Fi의 비밀번호를 입력합니다.

// 현재 출력 상태를 저장하는 보조 변수
String output2State = "off";

// GPIO 핀에 출력 변수 할당
const int output2 = 2;

// Create AsyncWebServer object on port 80
AsyncWebServer server(80);

const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="icon" href="data:,">
  <style>
    html { font-family: Helvetica; display: inline-block; 
            margin: 0px auto; text-align: center; }
    .button { background-color: #4CAF50; border: none; 
              color: white; padding: 16px 40px; text-decoration: none; 
              font-size: 30px; margin: 2px; cursor: pointer; }
    .button2 { background-color: #555555; }
  </style>
</head>
<body>
  <h1>ESP32 웹 서버</h1>
  <p>GPIO 2 - 상태 %STATE%</p>
  %BUTTON%
</body>
</html>
)rawliteral";

// Replaces placeholder with button section in your web page
String processor(const String& var){
  //Serial.println(var);
  if(var == "STATE")
  {
    return output2State;
  }
  if(var == "BUTTON"){
    String buttons = "";
    
    if (output2State == "off")
    {
      buttons += "<p><a href=\"/2/on\"> \
                  <button class=\"button\">ON</button></a></p>";
    }
    else
    {
      buttons += "<p><a href=\"/2/off\"> \
                  <button class=\"button button2\">OFF</button></a></p>";
    }
    return buttons;
  }
  return String();
}

void setup(){
  // Serial port for debugging purposes
  Serial.begin(115200);
  delay(3000);

  // 출력 변수를 출력으로 초기화
  pinMode(output2, OUTPUT);
  // 출력을 LOW로 설정
  digitalWrite(output2, LOW);
  
  // SSID와 비밀번호로 Wi-Fi 네트워크에 연결
  Serial.print("연결 중: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  // 로컬 IP 주소 출력 및 웹 서버 시작
  Serial.println("");
  Serial.println("Wi-Fi 연결됨.");
  Serial.println("IP 주소: ");
  Serial.println(WiFi.localIP());
  
  // Route for root / web page
  server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/on 
  server.on("/2/on", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 ON");
    output2State = "on";
    digitalWrite(output2, HIGH);
    request->send_P(200, "text/html", index_html, processor);
  });

  // Send a GET request to <ESP_IP>/2/off
  server.on("/2/off", HTTP_GET, [] (AsyncWebServerRequest *request) {
    Serial.println("GPIO 2 OFF");
    output2State = "off";
    digitalWrite(output2, LOW);
    request->send_P(200, "text/html", index_html, processor);
  });
  
  // Start server
  server.begin();
}

void loop() {

}
```

2. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

3. {도구} -> {시리얼 모니터} 를 클릭하세요.

4. ESP32가 Wi-Fi에 연결됬다면, IP 주소가 표시됩니다.

5. 웹브라우저에 해당 IP 주소를 입력하면, ESP32 웹서버에 접속됩니다.

　　ESP32 내장 LED의 상태 확인과 LED ON/OFF 버튼을 통해 제어할 수 있습니다. 

[Honeycam 2024-06-27 06-21-25.webm](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/e73701f8-aeb2-4b26-9b4e-1af8b33b45ea)

## ⑷ DH11 센서를 사용한 온습도 표시 웹서버 만들고 접속하기

**준비물 : ESP32 확장 실드, 점퍼 케이블, 온습도 센서**

> DH11 센서 온습도 표시하기

1. GPIO 18번 핀에 점퍼 케이블을 사용하여 온습도 센서 모듈을 연결합니다.

2. Arduino IDE 에서 [Ctrl] + [N] 키를 누르세요.

3. 왼쪽 사이드의 라이브러리 매니저 ( 3번째 아이콘 ) (을)를 클릭합니다.

4. "DHT sersor library by Adafruit" 를 설치합니다. ( 종속성 라이브러리도 모두 설치합니다. )

5. 아래 코드를 입력합니다.

```
#include <DHT.h>

#define DHTPIN 18          // DHT11 센서에 연결된 핀 번호

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE DHT11     // DHT 센서 유형

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  Serial.begin(115200);
  dht.begin();
}

void loop() {
  delay(2000);  // 2초마다 센서 값을 읽습니다.

  // 온도 및 습도 값 읽기
  float temperature = dht.readTemperature();
  float humidity = dht.readHumidity();

  // 센서 값 출력
  Serial.print("온도: ");
  Serial.print(temperature);
  Serial.print(" °C, 습도: ");
  Serial.print(humidity);
  Serial.println(" %");
}

```

6. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

7. <출력> 탭 옆에 있는 <시리얼 모니터> 탭을 클릭하세요.

8. 현재 온도와 습도가 2초 간격으로 표시됩니다.

![image](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/437f7cf0-edd3-420a-91f4-eeca40d9c7b1)

> DH11 센서의 온습도를 표시하는 웹서버 실행하기

9. Arduino IDE 에서 [Ctrl] + [N] 키를 누르세요.

10. 아래 코드를 입력하세요.

```
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebSrv.h>
#include <Adafruit_Sensor.h>
#include <DHT.h>

// 실습 환경의 WIFI아이디와 비밀번호로 수정하세요.
const char* ssid = ""; // 연결할 Wi-Fi의 SSID를 입력합니다.
const char* password = ""; // 연결할 Wi-Fi의 비밀번호를 입력합니다.

#define DHTPIN 18     // DHT 센서에 연결된 디지털 핀

// 사용 중인 센서 유형으로 변경하세요. DHT11, DHT22, DHT21
#define DHTTYPE    DHT11     // 
// 온습도 센서 객체 생성
DHT dht(DHTPIN, DHTTYPE);

// 80번 포트에서 AsyncWebServer 객체 생성
AsyncWebServer server(80);

// DHT 온도 읽기 함수
String readDHTTemperature() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  // 기본값으로 섭씨로 온도 읽기
  float t = dht.readTemperature();
  // 화씨로 온도 읽으려면 매개 변수를 true로 설정
  //float t = dht.readTemperature(true);
  // 읽기 실패 시 조기에 종료하고 다시 시도합니다.
  if (isnan(t)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(t);
    return String(t);
  }
}

// DHT 습도 읽기 함수
String readDHTHumidity() {
  // 센서 읽기는 최대 2초가 소요될 수 있습니다. (센서가 매우 느립니다.)
  float h = dht.readHumidity();
  if (isnan(h)) {
    Serial.println("DHT 센서에서 읽기 실패!");
    return "--";
  }
  else {
    Serial.println(h);
    return String(h);
  }
}

// 인덱스 HTML 페이지
const char index_html[] PROGMEM = R"rawliteral(
<!DOCTYPE HTML>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" 
    href="https://use.fontawesome.com/releases/v5.7.2/css/all.css" 
    integrity=
    "sha384-fnmOCqbTlWIlj8LyTjo7mOUStjsKC4pOpQbqyi7RrhN7udi9RwhKkMHpvLbHG9Sr" 
    crossorigin="anonymous">
  <style>
    html {
      font-family: Arial;
      display: inline-block;
      margin: 0px auto;
      text-align: center;
    }
    h2 { font-size: 3.0rem; }
    p { font-size: 3.0rem; }
    .units { font-size: 1.2rem; }
    .dht-labels {
      font-size: 1.5rem;
      vertical-align: middle;
      padding-bottom: 15px;
    }
  </style>
</head>
<body>
  <h2>ESP32 DHT Server</h2>
  <p>
    <i class="fas fa-thermometer-half" style="color:#059e8a;"></i>
    <span class="dht-labels">온도</span>
    <span id="temperature">%TEMPERATURE%</span>
    <sup class="units">&deg;C</sup>
  </p>
  <p>
    <i class="fas fa-tint" style="color:#00add6;"></i>
    <span class="dht-labels">습도</span>
    <span id="humidity">%HUMIDITY%</span>
    <sup class="units">&percnt;</sup>
  </p>
</body>
<script>
setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/temperature" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 온도 값을 업데이트합니다.
      document.getElementById("temperature").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/temperature", true);
  xhttp.send();
}, 2000); // 2초 간격으로 업데이트합니다.

setInterval(function() {
  // XMLHttpRequest 객체를 사용하여 "/humidity" 엔드포인트로 GET 요청을 전송
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      // 요청이 완료되고 성공적인 응답을 받았을 때, 습도 값을 업데이트합니다.
      document.getElementById("humidity").innerHTML = this.responseText;
    }
  };
  xhttp.open("GET", "/humidity", true);
  xhttp.send();
}, 2000); //2초 간격으로 업데이트합니다.
</script>
</html>
)rawliteral";

// 플레이스홀더를 DHT 값으로 대체하는 함수
String processor(const String& var){
  if(var == "TEMPERATURE"){
    return readDHTTemperature();
  }
  else if(var == "HUMIDITY"){
    return readDHTHumidity();
  }
    return String();
}

void setup(){
  // 디버깅용 시리얼 포트 설정
  Serial.begin(115200);

  dht.begin();

  // Wi-Fi 연결
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Wi-Fi에 연결 중...");
}

// ESP32 로컬 IP 주소 출력
Serial.println(WiFi.localIP());

// 루트(/) 웹 페이지 라우팅
server.on("/", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/html", index_html, processor);
});

// "/temperature" 엔드포인트에 대한 GET 요청 처리
server.on("/temperature", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTTemperature().c_str());
});

// "/humidity" 엔드포인트에 대한 GET 요청 처리
server.on("/humidity", HTTP_GET, [](AsyncWebServerRequest *request){
  request->send_P(200, "text/plain", readDHTHumidity().c_str());
});

// 서버 시작
server.begin();
}

void loop(){
}
```

11. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

12. <출력> 탭 옆에 있는 <시리얼 모니터> 탭을 클릭하세요.

13. ESP32가 Wi-Fi에 연결됬다면, IP 주소가 표시됩니다.

14. 웹브라우저에 해당 IP 주소를 입력하면, ESP32 웹서버에 접속됩니다.

　　현재 온도와 습도가 웹서버에 표시됩니다.

![image](https://github.com/IcsFood/KMJ_SmartDevice/assets/164013272/12d33ccd-a37e-43b7-9720-d116e0a66fa7)

# ★ 7주차 후기

ECP32 보드에 연결된 센서를 웹서버를 통해 제어하는 프로그램을 업로드했다.

스마트디바이스의 센서를 웹서버를 사용하여 제어하는 과정이 신기했던 것 같다.

스마트디바이스의 센서를 사용해 다양하게 활용할 수 있을 것 같다.