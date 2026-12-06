<p align="center"><img src="./assets/masthead.svg" width="100%" alt="It Works on My Oscilloscope — SERU247153"></p>

> ***Abstract***
>
> ```text
> SERU247153 · Mixed-Signal Undergraduate · Rev. 3 (3rd year)
> FEATURES
>   ■ PCB / RF   LoRa narrow-band transceiver ............ done
>   ■ FPGA       Enigma cipher on Zynq-7020 .............. board tested
>   ■ OS         seru_shell (fork · pipe · System V IPC) . done
>   ■ Edge AI    capstone, Edge AI × LoRa ................ sampling…
> ```

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## I. Introduction

하드웨어와 소프트웨어를 따로 배우다 보니 둘이 만나는 지점이 궁금해졌습니다. 그래서 과제를 할 때 가능하면 아래 계층부터 직접 만들어 보려고 합니다. Fig. 1 은 지금까지 한 프로젝트가 어느 계층에 해당하는지 정리한 그림입니다.

<p align="center"><img src="./assets/fig1.svg" width="92%" alt="Fig. 1"></p>

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## II. Projects

<p align="center"><sub><b>TABLE I</b> &nbsp;·&nbsp; PROJECTS</sub></p>

| | Project | Layer | 한 일 | Status |
|:-:|---|:-:|---|:-:|
| (a) | Edge AI × LoRa | L1, L4 | 졸업작품. 건설현장 자재를 엣지 노드에서 영상으로 계측하고 LoRa 로 보내는 시스템을 설계하고 있습니다. DINOv2 로 YOLO 를 학습하는 방법을 검토 중입니다 | 준비 중 |
| (b) | [**seru_shell**](https://github.com/SERU247153/seru_shell) <sup>[1]</sup> | L3 | 시스템 프로그래밍 과제. `.myshell` 의 PATH 를 명령마다 읽어 순서대로 찾는 셸입니다. 파이프 · 리다이렉션과 System V 공유 메모리 · 세마포어도 넣었고, 함수 18개를 모두 순서도로 그렸습니다 | 완료 |
| (c) | Enigma on FPGA <sup>[2]</sup> | L1, L2 | FPGA 실습 과제. Zynq-7020 보드에 에니그마 로직을 Verilog 로 구현하고 보드에서 동작을 확인했습니다. 키판 · 램프판 · 플러그보드도 직접 설계하고 있습니다 | 보드 동작 확인 |
| (d) | LoRa NB Transceiver | L1 | 협대역 LoRa 송수신기 기판을 회로도부터 거버까지 직접 만들었습니다 | 완료 |

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## III. Environment

<p align="center"><sub><b>TABLE II</b> &nbsp;·&nbsp; WHAT I WORK WITH</sub></p>

| Category | 사용하는 것 |
|---|---|
| PC | Ryzen 7 7800X3D, RTX 4070 SUPER 12 GB (딥러닝 학습용) |
| Server | OpenStack 위 x86 VM, RHEL 9, Fedora |
| 계측 · 네트워크 | 오실로스코프 Tektronix TDS3054, 라우터 · 스위치 |
| Tools | Vivado, gcc, LaTeX / TikZ, KiCad |

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

## IV. What I Tried

seru_shell 을 만들면서 요구사항을 "~해야 한다" 문장으로 정리하고, 순서도를 TikZ 로 직접 그려 코드와 한 줄씩 맞춰 봤습니다. 커밋도 단계마다 나눠서 만든 과정이 남도록 했습니다. 다음 프로젝트에서도 이렇게 해 볼 생각입니다.

## V. Next

졸업작품 (a) 를 혼자 끝까지 만들어 보는 것이 목표입니다. 새 프로젝트가 저장소로 올라가면 이 표도 같이 고치겠습니다.

<p align="center"><img src="./assets/ornament.svg" width="60%"></p>

<sub>

**References**

[1] SERU247153, "seru_shell," GitHub repository, 2026. https://github.com/SERU247153/seru_shell <br>
[2] SERU247153, "Enigma on FPGA," FPGA 실습 과제, 국립한밭대학교, 2026 (비공개).

</sub>
