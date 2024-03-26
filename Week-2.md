# 2주차 : ESP32 개발환경 설정하기

> #### 2024/03/13

***

## ⑴ Arduino IDE 다운로드 및 설치

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_001.webp"/>

1. 웹 브라우저에서
www.arduino.cc 
 으로 접속합니다.

2. 상단의 [Software] 탭을 클릭하세요.

3. 자신의 컴퓨터 OS에 맞는 다운로드 옵션을 클릭하세요.

4. [Just Download] 를 2번 클릭하세요.

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_02.webp"/>

5. 다운로드 받은 파일을 실행합니다.

6. [다음 >] 버튼을 클릭해 설치를 진행합니다. _( 광고 프로그램 없음 )_

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_11.jpg"/>

　　설치가 완료되면 [마침] 버튼을 클릭하세요.

　　Arduino IDE가 자동으로 실행됩니다.

　　방화벽 관련 팝업이 표시되면 [허용] 버튼을 클릭하시고, 드라이버 설치 팝업이 표시되면 [설치(I)] 버튼을 클릭하세요.

　

## ⑵ Ardunio IDE 에 ESP32 보드 매니저를 설정하기

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_03.webp"/>

7. {File} -> {Preferences...} 를 클릭하세요.

8. 'Language' 를 한국어 로 설정합니다.

9. 'Additional boards manager URLs' 에 아래의 URL를 입력합니다. : 

   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
 _( URL를 클릭하지 마세요. )_

10. [OK]를 클릭합니다.

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_04.webp"/>

11. 왼쪽 사이드의 보드 매니저 ( 2번째 아이콘 ) (을)를 클릭합니다.

12. "**esp32** by Espressif Systems" 를 설치합니다.

　

## ⑶ Ardunio IDE 에 ESP32 보드를 선택 하기

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_05.webp"/>

13. 상단 툴바에 있는 보드 선택 옆에 있는 아래 방향 화살표를 클릭한 후, 보드 및 포트를 선택하세요 를 클릭하세요.

14. "DOIT ESP32 DEVKIT V1" 을 선택하고, 확인 버튼을 클릭하세요.

　

## ⑷ ESP32 보드를 컴퓨터에 연결하고, 드라이버를 설치하기

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_06.webp"/>

15. 웹 브라우저에서
https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads
 으로 접속합니다.

16. 웹 사이트 아래 Software 에서 자신의 컴퓨터 OS에 맞는 드라이버를 다운로드 하세요.

　　( 드라이버 파일이 압축 파일이라면 소프트웨어를 사용해 압축을 해제해주세요. )

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_07.webp"/>

17. 키보드의 [Windows Key] + [X]를 동시에 누르고, 장치 관리자를 클릭하세요.

18. ESP32 보드를 컴퓨터에 연결하세요.

19. "CP2102 USB to UART Bridge Controller" 를 더블 클릭하세요.

20. [드라이버 업데이트(U)...]를 클릭하세요.

21. [내 컴퓨터에서 드라이버 찾아보기(R)]를 클릭하세요.

22. [찾아보기(R)]를 클릭하고 ESP32 드라이버 폴더를 선택한 후 [다음(N)] 버튼을 클릭하세요.

23. 드라이버가 설치될 때까지 기다리세요. 완료되면 [닫기(C)] 버튼을 클릭하세요.

　

## ⑸ Ardunio IDE 에 ESP32 보드의 포트를 선택하기

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_08.webp"/>

24. Arduino IDE에서 상단 툴바에 있는 보드 선택 옆에 있는 아래 방향 화살표를 클릭한 후, 보드 및 포트를 선택하세요 를 클릭하세요.

25. "DOIT ESP32 DEVKIT V1" 을 선택하고, "**(USB)**" 가 적혀 있는 Serial Port를 선택한 뒤, 확인 버튼을 클릭하세요.

　

## ⑹ Ardunio IDE 에서 Blink 예제를 ECP32에 업로드 하기

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_09.webp"/>

26. {파일} -> {예제} -> {01.Basics} -> {Blink} 를 클릭하세요.

27. 오른쪽 화살표 ( → ) 모양 업로드를 클릭하세요.

<img width="70%" src="https://github.com/IcsFood/KMJ_SmartDevice/blob/main/Week2/Week2_10.webp"/>

28. 업로드가 완료되면 ECP32 보드에 파란색 LED가 1초 간격으로 깜빡입니다.

　　( 파란색 LED는 빨간색 LED 옆에 있습니다. )

　

# ★ 2주차 후기

이번 주는 Arduino IDE를 PC에 설치하고 ECP32 보드를 PC에 세팅해 LED가 깜빡이는 프로그램을 업로드했다. 세팅하는 데에는 큰 어려움이 없었다. 

그러나 이 보고서를 작성하는 것은 ( 처음이라서 ) 힘들었다고 생각한다. 하지만 시작이 반이라는 말이 있듯이 다음 활동이 기대되는 시간이였다고 생각한다.
