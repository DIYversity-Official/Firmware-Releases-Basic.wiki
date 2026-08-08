# 🔗 그룹과 기기 등록 / Groups & Registration

여러 컨트롤러를 하나의 그룹으로 묶고, 기기를 추가·제거하는 방법입니다.
How to combine controllers into a group and add/remove devices.

---

## 한국어

### 마스터와 슬레이브

- **마스터(Master)** = 그룹의 기준이 되는 한 대. 명령을 내리고 동기 시계를 제공합니다. 누구도 따라가지 않습니다.
- **슬레이브(Slave)** = 마스터를 따라 **같은 순간에** 표시하는 나머지 기기.
- **역할은 자동입니다.** 마스터 명단에 등록되면 그 기기는 자동으로 슬레이브가 되고, 명단에서 빠지면 자동으로 다시 마스터(자기 자신의 1인 그룹)로 돌아옵니다.

### 새 기기를 그룹에 추가하기

마스터가 이미 동작 중이고, 새 기기 한 대를 추가하는 과정입니다. **새 기기에서는 아무 조작도 하지 않습니다.**

```mermaid
flowchart TD
  A["마스터 화면에서<br/>그룹연결 마법사 또는<br/>＋ 주변 기기 검색"] --> B["주변 기기 목록에서<br/>새 기기를 탭"]
  B --> C["선택한 기기의 스트립이<br/>흰색으로 깜빡임 ✨"]
  C --> D{"내가 찾던<br/>그 기기가 맞나?"}
  D -- "맞음" --> E["선택완료 / 추가"]
  D -- "아님" --> B
  E --> F["새 기기가 자동으로<br/>그룹에 합류 (1초 이내)"]
  F --> G["WiFi 미설정이면<br/>공유기 정보까지 자동 전달"]
```

1. **마스터 화면**의 🔗 그룹 연결 탭에서 **🪄 그룹연결 마법사** 또는 **＋ 주변 기기 검색**을 누릅니다.
2. 주변에서 발견된 기기 목록이 뜹니다. 추가할 기기를 **탭**하면 **그 기기의 스트립 전체가 흰색으로 초당 2회 깜빡입니다** — "지금 고른 게 저 기기가 맞다"를 눈으로 확인하는 용도입니다.
3. 맞으면 **선택완료**(마법사) 또는 **추가**를 누릅니다.
4. 새 기기가 스스로 슬레이브로 합류합니다. 보통 **1초 이내**, 무선 상태가 나쁘면 최대 15초쯤 걸립니다.

> 💡 **식별 깜빡임(identify)**: 흰색, 초당 2회, 10초간. 선택하는 동안 계속 유지되고, 등록이 끝나거나 선택을 풀면 즉시 멈춥니다. 이미 등록된 기기는 깜빡이지 않습니다.

> ⚠️ **첫 슬레이브 등록 직후 팁 (공유기 없는 허브 AP 현장)**: 마스터의 자체 WiFi 이름은 부팅 시점에만 정해집니다. 슬레이브가 0대이던 마스터에 **첫 기기를 등록한 직후에는 마스터를 한 번 재부팅**해야 허브 AP 이름이 그룹명으로 바뀌어 자동 합류가 매끄럽게 됩니다. (공유기가 있는 현장에서는 신경 쓸 필요 없습니다.)

- **한 그룹 최대 슬레이브: 8대.**

### "주변 기기(후보)"란?

등록 화면에 뜨는 후보는 **아직 이 그룹에 속하지 않은 주변 기기**입니다. 두 종류가 있습니다.

- **무선으로 들린 기기** — 근처에서 신호가 잡힌 다른 (1인 그룹) 마스터. 60초간 신호가 없으면 목록에서 사라집니다.
- **미구성 기기의 AP** — 아직 설정 안 된 기기가 띄운 `DIYversity-<MAC>` WiFi. 120초 후 숨겨집니다.

### 기기 제거(등록 해제)

- 마스터 화면의 구성 목록에서 해당 기기 행의 **✕**를 누르고, 빨간 **확인**을 2.5초 안에 다시 누릅니다(2번 눌러 확인).
- 제거된 기기는 **공장 상태와 똑같은 단독 기기**로 돌아갑니다. 다시 등록하면 아무 조작 없이 재합류합니다.
- 공유기에 붙어 있던 기기는 재부팅 없이 즉시 단독으로 동작합니다. 허브 AP에 붙어 있던 기기는 자기 AP를 다시 열며 재부팅합니다.

> 참고 — **"혼자(솔로)"는 제거가 아닙니다.** 그룹에는 남아 있되 이어짐 대열에서만 빠져, 연출 전체를 자기 스트립에 재생합니다. 시작 시점은 그대로 그룹과 공유합니다.

![구성 행 해부 + 슬레이브 화면 경고](img/ui-group.svg)

### ⚠️ 반드시 알아둘 한계 — 미아 슬레이브

**마스터가 고장·분실·폐기되어 영구히 돌아오지 않으면, 그 그룹의 슬레이브는 자동으로 복구되지 않습니다.** 슬레이브는 계속 사라진 마스터를 기다리며, 다른 마스터가 새로 입양할 수도 없습니다. 허브 AP 현장이었다면 붙을 WiFi가 사라져 네트워크로 접근조차 안 됩니다.

- **복구 방법**: 공유기에 붙어 접근 가능하면 그 기기 설정에서 역할을 마스터로 되돌립니다. 접근 불가하면 **초기화 버튼 5초 길게 누르기가 유일한 복구 수단**입니다. ([[공장초기화|Factory-Reset-and-Troubleshooting]])

> 📢 **마스터를 교체·폐기할 때는, 없애기 전에 반드시 앱에서 모든 슬레이브를 그룹에서 먼저 해제하세요.**

---

## English

### Master and slave
- **Master** — the group's reference device; issues commands and provides the sync clock; follows no one.
- **Slave** — the other devices, showing the same thing at **the same instant**.
- **Roles are automatic.** Added to the master's roster → becomes a slave. Removed from the roster → becomes its own (1-device) master again.

### Add a new device
Master already running; you add one new unit. **You do nothing on the new device.**

1. On the **master's** 🔗 Group tab, tap **🪄 Group Wizard** or **＋ Scan nearby devices**.
2. A list of nearby devices appears. **Tap** the one to add — **its whole strip blinks white twice per second** so you can visually confirm it's the right unit.
3. If correct, tap **Done** (wizard) or **Add**.
4. The new device joins as a slave by itself — usually within **1 second**, up to ~15 s on poor wireless. If its WiFi wasn't set, the router credentials are handed over automatically too.

> 💡 **Identify blink**: white, 2×/second, for 10 s. It continues while selected and stops the moment registration finishes or you deselect. Already-registered devices don't blink.

> ⚠️ **After adding the first slave (routerless / hub-AP sites)**: the master's own WiFi name is decided only at boot. Right after adding the **first** slave, **reboot the master once** so its hub-AP name becomes the group name and auto-join works smoothly. (Not needed on sites with a router.)

- **Maximum: 8 slaves per group.**

### What are "candidates"?
Nearby devices not yet in this group: **heard over the air** (another 1-device master; drops off the list after 60 s of silence) and **an unconfigured device's AP** (`DIYversity-<MAC>`; hidden after 120 s).

### Remove a device
Tap **✕** on its row, then the red **Confirm** within 2.5 s. A removed device returns to a **factory-like standalone** state and re-joins with no effort if registered again. (Router-connected: no reboot; hub-AP: reboots and reopens its own AP.)

> Note — **"Solo" is not removal.** The device stays in the group but leaves the continuous line, playing the whole effect on its own strip while still sharing the group's timing.

### ⚠️ Known limit — orphaned slave
**If a master is permanently gone (dead/lost/replaced), its slaves do not auto-recover.** A slave keeps waiting for the missing master and cannot be adopted by a new one; on a hub-AP site it becomes unreachable over the network. **Recovery:** set its role back to master if you can still reach it, otherwise the **5-second reset-button hold is the only way** ([[Factory-Reset-and-Troubleshooting]]).

> 📢 **Before replacing/decommissioning a master, remove all its slaves from the group first.**
