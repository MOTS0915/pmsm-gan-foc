# firmware

STM32 NUCLEO-G474RE용 FOC 펌웨어 위치 (진행 예정)

- 1차: SimpleFOC 기반 (IHM07M1 + GM4108H + AS5048A)
- 2차: 자체 구현 FOC (Clarke/Park, SVPWM, 전류·속도·위치 루프)

Claude가 작성하거나 크게 수정한 코드는 파일 상단 또는 해당 함수에 주석으로 표시

## 문서

| 문서 | 내용 |
|---|---|
| [01. STM32CubeMX 보드 설정 정리](docs/01-cubemx-setup.md) | 개발 환경, BSP, SYS·RCC·GPIO·LPUART, 클럭 화면, UART 프레임·엔디안, 코드 생성 옵션, 재생성과 Git |

## 학습 기록

마일스톤을 끝낼 때마다 아래 형식으로 추가

```
### 마일스톤 N. 제목 (날짜)
- 구현·작업 내용:
- 막힌 부분:
- Claude에게 질문하거나 도움받은 것:
- 참고 자료 (데이터시트, 포럼 등):
- 이해한 점:
- 결과 (그래프, 파형, 사진):
```
