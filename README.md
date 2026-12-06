<p align="center"><img src="./assets/masthead.svg" width="100%" alt="From Solder to Syscall — SERU247153"></p>

> ***Abstract*** — 이 프로필은 한 학부생이 기판, 디지털 논리, 운영체제, 엣지 AI 네 계층을 직접 손으로 만들며 지나온 기록이다. 협대역 LoRa 송수신기 기판을 회로도부터 설계했고, Zynq-7020 위에 에니그마 암호기를 납땜과 Verilog 로 올렸으며, 명령마다 PATH 를 다시 읽는 미니 셸을 System V IPC 와 함께 구현했다. 지금은 이 경험을 묶어 건설현장 자재를 계측하는 Edge AI × LoRa 시스템을 만들고 있다.

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## I. Introduction

좋은 시스템은 한 계층만 보아서는 이해되지 않는다고 믿는다. 그래서 납땜 연기가 나는 보드에서 시작해 `strace` 의 첫 줄까지, 각 계층을 한 번씩 직접 만들어 보는 것을 목표로 삼았다. Fig. 1 은 지금까지의 작업이 어느 계층에 걸쳐 있는지 보여 준다.

<p align="center"><img src="./assets/fig1.svg" width="92%" alt="Fig. 1"></p>

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## II. Selected Works

<p align="center"><sub><b>TABLE I</b> &nbsp;·&nbsp; SELECTED WORKS</sub></p>

| | Work | Layer | Contribution | Status |
|:-:|---|:-:|---|:-:|
| (a) | Edge AI × LoRa | L1, L4 | 자재를 노드에서 실시간 영상으로 계측하고 LoRa 협대역으로 전송. DINOv2 기반 YOLO 학습 검토 | *in preparation* |
| (b) | [**seru_shell**](https://github.com/SERU247153/seru_shell) <sup>[1]</sup> | L3 | `.myshell` 을 명령마다 다시 읽는 PATH 탐색, 파이프 · 리다이렉션, System V 공유 메모리 · 세마포어로 실행 실패 집계. 문자열을 복사하지 않는 주소 기반 자료구조 | completed |
| (c) | Enigma on FPGA <sup>[2]</sup> | L1, L2 | 26키 매트릭스 키판 · 램프판, 점퍼선 26소켓 플러그보드. 납땜부터 Verilog 검증까지 1인 제작 | completed |
| (d) | LoRa NB Transceiver <sup>[3]</sup> | L1 | 협대역 LoRa 송수신기 기판을 회로도부터 거버까지 설계 · 제작 | completed |

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## III. Experimental Setup

<p align="center"><sub><b>TABLE II</b> &nbsp;·&nbsp; LABORATORY ENVIRONMENT</sub></p>

| Category | Configuration | Purpose |
|---|---|---|
| Compute | Ryzen 7 7800X3D, RTX 4070 SUPER 12 GB, DDR5 32 GB | 학습 |
| Cloud | OpenStack (x86 VM), RHEL 9, Fedora | 실험 서버 |
| Bench | Tektronix TDS3054, router, switch | 계측 · 네트워크 |
| Tools | Vivado, KiCad, gcc, LaTeX / TikZ | 설계 · 구현 · 문서 |

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## IV. Methodology

요구사항은 IEEE 29148 식 *"~해야 한다"* 문장으로 적고, 설계 결정은 ADR 로 남긴다. 그림은 TikZ 로 직접 그리며, 순서도는 코드와 한 줄씩 대조한다. 커밋은 단계마다 작게 나누어 과정이 기록에 남도록 한다.

## V. Conclusion and Future Work

네 계층을 한 번씩 지나며 얻은 것은 각 계층의 *경계* 에 대한 감각이다. 다음 단계는 이 경계들을 하나의 시스템으로 잇는 것, 곧 (a) 를 완성하는 것이다.

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

<sub>

**References**

[1] SERU247153, "seru_shell: a mini shell with `.myshell` PATH resolution and System V IPC," GitHub repository, Dec. 2026. [Online]. Available: https://github.com/SERU247153/seru_shell <br>
[2] SERU247153, "Enigma cipher machine on a Zynq-7020 FPGA," FPGA practice report, Hanbat National University, Nov. 2026 (unpublished). <br>
[3] SERU247153, "LoRa narrow-band transceiver PCB," design files (unpublished).

</sub>
