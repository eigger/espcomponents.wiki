# 🚀 월패드 시작하기 — 처음부터 따라하기

ESPHome을 처음 써 보는 분도 순서대로 따라 하면 **월패드 조명·난방 등을 Home Assistant에서 제어**할 수 있도록 만든 가이드입니다.
예시는 **코콤(Kocom) 월패드**이며, 보드와 RS-485 모듈은 아래 [0단계](#0-준비물)에서 고른 조합에 맞춰 진행합니다.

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

### 보드 1개 + RS-485 모듈 1개

| 보드 (둘 중 하나) | RS-485 모듈 (둘 중 하나) |
|:--:|:--:|
| <img src="https://github.com/eigger/espcomponents/raw/master/docs/images/hardware/m5stack-atom-lite.webp" width="120"><br>**M5Stack Atom Lite** | <img src="https://github.com/eigger/espcomponents/raw/master/docs/images/hardware/m5stack-tail485.webp" width="120"><br>**Tail485** — 저렴하고 얇아서 월패드 뒤 좁은 공간에 좋음 |
| <img src="https://github.com/eigger/espcomponents/raw/master/docs/images/hardware/m5stack-atoms3-lite.webp" width="120"><br>**M5Stack AtomS3 Lite** | <img src="https://github.com/eigger/espcomponents/raw/master/docs/images/hardware/m5stack-atomic-rs485-base.webp" width="120"><br>**Atomic RS485 Base** — Atom을 위에 꽂는 받침 형태 |

**내 조합을 기억해 두세요.** 4단계에서 조합에 맞는 YAML을 고릅니다.

| 조합 | 보드 | RS-485 모듈 |
|:--:|--|--|
| **1** | Atom Lite | Tail485 |
| **2** | Atom Lite | Atomic RS485 Base |
| **3** | AtomS3 Lite | Tail485 |
| **4** | AtomS3 Lite | Atomic RS485 Base |

### 그 밖에 필요한 것

| 준비물 | 설명 |
|--|--|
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

**② 내 조합의 YAML을 펼쳐서 통째로 복사 → 붙여 넣기 → Save 클릭**

<details open>
<summary><b>조합 1 — Atom Lite + Tail485</b></summary>

```yaml
substitutions:
  name: "esp-kocom"
  friendly_name: "ESP Kocom"

esp32:
  board: m5stack-atom
  framework:
    type: esp-idf

packages:
  remote:
    url: https://github.com/eigger/espcomponents
    ref: master
    files:
      - packages/device_base.yaml
      - packages/wallpad/kocom/kocom.yaml

uart:                           # RS-485 모듈 연결 핀
  rx_pin: GPIO32
  tx_pin: GPIO26
```

</details>

<details>
<summary><b>조합 2 — Atom Lite + Atomic RS485 Base</b></summary>

```yaml
substitutions:
  name: "esp-kocom"
  friendly_name: "ESP Kocom"

esp32:
  board: m5stack-atom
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

</details>

<details>
<summary><b>조합 3 — AtomS3 Lite + Tail485</b></summary>

```yaml
substitutions:
  name: "esp-kocom"
  friendly_name: "ESP Kocom"

esp32:
  board: m5stack-atoms3
  framework:
    type: esp-idf

packages:
  remote:
    url: https://github.com/eigger/espcomponents
    ref: master
    files:
      - packages/device_base.yaml
      - packages/wallpad/kocom/kocom.yaml

uart:                           # RS-485 모듈 연결 핀
  rx_pin: GPIO1
  tx_pin: GPIO2
```

</details>

<details>
<summary><b>조합 4 — AtomS3 Lite + Atomic RS485 Base</b></summary>

```yaml
substitutions:
  name: "esp-kocom"
  friendly_name: "ESP Kocom"

esp32:
  board: m5stack-atoms3
  framework:
    type: esp-idf

packages:
  remote:
    url: https://github.com/eigger/espcomponents
    ref: master
    files:
      - packages/device_base.yaml
      - packages/wallpad/kocom/kocom.yaml

uart:                           # RS-485 모듈 연결 핀
  rx_pin: GPIO5
  tx_pin: GPIO6
```

</details>

> 조합마다 다른 곳은 `board:` 한 줄과 맨 아래 `uart:` 핀뿐입니다. **내 조합 것 하나만** 붙여 넣으세요.

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/07-editor-pasted.png" width="720">

<sub>화면은 조합 2 예시입니다. 조합 1·3·4는 맨 아래에 `uart:`가 더 있습니다.</sub>

> [!NOTE]
> **이 설정이 하는 일**
> - `device_base.yaml` — Wi-Fi 연결, Home Assistant 연동, 무선 업데이트 등 공통 기능
> - `kocom/kocom.yaml` — 코콤 월패드 통신 설정과 조명·난방 등 엔티티
>
> 두 파일은 GitHub에서 자동으로 받아오므로 직접 내려받을 필요가 없습니다.
> 코콤이 아닌 월패드는 마지막 줄만 바꾸면 됩니다 — [월패드 응용하기](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EC%9D%91%EC%9A%A9%ED%95%98%EA%B8%B0#2-다른-월패드-적용하기)

**③ 보드 선택 창이 나오면 내 보드를 클릭**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/08-select-board.png" width="720">

| 보드 | 고를 항목 |
|--|--|
| Atom Lite (조합 1·2) | **M5Stack-ATOM** |
| AtomS3 Lite (조합 3·4) | `m5stack-atoms3`와 같은 이름의 항목 (예: **M5Stack-ATOMS3**) |

> 붙여 넣은 설정의 보드와 장치를 처음 만들 때의 기본 보드가 달라서 나오는 창입니다.

---

## 5. USB로 첫 펌웨어 설치

처음 한 번은 반드시 USB로 설치해야 합니다. 이후에는 무선으로 업데이트할 수 있습니다.

**① Atom 보드를 USB-C 케이블로 PC에 연결** (RS-485 모듈은 아직 연결하지 않아도 됩니다)

**② 편집기 아래 Install 클릭**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/09-install-button.png" width="720">

**③ Plug into this computer 클릭 → 팝업에서 USB 포트 선택 → 연결**

<img src="https://github.com/eigger/espcomponents/raw/master/docs/images/packages/wallpad/getting-started/10-install-usb.png" width="720">

펌웨어를 빌드(컴파일)한 뒤 자동으로 설치합니다. **처음 빌드는 5~10분** 정도 걸리니 창을 닫지 말고 기다리세요.

> [!NOTE]
> **설치 후 보드의 LED가 꺼지는 것은 정상입니다.** 이 설정은 LED를 사용하지 않기 때문입니다. 장치가 켜져 있는지는 Device Builder의 **Online** 표시로 확인하세요. LED를 켜 두고 싶다면 [LED가 꺼져요](#led가-꺼져요)를 참고하세요.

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

1. Atom과 RS-485 모듈을 연결합니다.
   - **Tail485**: Atom 아래쪽 **Grove 단자**에 Tail485를 연결합니다.
   - **Atomic RS485 Base**: Atom을 Base 위에 꽂습니다.
2. 월패드 뒤쪽 단자에서 RS-485 통신선과 12V 전원선을 찾아 **모듈의 나사 단자**에 아래처럼 연결합니다.

| 월패드 단자 | 모듈 단자 | 설명 |
|--|--|--|
| RS485 A (+) | A | 통신선 + |
| RS485 B (-) | B | 통신선 - |
| 12V | 12V | 전원 입력 |
| GND | GND | 그라운드 |

3. 월패드 전원을 켜면 Atom도 함께 켜지고 Wi-Fi에 연결됩니다. (LED는 꺼져 있는 것이 정상입니다 — [LED가 꺼져요](#led가-꺼져요))

> - 월패드 단자 위치는 모델마다 다릅니다. 제조사별 정보는 [월패드 구성](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EA%B5%AC%EC%84%B1)을 참고하세요.
> - 모듈 단자의 표기(예: `A`/`B`, `12V`/`VIN`)는 제품마다 조금 다를 수 있으니 모듈에 인쇄된 표시를 확인하세요.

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
| 설치 후 **보드 LED가 꺼짐** | 정상입니다. 아래 [LED가 꺼져요](#led가-꺼져요) 참고 |
| Device Builder에서 계속 **Offline** | Secrets의 Wi-Fi 이름·비밀번호 철자, 2.4GHz 여부 |
| 빌드 중 `secret` 관련 오류 | Secrets에 `wifi_ssid`, `wifi_password`, `ota_password` 세 항목이 모두 있는지 |
| 엔티티는 생겼는데 제어가 안 됨 | 결선(A/B 반대 여부), 4단계에서 **내 조합(1~4)의 YAML**을 썼는지, 월패드 모델과 YAML이 맞는지 |
| 월패드 상태가 반영되지 않음 | 장치 카드의 **로그** 아이콘으로 패킷이 들어오는지 확인 |

로그에 패킷이 보이지 않거나 우리 집 월패드와 패킷이 다르면 [월패드 패킷 로그](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%ED%8C%A8%ED%82%B7-%EB%A1%9C%EA%B7%B8)로 패킷을 모아 분석할 수 있습니다.

### LED가 꺼져요

펌웨어를 올리면 Atom 보드의 LED가 꺼집니다. **고장이 아니라 정상**입니다.
기본 설정에는 LED 설정이 없어서 아무것도 켜지 않을 뿐, 보드는 정상적으로 동작합니다.

전원이 들어와 있는지 LED로 확인하고 싶다면, 4단계 YAML **맨 아래**에 보드에 맞는 설정을 추가하고 다시 설치하세요.

**Atom Lite (조합 1·2)**

```yaml
light:
  - platform: esp32_rmt_led_strip
    id: status_led
    name: "Status LED"
    pin: GPIO27
    num_leds: 1
    chipset: SK6812
    rgb_order: GRB
    restore_mode: ALWAYS_ON      # 전원이 들어오면 항상 켜짐
    initial_state:
      brightness: 30%
```

**AtomS3 Lite (조합 3·4)**

```yaml
light:
  - platform: esp32_rmt_led_strip
    id: status_led
    name: "Status LED"
    pin: GPIO35
    num_leds: 1
    chipset: WS2812
    rgb_order: GRB
    restore_mode: ALWAYS_ON      # 전원이 들어오면 항상 켜짐
    initial_state:
      brightness: 30%
```

> [!TIP]
> - 월패드 패키지에도 `light:`가 있지만 그대로 추가해도 됩니다. 패키지의 조명과 자동으로 합쳐집니다.
> - 월패드 YAML을 직접 붙여 넣어 쓰는 경우([응용하기 3-4·3-5](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EC%9D%91%EC%9A%A9%ED%95%98%EA%B8%B0))에는 `light:`가 두 번 나오면 오류가 나므로, `light:` 줄은 빼고 `- platform: esp32_rmt_led_strip`부터 기존 `light:` 목록 끝에 넣으세요.
> - Home Assistant에 **Status LED** 엔티티가 생기므로, 색과 밝기를 바꾸거나 끌 수도 있습니다.

## 다음 단계

- **설정을 고친 뒤 반영**: 장치 카드의 **Edit** → 수정 → **Save** → **Install** → **On the network**(무선 설치)
- **다른 월패드 적용, 보드·모듈 교체, 엔티티 이름 변경·방 삭제, YAML 직접 수정**: [월패드 응용하기](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EC%9D%91%EC%9A%A9%ED%95%98%EA%B8%B0)

---

설치에 성공했거나 오류가 발생했다면 [이슈](https://github.com/eigger/espcomponents/issues/new)로 제보해 주세요. 질문은 언제든 환영합니다 😊 [질문하기 (New Discussion)](https://github.com/eigger/espcomponents/discussions/new?category=q-a)
