> 초보자용 따라하기 단계로 ESPHome이 설치 되어 있다고 가정 <br>
> HW 구성은 [Atom RS485](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md) 사용 <br>
> 예제 Kocom(코콤)이나 원하는 월패드 [구성](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EA%B5%AC%EC%84%B1)으로 변경해서 사용



# 1. SECRETS 클릭
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/1-1.png" width="50%">
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/1-2.png" width="50%">

자신에 맞게 설정
```
wifi_ssid: "wifi ssid"
wifi_password: "wifi password"
ota_password: "ota password"
```

# 2. NEW DEVICE 클릭
  * :white_check_mark:CONTINUE 클릭
  * 이름 추가 : esp-kocom (원하는 이름으로 변경 가능)
  * :white_check_mark:NEXT 클릭
  * :white_check_mark:ESP32 클릭
  * :white_check_mark:SKIP 클릭
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-1.png" width="50%">
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-2.png" width="50%">
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-3.png" width="50%">


# 3. yaml 수정 
  * esp-kocom :white_check_mark:EDIT 클릭
  * 내용 전부 삭제후 아래 항목 붙여넣기
  * esp-kocom 이외에 이름을 변경했으면 동일하게 수정
  * packages/wallpad/kocom/kocom.yaml 을 월패드에 맞게 수정
  ```
  substitutions:
    name: "esp-kocom"
    friendly_name: "ESP Kocom"

  esp32:
    board: m5stack-atom
    framework:
      type: arduino

  packages:
    remote:
      refresh: always
      url: https://github.com/eigger/espcomponents/
      files:
        - packages/device_base.yaml
        - packages/esp32.yaml
        - packages/wallpad/kocom/kocom.yaml
  ```
- 추가 설명
    - 위의 yaml package는 github에 올려진 yaml을 그대로 ESPhome에 등록 하는 과정으로
    - 필요에 따라 yaml 내용을 직접 수정 하려면 package로 yaml을 등록 하지 않고 github의 yaml 내용을 그대로 복사해서 ESPhome에 붙여 넣기 하여 사용 가능
    - ex) kocom.yaml을 수정 하려면 - packages/wallpad/kocom/kocom.yaml을 지우고 [링크](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/kocom/kocom.yaml) 내용을 그대로 ESPHome에 붙여 넣기 하여 사용
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/3-1.png" width="50%">
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/3-2.png" width="50%">


# 4. Firmware 설치
  * 처음 설치 (크롬 브라우저)
    * PC or 노트북에 USB로 Atom(ESP32) 연결
    * Install - :white_check_mark:Plug into this computer 클릭
      > Plug into this computer로 설치가 안될 경우 <br>
      > Install - Manual Download - Factory format으로 *.bin 파일 다운로드 <br>
      > https://web.esphome.io/ - Connenct - Install - 다운로드 한 bin 파일 선택 - Install <br>
  * Update
    * Install - :white_check_mark:Wirelessly 클릭
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/4-1.png" width="50%">

# 5. 월패드 결선
  * RS485A(+) -> A
  * RS485B(-) -> B
  * 12V -> DC
  * GND -> GND

# 6. HomeAssistant에서 ESP Kocom 장치 추가
