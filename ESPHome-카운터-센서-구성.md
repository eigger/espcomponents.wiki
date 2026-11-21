# 카운터 센서 구성

보탬 CSM505 인원 카운터의 UART 이벤트를 [uartex](https://github.com/eigger/espcomponents/tree/master/components/uartex)로 받아 `People Count`를 증감하는 예제입니다.

- **하드웨어**: ESP32 보드 + 보탬 CSM505 (예: M5Stack Atom + RS-485 모듈)
- **YAML·설정**: [packages/count/botem](https://github.com/eigger/espcomponents/tree/master/packages/count/botem)

> [!NOTE]
> 실기기 검증 전 구성입니다. 설치 환경의 수신 로그에서 실제 증가·감소 패킷을 확인하세요.
