<div align="center">

<sub>SERU247153 / README.md</sub>

## SERU247153

국립한밭대학교 정보통신공학과 · 기판부터 셸까지 직접 만드는 사람<br>
<sub>납땜한 보드가 처음 깜빡이는 순간과 strace 첫 줄을 좋아합니다.</sub>

<img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white">
<img src="https://img.shields.io/badge/Verilog-1F3A60?style=flat-square">
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white">
<img src="https://img.shields.io/badge/Vivado-FF6600?style=flat-square">
<img src="https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white">
<br>
<img src="https://img.shields.io/badge/Red%20Hat%20Enterprise%20Linux-EE0000?style=flat-square&logo=redhat&logoColor=white">
<img src="https://img.shields.io/badge/Fedora-51A2DA?style=flat-square&logo=fedora&logoColor=white">
<img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white">
<img src="https://img.shields.io/badge/LoRa-1A1A1A?style=flat-square">
<img src="https://img.shields.io/badge/LaTeX%20%2F%20TikZ-008080?style=flat-square&logo=latex&logoColor=white">

</div>

---

### 대표 프로젝트

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| [**seru_shell**](https://github.com/SERU247153/seru_shell)<br><sub>시스템 프로그래밍 · 2026.12</sub> | `.myshell` 의 PATH 를 명령마다 다시 읽어 순서대로 탐색하는 미니 셸. 파이프 · 리다이렉션 · 따옴표, **System V 공유 메모리 · 세마포어**로 파이프 자식의 실행 실패를 집계. 문자열을 복사하지 않고 주소만 옮기는 자료구조, 함수 18개 전부 ISO 5807 순서도로 정리 | C99, POSIX, System V IPC, RHEL 9 |
| **Enigma on FPGA**<br><sub>FPGA 실습 · 2026.11</sub> | Zynq-7020 보드로 만든 에니그마 암호기. 26키 키판 · 램프판은 열 공유 매트릭스, 플러그보드는 실물 점퍼선 26소켓 스캔. 하드웨어 · 납땜 · 로직 · 검증(Verilog 테스트벤치)까지 1인 제작 | Verilog, Vivado, KiCad |
| **LoRa Narrow Band Transceiver**<br><sub>RF · 기판 설계</sub> | 협대역 LoRa 송수신기 기판을 회로도부터 거버까지 직접 설계 · 제작 | KiCad, LoRa |
| **Edge AI × LoRa 자재 계측**<br><sub>졸업작품 · 진행 중</sub> | 건설현장 자재를 Edge AI 노드가 실시간 영상으로 계측하고 LoRa 협대역으로 보내는 시스템. DINOv2 기반 YOLO 학습 검토 중 | PyTorch, YOLO, DINOv2, LoRa |

### 실험실 (집)

```text
compute   Ryzen 7 7800X3D · RTX 4070 SUPER 12GB · DDR5 32GB      # 학습용
cloud     OpenStack (x86 VM) · RHEL 9 · Fedora                    # 실험 서버
bench     Tektronix TDS3054 oscilloscope · router · switch        # 계측 · 네트워크
```

### 작업 방식

- 요구사항은 IEEE 29148 식 "~해야 한다" 문장으로, 설계 결정은 ADR 로 남깁니다.
- 그림은 TikZ 로 직접 그리고, 순서도는 코드와 한 줄씩 대조합니다.
- 커밋은 단계마다 작게, 메시지는 Conventional Commits 로 씁니다.

---

<div align="center"><sub><a href="https://github.com/SERU247153?tab=repositories">Repositories</a> · <a href="https://github.com/SERU247153/seru_shell">seru_shell</a></sub></div>
