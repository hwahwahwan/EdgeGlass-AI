# EdgeGlass-AI

안경에 단 카메라로 손동작을 인식해 Mac의 마우스를 움직이는 스마트글래스 시제품입니다.
손 검출부터 제스처 판별, 커서 보정까지 모두 안경에 달린 K230D-Zero 보드에서 처리합니다. 외부 서버로 영상을 보내지 않습니다.

<p align="center">
  <img src="assets/prototype.jpg" width="100%" alt="카메라, K230D-Zero 보드, OLED를 안경에 장착한 EdgeGlass-AI 시제품">
</p>

## 주요 기능

- **손 인식**: 손의 21개 관절을 찾아 검지 끝을 따라 커서를 움직입니다.
- **제스처 제어**: 손 모양으로 이동, 클릭, 드래그, 정지를 구분합니다.
- **커서 안정화**: 손떨림과 제스처가 바뀔 때 커서가 튀는 현상을 줄입니다.
- **OLED 표시**: 손 관절과 현재 동작, FPS를 안경의 작은 화면에 보여 줍니다.
- **유선·무선 연결**: USB(UART) 또는 Wi-Fi(UDP)로 Mac에 연결합니다.
- **웹 영상**: 같은 네트워크의 브라우저에서 카메라 영상과 손 관절을 볼 수 있습니다.

## 제스처

| 동작 | 손 모양 | OLED 화면 |
|---|---|:---:|
| `MOVE` 커서 이동 | 손을 펴고 검지 끝을 움직임 | <img src="assets/oled-move.png" width="200" alt="MOVE 상태 OLED 화면"> |
| `CLICK` 클릭 | 엄지와 검지를 맞댐 | <img src="assets/oled-click.png" width="200" alt="CLICK 상태 OLED 화면"> |
| `DRAG` 드래그 | 주먹을 쥠 | <img src="assets/oled-drag.png" width="200" alt="DRAG 상태 OLED 화면"> |
| `STOP` 정지 | 손을 치우거나 검지만 폄 | <img src="assets/oled-stop.png" width="200" alt="STOP 상태 OLED 화면"> |

OLED 화면은 실제 출력 코드에 예시 관절 좌표를 넣어 그린 것입니다. 손이 화면에 꽉 차도록 크기를 맞추기 때문에, 주먹을 쥔 `DRAG`는 접힌 손가락이 겹친 선으로 보입니다. 검지만 펴는 정지 동작은 단위 테스트까지만 확인했습니다.

## 동작 과정

<p align="center">
  <img src="assets/hand-tracking.jpg" width="480" alt="카메라 영상에서 손의 21개 관절을 추적하는 화면">
  <br>
  <sub>MOVE 상태의 실제 카메라 영상. 빨간 점이 커서 기준인 검지 끝입니다.</sub>
</p>

```mermaid
flowchart LR
    A[OV5647 카메라] --> B[손 검출]
    B --> C[21개 관절 추론]
    C --> D[제스처 판별]
    D --> E[커서 보정]
    E -->|UART / Wi-Fi| F[Mac 마우스]
    C --> G[OLED 표시]
```

손 검출과 관절 추론에는 CanMV K230 펌웨어에 들어 있는 예제 모델 `hand_det.kmodel`과 `handkp_det.kmodel`을 사용하며, 보드의 KPU에서 실행합니다. 이 프로젝트에서는 모델의 출력을 마우스 조작으로 바꾸는 제스처 판별과 커서 제어를 구현했습니다.

## 하드웨어

<p align="center">
  <img src="assets/hardware.jpg" width="100%" alt="EdgeGlass-AI 부품 구성과 연결을 나타낸 개념도">
  <br>
  <sub>부품 구성과 연결을 나타낸 개념도</sub>
</p>

| 부품 | 역할 |
|---|---|
| K230D-Zero | AI 추론, 제스처 판별, 커서 제어 |
| OV5647 | 카메라 |
| VLT-OL016 (SSD1306, 128×64) | 손 관절과 상태 표시 |
| ZEALOT-X 3.7 V 650 mAh | Li-Po 배터리 |
| DFR1026 | 배터리 전압을 5 V로 변환 |

## 커서 안정화

처음에는 손이 중심에서 벗어난 만큼 커서를 계속 움직였는데, 손을 멈춰도 커서가 흘러갔습니다. 손이 움직인 만큼만 커서를 옮기는 방식으로 바꾸자 흐름은 줄었지만, 떨림과 제스처 전환 시의 튐이 남았습니다. 이를 줄이기 위해 세 가지를 함께 적용했습니다.

- **One Euro Filter**: 천천히 움직일 때는 강하게, 빠르게 움직일 때는 약하게 떨림을 거릅니다.
- **원형 Dead Zone**: 5px 이하의 작은 흔들림은 무시합니다.
- **기준점 재동기화**: 클릭이나 드래그가 끝나면 현재 손 위치를 새 기준으로 잡습니다.

### 실험 결과

K230D-Zero에서 정지, 저속, 고속, 제스처 전환을 5회씩 총 20회 기록하고, 같은 손 좌표를 각 방식에 입력해 비교했습니다. 값은 5회 평균이며 단위는 px입니다. 모든 항목은 낮을수록 안정적입니다.

| 측정 항목 | 중립점 누적 | 상대 이동 | 최종 방식 |
|---|---:|---:|---:|
| 정지 중 커서 이동량 | 528.3 | 546.0 | **270.7** |
| 빠르게 움직인 뒤 잔여 이동량 | 89.0 | 75.3 | **17.4** |
| 제스처 전환 시 평균 튐 | **4.9** | 13.4 | 9.1 |

- 정지 중 이동량은 이전 두 방식보다 각각 48.8%, 50.4% 줄었고, 빠르게 움직인 뒤의 잔여 이동량은 80.4%, 76.8% 줄었습니다.
- 제스처 전환 시의 튐은 중립점 누적 방식이, 천천히 움직일 때 프레임별 이동량의 변동은 상대 이동 방식이 더 낮았습니다. 모든 조건에서 최종 방식이 나은 것은 아닙니다.
- 조건별 5회의 작은 실험이고 정지 조건은 반복마다 편차가 컸습니다. 입력부터 커서 이동까지의 지연, 배터리 사용 시간, 착용감은 측정하지 않았습니다.

## 실행 방법

### 준비

- CanMV 펌웨어가 설치된 K230D-Zero (실험 환경: CanMV v1.8, nncase v2.11.0)
- macOS와 Python 3

```bash
git clone https://github.com/hwahwahwan/EdgeGlass-AI.git
cd EdgeGlass-AI
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`firmware/`의 `.py` 파일을 보드의 `/sdcard/smart_glass/`에 복사합니다. 자세한 절차는 [배포 문서](tools/DEPLOY.md)에 있습니다.

마우스를 움직이려면 macOS의 **시스템 설정 → 개인정보 보호 및 보안 → 손쉬운 사용**에서 사용하는 터미널 앱을 허용해야 합니다.

### USB로 연결

1. CanMV IDE에서 `firmware/run_uart.py`를 실행합니다.
2. Mac에서 포트를 확인하고 브리지를 실행합니다.

```bash
python mac/mac_mouse_bridge.py --list
python mac/mac_mouse_bridge.py --port /dev/cu.usbmodemXXXX
```

보드의 USB 포트가 아니라 UART2(CH342K)에 해당하는 포트를 지정합니다.

### Wi-Fi로 연결

1. `firmware/wifi_credentials.py`를 만들고 보드에도 복사합니다. 이 파일은 Git에 올라가지 않습니다.

```python
HOME_SSID = "Wi-Fi 이름"
HOME_PASSWORD = "비밀번호"
HOTSPOT_SSID = ""  # 선택: 첫 번째 연결이 실패하면 사용
HOTSPOT_PASSWORD = ""
```

2. CanMV IDE에서 `firmware/run_wifi.py`를 실행합니다.
3. 같은 네트워크의 Mac에서 브리지를 실행하면 보드를 찾아 연결합니다.

```bash
python mac/mac_mouse_bridge.py --transport udp
```

웹 영상은 `http://<보드 IP>:8060/`에서 볼 수 있습니다. 네트워크 상태에 따라 영상이 끊길 수 있습니다.

전원만 연결해도 실행되게 하려면 [자동 실행 문서](tools/autorun/README.md)를 참고하세요.

### 테스트

보드 없이 Mac에서 실행할 수 있습니다.

```bash
python -m unittest discover -s tests
python -m unittest discover -s display/tests
```

## 폴더 구조

```text
firmware/      보드에서 실행하는 코드 (손 인식, 제스처, OLED, 통신, 웹 영상)
mac/           보드의 신호를 Mac 마우스 동작으로 바꾸는 브리지
display/       OLED 화면 테스트와 예제
tests/         제스처, 통신, 웹 서버 테스트
tools/         보드 배포와 자동 실행
experiments/   Wi-Fi와 실행 상태 진단 코드
```

## 기술 스택

- **보드**: MicroPython, CanMV, nncase
- **Mac**: Python, pyserial, PyObjC (Quartz)
- **통신**: UART, UDP, HTTP (MJPEG)
