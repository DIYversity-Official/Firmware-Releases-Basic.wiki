# ⬆️ 펌웨어 업데이트 (OTA) / Firmware Update

제품 화면에서 버튼 한 번으로 최신 펌웨어를 확인하고 그룹 전체에 적용합니다.
Check for and apply the latest firmware to the whole group, from the product screen.

---

## 한국어

### 실행 방법

**설정 탭 → 시스템 → 펌웨어 → 업데이트** 를 누릅니다.

```mermaid
flowchart TD
  A["업데이트 누름"] --> B["최신 버전 확인 중…"]
  B --> C{"새 버전이<br/>있는가?"}
  C -- "아니오" --> Z["현재 최신 버전입니다"]
  C -- "예" --> D["최신버전 vX.Y.Z 있습니다.<br/>업데이트 하시겠습니까? (예/아니요)"]
  D -- "아니요" --> Z2["아무 일도 없음"]
  D -- "예" --> E["펌웨어 다운로드 (1회)"]
  E --> F["슬레이브부터 한 대씩 적용<br/>→ 마스터가 마지막"]
  F --> G["업데이트 종료 (결과 표시)"]
```

1. **업데이트** 버튼 → 자동으로 최신 버전을 확인합니다.
2. 최신이면 "현재 최신 버전입니다", 새 버전이 있으면 릴리스 노트와 함께 **예 / 아니요**를 묻습니다.
3. **예**를 누르면 펌웨어를 한 번 내려받아, **슬레이브 → 마스터 순서로 한 대씩** 적용합니다. 각 기기는 `전송 중… → 재부팅 확인 중… → 완료 ✓`(또는 `실패 ✗`)로 진행됩니다.
4. 모두 끝나면 **업데이트 종료** 화면에 결과가 표시됩니다.

> **왜 슬레이브가 먼저인가?** 마스터가 마지막까지 살아 있어야 업데이트가 진행되는 동안에도 그룹의 동기와 배치가 유지되기 때문입니다.

### 소요 시간

- 기기 한 대당 최대 **60초**(재부팅 후 새 버전 확인까지) + 다운로드 시간.
- **3대 기준 약 3~4분**입니다. 전송 진행률(%) 표시는 없어 `전송 중…`이 수십 초 머무를 수 있습니다.

### 꼭 지킬 것

- ✅ **반드시 마스터 화면에서 실행하세요.** 슬레이브 화면에서 실행하면 그 슬레이브 한 대만 갱신되고 화면에는 "마스터"로 잘못 표시됩니다.
- ✅ 업데이트 중에는 **창을 닫거나 전원을 끄지 마세요.**
- ✅ 업데이트하는 브라우저(폰/PC)는 **인터넷과 기기 WiFi에 동시에** 닿아 있어야 합니다. (다운로드는 기기가 아니라 브라우저가 합니다.)

### 실패했을 때

| 증상 | 원인·조치 |
|---|---|
| "업데이트 확인 실패" | 인터넷/WiFi 확인 후 재시도 |
| "다운로드 실패" | 인터넷 확인 후 재시도 |
| 특정 기기 `실패 ✗` | 60초 안에 응답 없음(전원·무선·느린 재부팅). **자동 재시도·자동 되돌림은 없습니다** — 그 기기만 나중에 다시 업데이트하세요. |
| 목록에 없는 슬레이브 | IP를 아직 모르는 상태. 그 기기가 WiFi에 붙은 뒤 다시 실행 |
| 중간에 창을 닫음 | 남은 기기는 갱신 안 됨(혼재 버전). 다시 실행하면 됩니다 |

> 안심하세요: 기록 도중 문제가 생겨도 기기는 기존 펌웨어를 유지하고 재부팅하지 않습니다 — **업데이트 실패로 기기가 벽돌이 되지는 않습니다.**

---

## English

### How to run it
Tap **Settings → System → Firmware → Update**.

1. **Update** checks for the latest version automatically.
2. If up to date it says so; if a new version exists it shows the release note and asks **Yes / No**.
3. On **Yes**, it downloads the firmware once and applies it **one device at a time, slaves first, then the master**. Each device shows `Sending… → Verifying reboot… → Done ✓` (or `Failed ✗`).
4. When finished, an **Update complete** screen shows the results.

> **Why slaves first?** The master stays alive until last so the group's sync and layout hold during the update.

### How long it takes
Up to **60 s per device** (until it reports the new version after reboot) plus download time — about **3–4 minutes for 3 devices**. There is no percent bar, so `Sending…` may sit for tens of seconds.

### Must-do
- ✅ **Run it from the master's screen.** From a slave, only that one unit updates and it's mislabeled "master."
- ✅ **Don't close the window or cut power** during the update.
- ✅ The browser (phone/PC) must reach **both the internet and the device WiFi** — the browser does the download, not the device.

### If it fails
- "Check failed" / "Download failed" → verify internet/WiFi and retry.
- A device shows `Failed ✗` → no response within 60 s. **There is no auto-retry or rollback** — just update that device again later.
- A slave missing from the list → its IP isn't known yet; run again after it's on WiFi.
- Closed the window mid-way → remaining devices stay on the old version; just run it again.

> Reassurance: if writing is interrupted, the device keeps its existing firmware and does not reboot — **a failed update will not brick the device.**
