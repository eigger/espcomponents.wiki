# 월패드 패킷 로그

월패드에서 송수신되는 패킷을 Home Assistant에 날짜별 파일로 남겨 분석에 활용하는 방법입니다.

> [!NOTE]
> uartex의 `log` 텍스트 센서를 사용합니다. 제공 패키지(예: `kocom.yaml`)는 이미 `log: disabled: False`로 켜져 있습니다.
> 직접 작성한 YAML이라면 `uartex:` 아래에 `log:` 항목을 추가하세요. ([uartex README](https://github.com/eigger/espcomponents/tree/master/components/uartex))

## 1. logger.py 추가
`/config/python_scripts/logger.py` 파일을 만듭니다.
```python
import sys
import os
from datetime import datetime

def manage_log_files(base_path, max_files=30):
    """로그 파일의 최대 개수를 유지하며, 필요시 가장 오래된 파일을 삭제합니다."""
    files = [os.path.join(base_path, f) for f in os.listdir(base_path) if os.path.isfile(os.path.join(base_path, f))]
    files.sort(key=os.path.getmtime)

    while len(files) > max_files:
        oldest_file = files.pop(0)
        os.remove(oldest_file)
        print(f"Deleted old log file: {oldest_file}")

def log_message(base_path, message):
    """날짜별 로그 파일에 메시지를 기록하고, 로그 파일 개수를 관리합니다."""
    if not os.path.isdir(base_path):
        os.makedirs(base_path, exist_ok=True)

    now = datetime.now()
    date_string = now.strftime("%Y-%m-%d")
    time_string = now.strftime("%H:%M:%S.%f")[:-3]
    log_filename = os.path.join(base_path, f"{date_string}.txt")

    full_message = f"{time_string} {message}\n"

    with open(log_filename, "a") as log_file:
        log_file.write(full_message)
    print(f"Logged message to {log_filename}")

    manage_log_files(base_path)

if __name__ == "__main__":
    if len(sys.argv) >= 3:
        base_path = sys.argv[1]
        message = sys.argv[2]
        log_message(base_path, message)
    else:
        print("Usage: script.py <path> <message>")

```
## 2. shell_command 추가
`configuration.yaml`에 추가합니다.
```yaml
shell_command:
  logger: python3 /config/python_scripts/logger.py "{{ path }}" "{{ message }}"
```

## 3. Home Assistant 재시작

## 4. 자동화 등록
log 센서 값이 바뀔 때마다 `/config/logs/kocom`에 기록합니다.
> 엔티티 ID는 장치 이름에 따라 달라집니다. 예) 장치 이름 `esp-kocom` → `sensor.esp_kocom_log`
```yaml
alias: Kocom RS485 Log
description: ""
triggers:
  - entity_id:
      - sensor.esp_kocom_log
    trigger: state
conditions: []
actions:
  - metadata: {}
    data:
      path: /config/logs/kocom
      message: "{{ trigger.to_state.state }}"
    action: shell_command.logger
mode: parallel
max: 10
```

![image](https://github.com/user-attachments/assets/fbba1f5e-457b-495c-bcdc-613a4d8c5d3e)
![image](https://github.com/user-attachments/assets/1f69aec5-e918-47a2-8f91-e4c7959f6168)

## 로그 누락 방지
ESPHome 2025.6부터 API가 상태 변경을 묶어서(batch) 보내기 때문에, 100ms 이내의 연속 변화가 Home Assistant 기록에서 누락될 수 있습니다.
아래처럼 `batch_delay`를 0으로 두면 즉시 전송됩니다. `packages/device_base.yaml`을 사용한다면 이미 포함되어 있습니다.
```yaml
api:
 batch_delay: 0ms
```

