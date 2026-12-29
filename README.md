# Mini-EUV | PCB 노광기

2026.07 – 2026.08 · 캡스톤 설계

같은 도면으로 만든 PCB라도 노광 시간과 현상·식각 조건에 따라 회로 선폭이 달라질 수 있습니다. 어떤 조건에서 차이가 생겼는지 비교하려고 기판마다 공정 기록과 검사 사진을 함께 저장하는 장치를 설계했습니다.

## 제작 기록

12V UV LED를 광원으로 선정하고 STM32 제어부와 전력부 회로를 그렸습니다. 전력부는 차단기, 전원 공급 장치, 릴레이를 배전반에 배치하고 배선까지 마쳤습니다.

| 배전반 전력부 | 제어부와 전력부 회로도 | 검사 카메라 거치대 |
| :---: | :---: | :---: |
| [<img src="hardware/panel.png" width="220" alt="전원 공급 장치와 릴레이를 배선한 배전반">](hardware/panel.png) | [<img src="hardware/circuit.png" width="390" alt="STM32 제어부와 전력부의 회로 구성">](hardware/circuit.png) | [<img src="vision/mount.jpg" width="172" alt="암막 상자에 장착한 카메라와 거치대">](vision/mount.jpg) |

[회로도와 STM32 핀 배정](hardware/) · [카메라 거치대와 촬영 조건](vision/) · [공정별 기록 항목](process/)

## PCB Process Insight

[제안서 저장소](https://github.com/misang-30/P_Mini-EUV-Proposal/blob/main/제안서.md)에는 공정 장비와 자동 광학 검사 장치를 함께 설계한 과정이 담겨 있습니다. 해당 저장소는 접근 권한이 필요합니다.

예를 들어 식각 시간의 영향을 보려면 노광·현상 조건과 식각 온도는 고정하고 식각 시간만 바꿔 여러 기판을 만들어야 합니다. 각 기판의 같은 위치에서 선폭을 재고 단선 여부를 비교하는 실험을 계획했습니다.

공개된 결함 사진에는 기판별 처리 시간과 온도가 없어 직접 시편을 제작해야 했습니다. 현상액과 식각액, 반복 실험을 할 장소를 확보하지 못해 전력부 제작 후 중단했습니다. 장비 통합 시험과 결함 검출 성능 평가는 진행하지 못했습니다.

[팀 프로젝트 원본](https://github.com/Choi-gang/capstone_old1) · [팀 자료 보관용 포크](https://github.com/misang-30/P_Mini-EUV-fork)
