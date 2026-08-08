# 🛠️ 공장 초기화 · 문제 해결 / Factory Reset & Troubleshooting

---

## 한국어

### 공장 초기화 (초기화 버튼)

기기가 **켜져 있는 상태에서 초기화 버튼을 5초 이상** 누르면 공장 상태로 돌아갑니다.

![공장 초기화](img/factory-reset.svg)

- **5초를 채우면** 삭제를 실행하고, 결과에 따라 스트립 전체가 잠깐 색으로 물든 뒤 재부팅합니다.
  - 🔴 **빨강** = 완전 초기화 성공
  - 🟠 **앰버(주황)** = 일부 파일이 남음 → **다시 한 번 5초** 눌러 재시도
- 스트립에 전원이 안 들어와 색이 안 보여도 초기화 자체는 진행됩니다.

> ⚠️ **전원 인가 순간부터 버튼을 누르고 있으면 안 됩니다** — 기기가 부팅되지 않습니다. 반드시 정상 부팅한 뒤에 누르세요.

**지워지는 것**: WiFi 설정·비밀번호, 역할·그룹·슬레이브 명단, LED 길이, 밝기·연출 기본값, 저장된 프리셋.
**지워지지 않는 것**: **시퀀스**(`/diyseq.json`). 초기화 후에도 남으니, 없애려면 앱의 시퀀스 탭에서 개별 삭제하세요.

**초기화 직후**: 자기 자신이 마스터인 상태로 돌아가고, 자체 AP(`DIYversity-<MAC>`)를 다시 엽니다. 약 12초 뒤 자동 길이 감지가 시작됩니다. [[빠른 시작|Quick-Start]] 절차를 다시 밟으면 됩니다.

### 언제 초기화가 필요한가

1. 마스터가 영구히 사라진 슬레이브(미아 슬레이브)의 유일한 복구 수단 ([[그룹과 기기 등록|Groups-and-Registration]])
2. 잘못된 WiFi 정보를 저장해 접속도 안 되고 AP도 안 뜰 때
3. 기기를 다른 현장으로 옮기거나 재판매할 때
4. 그룹·역할 상태가 꼬여 앱에서 정리되지 않을 때

### 문제 해결

```mermaid
flowchart TD
  A["문제 발생"] --> B{"증상은?"}
  B -- "앱에서 기기가 안 보임" --> C["같은 WiFi인지 확인 →<br/>기기 전원 재투입 →<br/>안 되면 초기화 후 재설정"]
  B -- "한 대만 어긋나 보임" --> D["그 기기 자동 길이 감지 재실행<br/>(스트립 교체 시 필수)"]
  B -- "조명이 갑자기 꺼짐" --> E["과전류 차단일 수 있음 →<br/>전원 재투입 →<br/>반복되면 단락·과부하·LED 개수 점검"]
  B -- "슬레이브 화면 조작이<br/>저장 안 됨" --> F["정상 동작 →<br/>마스터 화면에서 조작"]
  B -- "새 기기가 그룹에<br/>안 붙음" --> G["첫 등록 후 마스터 1회 재부팅 →<br/>같은 WiFi/채널인지 확인"]
```

| 증상 | 조치 |
|---|---|
| 앱에서 기기가 안 보임 | 폰과 기기가 **같은 WiFi**인지 확인 → 기기 전원 재투입 → 그래도 안 되면 초기화 후 재설정 |
| 한 대만 살짝 어긋나 보임 | 그 기기의 **자동 길이 감지**를 다시 실행 (스트립을 바꿨다면 필수) |
| 조명이 갑자기 전부 꺼짐 | 과전류 차단일 수 있음 → **전원 재투입**. 반복되면 단락·과부하·LED 개수 설정 점검 ([[전원 보호|Power-Protection]]) |
| 슬레이브 화면에서 바꾼 게 저장 안 됨 | 정상입니다 — 그룹·설정은 **마스터 화면**에서 하세요 |
| 새 기기가 그룹에 안 붙음 | 첫 슬레이브 등록 직후라면 **마스터를 1회 재부팅**. 그리고 새 기기와 마스터가 같은 WiFi(공유기 채널)인지 확인 |
| 업데이트가 특정 기기에서 실패 | 그 기기만 나중에 다시 업데이트 ([[펌웨어 업데이트|Firmware-Update]]) |
| 마스터가 사라진 슬레이브 | 접근 가능하면 역할을 마스터로, 아니면 **초기화 버튼 5초** |

---

## English

### Factory reset (reset button)
Hold the reset button for **5+ seconds while the device is powered on** to return to factory state.

- After 5 s it wipes, then briefly floods the strip with a color and reboots:
  - 🔴 **Red** = full reset succeeded.
  - 🟠 **Amber** = some files remained → hold **5 s again** to retry.
- The reset still happens even if the rail is off and you can't see the color.

> ⚠️ **Do not hold the button while applying power** — the device won't boot. Press it only after it's running.

**Wiped**: WiFi settings & password, role/group/slave roster, LED length, brightness/effect defaults, saved presets.
**Not wiped**: **sequences** (`/diyseq.json`) — remove them in the app's Sequences tab if needed.

**After reset**: the device becomes its own master, reopens its AP (`DIYversity-<MAC>`), and auto-length runs ~12 s later. Follow [[Quick-Start]] again.

### When you need a reset
1. The only recovery for an orphaned slave whose master is permanently gone ([[Groups-and-Registration]]).
2. Wrong WiFi saved so it neither connects nor opens an AP.
3. Moving the device to another site or reselling.
4. Group/role state is tangled and can't be fixed from the app.

### Troubleshooting
| Symptom | Action |
|---|---|
| Device not visible in the app | Confirm phone & device are on the **same WiFi** → power-cycle the device → reset & reconfigure if needed |
| One device looks slightly out of step | Re-run **Auto-Length** on it (required after replacing a strip) |
| Lights suddenly all off | Possibly an overcurrent cutoff → **power-cycle**; if it repeats, check for a short/overload/wrong LED count ([[Power-Protection]]) |
| Changes on a slave's screen don't stick | Normal — do group/settings on the **master's** screen |
| A new device won't join the group | Right after the first registration, **reboot the master once**; also confirm both are on the same WiFi/channel |
| Update fails on one device | Re-run the update for that device later ([[Firmware-Update]]) |
| Slave whose master is gone | Set its role to master if reachable, otherwise **hold reset 5 s** |
