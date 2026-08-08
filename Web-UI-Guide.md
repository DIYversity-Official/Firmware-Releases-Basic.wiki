# 🖥️ 웹 UI 안내 / Web UI Guide

기기 주소(예: `http://4.3.2.1` 또는 앱)로 접속하면 나오는 제품 화면 안내입니다.
A guide to the product screen you get by connecting to the device (e.g. `http://4.3.2.1` or the app).

---

## 한국어

### 공통 규약

- **하단 탭 4개**로 화면을 전환합니다: 💡 **라이트** · 🔗 **그룹 연결** · 🎬 **시퀀스** · ⚙️ **설정**.
- **상단 우측 칩**은 그룹 상태를 보여줍니다 — 예: `● 3대 · 정밀 동기`. (백업 동기 / 마스터 끊김 등으로도 표시됩니다.)
- **토스트**: 조작하면 화면 하단에 잠깐 알림이 뜹니다.
- **시트(패널)**: 아래에서 올라오는 설정 패널. 어두운 배경을 탭하면 닫힙니다.
- **2번 눌러 확인**: 위험한 조작(제거·초기화 등)은 빨간 글씨로 바뀐 뒤 다시 눌러야 실행됩니다.

### 💡 라이트 탭 — 조명 조작

![라이트 탭](img/ui-light.svg)

- **미리보기**: 현재 연출을 보여주는 브라우저 애니메이션(실제 LED가 아님).
- **전원 / 밝기**: 그룹 전체를 켜고 끄고, 밝기를 조절합니다.
- **연출**: 즐겨찾기 타일 3개. **짧게 탭 = 적용**, **길게(0.55초) = 연출 고르기**. 아래에 선택한 연출의 세부 설정(속도·강도·팔레트)이 나옵니다.
- **색상**: 스위치를 켜면 색을 직접 고르고, 끄면 팔레트가 색을 정합니다.

> 💡 웰컴·서서히 밝아짐/어두움 같은 **단회성 연출**은 설정을 바꾸면 한 번 깜빡한 뒤 처음부터 다시 재생됩니다 — 정상입니다.

### 🔗 그룹 연결 탭 — 그룹 관리

- **🪄 그룹연결 마법사** / **＋ 주변 기기 검색**으로 기기를 추가합니다.
- **그룹 이름 변경**, **연결 모드**(하나로 잇기 / 함께 재생), **구성 목록**(순서·방향·혼자·제거)을 관리합니다.
- 자세한 등록 절차는 [[그룹과 기기 등록|Groups-and-Registration]] 참고.

**연결 모드 / Connection mode:**

![연결 모드](img/connection-mode.svg)

![구성 행 해부 + 슬레이브 화면 경고](img/ui-group.svg)

> ⚠️ **슬레이브 기기 화면에서는 조명(라이트 탭)만 사용하세요.** 그룹·시퀀스·설정 조작은 눌려도 저장되지 않고(성공 메시지가 떠도 5초 뒤 원복), 특히 **그룹 이름 변경은 그 기기를 그룹에서 이탈시킵니다.** 이런 조작은 반드시 **마스터 화면**에서 하세요.

### 🎬 시퀀스 탭 — 자동 연출

트리거(전원 온 / 트리거 신호 / 디지털 신호 / 스케줄)와 스텝을 조합해 시나리오를 만듭니다. [[시퀀스|Sequences]] 참고.

### ⚙️ 설정 탭 — 기기 설정

![설정 탭](img/ui-settings.svg)

- **설정 대상**: 상단 칩으로 기기를 고르면 아래 값이 그 기기 것으로 바뀝니다.
- **이 제어기**: 장비 종류, **LED 개수**(자동 감지 / 직접 입력), 역할.
- **전력**: 실시간 전류, 게이지, 한계 5,000 mA. ([[전원 보호|Power-Protection]])
- **시스템**: **펌웨어 업데이트**([[자세히|Firmware-Update]]), **네트워크(WiFi) 변경**.

> 참고: 설정 탭의 "이 제어기" 값은 상단 **설정 대상**에서 고른 기기의 값입니다. 다른 기기를 선택했다면 그 기기의 정보가 표시됩니다.

---

## English

### Common conventions
- **Four bottom tabs**: 💡 Light · 🔗 Group · 🎬 Sequences · ⚙️ Settings.
- **Top-right chip** shows group status, e.g. `● 3 devices · precise sync`.
- **Toast**: a brief notice at the bottom after each action.
- **Sheet**: a panel that slides up; tap the dark backdrop to close.
- **Two-tap confirm**: risky actions (remove, reset) turn red and must be tapped again.

### 💡 Light tab
Preview (a browser animation, not real LEDs); **Power/Brightness** for the whole group; **Effects** (3 favorite tiles — short tap = apply, long-press = pick); **Color** (switch on = pick manually, off = palette decides). One-shot effects (Welcome/Fade) replay from the start after a settings change — that's normal.

### 🔗 Group tab
Add devices via **Wizard** or **Scan**; manage **group name**, **connection mode** (one strip / mirror), and the **device list** (order, direction, solo, remove). See [[Groups-and-Registration]].

> ⚠️ **On a slave device's screen, use the Light tab only.** Group/sequence/settings actions won't stick (they revert after 5 s), and **renaming the group there removes the device from the group.** Do those on the **master's** screen.

### 🎬 Sequences tab
Combine a trigger (power on / trigger signal / digital signal / schedule) with steps. See [[Sequences]].

### ⚙️ Settings tab
- **Target**: pick a device with the top chip; the values below are that device's.
- **This controller**: device type, **LED count** (auto-detect / manual), role.
- **Power**: live current, gauge, 5,000 mA limit. See [[Power-Protection]].
- **System**: **firmware update** (see [[Firmware-Update]]) and **network (WiFi) change**.
