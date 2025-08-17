> 월패드에서 송수신되는 패킷 데이터를 기록하여, 이후 분석에 활용하기 위함


# 1. logger.py 추가
/config/python_scripts/logger.py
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
# 2. Shell command 추가
configuration.yaml에 shell command 추가
```yaml
shell_command:
  logger: python3 /config/python_scripts/logger.py "{{ path }}" "{{ message }}"
```

# 3. HA 재부팅 
# 4. 자동화 등록
로그 상태를 해당 경로(config/logs/kocom)에 파일로 남기도록 설정
>필요에 따라 경로 및 각자의 entity_id 로 변경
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
ESPHome 2025.06부터 과도한 이벤트 억제용 기본 스로틀/디바운싱 처리 때문에 100ms 이내 연속 상태 변화가 병합·무시되어, <br>
그 결과 동일 간격(≤100ms) 변화가 Home Assistant 로그/히스토리에서 누락될 수 있다. <br>
따라서 연속 상태 변화를 즉시 업데이트 하도록 ESPHome 구성에 다음과 같이 항목 추가
```yaml
api:
 batch_delay: 0ms
```

