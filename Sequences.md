# 🎬 시퀀스 / Sequences

"어떤 일이 생기면 → 이 연출들을 이 순서로 재생하라"를 저장해 자동으로 실행합니다.
Save "when X happens → play these effects in this order" and run it automatically.

---

## 한국어

### 시퀀스란

특정 조건(트리거)이 발생하면 지정한 연출들을 순서대로 재생하는 시나리오입니다. 앱의 **🎬 시퀀스** 탭에서 만듭니다.

- 시퀀스는 **마스터에만 저장·실행**되며, 각 스텝은 **그룹 전체**(혼자 설정된 기기 포함)에 동시에 적용됩니다.
- 제한: **시퀀스 최대 16개**, **시퀀스당 스텝 최대 32개**.

![시퀀스 편집 화면](img/ui-sequence.svg)

### 만드는 순서

```mermaid
flowchart LR
  A["＋ 시퀀스 추가"] --> B["실행 조건<br/>(트리거) 선택"]
  B --> C["실행 순서에<br/>스텝 쌓기"]
  C --> D["반복 설정"]
  D --> E["▶ 미리보기로 확인"]
  E --> F["추가하기 (저장)"]
  F --> G["목록 토글로<br/>켜고 끄기"]
```

### 트리거 4종

| 트리거 | 언제 실행되나 |
|---|---|
| **⏻ 전원 온** | 전원이 켜진 직후 1회 |
| **⎍ 트리거 신호** | 외부 접점(스위치/센서)이 **켜질 때(HIGH)** 또는 **꺼질 때(LOW)** — 각각 별도 조건으로 지정 |
| **⎓ 디지털 신호** | 등록된 I2C 기기(예: 모션·조도·터치 센서)의 신호가 감지될 때 |
| **⏰ 스케줄** | 지정한 요일·시각에 (실시간 시계가 잡혀 있어야 함) |

- 같은 종류의 트리거로 **켜져 있는 시퀀스는 1개만** 발화합니다. 저장할 때 같은 조건이 이미 있으면 거부됩니다(끈 시퀀스는 공존 허용).
- 트리거 신호는 **그룹 안 어느 기기에 배선해도** 그룹 전체를 움직입니다.

### 스텝 2종

- **연출 — 반복형**: 지정한 **재생 시간**이 지나면 다음 스텝으로.
- **연출 — 단회성**(웰컴 / 서서히 밝아짐 / 서서히 어두움): **효과가 끝나면** 자동으로 다음 스텝으로.
- **대기**: 이전 화면을 지정 시간 동안 그대로 유지.

**반복**은 "반복 없음"(마지막 상태 유지) 또는 특정 스텝으로 돌아가기(구간 반복)를 고를 수 있습니다.

> ⚠️ **현재 안내**: 그룹연결 마법사의 **"센서(트리거 신호)" 자동 설정 단계는 실제 센서 입력을 감지하지 못하고 화면의 데모 버튼으로만 진행됩니다.** 실제 스위치·센서로 동작하는 시퀀스를 만들려면, 마법사가 아니라 **🎬 시퀀스 탭에서 직접** "트리거 신호" 또는 "디지털 신호" 시퀀스를 만드세요. (시퀀스 엔진 자체의 트리거 동작은 정상입니다.)

---

## English

### What a sequence is
A scenario that plays chosen effects in order when a condition (trigger) fires. Built in the **🎬 Sequences** tab.

- Sequences are **stored and run on the master only**; each step applies to the **whole group** (including solo devices) at once.
- Limits: **up to 16 sequences**, **up to 32 steps each**.

### Build order
**＋ Add sequence → choose trigger → stack steps → set looping → ▶ Preview → Save → toggle on/off in the list.**

### The four triggers
| Trigger | Fires when |
|---|---|
| **⏻ Power on** | Once, right after power-up |
| **⎍ Trigger signal** | An external contact turns **on (HIGH)** or **off (LOW)** — each set as its own condition |
| **⎓ Digital signal** | A registered I2C device (motion/light/touch sensor) signals |
| **⏰ Schedule** | At a chosen weekday/time (needs a real-time clock) |

- Only **one enabled sequence per trigger type** fires; saving a duplicate condition is rejected (disabled ones may coexist).
- A trigger wired to **any device** in the group drives the whole group.

### The two step types
- **Effect — timed**: advances after the set **play time**.
- **Effect — one-shot** (Welcome / Fade In / Fade Out): advances **when the effect finishes**.
- **Wait**: holds the previous look for a set time.

**Looping**: "no loop" (hold the last state) or jump back to a specific step (loop a range).

> ⚠️ **Current note**: the Group Wizard's **"sensor (trigger signal)" step does not watch real sensor input — it only advances via the on-screen demo button.** To create a sequence that reacts to a real switch/sensor, build a "Trigger signal" or "Digital signal" sequence **directly in the 🎬 Sequences tab**, not through the wizard. (The sequence engine's trigger behavior itself works correctly.)
