# 📏 자동 길이 감지 / Auto-Length

LED를 하나씩 켜 보고 전류 변화를 재서, 스트립에 LED가 몇 개 붙어 있는지 자동으로 알아냅니다.
Lights LEDs one by one and measures current to auto-detect how many LEDs are on the strip.

---

## 한국어

### 무엇을 하나

컨트롤러 내부 전류계가 LED 하나가 켜질 때 늘어나는 전류를 측정해 **스트립의 LED 개수(최대 2000개)를 자동으로 알아냅니다.** 측정된 개수는 저장되어 이후 정확한 밝기 제한과 동기에 사용됩니다.

### 언제 실행되나

- **자동**: 저장된 길이가 없을 때(공장 상태)나 스트립을 교체했을 때, **부팅 약 12초 뒤** 스스로 실행됩니다.
- **수동**: 설정 탭 → **이 제어기 → LED 개수** 행의 **자동 감지** 링크. (그룹의 슬레이브도 마스터 화면에서 대상 칩으로 선택해 실행할 수 있습니다.)

### 측정 중 보게 되는 것

```mermaid
flowchart LR
  A["전체 소등<br/>~1.5초"] --> B["준비<br/>~2초"]
  B --> C["맨 앞 LED 1개<br/>켬/끔 반복 (보정)"]
  C --> D["중간중간 LED 1개씩<br/>켜며 위치 좁힘 (탐색)"]
  D --> E["검증"]
  E --> F["원래 화면으로 복귀<br/>+ 개수 저장"]
```

- 측정 중에는 **조명이 꺼지고 LED가 하나씩만 반짝입니다.** 정상 동작입니다.
- **소요 시간**: 보통 **1분 안팎**, 노이즈가 크면 1~2분, 최대 **4분**에 자동 종료됩니다.

> ⚠️ **측정 중에는 전원을 끄지 마세요.** 스트립이 깜빡이는 것은 고장이 아닙니다.

### 성공 / 실패

| 결과 | 표시 |
|---|---|
| **성공** | 감지된 개수가 LED 개수로 저장되고 화면에 표시됩니다(예: `160 px`). |
| **실패** | "자동 감지 실패 — 직접 입력을 사용해주세요" 토스트. **길이는 바뀌지 않습니다**(엉뚱한 값으로 헤매지 않음). |

### 그룹 슬레이브에서도 정상 동작

이전에는 그룹으로 묶인 슬레이브에서 자동 감지가 항상 실패했지만, **이제 정상 동작합니다.** 마스터 화면에서 슬레이브를 대상으로 선택해 자동 감지를 실행하세요.

### 언제 직접 입력을 쓰나

다음 경우에는 자동 감지가 부정확하거나 실패할 수 있으니, 설정 → LED 개수 → **직접 입력**으로 개수를 넣으세요.

- 스트립이 매우 짧을 때 (LED 1개의 전류 변화가 잡음에 묻힘)
- 같은 출력에 LED 외의 부하가 병렬로 물려 있을 때
- 저전력·특수 픽셀을 쓸 때
- 이미 정확한 개수를 알고 있을 때 (1분 기다릴 이유가 없음)

![LED 길이 3값](img/led-length.svg)

### 안전장치

측정 중에는 밝기가 최대로 올라가고 일반 밝기 제한이 잠시 해제되지만, **별도 감시가 5,000mA 초과를 감지하면 즉시 측정을 중단하고 전원을 차단**합니다. 측정용 임시 설정이 영구 저장되지 않도록도 보호됩니다.

---

## English

### What it does
The controller's current sensor measures the extra current when each LED lights, to **auto-detect the LED count (up to 2000)**. The result is saved and used for accurate brightness limiting and sync.

### When it runs
- **Automatic**: on a factory unit or after replacing a strip, it runs by itself **about 12 s after boot**.
- **Manual**: Settings → **This controller → LED count → Auto-detect**. (You can run it for a slave too, by selecting it with the target chip on the master's screen.)

### What you'll see
The strip goes dark and **single LEDs blink** during measurement — this is normal. It usually takes **about a minute**, up to **4 minutes** before timing out. **Do not cut power during measurement.**

### Success / failure
- **Success**: the detected count is saved and shown (e.g. `160 px`).
- **Failure**: a "detection failed — use manual entry" message; the **length is left unchanged**.

### Works on grouped slaves now
Auto-detect previously always failed on grouped slaves; **it now works.** Select the slave as the target on the master's screen and run it.

### When to enter the length manually
Use Settings → LED count → **Manual entry** when: the strip is very short, non-LED loads share the output, special/low-power pixels are used, or you already know the exact count.

### Safety during measurement
Brightness is forced high and the normal limiter is briefly relaxed, but a separate watchdog **cuts power immediately if it sees more than 5,000 mA**, and temporary measurement settings are prevented from being saved permanently.
