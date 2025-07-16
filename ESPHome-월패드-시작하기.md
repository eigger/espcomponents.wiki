# 🚀 ESPHome 기반 월패드 설치 및 Home Assistant 연동 튜토리얼

## 🔹 개요  
Atom RS485 (ESP32 기반) 월패드를 ESPHome과 Home Assistant에 연동하는 초보자용 단계별 가이드입니다.
> [!NOTE]
> HW 구성은 [Atom RS485](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md) 사용 <br>
> 예제 Kocom(코콤)이나 원하는 월패드 [구성](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EA%B5%AC%EC%84%B1)으로 변경해서 사용



## 1. SECRETS 설정
> ESPHome 환경변수를 저장하는 파일입니다.

|순서|설명|
|--|--|
|1. ESPHome 대시보드에서 **SECRETS** 클릭|<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/1-1.png">|
|2. 아래 예시처럼 본인 환경에 맞게 작성|<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/1-2.png">|

```yaml
wifi_ssid: "사용중인 와이파이 이름"
wifi_password: "와이파이 비밀번호"
ota_password: "OTA 업데이트 비밀번호"
```
> ota_password: OTA(wifi)로 펌웨어를 전송할 때 인증을 거치기 위한 비밀번호입니다. <br>
> 비밀번호로 사용할 문자를 지정합니다.
## 2. NEW DEVICE 생성  

|순서|설명|
|--|--|
|1. **NEW DEVICE** → **CONTINUE** 클릭 |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-1.png">|
|2. 장치 이름 입력 (예: `esp-kocom`) → **NEXT** 클릭 |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-2.png">|
|3. **ESP32** 보드 선택  |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-3.png">|
|4. **SKIP** 선택  |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-4.png">|


## 3. yaml 수정 

|순서|설명|
|--|--|
|1. esp-kocom EDIT 클릭 |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/3-1.png">|
|2. 내용 전부 삭제후 아래 항목 붙여넣기 |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/3-2.png">|

- esp-kocom 이외에 이름을 변경했으면 동일하게 수정
- packages/wallpad/kocom/kocom.yaml 을 월패드에 맞게 수정
  - ex) packages/wallpad/commax/commax.yaml commax 추가시
- 485Tail 혹은 AtomS3 사용시 추가로 uart pin 재정의 추가 [(참조)](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md)

```yaml
substitutions:
  name: "esp-kocom"
  friendly_name: "ESP Kocom"

esp32:
  board: m5stack-atom
  #board: m5stack-atoms3 #s3 사용시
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
> [!NOTE]
> 위의 yaml package는 github에 올려진 yaml을 그대로 ESPhome에 등록 하는 과정으로 <br>
> 필요에 따라 yaml 내용을 직접 수정 하려면 package로 yaml을 등록 하지 않고 github의 yaml 내용을 그대로 복사해서 ESPhome에 붙여 넣기 하여 사용 가능 <br>
> ex) kocom.yaml을 수정 하려면 - packages/wallpad/kocom/kocom.yaml을 지우고 [링크](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/kocom/kocom.yaml) 내용을 그대로 ESPHome에 붙여 넣기 하여 사용

- 코드 수정시 ESPHome yaml에서 직접 추가 및 수정
>```yaml
>substitutions:
>  name: "esp-kocom"
>  friendly_name: "ESP Kocom"
>
>esp32:
>  board: m5stack-atom
>  framework:
>    type: arduino
>
>packages:
>  remote:
>    refresh: always
>    url: https://github.com/eigger/espcomponents/
>    files:
>      - packages/device_base.yaml
>      - packages/esp32.yaml
>      #- packages/wallpad/kocom/kocom.yaml
>
>uart:
>  baud_rate: 9600
>  data_bits: 8
>  parity: NONE
>  stop_bits: 1
>  rx_pin: GPIO22
>  tx_pin: GPIO19
>
>external_components:
>  - source: github://eigger/espcomponents@latest
>    components: [ uartex ]
>    refresh: always  
>
>uartex:
>  rx_timeout: 10ms
>  tx_delay: 50ms
>  tx_timeout: 500ms
>  tx_retry_cnt: 3
>
>  rx_header: [0xAA, 0x55]
>  rx_footer: [0x0D, 0x0D]
>  tx_header: [0xAA, 0x55]
>  tx_footer: [0x0D, 0x0D]
>
>  rx_checksum: add_no_header
>  tx_checksum: add_no_header
>
>  version:
>    disabled: False
>  error:
>    disabled: False
>  log:
>    disabled: False
>
>light:
>  #Room0
>  - platform: uartex
>    name: "Room 0 Light 1"
>    id: room_0_light_1
>    state: 
>      data: [0x30, 0xd0, 0x00, 0x0e, 0x00]
>      mask: [0xff, 0xf0, 0xff, 0xff, 0xff]
>    state_on:
>      offset: 8
>      data: [0xff]
>    state_off:
>      offset: 8
>      data: [0x00]
>    command_on: !lambda |-
>      uint8_t light2 = id(room_0_light_2).current_values.is_on() ? 0xff : 0x00;
>      return {{0x30, 0xbc, 0x00, 0x0e, 0x00, 0x01, 0x00, 0x00, 0xff, light2, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00}, {0x30, 0xdc}};
>    command_off: !lambda |-
>      uint8_t light2 = id(room_0_light_2).current_values.is_on() ? 0xff : 0x00;
>      return {{0x30, 0xbc, 0x00, 0x0e, 0x00, 0x01, 0x00, 0x00, 0x00, light2, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00}, {0x30, 0xdc}};
>    #command_state: [0x30, 0xbc, 0x00, 0x0e, 0x00, 0x01, 0x00, 0x3a, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00]
>    #update_interval: 300s
>.... 필요시 추가 및 삭제
>```


## 4. 펌웨어 설치  
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/4-1.png" width="50%">

### 4.1 첫 설치 (USB 연결, 크롬 브라우저)  

- Atom RS485(ESP32)를 PC/노트북 USB 포트에 연결  
- ESPHome 대시보드 → **Install** → **Plug into this computer** 클릭  

> [!TIP]
> ⚠️ 설치 실패 시 <br>
> - **Install** → **Manual Download** → **Factory format** `.bin` 파일 다운로드 <br>
> - [ESPHome 웹](https://web.esphome.io/) 접속 → Connect → Install → `.bin` 파일 선택 후 설치  

### 4.2 OTA 업데이트 (무선)  

- ESP가 와이파이에 연결된 상태에서  
- ESPHome 대시보드 → **Install** → **Wirelessly** 클릭  


## 5. 월패드 하드웨어 결선  

| 월패드 핀 | 연결 대상     | 설명           |
|-----------|--------------|----------------|
| RS485A (+) | RS485 A (통신선) | RS485 신호 +선 |
| RS485B (-) | RS485 B (통신선) | RS485 신호 -선 |
| 12V        | DC 전원        | 12V 전원 입력  |
| GND        | 접지           | 그라운드      |

> [!CAUTION]
> 결선 시 신호선과 전원선 연결을 꼭 확인하세요. <br>
> 전원선 GND <-> 12V 역결선 시 보드 손상 가능

## 6. Home Assistant 장치 추가  

1. Home Assistant 메인 화면 → **설정** → **장치 및 서비스**  
2. 우측 하단 **장치 추가** 클릭  
3. 검색창에 `esp-kocom` (또는 장치 이름) 입력  
4. 검색된 장치 선택 후 연결  
5. 센서, 버튼 등 엔티티 자동 생성  
6. Lovelace 대시보드에 카드 추가해 상태 확인 및 제어 가능 

## 부가 정보 및 팁  
> [!TIP]
> **ESPHome 로그 확인**: ESPHome 대시보드 → `LOGS` 메뉴  <br>
> **YAML 수정 후 펌웨어 업데이트**: `SAVE` → `INSTALL` → `Wirelessly` → OTA 자동 업데이트  <br>
> **다른 월패드 모델 적용 가능**: 예) `packages/wallpad/commax/commax.yaml`  

---

## 마무리  

월패드를 ESPHome과 Home Assistant에 쉽게 연결해 스마트홈 통합 시작!  
질문 언제든 환영합니다 😊  
[질문하기 (New Discussion)](https://github.com/eigger/espcomponents/discussions/new?category=q-a)

---
