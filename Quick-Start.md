# ⚡ 빠른 시작 / Quick Start

박스에서 꺼낸 컨트롤러를 처음 켜고 사용하기까지의 과정입니다.
From unboxing to first use.

---

## 한국어

### 1. 전원을 넣으면 (자동으로 일어나는 일)

전원을 연결하면 컨트롤러가 스스로 다음을 수행합니다. 사용자가 할 일은 없습니다.

```mermaid
flowchart TD
  A["전원 인가"] --> B["장비 자동 인식<br/>(약 0.2~0.3초)"]
  B --> C["기기 이름 자동 부여<br/>DIYversity-LINE 5V"]
  C --> D{"저장된 LED 길이가<br/>있는가?"}
  D -- "없음 (공장 상태)" --> E["부팅 약 12초 뒤<br/>자동 길이 감지 시작"]
  D -- "있음" --> F["저장된 설정으로 점등"]
  E --> F
  F --> G["WiFi/그룹에 따라<br/>단독 또는 그룹으로 동작"]
```

- 공장 상태의 단독 기기는 켜지면 기본색(주황)으로 점등합니다.
- 스트립을 처음 연결했거나 교체했다면, 부팅 약 12초 뒤 **자동으로 LED 개수를 측정**합니다(스트립이 깜빡입니다 — 정상). 자세한 내용은 [[자동 길이 감지|Auto-Length]] 참고.

> ⚠️ **초기화 버튼을 누른 채 전원을 넣지 마세요.** 기기가 부팅되지 않습니다. 초기화는 항상 켜진 뒤에 누릅니다.

### 2. 폰으로 접속하기

공장 상태의 기기는 자체 WiFi(AP)를 띄웁니다.

| 항목 | 값 |
|---|---|
| WiFi 이름(SSID) | **`DIYversity-<기기MAC 12자리>`** (예: `DIYversity-3C8427D23DC8`) |
| 비밀번호 | **`dv112233`** |
| 접속 주소 | **`http://4.3.2.1`** |

1. 폰의 WiFi 목록에서 **`DIYversity-…`** 로 시작하는 이름을 선택하고 비밀번호 `dv112233` 입력
2. 대부분 자동으로 설정 화면이 열립니다. 안 열리면 브라우저에 **`4.3.2.1`** 직접 입력

> 📌 빌드 설정상의 이름은 `DIYversity-AP`이지만, 실제 기기는 첫 부팅에서 이를 **`DIYversity-<MAC 12자리>`** 로 바꿉니다. AP 목록에서 `DIYversity-AP`를 찾지 마세요.

### 3. 어떻게 쓸지 고르기

#### 케이스 A — 한 대만 단독으로 (집/현장에 공유기 있음)
1. 접속 화면의 **네트워크** 설정에서 집/현장 공유기를 선택하고 비밀번호 입력 → 저장 → 재부팅
2. 재부팅 후 공유기에 연결됩니다. 앱이 자동으로 기기를 찾습니다.
3. 이제 [[라이트 탭|Web-UI-Guide]]에서 전원·밝기·연출·색을 조작하면 됩니다.

#### 케이스 B — 기존 그룹에 새 기기를 합류 (가장 쉬움)
**새 기기에서는 아무것도 하지 않습니다.** WiFi 입력도, 앱 연결도 필요 없습니다.
- 마스터 화면에서 새 기기를 등록하기만 하면, 새 기기가 알아서 그룹에 합류하고 공유기 정보까지 넘겨받습니다.
- 자세한 절차는 [[그룹과 기기 등록|Groups-and-Registration]]을 보세요.

#### 케이스 C — 공유기가 없는 현장 (허브 AP)
공유기 없이도 그룹이 완전하게 동작합니다.
- 마스터가 자체 WiFi(`DIYversity-<그룹명>`)를 상시 열고, 슬레이브들이 여기에 붙습니다.
- 폰으로 제어할 때는 폰을 `DIYversity-<그룹명>` / `dv112233` 에 붙이고 `http://4.3.2.1` 로 접속합니다.
- ⚠️ 한 그룹은 하나의 WiFi 위에만 있어야 합니다. 리피터/메시로 나뉘면 동기가 흔들립니다.

### 4. LED 길이 개념 (설치자용)

![LED 길이 3값](img/led-length.svg)

- **총개수(Length)**: 실제로 달린 픽셀 수. 자동 감지되거나 직접 입력합니다.
- **시작점(Start)**: 앞에서 건너뛸 픽셀 수.
- **실동작 개수(VisLen)**: 라인에 참여해 실제로 켜지는 픽셀 수(0 = 전부).

---

## English

### 1. When you apply power (automatic)

On power-up the controller does the following by itself — nothing for you to do:

- Auto-detects the device type (~0.2–0.3 s) and names itself `DIYversity-LINE 5V`.
- If no LED length is stored (factory state), it **auto-measures the number of LEDs about 12 s after boot** (the strip blinks — this is normal). See [[Auto-Length]].
- A factory standalone unit lights up in the default color (amber).

> ⚠️ **Do not hold the reset button while applying power** — the device won't boot. Only press reset after it is running.

### 2. Connect with your phone

A factory unit broadcasts its own WiFi (AP):

| Item | Value |
|---|---|
| WiFi name (SSID) | **`DIYversity-<device MAC, 12 hex>`** (e.g. `DIYversity-3C8427D23DC8`) |
| Password | **`dv112233`** |
| Address | **`http://4.3.2.1`** |

1. On your phone pick the network starting with **`DIYversity-…`**, password `dv112233`.
2. The setup page usually opens automatically; if not, type **`4.3.2.1`** in a browser.

> 📌 The build-time name is `DIYversity-AP`, but the device renames it to **`DIYversity-<MAC>`** on first boot. Don't look for `DIYversity-AP`.

### 3. Choose how to use it

**Case A — single unit (router available):** in **Network** settings choose your router, enter its password, save, reboot. The app then finds the device automatically.

**Case B — add a new unit to an existing group (easiest):** do **nothing** on the new device. Just register it from the master; it joins the group and even receives the WiFi credentials automatically. See [[Groups-and-Registration]].

**Case C — no router (hub AP):** the master keeps its own WiFi (`DIYversity-<group>`) open and slaves connect to it. To control, join `DIYversity-<group>` / `dv112233` and open `http://4.3.2.1`. ⚠️ A group must live on one WiFi — repeaters/mesh split the sync.

### 4. LED length concept (installers)

See the diagram above. **Length** = physical pixel count (auto-detected or entered). **Start** = pixels skipped at the front. **VisLen** = pixels that actually light up and join the line (0 = all).
