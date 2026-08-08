# 🔌 전원 보호 (밝기 자동 제한 · 과전류 차단) / Power Protection

컨트롤러가 출력 커넥터 정격 **5A(5,000mA)** 를 넘기지 않도록 스스로를 3중으로 지킵니다.
The controller protects itself in three layers so it never exceeds the **5 A (5,000 mA)** connector rating.

---

## 한국어

![배선 개념도](img/wiring.svg)

### 3단 보호 사다리

LED가 많이 켜질수록 전류가 늘어납니다. 컨트롤러는 다음 순서로 대응합니다.

```mermaid
flowchart TD
  A["출력할 그림 계산"] --> B["1단: 미리 누르기<br/>5A 넘길 그림이면<br/>매 프레임 밝기를 자동 하향"]
  B --> C{"실측 전류가<br/>5A를 넘나?"}
  C -- "아니오" --> Z["정상 출력"]
  C -- "예" --> D["2단: 실측 감광<br/>0.5초마다 10%씩 낮춤<br/>(최저 약 35%)"]
  D --> E{"그래도<br/>급격한 과전류(6.5A)<br/>또는 최저에서도 5A 초과?"}
  E -- "아니오" --> F["4.5A 아래로 안정 →<br/>3.5A 아래 5초 지속 시<br/>서서히 원래 밝기로 복구"]
  E -- "예" --> G["3단: 즉시 출력 차단<br/>(단락 등으로 판단)"]
```

- **1단 — 미리 누르기**: 화면에 그릴 색을 실제로 내보내기 전에 소비 전류를 계산해, 5A를 넘길 그림이면 밝기를 알아서 낮춰 출력합니다. 매 프레임 동작하는 상시 보호입니다.
- **2단 — 실측 감광**: 전류 센서가 실제로 5A 초과를 읽으면 **0.5초마다 10%씩** 출력을 줄여(최저 약 35%) 4.5A 아래로 조입니다. 전류가 3.5A 아래로 **5초간 안정**되면 다시 서서히 원래 밝기로 복구합니다.
- **3단 — 하드컷(차단)**: 급격한 과전류(정격의 1.3배 = **6.5A**)는 감광 없이 **즉시 차단**. 또는 최저 밝기까지 내렸는데도 여전히 5A를 넘으면(= LED가 아니라 배선 단락류로 판단) 약 0.9초 만에 차단합니다.

> **온도·전압 보호는 없습니다.** 판단 근거는 오직 전류(mA)입니다.

### 그룹은 함께 어두워집니다

한 기기가 감광에 들어가면 그 비율이 그룹 전체에 전달되어 **모든 기기가 같은 비율로 어두워집니다.** 긴 라인에서 "가운데 등만 침침"한 현상을 막기 위한 것입니다.

### 사용자가 보는 것

- 감광이 걸리면 화면 상단에 주황색 띠: **"인텔리전트 전류 조정 동작(안전을 위해 최대 밝기를 제한합니다.)"** (설정 탭에서 갱신됩니다.)
- 설정 → 전력 카드에서 **실시간 전류**, 게이지, **한계 5,000 mA**를 볼 수 있습니다. 과전류가 차단되면 **⚠ 과전류 알람 발생 상태** 문구가 표시됩니다.

![설정 탭의 전력 게이지](img/ui-settings.svg)

### 과전류로 차단된 경우 복구

- **스트립 전체가 꺼집니다**(경고 점멸 없음).
- **복구 방법: 컨트롤러 전원을 껐다 켜세요.** (제품 화면에는 알람 해제 버튼이 없습니다.)
- 차단이 반복되면 배선 단락, 과부하, 또는 LED 개수 오설정을 점검하세요.

### 설정 (설치자)

- **기본값 5,000 mA는 출력 커넥터의 정격**입니다. 일반 사용자 화면에는 이 값을 바꾸는 항목이 없습니다(읽기 전용).
- 감시 자체를 끌 수는 없습니다. 값은 1~5,000 mA 범위로만 유효하며, 그 범위를 벗어나면 자동으로 5,000으로 교정됩니다.
- 2·3단 보호는 내부 전류 센서(INA226)가 있어야 동작합니다. 센서가 없으면 1단(계산 기반)만 동작합니다.

---

## English

### The three-tier ladder
- **Tier 1 — predictive**: before sending a frame, the controller computes its current draw and dims automatically if the frame would exceed 5 A. Runs every frame, always on.
- **Tier 2 — measured dimming**: if the sensor actually reads over 5 A, it reduces output **by 10% every 0.5 s** (down to ~35%) until below 4.5 A. Once current stays **below 3.5 A for 5 s**, it gradually restores brightness.
- **Tier 3 — hard cutoff**: a sharp overcurrent (1.3× rating = **6.5 A**) cuts output **instantly**. Also, if brightness is already at the floor but current still exceeds 5 A (i.e. a wiring short, not LEDs), it cuts within ~0.9 s.

> **There is no temperature or voltage protection** — the only signal used is current (mA).

### The group dims together
When one device dims, that ratio is shared across the group so **all devices dim by the same amount**, avoiding a "only the middle looks dim" effect on a long line.

### What you see
- An amber banner appears: **"Intelligent current adjustment active (limiting maximum brightness for safety)."** (It refreshes on the Settings tab.)
- Settings → Power card shows **live current**, a gauge, and **limit 5,000 mA**. If tripped, it shows **⚠ overcurrent alarm**.

### Recovery after a trip
The **whole strip turns off** (no warning flash). **To recover, power-cycle the controller** — there is no alarm-reset button in the product UI. If it keeps tripping, check for a short, overload, or a wrong LED count.

### Configuration (installers)
- The **default 5,000 mA is the output connector's rating**; it is read-only in the normal UI. The watchdog cannot be turned off, and values are clamped to 1–5,000 mA (out-of-range is corrected to 5,000). Tiers 2–3 require the internal current sensor (INA226); without it only Tier 1 (computed) runs.
