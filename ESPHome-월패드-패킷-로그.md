# 월패드 패킷 로그

Home Assistant의 기록에서 UARTEx 송수신 로그를 CSV로 내려받을 수 있습니다.

## 패킷 로그 내려받기

1. 로그를 남길 시간대를 확인하고 월패드에서 분석할 기능을 조작합니다. 예를 들어 조명 하나를 켰다 끕니다.
2. Home Assistant 사이드바에서 **기록(History)**을 엽니다.
3. UARTEx 로그 센서(예: `sensor.esp_kocom_log`)와 조작한 시간대를 선택합니다.
4. 우측 상단 **⋮ → 데이터 다운로드**를 눌러 `history.csv`를 저장합니다.

CSV의 `state` 열에서 `[R]`(수신)과 `[W]`(송신) 패킷을 확인할 수 있습니다. `last_changed`는 Home Assistant가 기록한 상태 변경 시각입니다. [Home Assistant 기록 내보내기](https://www.home-assistant.io/integrations/history/#exporting-data-from-the-history-panel)

## 기록에 로그가 보이지 않을 때

장치에 UARTEx 로그 센서가 활성화되어 있고 Home Assistant의 Recorder가 해당 센서를 기록하는지 확인합니다. Kocom 등 제공 패키지는 로그 센서를 이미 활성화합니다. 직접 작성한 YAML에서 센서를 켜려면 기존 `uartex:` 설정에 `log:`를 추가하고 `disabled: false`로 설정합니다. [UARTEx 진단 센서 설정](https://github.com/eigger/espcomponents/tree/master/components/uartex#diagnostic-sensors)

연속 패킷이 빠지는 경우 ESPHome의 기존 `api:` 설정에 `batch_delay: 0ms`가 있는지 확인합니다. `packages/device_base.yaml`과 `packages/device_base_wired.yaml`에는 이 설정이 포함되어 있습니다. CSV에는 Home Assistant가 실제로 기록한 상태가 들어갑니다. [ESPHome Native API 설정](https://esphome.io/components/api/)

## 지금부터 로그를 파일로 남기기

ESPHome CLI를 사용하는 경우 장치 YAML과 IP를 지정해 실시간 로그를 저장할 수 있습니다. 월패드를 조작한 뒤 `Ctrl+C`로 캡처를 종료합니다. 저장한 파일에서 UARTEx 로그 센서의 `[R]`·`[W]` 상태를 찾습니다. [ESPHome CLI 로그](https://esphome.io/guides/cli/#logs-command)

```sh
esphome logs kocom.yaml --device 192.168.1.100 --states | tee wallpad.log
```
