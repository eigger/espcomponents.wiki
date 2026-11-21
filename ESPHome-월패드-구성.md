# 월패드 구성

## 하드웨어
M5Stack Atom 보드 + RS-485 모듈(Atomic RS485 Base 또는 Tail485)을 사용합니다.
보드별 UART 핀과 결선은 [월패드 패키지 README](https://github.com/eigger/espcomponents/blob/master/packages/wallpad/README.md#하드웨어와-uart-핀)를 참고하세요.

## 제조사별 YAML

| 제조사 | 패키지 | 상태 |
|--|--|--|
| 코콤 (Kocom) | [범용 / Theart / Thinks / 현관문](https://github.com/eigger/espcomponents/tree/master/packages/wallpad/kocom) | |
| 현대 (Hyundai) | [Imazu / 현관문](https://github.com/eigger/espcomponents/tree/master/packages/wallpad/hyundai) | |
| 삼성 SDS | [월패드 / 현관문](https://github.com/eigger/espcomponents/tree/master/packages/wallpad/samsung) | |
| 코맥스 (Commax) | [commax](https://github.com/eigger/espcomponents/tree/master/packages/wallpad/commax) | 실기기 검증 전 |
| CVnet | [cvnet](https://github.com/eigger/espcomponents/tree/master/packages/wallpad/cvnet) | 작성 중 / 실기기 검증 전 |
| 이지빌 (Ezville) | [ezville](https://github.com/eigger/espcomponents/tree/master/packages/wallpad/ezville) | 작성 중 / 실기기 검증 전 |

같은 제조사라도 단지·모델에 따라 패킷과 방 주소가 다를 수 있습니다.
보드·모듈을 바꾸거나 YAML을 고치려면 [월패드 응용하기](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EC%9D%91%EC%9A%A9%ED%95%98%EA%B8%B0)를 참고하세요.
처음 설치한다면 [월패드 시작하기](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)를, 패킷이 맞지 않으면 [패킷 로그](https://github.com/eigger/espcomponents/wiki/ESPHome-%EC%9B%94%ED%8C%A8%EB%93%9C-%ED%8C%A8%ED%82%B7-%EB%A1%9C%EA%B7%B8)로 실제 패킷을 확인하세요.
