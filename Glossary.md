# 📖 용어집 / Glossary

---

## 한국어

| 용어 | 뜻 |
|---|---|
| **마스터 (Master)** | 그룹의 기준이 되는 컨트롤러. 명령을 내리고 명단을 관리하며 동기 시계를 제공합니다. 누구도 따라가지 않습니다. 그룹에 속하지 않은 기기는 자동으로 자기 자신의 마스터입니다. |
| **슬레이브 (Slave)** | 마스터를 따라 같은 순간에 표시하는 컨트롤러. 마스터 명단에 등록되면 자동으로 슬레이브가 되고, 빠지면 자동으로 마스터로 돌아옵니다. 슬레이브 화면의 조작은 그 기기에만 적용됩니다. |
| **그룹 (Group)** | 함께 움직이는 컨트롤러들의 묶음이자 그 이름. 이름이 다르면 서로 신호를 듣지 않아 같은 공간의 다른 세트와 간섭하지 않습니다. |
| **라인 (Line)** | 컨트롤러 한 대가 켜는 실제 LED 스트립 한 줄. |
| **가상 스트립 (하나로 잇기)** | 그룹 전체를 하나로 이어진 긴 스트립처럼 취급하는 모드. 흐르는 연출이 기기 경계를 넘어 이어집니다. 끄면 미러 모드(모두 같은 연출을 각자 재생). |
| **혼자 / 솔로 (Solo)** | 그룹에는 남되 이어짐 대열에서만 빠지는 멤버. 시작 시점은 그대로 공유하되 연출 전체를 자기 스트립에 재생합니다. |
| **후보 (Candidate)** | 등록 화면에 뜨는, 아직 이 그룹에 속하지 않은 주변 기기. |
| **식별 깜빡임 (Identify)** | 등록 화면에서 기기를 고르면 그 기기가 흰색으로 초당 2회 깜빡이는 것. "저 기기가 맞다"를 눈으로 확인하는 용도. |
| **허브 AP (Hub AP)** | 슬레이브를 거느린 마스터가 상시 여는 자체 WiFi(`DIYversity-<그룹명>`). 공유기 없는 현장의 최종 네트워크이자, 새 기기가 잠시 붙어 공유기 정보를 넘겨받는 통로. |
| **시퀀스 (Sequence)** | "어떤 일이 생기면 → 이 연출들을 이 순서로"를 저장한 것. 트리거는 전원 온·트리거 신호·디지털 신호·스케줄 4종. 마스터에만 저장·실행됩니다. |
| **스텝 (Step)** | 시퀀스의 한 칸. 연출(반복형/단회성) 또는 대기. |
| **자동 길이 감지 (Auto-Length)** | LED를 하나씩 켜 전류 변화를 재서 LED 개수를 자동으로 알아내는 기능. |
| **총개수 / 실동작 개수** | 총개수 = 실제로 달린 픽셀 수(항상 전 구간 전송). 실동작 = 그중 실제로 켜지는 개수. |
| **자동 밝기 제한 (ABL)** | 전류가 정격을 넘지 않도록 밝기를 자동으로 낮추는 보호. |
| **과전류 하드컷** | 정격을 크게 넘는 전류를 감지하면 즉시 출력을 차단하는 최종 안전장치(기본 5,000mA). |
| **공장 초기화** | 초기화 버튼을 켜진 상태에서 5초 눌러 설정·자격증명·프리셋을 지우고 재부팅. 빨강=성공, 앰버=불완전. 시퀀스는 지워지지 않음. |

---

## English

| Term | Meaning |
|---|---|
| **Master** | The group's reference controller — issues commands, manages the roster, provides the sync clock; follows no one. A device not in a group is its own master. |
| **Slave** | A controller that follows the master at the same instant. Added to the roster → becomes a slave; removed → becomes a master again. Actions on a slave's screen affect only that device. |
| **Group** | A set of controllers that move together, and its name. Different names don't hear each other, so nearby sets don't interfere. |
| **Line** | The physical LED strip a single controller drives. |
| **Virtual strip (One strip)** | Treats the whole group as one long continuous strip; flowing effects cross device boundaries. Turn it off for mirror mode (all play the same effect). |
| **Solo** | A member that stays in the group but leaves the continuous line, playing the whole effect on its own strip while still sharing the group's timing. |
| **Candidate** | A nearby device shown on the registration screen that isn't in this group yet. |
| **Identify (blink)** | Selecting a device on the registration screen makes it blink white twice per second, so you can confirm it's the right unit. |
| **Hub AP** | The always-on WiFi (`DIYversity-<group>`) a master with slaves opens — the final network on routerless sites, and the channel a new device briefly joins to receive router credentials. |
| **Sequence** | A saved "when X → play these effects in order." Triggers: power on, trigger signal, digital signal, schedule. Stored and run on the master only. |
| **Step** | One entry in a sequence: an effect (timed/one-shot) or a wait. |
| **Auto-Length** | Auto-detects the LED count by lighting LEDs one by one and measuring current. |
| **Length / VisLen** | Length = physical pixel count (always fully driven); VisLen = how many actually light up. |
| **ABL (Auto Brightness Limiter)** | Protection that lowers brightness so current stays within the rating. |
| **Overcurrent hardcut** | Final safety that cuts output instantly on a large overcurrent (default 5,000 mA). |
| **Factory reset** | Hold the reset button 5 s while powered on to wipe settings/credentials/presets and reboot. Red = success, amber = incomplete. Sequences are not wiped. |
