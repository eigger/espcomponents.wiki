# 🚀 ESPHome 기반 ESP 월패드 설치 및 Home Assistant 연동 튜토리얼

## 🔹 개요  
Atom RS485 (ESP32 기반) 월패드를 ESPHome과 Home Assistant에 연동하는 초보자용 단계별 가이드입니다.

> HW 구성은 [Atom RS485](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md) 사용 <br>
> 예제 Kocom(코콤)이나 원하는 월패드 [구성](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EA%B5%AC%EC%84%B1)으로 변경해서 사용



## 1. SECRETS 설정  
> ESPHome 환경변수를 저장하는 파일입니다.

1. ESPHome 대시보드에서 **SECRETS** 클릭  
2. 아래 예시처럼 본인 환경에 맞게 작성  

```yaml
wifi_ssid: "사용중인 와이파이 이름"
wifi_password: "와이파이 비밀번호"
ota_password: "OTA 업데이트 비밀번호"
```
|순서|설명|
|--|--|
|1. ESPHome 대시보드에서 **SECRETS** 클릭|<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/1-1.png">|
|2. 아래 예시처럼 본인 환경에 맞게 작성|<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/1-2.png">|

## 2. NEW DEVICE 생성  

- **NEW DEVICE** → **CONTINUE** 클릭  
- 장치 이름 입력 (예: `esp-kocom`)  
- **NEXT** 클릭  
- **ESP32** 보드 선택  
- **SKIP** 클릭  

|순서|설명|
|--|--|
|1. **NEW DEVICE** → **CONTINUE** 클릭 |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-1.png">|
|2. 장치 이름 입력 (예: `esp-kocom`) → **NEXT** 클릭 |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-2.png">|
|3. **ESP32** 보드 선택  |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/2-3.png">|


## 3. yaml 수정 
- esp-kocom EDIT 클릭
- 내용 전부 삭제후 아래 항목 붙여넣기
- esp-kocom 이외에 이름을 변경했으면 동일하게 수정
- packages/wallpad/kocom/kocom.yaml 을 월패드에 맞게 수정
  - ex) packages/wallpad/commax/commax.yaml commax 추가시
- 485Tail 혹은 AtomS3 사용시 추가로 uart pin 재정의 추가 [(참조)](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md)

|순서|설명|
|--|--|
|1. esp-kocom EDIT 클릭 |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/3-1.png">|
|2. 내용 전부 삭제후 아래 항목 붙여넣기 |<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/3-2.png">|
  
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

## 4. 펌웨어 설치  
<img src="https://github.com/eigger/espcomponents/raw/master/documents/wallpad/4-1.png" width="50%">

### 4.1 첫 설치 (USB 연결, 크롬 브라우저)  

- Atom RS485(ESP32)를 PC/노트북 USB 포트에 연결  
- ESPHome 대시보드 → **Install** → **Plug into this computer** 클릭  

> ⚠️ 설치 실패 시  
> - **Install** → **Manual Download** → **Factory format** `.bin` 파일 다운로드  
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

> ⚠️ 결선 시 신호선과 전원선 연결을 꼭 확인하세요.

## 6. Home Assistant 장치 추가  

1. Home Assistant 메인 화면 → **설정** → **장치 및 서비스**  
2. 우측 하단 **장치 추가** 클릭  
3. 검색창에 `esp-kocom` (또는 장치 이름) 입력  
4. 검색된 장치 선택 후 연결  
5. 센서, 버튼 등 엔티티 자동 생성  
6. Lovelace 대시보드에 카드 추가해 상태 확인 및 제어 가능 

## 부가 정보 및 팁  

- **ESPHome 로그 확인**: ESPHome 대시보드 → `LOGS` 메뉴  
- **YAML 수정 후 펌웨어 업데이트**: `SAVE` → `UPLOAD` → OTA 자동 업데이트  
- **다른 월패드 모델 적용 가능**: 예) `packages/wallpad/commax/commax.yaml`  

---

## 마무리  

ESP Kocom 월패드를 ESPHome과 Home Assistant에 쉽게 연결해 스마트홈 통합 시작!  
질문 언제든 환영합니다 😊  
[질문하기 (New Discussion)](https://github.com/eigger/espcomponents/discussions/new?category=q-a)

---
