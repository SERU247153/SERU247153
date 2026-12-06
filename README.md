<p align="center"><img src="./assets/masthead.svg" width="100%" alt="It Works on My Oscilloscope — SERU247153"></p>

<p align="center"><img src="./assets/abstract.svg" width="100%" alt="Abstract: LoRa NB transceiver (done), seru_shell (done), Edge AI x LoRa (in progress)"></p>

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## I. Introduction

하드웨어와 소프트웨어를 따로 배우다 보니 둘이 만나는 지점이 궁금해졌습니다. 그래서 과제를 할 때 가능하면 아래 계층부터 직접 만들어 보려고 합니다. Fig. 1 은 지금까지 한 프로젝트가 어느 계층에 해당하는지 정리한 그림입니다.

<p align="center"><img src="./assets/fig1.svg" width="92%" alt="Fig. 1"></p>

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## II. Functional Blocks

<p align="center"><sub><b>TABLE I</b> &nbsp;·&nbsp; BLOCK DESCRIPTION</sub></p>

| Block | Layer | Description | I/O | Status |
|---|:-:|---|---|:-:|
| **(a) Edge AI × LoRa** | L1 · L3 | 졸업작품. 건설현장 자재를 엣지 노드에서 영상으로 계측해 LoRa 로 보냅니다. DINOv2 로 YOLO 학습하는 방법을 검토 중 | in: camera · out: LoRa | `sampling…` |
| **(b) [seru_shell](https://github.com/SERU247153/seru_shell)** <sup>[1]</sup> | L2 | 시스템 프로그래밍 과제. `.myshell` 의 PATH 를 명령마다 다시 읽어 앞에서부터 찾는 미니 셸. 파이프 · 리다이렉션, System V shm · sem 으로 실행 실패 집계, 함수 18개 전부 순서도 | in: `stdin` · out: `fork` → `execv` | `done` |
| **(c) LoRa NB Transceiver** | L1 | 협대역 LoRa 송수신기 기판을 회로도부터 거버까지 직접 만듦 | in: schematic · out: gerber | `done` |

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## III. Test Setup

<p align="center"><img src="./assets/setup.svg" width="100%" alt="Test setup"></p>

## IV. Application Note

<p align="center"><img src="./assets/appnote.svg" width="100%" alt="AN-001 How seru_shell was built"></p>

## V. Revision History

<p align="center"><img src="./assets/revisions.svg" width="100%" alt="Revision history"></p>

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

<sub>

**References**

[1] SERU247153, "seru_shell," GitHub repository, 2026. https://github.com/SERU247153/seru_shell

</sub>
