# 🛠 월패드 응용하기 — 보드·모듈·월패드 바꾸기, YAML 수정

[월패드 시작하기](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)를 마친 뒤, 다른 조합을 쓰거나 설정을 바꾸고 싶을 때 보는 페이지입니다.
아래 예시 YAML은 모두 ESPHome 2026.11에서 `esphome config` 검증을 통과했습니다.

| 하고 싶은 것 | 바로가기 |
|--|--|
| 설치한 장치의 **보드·RS-485 모듈 교체** | [1. 보드와 RS-485 모듈 바꾸기](#1-보드와-rs-485-모듈-바꾸기) |
| 코콤이 아닌 **다른 월패드** | [2. 다른 월패드 적용하기](#2-다른-월패드-적용하기) |
| 엔티티 이름 변경, 안 쓰는 방 삭제 | [3. YAML로 수정하기](#3-yaml로-수정하기) |
| 패킷·조명 구성을 직접 고치기 | [3-4. 월패드 YAML 전체를 가져와서 고치기](#3-4-월패드-yaml-전체를-가져와서-고치기) |
| GitHub 없이 YAML 하나로 쓰기 | [3-5. 패키지 없이 YAML 하나로 쓰기](#3-5-패키지-없이-yaml-하나로-쓰기) |

> [!TIP]
> **수정한 설정 반영하기**: Device Builder 장치 카드의 **Edit** → 수정 → **Save** → **Install** → **On the network**
> 처음 한 번 USB로 설치한 뒤에는 무선으로 업데이트할 수 있습니다.

---

## 1. 보드와 RS-485 모듈 바꾸기

보드·모듈 조합별 YAML은 [시작하기 4단계](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0#4-설정yaml-붙여넣기)에 **조합 1~4**로 정리되어 있습니다. 이미 설치한 장치를 다른 조합으로 바꿀 때는 다음 순서로 진행합니다.

1. Device Builder 장치 카드의 **Edit**
2. 시작하기 4단계에서 **새 조합의 YAML**을 복사해 기존 내용을 모두 바꾸고 **Save** (보드 선택 창이 나오면 새 보드 선택)
3. **Install**

| 바꾸는 것 | 설치 방법 |
|--|--|
| RS-485 모듈만 (Tail485 ↔ Atomic RS485 Base) | **On the network**(무선)로 설치한 뒤 모듈 교체 |
| 보드 (Atom Lite ↔ AtomS3 Lite) | 새 보드는 처음이므로 **Plug into this computer**(USB)로 설치 |

> [!NOTE]
> 이미 이름 변경·방 삭제 등을 추가했다면, 2번에서 전체를 바꾸지 말고 `board:` 한 줄과 맨 아래 `uart:` 부분만 새 조합에 맞게 고치세요.

---

## 2. 다른 월패드 적용하기

`files:`의 **마지막 줄**만 바꾸면 됩니다.

```yaml
    files:
      - packages/device_base.yaml
      - packages/wallpad/samsung/samsung_sds.yaml   # ← 우리 집 월패드 파일로 변경
```

| 제조사 | `files:`에 넣을 경로 |
|--|--|
| 코콤 (범용) | `packages/wallpad/kocom/kocom.yaml` |
| 코콤 Theart 단지 | `packages/wallpad/kocom/kocom_theart.yaml` |
| 코콤 Thinks 단지 | `packages/wallpad/kocom/kocom_thinks.yaml` |
| 현대 Imazu | `packages/wallpad/hyundai/hyundai_imazu.yaml` |
| 삼성 SDS 월패드 | `packages/wallpad/samsung/samsung_sds.yaml` |
| 삼성 SDS 월패드 + 같은 회선의 가상 인터폰 | `packages/wallpad/samsung/samsung_sds_shared.yaml` |
| 코맥스 | `packages/wallpad/commax/commax.yaml` |
| CVnet | `packages/wallpad/cvnet/cvnet.yaml` |
| 이지빌 | `packages/wallpad/ezville/ezville.yaml` |

> [!IMPORTANT]
> - 같은 제조사라도 **단지·모델마다 패킷과 방 주소가 다를 수 있습니다.** 설치 후 제어가 안 되면 [패킷 로그](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%ED%8C%A8%ED%82%B7-%EB%A1%9C%EA%B7%B8)로 실제 패킷을 확인하세요.
> - 장치 이름도 바꾸는 것이 좋습니다. 예) `name: "esp-samsung"`, `friendly_name: "ESP Samsung"`
> - **현관문 패키지**(`kocom_door.yaml`, `hyundai_door.yaml`, `samsung_sds_door.yaml`)를 쓸 때는 별도 장치를 구성하세요. 삼성 SDS 월패드와 가상 인터폰이 같은 회선에 있으면 표의 `samsung_sds_shared.yaml` 한 파일을 선택하세요.
> - 제조사별 자세한 설명은 [월패드 구성](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EA%B5%AC%EC%84%B1) 페이지를 참고하세요.

> [!TIP]
> **제보해 주세요!** 구성이 잘 동작했거나, 새 단지·장치 구성을 추가했거나, 오류가 발생했다면 [이슈](https://github.com/eigger/espcomponents/issues/new) 또는 [토론](https://github.com/eigger/espcomponents/discussions/new?category=q-a)으로 알려 주세요. 제조사·단지(모델), 사용한 파일, 가능하면 수신 로그를 함께 적어 주시면 큰 도움이 됩니다.

---

## 3. YAML로 수정하기

### 기본 원리

GitHub에서 가져온 패키지 아래에 **내가 적은 내용이 우선**합니다.

| 종류 | 예시 | 적는 방법 |
|--|--|--|
| 설정 묶음 (목록이 아닌 것) | `uart:`, `logger:`, `esp32:` | 바꿀 값만 적으면 **합쳐짐** |
| 엔티티 목록 (`- ` 로 시작) | `light:`, `climate:` | `id`를 지정해서 `!extend`(수정) / `!remove`(삭제) |

엔티티의 `id`는 패키지 파일에서 확인합니다. 예) [kocom.yaml](https://github.com/eigger/espcomponents/blob/latest/packages/wallpad/kocom/kocom.yaml)의 `id: room_0_light_1`

### 3-1. 엔티티 이름 바꾸기 — `!extend`

```yaml
light:
  - id: !extend room_0_light_1
    name: "거실 조명 1"
  - id: !extend room_0_light_2
    name: "거실 조명 2"

climate:
  - id: !extend room_0_heater
    name: "거실 난방"
```

> Home Assistant에서 이름만 바꾸고 싶다면 HA의 엔티티 설정에서 바꿔도 됩니다. YAML에서 바꾸면 장치를 다시 추가해도 이름이 유지됩니다.

### 3-2. 안 쓰는 방 지우기 — `!remove`

예) 방 3이 없는 집

```yaml
light:
  - id: !remove room_3_light_1
  - id: !remove room_3_light_2

climate:
  - id: !remove room_3_heater
```

> 코콤 최신 패키지에서는 조명을 하나씩 삭제할 수 있습니다. 남은 조명은 수신한 상태 패킷으로 다른 채널의 상태를 유지합니다. `command_update`가 있는 조명을 삭제하는 경우 상태 조회가 필요하면 같은 방의 남은 조명으로 조회 설정을 옮기세요.

### 3-3. 로그 자세히 보기

패킷이 들어오는지 확인할 때 잠시 켭니다. 확인이 끝나면 지우세요.

```yaml
logger:
  level: DEBUG
```

Device Builder 장치 카드의 **로그** 아이콘에서 확인합니다.

### 3-4. 월패드 YAML 전체를 가져와서 고치기

패킷 값, 조명 개수, 새 엔티티 추가처럼 **많이 고쳐야 할 때** 쓰는 방법입니다.
공통 기능(`device_base.yaml`)은 그대로 GitHub에서 받고, **월패드 부분만 내 YAML로** 가져옵니다.

**① `files:`에서 월패드 줄을 지웁니다**

```yaml
packages:
  remote:
    url: https://github.com/eigger/espcomponents
    ref: latest
    files:
      - packages/device_base.yaml
      # - packages/wallpad/kocom/kocom.yaml   ← 지우거나 앞에 # 를 붙임
```

**② 월패드 YAML 전체를 복사합니다**

[kocom.yaml](https://github.com/eigger/espcomponents/blob/latest/packages/wallpad/kocom/kocom.yaml)을 열고 오른쪽 위 **Copy raw file**(📋) 버튼을 누릅니다. 다른 월패드는 [2번 표](#2-다른-월패드-적용하기)의 파일을 엽니다.

**③ Device Builder 편집기 맨 아래에 붙여 넣고 Save**

복사한 파일의 `substitutions:` 항목을 기존 `substitutions:`에 합치세요. `!include`로 다른 파일을 불러오는 Theart와 삼성 SDS 공용 회선 구성은 원격 패키지로 가져온 뒤 `!extend`로 수정하세요.

> [!WARNING]
> **Tail485나 AtomS3 Lite를 쓰는 경우(시작하기 조합 1·3·4)** 편집기 맨 아래에 이미 `uart:` 블록이 있습니다. 붙여 넣은 내용에도 `uart:`가 있어서 `Duplicate key "uart"` 오류가 나므로, **기존 맨 아래 `uart:` 블록을 지우고** 붙여 넣은 `uart:`의 `rx_pin`, `tx_pin`을 내 조합의 핀으로 고치세요.

완성된 모습은 아래와 같습니다.

```yaml
substitutions:
  name: "esp-kocom"
  friendly_name: "ESP Kocom"
  kocom_uartex_ref: latest

esp32:
  board: m5stack-atom
  framework:
    type: esp-idf

packages:
  remote:
    url: https://github.com/eigger/espcomponents
    ref: latest
    files:
      - packages/device_base.yaml

# ↓ 여기부터 kocom.yaml의 나머지 내용
uart:
  baud_rate: 9600
  ...

external_components:
  - source: github://eigger/espcomponents@${kocom_uartex_ref}
    components: [uartex]
    refresh: always

uartex:
  ...

light:
  - platform: uartex
    name: "Room 0 Light 1"
    ...
```

**④ 원하는 부분을 고친 뒤 Save → Install**

| 예시 | 고칠 곳 |
|--|--|
| 엔티티 이름 | 각 항목의 `name:` |
| 없는 방·조명 | 해당 `- platform: uartex` 블록 전체 삭제 |
| UART 핀 | 맨 위 `uart:`의 `rx_pin`, `tx_pin` |
| 패킷 값 | `state:`, `command_on:` 등 — [uartex README](https://github.com/eigger/espcomponents/tree/latest/components/uartex) 참고 |

> [!NOTE]
> 이 방법을 쓰면 GitHub의 월패드 패키지가 업데이트돼도 **자동으로 반영되지 않습니다.** 이름 변경·방 삭제 정도라면 3-1, 3-2 방법이 더 간단합니다.

### 3-5. 패키지 없이 YAML 하나로 쓰기

패키지 설정을 **내 YAML 한 파일에서** 관리할 때 씁니다. 3-4에서 `device_base.yaml`까지 직접 붙여 넣는 방식입니다. 빌드할 때는 `external_components`에 지정한 UARTEx를 GitHub에서 가져옵니다.

1. `packages:` 블록 **전체를 지웁니다.** (`substitutions:`, `esp32:`만 남김)
2. [device_base.yaml](https://github.com/eigger/espcomponents/blob/latest/packages/device_base.yaml)을 **Copy raw file**로 복사해 맨 아래에 붙여 넣습니다.
3. 이어서 월패드 YAML(예: [kocom.yaml](https://github.com/eigger/espcomponents/blob/latest/packages/wallpad/kocom/kocom.yaml))을 붙여 넣습니다.
4. **같은 이름의 항목이 두 번 나오면 하나로 합칩니다.** (코콤은 `sensor:`, `text_sensor:`)

> [!WARNING]
> 두 파일을 그냥 이어 붙이면 `sensor:`가 두 번 나와서 **`Duplicate key "sensor"` 오류**가 납니다.
> 뒤쪽 `sensor:` 아래의 항목들을 **앞쪽 `sensor:` 목록 끝으로 옮기고**, 뒤쪽 `sensor:` 줄은 지우세요. `text_sensor:`도 같은 방법으로 합칩니다.

```yaml
sensor:
  # device_base.yaml에 있던 항목
  - platform: uptime
    name: "Uptime"
    ...
  - platform: wifi_signal
    ...
  # ↓ kocom.yaml의 sensor: 아래 항목을 여기로 옮김
  - platform: uartex
    name: "Elevator Floors"
    ...

text_sensor:
  # device_base.yaml에 있던 항목
  - platform: wifi_info
    ...
  # ↓ kocom.yaml의 text_sensor: 아래 항목을 여기로 옮김
  - platform: uartex
    name: "Elevator Direction"
    ...
```

> [!TIP]
> 다 붙여 넣은 뒤 **Save**를 누르면 Device Builder가 오류 위치를 줄 번호와 함께 알려 줍니다. `Duplicate key` 오류가 나면 그 이름의 항목을 위 예시처럼 합치세요.
> Secrets(`wifi_ssid`, `wifi_password`, `ota_password`)는 이 방법에서도 그대로 사용합니다.

### 3-6. 최신 패키지 바로 받기

ESPHome은 기본적으로 원격 패키지의 변경 여부를 하루마다 확인합니다. 빌드할 때마다 새 릴리스를 확인하려면 `refresh: always`를 추가하세요.

```yaml
packages:
  remote:
    url: https://github.com/eigger/espcomponents
    ref: latest
    refresh: always
    files:
      ...
```

---

질문은 언제든 환영합니다 😊 [질문하기 (New Discussion)](https://github.com/eigger/espcomponents/discussions/new?category=q-a)
