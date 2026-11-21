# 🚀 월패드 시작하기 — 처음부터 따라하기

ESPHome을 처음 써 보는 분도 순서대로 따라 하면 **월패드 조명·난방 등을 Home Assistant에서 제어**할 수 있도록 만든 가이드입니다.
예시는 **코콤(Kocom) 월패드 + M5Stack Atom Lite + Atomic RS485 Base** 조합입니다.

> [!NOTE]
> 화면은 **ESPHome Device Builder 1.28 (ESPHome 2026.11)** 기준입니다. 버전에 따라 버튼 위치나 문구가 조금 다를 수 있습니다.
> **빨간 상자**가 클릭할 곳입니다.

### 전체 흐름

| 단계 | 할 일 | 걸리는 시간 |
|:--:|--|--|
| 0 | 준비물 확인 | - |
| 1 | Home Assistant에 ESPHome Device Builder 설치 | 5분 |
| 2 | Wi-Fi 정보 등록 (Secrets) | 2분 |
| 3 | 새 장치 만들기 | 2분 |
| 4 | 설정(YAML) 붙여넣기 | 3분 |
| 5 | USB로 첫 펌웨어 설치 | 5~10분 |
| 6 | 월패드에 연결 | 10분 |
| 7 | Home Assistant에 장치 추가 | 2분 |

---

## 0. 준비물

| 준비물 | 설명 |
|--|--|
| <img src="https://github.com/eigger/espcomponents/raw/master/docs/images/hardware/m5stack-atom-lite.webp" width="120"><br>**M5Stack Atom Lite** | ESP32 보드 (AtomS3 Lite도 가능) |
| <img src="https://github.com/eigger/espcomponents/raw/master/docs/images/hardware/m5stack-atomic-rs485-base.webp" width="120"><br>**Atomic RS485 Base** | 월패드 RS-485 통신선 연결용 (Tail485도 가능) |
| **USB-C 데이터 케이블** | 충전 전용 케이블은 인식되지 않습니다 |
| **Home Assistant** | 이미 설치되어 있어야 합니다 |
| **PC + Chrome 또는 Edge** | 첫 설치(USB)에 필요합니다. Safari·Firefox는 USB 설치를 지원하지 않습니다 |
| **2.4GHz Wi-Fi** | ESP32는 5GHz Wi-Fi에 연결할 수 없습니다 |

---

## 1. ESPHome Device Builder 설치

Home Assistant에서 ESPHome 장치를 만들고 설치하는 도구입니다.

1. Home Assistant에서 **설정 → 앱**(이전 버전은 **애드온**) → **스토어**로 이동
2. **ESPHome Device Builder** 검색 → **설치**
3. 설치가 끝나면 **사이드바에 표시**를 켜고 **시작**
4. 왼쪽 사이드바의 **ESPHome Builder**를 클릭하면 아래 화면이 열립니다

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/01-home.png" width="720">

> [!TIP]
> 처음 열면 환영 안내 창이 나옵니다. **New to ESPHome**(추천)을 고르고 **Continue**를 눌러 넘어가면 됩니다.

---

## 2. Wi-Fi 정보 등록 (Secrets)

Wi-Fi 이름과 비밀번호를 한 곳에 저장해 두는 단계입니다. 설정 파일에는 비밀번호 대신 `!secret wifi_password` 같은 이름만 들어갑니다.

**① 오른쪽 위 `⋮` 메뉴 → Secrets 클릭**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/02-menu-secrets.png" width="720">

**② 아래 세 항목을 만들고 Save 클릭**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/03-secrets.png" width="720">

| 이름 (왼쪽 칸) | 값 (오른쪽 칸) |
|--|--|
| `wifi_ssid` | 집 Wi-Fi 이름 (2.4GHz) |
| `wifi_password` | Wi-Fi 비밀번호 |
| `ota_password` | 아무 문자열 — 나중에 무선 업데이트할 때 쓰는 비밀번호 |

> [!IMPORTANT]
> 이름(`wifi_ssid` 등)은 **철자 그대로** 입력해야 합니다. 항목이 부족하면 **+ Add secret**으로 추가하세요.
> `{}` 버튼을 누르면 아래처럼 직접 입력할 수도 있습니다.
> ```yaml
> wifi_ssid: "MyHomeWiFi"
> wifi_password: "my-wifi-password"
> ota_password: "my-ota-password"
> ```

---

## 3. 새 장치 만들기

**① 첫 화면 오른쪽 아래 Create device 클릭**

**② Advanced set up options 펼치기 → Empty Configuration 클릭**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/04-create-empty.png" width="720">

> **Create new project**가 아니라 **Empty Configuration**을 고르세요. 설정은 다음 단계에서 붙여 넣습니다.

**③ Device name에 `ESP Kocom` 입력 → Finish setup 클릭**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/05-device-name.png" width="720">

> 아래에 표시되는 `Hostname: esp-kocom`이 네트워크에서 쓰는 장치 이름입니다. 다음 단계에서 같은 이름을 사용합니다.

---

## 4. 설정(YAML) 붙여넣기

**① 오른쪽 편집기의 기본 내용을 모두 지웁니다**

편집기를 클릭하고 `Ctrl + A`(맥은 `⌘ + A`) → `Delete`

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/06-editor-default.png" width="720">

**② 아래 내용을 복사해서 붙여 넣고 Save 클릭**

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

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/07-editor-pasted.png" width="720">

> [!NOTE]
> **이 설정이 하는 일**
> - `device_base.yaml` — Wi-Fi 연결, Home Assistant 연동, 무선 업데이트 등 공통 기능
> - `kocom/kocom.yaml` — 코콤 월패드 통신 설정과 조명·난방 등 엔티티
>
> 두 파일은 GitHub에서 자동으로 받아오므로 직접 내려받을 필요가 없습니다.

**③ 보드 선택 창이 나오면 M5Stack-ATOM 클릭**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/08-select-board.png" width="720">

> 설정의 보드(`m5stack-atom`)와 처음 만들 때의 기본 보드가 달라서 나오는 창입니다. AtomS3 Lite를 쓴다면 해당 보드를 고르세요.

### 다른 월패드나 보드를 쓴다면

| 상황 | 바꿀 곳 |
|--|--|
| 코콤이 아닌 월패드 | 마지막 줄을 해당 제조사 파일로 변경 — [월패드 구성](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EA%B5%AC%EC%84%B1) 참고 |
| AtomS3 Lite | `board: m5stack-atoms3` + UART 핀 변경 |
| Tail485 | UART 핀 변경 |

UART 핀은 [보드별 UART 핀 표](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md#하드웨어와-uart-핀)를 보고 아래처럼 맨 끝에 추가합니다. (예: AtomS3 Lite + Atomic RS485 Base)

```yaml
uart:
  rx_pin: GPIO5
  tx_pin: GPIO6
```

---

## 5. USB로 첫 펌웨어 설치

처음 한 번은 반드시 USB로 설치해야 합니다. 이후에는 무선으로 업데이트할 수 있습니다.

**① Atom Lite를 USB-C 케이블로 PC에 연결**

**② 편집기 아래 Install 클릭**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/09-install-button.png" width="720">

**③ Plug into this computer 클릭 → 팝업에서 USB 포트 선택 → 연결**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/10-install-usb.png" width="720">

펌웨어를 빌드(컴파일)한 뒤 자동으로 설치합니다. **처음 빌드는 5~10분** 정도 걸리니 창을 닫지 말고 기다리세요.

> [!TIP]
> **USB 포트가 안 보이거나 설치가 실패하면**
> 1. 충전 전용이 아닌 **데이터 케이블**인지 확인하고, 다른 USB 포트에도 꽂아 봅니다.
> 2. 그래도 안 되면 **Advanced options → Download firmware binary**로 펌웨어 파일을 받습니다. (형식을 고르라고 하면 **Factory format**)
>
>    <img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/11-install-download.png" width="600">
>
> 3. Chrome/Edge에서 [ESPHome Web](https://web.esphome.io/) 접속 → **Connect** → USB 포트 선택 → **Install** → 받은 파일 선택

---

## 6. 월패드에 연결

> [!CAUTION]
> **작업 전 월패드 전원을 차단하세요.** 12V와 GND를 반대로 연결하면 보드가 손상될 수 있습니다.

1. Atom Lite를 Atomic RS485 Base에 꽂습니다.
2. 월패드 뒤쪽 단자에서 RS-485 통신선과 12V 전원선을 찾아 아래처럼 연결합니다.

| 월패드 단자 | RS485 Base 단자 | 설명 |
|--|--|--|
| RS485 A (+) | A | 통신선 + |
| RS485 B (-) | B | 통신선 - |
| 12V | 12V | 전원 입력 |
| GND | GND | 그라운드 |

3. 월패드 전원을 켜면 Atom Lite도 함께 켜지고 Wi-Fi에 연결됩니다.

> 단자 위치는 월패드 모델마다 다릅니다. 제조사별 정보는 [월패드 구성](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EA%B5%AC%EC%84%B1)을 참고하세요.

---

## 7. Home Assistant에 장치 추가

장치가 Wi-Fi에 연결되면 Device Builder 첫 화면에 **Online**으로 표시됩니다.

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/12-home-device.png" width="720">

1. Home Assistant **설정 → 기기 및 서비스**로 이동
2. **발견됨**에 나온 **ESP Kocom**의 **추가**(또는 **구성**) 클릭 → **제출**
3. 영역(방)을 지정하고 **완료**

이제 **ESP Kocom** 기기 안에 조명·난방 등의 엔티티가 만들어지고, 대시보드에서 제어할 수 있습니다. 🎉

> [!TIP]
> **발견됨에 나오지 않으면** **통합구성요소 추가 → ESPHome**을 고르고 호스트에 `esp-kocom.local`(또는 장치 IP)을 입력하세요.

---

## 문제 해결

| 증상 | 확인할 것 |
|--|--|
| Device Builder에서 계속 **Offline** | Secrets의 Wi-Fi 이름·비밀번호 철자, 2.4GHz 여부 |
| 빌드 중 `secret` 관련 오류 | Secrets에 `wifi_ssid`, `wifi_password`, `ota_password` 세 항목이 모두 있는지 |
| 엔티티는 생겼는데 제어가 안 됨 | 결선(A/B 반대 여부), 월패드 모델과 YAML이 맞는지 |
| 월패드 상태가 반영되지 않음 | 장치 카드의 **로그** 아이콘으로 패킷이 들어오는지 확인 |

로그에 패킷이 보이지 않거나 우리 집 월패드와 패킷이 다르면 [월패드 패킷 로그](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%ED%8C%A8%ED%82%B7-%EB%A1%9C%EA%B7%B8)로 패킷을 모아 분석할 수 있습니다.

## 다음 단계

- **설정을 고친 뒤 반영**: 장치 카드의 **Edit** → 수정 → **Save** → **Install** → **On the network**(무선 설치)
- **조명 개수·방 구성 변경**: `files:`에서 `kocom.yaml` 줄을 지우고, [kocom.yaml](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/kocom/kocom.yaml) 내용을 복사해 편집기 맨 아래에 붙여 넣은 뒤 필요한 부분만 수정하세요.

---

질문은 언제든 환영합니다 😊 [질문하기 (New Discussion)](https://github.com/eigger/espcomponents/discussions/new?category=q-a)
