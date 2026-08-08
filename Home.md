# DIYversity 조명 컨트롤러 사용 설명서
### DIYversity Lighting Controller — User Manual

> 고객·설치자를 위한 통합 매뉴얼입니다. / An integrated manual for customers and installers.
> 기준 펌웨어 **v1.0.4** · 언어: 한국어 + English

---

## 한국어

**DIYversity는 한 대로도 완결되고, 여러 대를 묶으면 한 줄처럼 움직이는 LED 라인 컨트롤러입니다.**

컨트롤러 한 대가 LED 스트립 한 줄(**라인**)을 켭니다. 여러 대를 하나의 **그룹**으로 묶으면, 흐르는 연출이 기기 경계를 넘어 끊김 없이 이어지고 모든 기기가 **같은 순간에** 함께 반응합니다. 별도의 컴퓨터나 서버 없이 기기끼리 알아서 동기를 맞춥니다.

![구성 3가지](img/topology.svg)

### 이 매뉴얼에서 찾을 수 있는 것

| 페이지 | 무엇을 다루나 | 대상 |
|---|---|---|
| [[⚡ 빠른 시작|Quick-Start]] | 박스 개봉 → WiFi 연결 → 첫 점등 | 고객 |
| [[🔗 그룹과 기기 등록|Groups-and-Registration]] | 마스터/슬레이브, 기기 추가·제거, 마법사 | 고객·설치자 |
| [[🔄 동기화|Synchronization]] | 왜 함께 움직이는가 (사용자가 할 일 없음) | 고객 |
| [[🎬 시퀀스|Sequences]] | 자동 연출 시나리오 만들기 | 고객·설치자 |
| [[📏 자동 길이 감지|Auto-Length]] | LED 개수 자동 측정 | 설치자 |
| [[🔌 전원 보호|Power-Protection]] | 밝기 자동 제한과 과전류 차단 | 설치자·고객 |
| [[⬆️ 펌웨어 업데이트|Firmware-Update]] | 최신 펌웨어로 갱신 | 고객·설치자 |
| [[🖥️ 웹 UI 안내|Web-UI-Guide]] | 화면별 버튼·설정 안내 | 전체 |
| [[🛠️ 공장초기화·문제해결|Factory-Reset-and-Troubleshooting]] | 초기화 버튼과 흔한 문제 | 설치자·고객 |
| [[📖 용어집|Glossary]] | 마스터/슬레이브/그룹/시퀀스 등 용어 | 전체 |

### 가장 먼저 알아둘 3가지

1. **마스터와 슬레이브** — 그룹의 기준이 되는 한 대가 **마스터**, 나머지가 **슬레이브**입니다. 역할은 자동으로 정해집니다.
2. **설정은 마스터 화면에서** — 그룹·시퀀스·업데이트 같은 조작은 반드시 **마스터** 기기의 화면에서 하세요. 슬레이브 화면에서는 조명만 조작합니다.
3. **초기화 버튼** — 문제가 생기면 기기의 초기화 버튼을 **켜진 상태에서 5초** 눌러 공장 상태로 되돌릴 수 있습니다. ([[자세히|Factory-Reset-and-Troubleshooting]])

---

## English

**DIYversity is an LED line controller that works on its own and, when several are grouped, behaves like one continuous strip.**

One controller drives one LED strip (a **line**). Group several together and flowing effects continue seamlessly across device boundaries, with every device reacting at **the same instant** — no PC or server required; the devices synchronize themselves.

### What's in this manual

| Page | Topic | Audience |
|---|---|---|
| [[Quick Start|Quick-Start]] | Unbox → connect WiFi → first light | Customer |
| [[Groups & Registration|Groups-and-Registration]] | Master/slave, add/remove, wizard | Customer · Installer |
| [[Synchronization|Synchronization]] | Why devices move together (nothing to set) | Customer |
| [[Sequences|Sequences]] | Build automatic effect scenarios | Customer · Installer |
| [[Auto-Length|Auto-Length]] | Auto-measure the number of LEDs | Installer |
| [[Power Protection|Power-Protection]] | Auto brightness limit & overcurrent cutoff | Installer · Customer |
| [[Firmware Update|Firmware-Update]] | Update to the latest firmware | Customer · Installer |
| [[Web UI Guide|Web-UI-Guide]] | Every screen, button and setting | Everyone |
| [[Factory Reset & Troubleshooting|Factory-Reset-and-Troubleshooting]] | Reset button & common problems | Installer · Customer |
| [[Glossary|Glossary]] | Master/slave/group/sequence terms | Everyone |

### Three things to know first

1. **Master and slave** — one device is the group's reference (**master**); the rest are **slaves**. Roles are assigned automatically.
2. **Configure from the master** — do group/sequence/update actions on the **master** device's screen. On a slave's screen, use light control only.
3. **Reset button** — if something goes wrong, hold the device's reset button for **5 seconds while it is powered on** to return to factory state. ([[details|Factory-Reset-and-Troubleshooting]])
