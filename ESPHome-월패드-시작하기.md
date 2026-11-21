# 🚀 ESPHome 월패드 시작하기

Atom RS485(ESP32) 보드로 월패드를 ESPHome과 Home Assistant에 연동하는 초보자용 단계별 가이드입니다.

> [!NOTE]
> 하드웨어 구성과 제조사별 패키지는 [월패드 패키지 README](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md)를 참고하세요. <br>
> 아래 예시는 코콤(Kocom) 범용 구성입니다. 다른 월패드는 [월패드 구성](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EA%B5%AC%EC%84%B1)을 참고해 바꿔 사용하세요.

## 1. SECRETS 설정

ESPHome에서 공통으로 쓰는 비밀 값을 저장하는 파일입니다.

|순서|화면|
|--|--|
|1. ESPHome 대시보드에서 **SECRETS** 클릭|<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/1-1.png">|
|2. 아래 예시처럼 본인 환경에 맞게 작성|<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/1-2.png">|

```yaml
wifi_ssid: "사용중인 와이파이 이름"
wifi_password: "와이파이 비밀번호"
ota_password: "OTA 업데이트 비밀번호"
```

> `ota_password`는 무선(OTA)으로 펌웨어를 올릴 때 인증에 쓰는 비밀번호입니다. 원하는 문자열을 정하면 됩니다.

## 2. NEW DEVICE 생성

|순서|화면|
|--|--|
|1. **NEW DEVICE** → **CONTINUE** 클릭|<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/2-1.png">|
|2. 장치 이름 입력 (예: `esp-kocom`) → **NEXT** 클릭|<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/2-2.png">|
|3. **ESP32** 보드 선택|<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/2-3.png">|
|4. **SKIP** 선택|<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/2-4.png">|

## 3. YAML 작성

|순서|화면|
|--|--|
|1. `esp-kocom`의 **EDIT** 클릭|<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/3-1.png">|
|2. 내용을 모두 지우고 아래 YAML 붙여넣기|<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/3-2.png">|

```yaml
substitutions:
  name: "esp-kocom"
  friendly_name: "ESP Kocom"

esp32:
  board: m5stack-atom          # AtomS3 Lite 사용 시: m5stack-atoms3
  framework:
    type: esp-idf

packages:
  remote:
    url: https://github.com/eigger/espcomponents
    ref: master
    files:
      - packages/device_base.yaml
      - packages/wallpad/kocom/kocom.yaml
```

- 2단계에서 다른 이름을 썼다면 `name`도 같게 바꾸세요.
- 다른 제조사는 마지막 줄을 해당 패키지로 바꿉니다. 예) `packages/wallpad/commax/commax.yaml`
- Tail485 또는 AtomS3를 쓰면 `uart:` 핀을 덮어써야 합니다. [보드별 UART 핀](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md#하드웨어와-uart-핀)을 참고하세요.

> [!TIP]
> **패키지 내용을 직접 고치고 싶다면** <br>
> 위 방식은 GitHub에 있는 YAML을 그대로 가져옵니다. 조명·방 구성 등을 바꾸려면 `files:`에서 `kocom.yaml` 줄을 지우고,
> [kocom.yaml](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/kocom/kocom.yaml) 내용을 복사해 ESPHome YAML 아래에 붙여 넣은 뒤 필요한 부분만 수정하세요.

## 4. 펌웨어 설치

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/4-1.png" width="50%">

### 4.1 첫 설치 (USB 연결, 크롬 브라우저)

- Atom RS485(ESP32)를 PC USB 포트에 연결
- ESPHome 대시보드 → **Install** → **Plug into this computer** 클릭

> [!TIP]
> **설치가 실패하면** <br>
> **Install** → **Manual Download** → **Factory format** `.bin` 파일을 받은 뒤,
> [ESPHome Web](https://web.esphome.io/) → **Connect** → **Install**에서 `.bin` 파일을 선택해 설치하세요.

### 4.2 OTA 업데이트 (무선)

ESP가 와이파이에 연결된 상태에서 ESPHome 대시보드 → **Install** → **Wirelessly** 클릭

## 5. 월패드 결선

| 월패드 단자 | 연결 대상 | 설명 |
|--|--|--|
| RS485 A (+) | RS485 A | 통신선 + |
| RS485 B (-) | RS485 B | 통신선 - |
| 12V | DC 전원 | 12V 전원 입력 |
| GND | 접지 | 그라운드 |

> [!CAUTION]
> 결선 전에 신호선과 전원선을 꼭 확인하세요. 12V와 GND를 반대로 연결하면 보드가 손상될 수 있습니다.

## 6. Home Assistant 장치 추가

1. **설정** → **기기 및 서비스**
2. 우측 하단 **통합구성요소 추가** 클릭 후 **ESPHome** 선택 (자동 발견된 경우 **구성** 클릭)
3. 장치 이름(`esp-kocom`) 또는 IP 입력 후 연결
4. 엔티티가 자동으로 생성되면 대시보드에 카드를 추가해 상태 확인·제어

## 팁

> [!TIP]
> - **로그 확인**: ESPHome 대시보드 → **LOGS** <br>
> - **YAML 수정 후 반영**: **SAVE** → **INSTALL** → **Wirelessly** <br>
> - **패킷 분석**: [월패드 패킷 로그](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%ED%8C%A8%ED%82%B7-%EB%A1%9C%EA%B7%B8)

---

질문은 언제든 환영합니다 😊 [질문하기 (New Discussion)](https://github.com/eigger/espcomponents/discussions/new?category=q-a)
