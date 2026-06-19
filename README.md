<div align="center">

# ⚛️ Electromagnetism Distilled

### 맥스웰 방정식을 **외워서 푸는 것** 과,

$$\nabla\times\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}\;\;\xrightarrow{\;\rho=0,\,\mathbf J=0\;}\;\;\nabla^2\mathbf E=\frac1{c^2}\frac{\partial^2\mathbf E}{\partial t^2}$$

### **네 개의 방정식이 어떻게 빛을 예언하는지** — 진공에서 파동방정식으로 합쳐지고

### $c=1/\sqrt{\varepsilon_0\mu_0}$ 가 나오는 과정을 — 유도하는 것은 **다르다.**

<br/>

> *"전기장·자기장이 있다" 고 **말하는 것** 과,*
>
> $$\mathbf S=\frac1{\mu_0}\mathbf E\times\mathbf B,\qquad \mathbf g=\varepsilon_0\,\mathbf E\times\mathbf B$$
>
> *장(field)이 *비유가 아니라 존재* 임을 — 에너지와 운동량을 나르고(포인팅·응력텐서), 원천이 사라져도 스스로 전파함을 — 아는 것은 다르다.*
>
> *벡터 퍼텐셜 $\mathbf A$ 를 **계산 편의로 쓰는 것** 과,*
>
> $$\mathbf A\to\mathbf A+\nabla\chi,\quad \phi\to\phi-\frac{\partial\chi}{\partial t}\;\;\Rightarrow\;\;\mathbf E,\mathbf B\ \text{불변}$$
>
> *게이지 자유도가 왜 "측정 불가능한 것은 물리가 아니다" 의 교과서 사례이고, 국소 $U(1)$ 대칭이 어떻게 전자기를 *지정* 하는지 아는 것은 다르다.*
>
> *전기와 자기를 **따로 배우는 것** 과,*
>
> $$F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu,\qquad S=-\tfrac14\!\int F_{\mu\nu}F^{\mu\nu}\,d^4x$$
>
> *둘이 사실 *하나* 이며(한 관성계의 전기장이 다른 계에선 자기장), 상대론적 공변 형식이 통합을 드러내고, 변분이 맥스웰을 낳음을 아는 것은 다르다.*

<br/>

**네 방정식이 빛을 예언한다** — 장(field)은 실재이고, 게이지 대칭이 전자기를 지정하며, 전기와 자기는 상대성으로 하나가 된다. 그리고 게이지 원리는 표준모형으로 가는 문이다.

<br/>

**다루는 구조 (원천 → 빛 → 게이지 → 통합순)**

원격작용 vs 장 · 쿨롱 역제곱 · 가우스 법칙 · 스칼라 퍼텐셜 · $\nabla\cdot\mathbf B=0$ · 앙페르 법칙 · 변위전류 · 패러데이 유도 · 전하 보존 · 경계조건 · 파동방정식 · $c=1/\sqrt{\varepsilon_0\mu_0}$ · 횡파·편광 · 포인팅 벡터 · 맥스웰 응력텐서 · 쌍극자 복사·라모 · 벡터/스칼라 퍼텐셜 · 게이지 자유도 · 쿨롱·로런츠 게이지 · $U(1)$ 게이지 원리 · 아로노프–봄 · 전기=자기(상대성) · $A^\mu$·$F_{\mu\nu}$ · 로런츠 변환 장 · 전자기 라그랑지안 · 에너지–운동량 텐서 · 체렌코프·싱크로트론 · 유전체·분극 · 자성체·강자성 · 분산·굴절률 · 크라머스–크로니히 · 도파관·플라스마 · FDTD · 경계값 완화법 · 복사 패턴 · QED 다리

<br/>

**핵심 질문**

> **네 방정식은 무엇을 예언하고, 장은 어디까지 실재이며, 게이지가 무엇을 지정하는가?** 이 레포는 **"맥스웰 방정식을 안다"** 를 금지하고, 진공 맥스웰에서 파동방정식과 $c$ 를 *끌어내며*, 장이 에너지·운동량을 나르는 실재임을 포인팅·응력텐서로 보이고, 게이지 자유도가 "측정 불가는 물리 아님" 의 사례임을 명시하며, 전기와 자기가 $F_{\mu\nu}$ 하나로 통합됨을 — **원리 식별 → 제1원리 유도 → 실험 증거 → 경계 진단** 을 한 줄씩 — 보입니다. 그리고 고전 전자기가 깨지는 곳(복사반작용·강한 장·점전하 자기에너지 발산)에 **새 물리(QED·게이지 이론)** 가 있음을 위 레이어로 화살표 합니다.

<br/>

[![Physis](https://img.shields.io/badge/Physis-L1_전자기-6366f1?style=flat-square&logo=atom&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-37개-6366f1?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Derivations](https://img.shields.io/badge/유도(□)-335개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-65개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-111개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Derive, don't accept.***
*From the fewest principles, the widest world.*

</div>

---

## 🎯 이 레포에 대하여

전자기를 다루는 자료는 대부분 **"맥스웰 방정식이 이렇게 생겼다"** 또는 **"이 문제를 이렇게 푼다"** 에서 멈춥니다. 하지만 네 방정식이 *왜* 빛을 예언하는지(진공에서 파동방정식으로 합쳐짐, 변위전류가 핵심), 장(field)이 *왜* 비유가 아니라 실재인지(에너지·운동량을 나르고 지연되어 전파), 게이지 자유도가 *왜* "측정 불가는 물리 아님" 의 사례인지, 전기와 자기가 *어떻게* 상대성으로 하나가 되는지 — 이런 "왜" 와 "어떻게" 는 제대로 설명되지 않습니다.

이 레포는 **전자기를 제1원리에서 유도 가능한 구조** 로 환원합니다. 모든 결과에 **출발 원리(맥스웰/게이지/변분) · 유도 단계 · 실험 증거 · 깨지는 조건** 을 명시하고, numpy·scipy 수치 실험(FDTD·경계값 완화법·게이지 불변량·복사 패턴)으로 그 주장을 눈으로 검증합니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "맥스웰 방정식은 네 개다" | **네 방정식이 빛을 예언** — 진공($\rho=0,\mathbf J=0$)에서 $\nabla\times$ 취하고 대입 → $\nabla^2\mathbf E=\tfrac1{c^2}\partial_t^2\mathbf E$. 변위전류가 *없으면* 파동도 없음. 빛은 전자기파일 수밖에 없다 $\square$ |
| "$c$ 는 $3\times10^8$ m/s" | **$c$ 의 정체** — $c=1/\sqrt{\varepsilon_0\mu_0}$, 두 정전기·정자기 상수로부터 빛의 속도가 *나온다*. CODATA 값으로 수치 복원 $\square$ |
| "전기장·자기장이 있다" | **장은 실재** — 포인팅 $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$ (에너지 흐름), 운동량 밀도 $\mathbf g=\varepsilon_0\mathbf E\times\mathbf B$ (복사압), 응력텐서 $T_{ij}$ (힘 전달). 원천이 사라져도 장은 스스로 전파 $\square$ |
| "$\mathbf B=\nabla\times\mathbf A$ 로 두면 편하다" | **게이지 자유도 = 측정 불가는 물리 아님** — $\mathbf A\to\mathbf A+\nabla\chi$ 가 $\mathbf E,\mathbf B$ 를 안 바꾼다. 퍼텐셜은 임의, 장은 관측 가능. "측정 가능한 것만 물리"(→ L0 measurement) $\square$ |
| "게이지는 고정하면 된다" | **게이지가 전자기를 *지정*** — 국소 $U(1)$ 대칭을 요구하면 공변미분 $D_\mu=\partial_\mu+iqA_\mu$ 가 강제되고 전자기 상호작용이 *나온다*. 표준모형으로 가는 문(→ L0 symmetry, → L3) $\square$ |
| "아로노프–봄은 신기한 현상" | **퍼텐셜의 실재성** — 장이 0 인 영역에서도 $\oint\mathbf A\cdot d\boldsymbol\ell$ 가 간섭 위상을 바꾼다. 게이지 *불변량*(자속)이 물리, 국소 $\mathbf A$ 는 아님(→ L3) $\square$ |
| "전기와 자기는 다른 힘" | **전기·자기는 하나** — 정지 전하는 $\mathbf E$ 만, 운동 전하는 $\mathbf E+\mathbf B$. 로런츠 변환이 둘을 섞는다 → $F_{\mu\nu}$ 하나로 통합. 자기는 전기의 상대론적 효과(→ L4) $\square$ |
| "전자기 작용은 외워라" | **변분 → 맥스웰** — $S=-\tfrac14\int F_{\mu\nu}F^{\mu\nu}d^4x$ 의 오일러–라그랑주가 맥스웰 두 방정식, 나머지 둘은 비앙키 항등식(→ L0 variational) $\square$ |
| "전하 보존은 가정" | **맥스웰에 *내장*** — $\nabla\times\mathbf B$ 식에 발산 취하면 $\partial_t\rho+\nabla\cdot\mathbf J=0$ 가 자동. 변위전류가 *없으면* 전하 보존이 깨진다(→ L0 symmetry) $\square$ |
| 방법 나열 | numpy/scipy 로 **1D 맥스웰 FDTD(Yee 격자)·펄스 $c$ 전파** · **라플라스 완화법 경계값** · **게이지 변환 후 $\mathbf E,\mathbf B$ 불변 수치 확인** · **쌍극자 복사 패턴($\sin\theta$ 도넛)** · **플라스마 분산관계·차단 진동수** 를 직접 구현해 물리적 주장을 눈으로 확인 |

---

## 📌 Physis 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L1 (이 레이어) ────────────────┐
[L0 symmetry-conservation]┤                                                │
   게이지·U(1)·전하보존    │   ⚛️  Electromagnetism Distilled               │
[L0 measurement]        ──┤   "네 방정식이 빛을 예언한다"                   │
   게이지 자유도=측정불가  │   "장은 실재 · 게이지가 전자기를 지정"          │
[L0 variational]        ──┤   "전기와 자기는 하나"                          │
   -¼F²의 변분            └────────────────────────┬───────────────────────┘
                                                   │  고전 전자기가 깨지는 곳 = 새 물리
        ┌──────────────────────────────────────────┼─────────────────────────────────┐
        ▼                       ▼                   ▼                  ▼                ▼
[L1 oscillations·waves]  [L1 classical-field]  [L4 relativity·GR]  [L3 QFT·표준모형]  [L6 symmetry]
 파동방정식·편광          전자기장의 장론적 형식  전기=자기 · 중력원    QED·광자·게이지     U(1)이 회수되는 곳
 횡파·분산                하전입자 동역학         F_μν · T_μν          장의 양자화·재규격화 일반화 SU(2)×U(1)×SU(3)
```

> ⚠️ **선행 학습 (L0)**: 이 레포는 **symmetry-conservation-distilled** (게이지 대칭·$U(1)$·전하 보존) 를 **필수** 로 전제합니다. **variational-principles-distilled** (전자기 라그랑지안 $-\tfrac14 F_{\mu\nu}F^{\mu\nu}$ 의 변분) 과 **measurement-uncertainty-distilled** (게이지 자유도 = 관측 불가) 를 병행하면 Chapter 4·5 가 자연스럽습니다. 파동방정식의 수학은 **oscillations-waves-distilled** (L1) 와 교차합니다.

> 🤝 **L1 내부 시너지**: **classical-field-theory-distilled** — 전자기장의 완전한 장론적 형식, **classical-mechanics-distilled** — 로런츠 힘 아래 하전입자 동역학. 본문은 자족적으로 전개되지만 이 둘과 언어를 공유합니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 5 의 $F_{\mu\nu}$·로런츠 변환은 **L4 special-relativity** (전기와 자기는 하나, 전자기가 상대성을 *강제*) 와 **L4 general-relativity** (전자기 에너지–운동량 텐서가 중력원) 로, Chapter 4 의 $U(1)$ 게이지 원리는 **L3 quantum-field-theory** (QED·광자·장의 양자화) 와 **L3 standard-model** ($SU(2)\times U(1)\times SU(3)$ 로의 일반화) 로, 매질의 자성·초전도는 **L3 emergent-quantum-matter** (창발 게이지장) 로, 그리고 $U(1)$ 게이지는 **L6 symmetry-everywhere** 에서 *다시* 회수됩니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 일부 주제 — **고전 복사반작용(아브라함–로런츠)의 병리**, **점전하 자기에너지 발산**, **강한 장에서의 양자전기역학적 보정** — 는 고전 전자기의 *경계* 이며 양자 이론을 요구합니다. 레포는 "전자기는 완결됐다" 가 아니라 **"네 방정식이 어디까지 예언하고 어디서 깨지는가의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-장이라는_존재론-6366f1?style=for-the-badge)](./ch1-field-ontology/01-action-at-distance-vs-field.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-맥스웰_조립-6366f1?style=for-the-badge)](./ch2-maxwell-assembly/01-ampere-law-flaw.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-빛의_필연-6366f1?style=for-the-badge)](./ch3-light-inevitable/01-wave-equation.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-게이지와_퍼텐셜-6366f1?style=for-the-badge)](./ch4-gauge-potential/01-vector-scalar-potential.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-상대론적_전자기-6366f1?style=for-the-badge)](./ch5-relativistic-em/01-electric-magnetic-one.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-매질_속_전자기-6366f1?style=for-the-badge)](./ch6-media/01-dielectrics-polarization.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-6366f1?style=for-the-badge)](./ch7-synthesis-numerical/01-fdtd.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 37개 문서**

<br/>

### 🔹 Chapter 1: 장(field)이라는 존재론

> **핵심 질문:** 원격작용(action at a distance)은 왜 불편한가 — 장은 왜 *실재* 인가(에너지·운동량을 나르고 지연되어 전파)? 쿨롱의 역제곱은 무엇을 뜻하고, 가우스 법칙과 어떻게 동치인가? 정전기에서 $\nabla\times\mathbf E=0$ 이 스칼라 퍼텐셜을 허락하는 이유는? 그리고 $\nabla\cdot\mathbf B=0$ — 자기홀극은 왜 없는가?

<details>
<summary><b>원격작용 vs 장부터 자기장의 수수께끼까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 원격작용 vs 장](./ch1-field-ontology/01-action-at-distance-vs-field.md) | **장의 존재론** — 뉴턴 중력의 즉시작용이 주는 불편함, 정보 전달의 지연. 장이 에너지·운동량을 나르고 원천 없이 전파하는 *실재* 임. 근접작용(field) 패러다임의 출발 |
| [02. 전하와 쿨롱](./ch1-field-ontology/02-charge-and-coulomb.md) | **역제곱의 의미** — $\mathbf F=\tfrac{q_1q_2}{4\pi\varepsilon_0 r^2}\hat{\mathbf r}$, 중첩원리(선형성). 전하의 양자화 맛보기($e$ 의 보편성). 시험전하로 장을 정의 $\square$ |
| [03. 전기장과 가우스 법칙](./ch1-field-ontology/03-electric-field-gauss.md) | **플럭스 ↔ 발산** — $\oint\mathbf E\cdot d\mathbf A=Q/\varepsilon_0 \Leftrightarrow \nabla\cdot\mathbf E=\rho/\varepsilon_0$. 역제곱과 가우스 법칙의 동치(입체각). 대칭(구·원통·평면) 활용 $\square$ |
| [04. 전위와 보존성](./ch1-field-ontology/04-potential-conservative.md) | **스칼라 퍼텐셜** — 정전기 $\nabla\times\mathbf E=0\Rightarrow\mathbf E=-\nabla\phi$. 경로 독립·보존장, 정전 에너지 $U=\tfrac{\varepsilon_0}2\int E^2dV$. 퍼텐셜은 계산 도구이자 에너지 $\square$ |
| [05. 자기장의 수수께끼](./ch1-field-ontology/05-magnetic-field-mystery.md) | **$\nabla\cdot\mathbf B=0$** — 자기홀극이 없다는 진술. 자기력선은 닫힌 고리. 만약 홀극이 있다면(디랙 양자화 예고 → L3). 전기와의 비대칭이 던지는 질문 |

</details>

<br/>

### 🔹 Chapter 2: 맥스웰 방정식의 조립

> **핵심 질문:** 정상전류의 앙페르 법칙은 어디서 *모순* 을 일으키는가(연속성과의 충돌)? 변위전류 $\varepsilon_0\partial_t\mathbf E$ 는 *왜* 필요한가 — 전하 보존의 요구? 패러데이 유도에서 운동기전력과 변환기전력은 같은가 다른가? 네 방정식이 완성되면 전하 보존이 *내장* 됨은 어떻게 보이는가? 매질 계면에서 장은 어떻게 거동하는가?

<details>
<summary><b>앙페르 법칙의 결함부터 경계조건까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 앙페르 법칙과 그 결함](./ch2-maxwell-assembly/01-ampere-law-flaw.md) | **모순의 발견** — $\nabla\times\mathbf B=\mu_0\mathbf J$ 에 발산 취하면 $\nabla\cdot\mathbf J=0$ 강제. 충전 중인 축전기에서 전류 연속성과 충돌. 정상전류 가정의 한계 $\square$ |
| [02. 변위전류](./ch2-maxwell-assembly/02-displacement-current.md) | **맥스웰의 수정** — $\mathbf J\to\mathbf J+\varepsilon_0\partial_t\mathbf E$. 전하 보존이 *요구* 한다. 축전기 틈의 자기장으로 검증. 변위전류가 빛을 가능케 함(→ Ch3) $\square$ |
| [03. 패러데이 법칙](./ch2-maxwell-assembly/03-faraday-law.md) | **전자기 유도** — $\nabla\times\mathbf E=-\partial_t\mathbf B$. 운동기전력 vs 변환기전력의 통합, 렌츠 법칙(에너지 보존·부호). 변하는 $\mathbf B$ 가 $\mathbf E$ 를 만든다 $\square$ |
| [04. 네 방정식의 완성](./ch2-maxwell-assembly/04-four-equations.md) | **미분형·적분형** — 가우스·$\nabla\cdot\mathbf B=0$·패러데이·앙페르–맥스웰. 각 방정식의 물리적 내용. 원천 방정식 둘 + 구조 방정식 둘 $\square$ |
| [05. 전하 보존과 연속방정식](./ch2-maxwell-assembly/05-charge-conservation.md) | **맥스웰에 *내장*** — 앙페르–맥스웰에 발산 → $\partial_t\rho+\nabla\cdot\mathbf J=0$ 자동. 변위전류 없이는 깨진다. $U(1)$ 대칭의 보존류(→ L0 symmetry) $\square$ |
| [06. 경계조건](./ch2-maxwell-assembly/06-boundary-conditions.md) | **계면에서의 장** — $E_\parallel$·$B_\perp$ 연속, $D_\perp$·$H_\parallel$ 점프(면전하·면전류). 도체·유전체 경계, 굴절·반사의 토대 $\square$ |

</details>

<br/>

### 🔹 Chapter 3: 빛의 필연

> **핵심 질문:** 진공 맥스웰에서 파동방정식은 *어떻게* 출현하는가(제1원리 유도)? $c=1/\sqrt{\varepsilon_0\mu_0}$ — 빛이 전자기파일 수밖에 없는 이유는? 전자기파는 왜 횡파이고 $\mathbf E\perp\mathbf B\perp\mathbf k$ 인가, 편광 상태는? 포인팅 벡터와 응력텐서는 장이 에너지·운동량을 나름을 어떻게 보이는가? 가속하는 전하는 *왜* 빛을 내는가(라모)?

<details>
<summary><b>파동방정식의 출현부터 복사까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 파동방정식의 출현](./ch3-light-inevitable/01-wave-equation.md) | **제1원리 유도** — 진공 맥스웰에 $\nabla\times$ 취하고 대입 → $\nabla^2\mathbf E=\tfrac1{c^2}\partial_t^2\mathbf E$. 변위전류가 핵심 고리. 빛은 네 방정식의 *필연* $\square$ |
| [02. $c$ 의 정체](./ch3-light-inevitable/02-speed-of-light.md) | **$c=1/\sqrt{\varepsilon_0\mu_0}$** — 정전기·정자기 상수에서 빛의 속도가 나옴. CODATA 값으로 $2.998\times10^8$ m/s 수치 복원. 빛 = 전자기파의 증명 $\square$ |
| [03. 전자기파의 구조](./ch3-light-inevitable/03-em-wave-structure.md) | **횡파·편광** — $\mathbf E\perp\mathbf B\perp\mathbf k$, $|\mathbf E|=c|\mathbf B|$. 선형·원형·타원 편광, 스토크스 파라미터. 평면파 해의 구조 $\square$ |
| [04. 에너지·운동량](./ch3-light-inevitable/04-energy-momentum.md) | **장이 운동량을 나른다** — 포인팅 $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$, 운동량 밀도 $\varepsilon_0\mathbf E\times\mathbf B$, 복사압, 맥스웰 응력텐서 $T_{ij}$. 장은 실재 $\square$ |
| [05. 복사](./ch3-light-inevitable/05-radiation.md) | **가속 전하가 빛을 낸다** — 쌍극자 복사장 $\propto\sin\theta/r$, 라모 공식 $P=\tfrac{q^2a^2}{6\pi\varepsilon_0c^3}$. **경계**: 복사반작용(아브라함–로런츠)의 병리(→ L3) $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 게이지와 퍼텐셜

> **핵심 질문:** 장을 퍼텐셜 $(\mathbf A,\phi)$ 로 표현하면 무엇이 보이는가? 게이지 변환 $\mathbf A\to\mathbf A+\nabla\chi$ 가 물리를 안 바꾼다는 것은 *왜* "측정 불가는 물리 아님" 인가? 쿨롱·로런츠 게이지는 각각 무엇에 쓸모 있는가? 국소 $U(1)$ 대칭이 어떻게 전자기를 *지정* 하는가(게이지 원리)? 아로노프–봄 효과는 퍼텐셜이 장보다 근본적임을 뜻하는가?

<details>
<summary><b>벡터·스칼라 퍼텐셜부터 아로노프–봄까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 벡터·스칼라 퍼텐셜](./ch4-gauge-potential/01-vector-scalar-potential.md) | **퍼텐셜 표현** — $\nabla\cdot\mathbf B=0\Rightarrow\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$. 구조 방정식 둘이 자동 만족. 6 성분 장 → 4 성분 퍼텐셜(→ L0 symmetry) $\square$ |
| [02. 게이지 자유도](./ch4-gauge-potential/02-gauge-freedom.md) | **측정 불가는 물리 아님** — $\mathbf A\to\mathbf A+\nabla\chi$, $\phi\to\phi-\partial_t\chi$ 에서 $\mathbf E,\mathbf B$ 불변. 퍼텐셜은 임의, 장만 관측 가능(→ L0 measurement) $\square$ |
| [03. 게이지 고정](./ch4-gauge-potential/03-gauge-fixing.md) | **쿨롱 vs 로런츠** — 쿨롱 $\nabla\cdot\mathbf A=0$(순간 퍼텐셜, 비상대론적 편의), 로런츠 $\partial_\mu A^\mu=0$(공변, 파동방정식 분리). 각각의 쓸모와 한계 $\square$ |
| [04. 게이지 원리 예고](./ch4-gauge-potential/04-gauge-principle.md) | **$U(1)$ 이 전자기를 *지정*** — 국소 위상 대칭 요구 → 공변미분 $D_\mu=\partial_\mu+iqA_\mu$ 강제 → 전자기 상호작용 출현. 표준모형의 문(→ L0 symmetry, → L3) $\square$ |
| [05. 아로노프–봄 효과](./ch4-gauge-potential/05-aharonov-bohm.md) | **퍼텐셜의 실재성** — $\mathbf B=0$ 영역에서도 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi$ 가 간섭 위상을 이동. 게이지 *불변량*(자속)이 물리, 국소 $\mathbf A$ 는 아님(→ L3) $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 상대론적 전자기

> **핵심 질문:** 한 관성계의 전기장이 다른 계에선 자기장이 된다는 것은 무슨 뜻인가 — 전기와 자기는 *하나* 인가? $A^\mu$ 와 $F_{\mu\nu}$ 로 맥스웰을 공변 형식으로 쓰면 무엇이 단순해지는가? 운동하는 전하의 장은 어떻게 변환(수축)되는가? 전자기 라그랑지안 $-\tfrac14 F^2$ 의 변분이 *어떻게* 맥스웰을 낳는가? 에너지–운동량 텐서는 왜 중력원이 되는가?

<details>
<summary><b>전기·자기 통합부터 복사의 상대론까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 전기와 자기는 하나](./ch5-relativistic-em/01-electric-magnetic-one.md) | **상대성이 둘을 잇는다** — 정지 전하는 $\mathbf E$ 만, 운동 전하는 $\mathbf B$ 도. 한 계의 순수 $\mathbf E$ 가 다른 계에선 $\mathbf E+\mathbf B$. 자기 = 전기의 상대론적 효과(→ L4) $\square$ |
| [02. 4-퍼텐셜과 장텐서](./ch5-relativistic-em/02-four-potential-field-tensor.md) | **공변 형식** — $A^\mu=(\phi/c,\mathbf A)$, $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$. 맥스웰 = $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ + 비앙키. 6 성분이 한 텐서로 $\square$ |
| [03. 로런츠 변환된 장](./ch5-relativistic-em/03-lorentz-transformed-fields.md) | **장의 변환 규칙** — $F_{\mu\nu}$ 의 텐서 변환 → $\mathbf E,\mathbf B$ 의 섞임. 운동 전하 장의 수축(팬케이크). 불변량 $\mathbf E\cdot\mathbf B$, $E^2-c^2B^2$ $\square$ |
| [04. 전자기 라그랑지안](./ch5-relativistic-em/04-em-lagrangian.md) | **변분 → 맥스웰** — $S=-\tfrac14\int F_{\mu\nu}F^{\mu\nu}d^4x-\int J^\mu A_\mu d^4x$. 오일러–라그랑주가 원천 방정식 둘. 게이지 불변 작용(→ L0 variational) $\square$ |
| [05. 에너지–운동량 텐서](./ch5-relativistic-em/05-stress-energy-tensor.md) | **장의 $T^{\mu\nu}$** — 에너지 밀도·포인팅·맥스웰 응력의 공변 통합. $\partial_\mu T^{\mu\nu}=0$(보존). 일반상대성에서 중력원(→ L4 GR) $\square$ |
| [06. 복사의 상대론](./ch5-relativistic-em/06-relativistic-radiation.md) | **가속 전하의 상대론적 빛** — 리에나르–비헤르트 퍼텐셜, 체렌코프(매질 속 $v>c/n$)·싱크로트론 복사. 상대론적 빔 패턴(전방 집중) $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 매질 속 전자기

> **핵심 질문:** 유전체의 분극은 $\mathbf D$ 장과 어떻게 연결되는가(속박전하)? 상자성·반자성·강자성의 차이는, 그리고 강자성은 *왜* 자발 대칭 깨짐인가? 굴절률은 어디서 오고 빛은 매질에서 *왜* 느려지는가? 인과율은 분산을 어떻게 *구속* 하는가(크라머스–크로니히)? 도파관·플라스마의 차단 진동수는?

<details>
<summary><b>유전체와 분극부터 도파관·플라스마까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 유전체와 분극](./ch6-media/01-dielectrics-polarization.md) | **속박전하와 $\mathbf D$** — 분극 $\mathbf P$, $\mathbf D=\varepsilon_0\mathbf E+\mathbf P$, 감수율 $\chi_e$·유전율 $\varepsilon$. 자유전하 vs 속박전하의 분리 $\square$ |
| [02. 자성체](./ch6-media/02-magnetic-materials.md) | **자화와 $\mathbf H$** — 상자성·반자성·강자성, $\mathbf H=\mathbf B/\mu_0-\mathbf M$. **강자성 = 자발 대칭 깨짐**(→ L0 symmetry), 히스테리시스 $\square$ |
| [03. 분산과 굴절률](./ch6-media/03-dispersion-refraction.md) | **빛이 느려지는 기전** — 주파수 의존 $\varepsilon(\omega)$, 로런츠 진동자 모델, $n(\omega)=\sqrt{\varepsilon_r\mu_r}$. 정상·이상 분산 $\square$ |
| [04. 흡수와 인과율](./ch6-media/04-absorption-causality.md) | **크라머스–크로니히** — 인과율 → $\varepsilon$ 의 실·허부가 힐베르트 변환으로 묶임. 흡수(허부)가 분산(실부)을 *구속*. 측정 불가능한 위반은 없다 $\square$ |
| [05. 도파관·플라스마](./ch6-media/05-waveguide-plasma.md) | **차단 진동수** — 도파관 모드 분산관계, 플라스마 $\varepsilon(\omega)=1-\omega_p^2/\omega^2$, $\omega<\omega_p$ 차단(반사). 차원 논증(→ L0 dimensional) $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** Yee 격자 FDTD 로 진공에서 펄스가 *정말* $c$ 로 전파하는가(수치 분산·Courant 안정성)? 라플라스 완화법으로 정전기 경계값을 풀고 분리변수 해와 대조하면? 진동 쌍극자의 복사 패턴(도넛)은 어떻게 그리는가? 전자기는 *어떻게* QED 로 이어지는가(광자·장의 양자화·진공의 비어있지 않음)? 그리고 종합 — 네 방정식이 빛·상대성·게이지를 낳는다?

<details>
<summary><b>맥스웰 수치해부터 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 유도·현상·검증 |
|------|---------------------|
| [01. 맥스웰 수치해 (FDTD)](./ch7-synthesis-numerical/01-fdtd.md) | **Yee 격자 시간영역** — $E_z,H_y$ 를 반격자에서 교대 갱신. 진공 펄스의 $c$ 전파, 수치 분산, Courant 안정성 조건. 파동의 직접 시뮬레이션(Python) $\square$ |
| [02. 정전기·정자기 경계값](./ch7-synthesis-numerical/02-boundary-value.md) | **라플라스 완화법** — 경계 전위 고정 → 자코비/가우스–자이델 반복으로 $\nabla^2\phi=0$. 등전위선·전기장 시각화, 분리변수 해와 대조(Python) $\square$ |
| [03. 복사 패턴 계산](./ch7-synthesis-numerical/03-radiation-pattern.md) | **안테나·쌍극자** — 원거리장 $\propto\sin\theta/r$ 극좌표 플롯(도넛), 라모 총복사 전력 확인, 배열 안테나 간섭 패턴(Python) $\square$ |
| [04. 전자기 → QED 다리](./ch7-synthesis-numerical/04-qed-bridge.md) | **장의 양자화 예고** — 광자, $A_\mu$ 의 양자화, 진공이 비어있지 않음(영점요동). 게이지 원리가 QED 로(→ L3 QFT) |
| [05. 종합](./ch7-synthesis-numerical/05-synthesis.md) | **네 방정식이 빛·상대성·게이지를 낳는다** — 장의 실재·게이지의 지정·전기=자기의 통합을 하나로. L1 의 종착, L4·L3·L6 으로의 발사대(→ L0, L4, L3, L6) |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch2-02 의 변위전류를 전하 보존의 *요구* 로 재구성(축전기 틈 자기장 수치 검증), Ch3-01 의 파동방정식 출현을 $\nabla\times(\nabla\times)$ 항등식으로 한 줄씩 명시, Ch3-04 의 응력텐서로 복사압을 정량화, Ch4-04 의 게이지 원리를 공변미분 $D_\mu$ 유도로 보강, Ch5-02 의 $F_{\mu\nu}$ 공변 형식과 비앙키 항등식 분리, Ch6-04 의 크라머스–크로니히를 인과율 → 힐베르트 변환으로 유도, Ch7-01 의 FDTD Courant 안정성·수치 분산을 1D 펄스로 측정 — **10-섹션 Principle → Boundary → Emergence 골격이 전체 37개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Emergence

모든 문서는 **Physis 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Emergence)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 전자기 현상을, 어떤 원리(맥스웰/게이지/변분)에서 유도하나 |
| 2 | 🌍 **어디서 나타나나** | 이 전자기 구조가 작동하는 구체적 장면 |
| 3 | 🔍 **직관의 함정** | "장은 비유"·"퍼텐셜은 가짜" 같은 오해 |
| 4 | ⚙️ **제1원리 유도** | **맥스웰/게이지/변분에서 결과를 끌어낸다** (단계 명시) |
| 5 | 🧪 **실험·관측 증거** | 빛의 속도·복사·편광·아로노프–봄 등 실측 |
| 6 | 🔬 **경계** | 고전 전자기가 깨지는 곳 (복사반작용·강한 장·점전하 발산) |
| 7 | 🧬 **횡단 원리** | 대칭(게이지)·최소작용·정보가 여기서 어떻게 반복되나 |
| 8 | 🪜 **창발** | 위 레이어(상대성·QED·표준모형)에서 무엇이 나타나나 |
| 9 | 📐 **예측·반증** | 분산관계·복사 패턴 등 검증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle — 맥스웰/게이지/변분에서 무엇이 나오나
🔬 Boundary  — 고전 전자기가 깨지는 조건: 복사반작용 · 강한 장 · 점전하 자기에너지 발산
🪜 Emergence — 위 레이어(상대성·QED·표준모형)에서 같은 구조가 낳는 것 + 검증 실험
```

> 📚 **연습문제 총 111개** (37 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 가우스 법칙 대칭 활용부터 변위전류 손 유도, 파동방정식 도출, 게이지 변환 불변성, $F_{\mu\nu}$ 변환, 크라머스–크로니히, FDTD 안정성까지 단계적 심화.
>
> 🧮 **수치 실험 총 65개** (문서당 1~4개 — `### 실험 N` 형식): Python 3 + numpy + scipy + matplotlib. $c$ 복원 · 1D 맥스웰 FDTD · 라플라스 완화법 경계값 · 게이지 불변량 점검 · 쌍극자 복사 패턴 · 플라스마 분산관계. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 유도** 또는 **numpy/scipy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 유도 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **가우스 ↔ 역제곱** | $\oint\mathbf E\cdot d\mathbf A=Q/\varepsilon_0 \Leftrightarrow \nabla\cdot\mathbf E=\rho/\varepsilon_0$ | [Ch1-03](./ch1-field-ontology/03-electric-field-gauss.md) |
| **변위전류의 필연** | $\mathbf J\to\mathbf J+\varepsilon_0\partial_t\mathbf E$ — 전하 보존의 요구 | [Ch2-02](./ch2-maxwell-assembly/02-displacement-current.md) |
| **전하 보존 내장** | $\partial_t\rho+\nabla\cdot\mathbf J=0$ 가 맥스웰에 자동 내장 | [Ch2-05](./ch2-maxwell-assembly/05-charge-conservation.md) |
| **파동방정식 출현** | 진공 맥스웰 → $\nabla^2\mathbf E=\tfrac1{c^2}\partial_t^2\mathbf E$ | [Ch3-01](./ch3-light-inevitable/01-wave-equation.md) |
| **빛의 속도** | $c=1/\sqrt{\varepsilon_0\mu_0}=2.998\times10^8$ m/s | [Ch3-02](./ch3-light-inevitable/02-speed-of-light.md) |
| **포인팅 벡터** | $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$ — 에너지 흐름 | [Ch3-04](./ch3-light-inevitable/04-energy-momentum.md) |
| **라모 공식** | $P=\tfrac{q^2a^2}{6\pi\varepsilon_0c^3}$ — 가속 전하 복사 | [Ch3-05](./ch3-light-inevitable/05-radiation.md) |
| **게이지 불변** | $\mathbf A\to\mathbf A+\nabla\chi$ 에서 $\mathbf E,\mathbf B$ 불변 | [Ch4-02](./ch4-gauge-potential/02-gauge-freedom.md) |
| **게이지 원리** | 국소 $U(1)$ → 공변미분 $D_\mu=\partial_\mu+iqA_\mu$ | [Ch4-04](./ch4-gauge-potential/04-gauge-principle.md) |
| **아로노프–봄 위상** | $\Delta\varphi=\tfrac{q}{\hbar}\oint\mathbf A\cdot d\boldsymbol\ell=\tfrac{q\Phi}{\hbar}$ | [Ch4-05](./ch4-gauge-potential/05-aharonov-bohm.md) |
| **공변 맥스웰** | $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$, $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ | [Ch5-02](./ch5-relativistic-em/02-four-potential-field-tensor.md) |
| **장 불변량** | $E^2-c^2B^2$, $\mathbf E\cdot\mathbf B$ 가 로런츠 불변 | [Ch5-03](./ch5-relativistic-em/03-lorentz-transformed-fields.md) |
| **변분 → 맥스웰** | $S=-\tfrac14\int F_{\mu\nu}F^{\mu\nu}d^4x$ 의 오일러–라그랑주 | [Ch5-04](./ch5-relativistic-em/04-em-lagrangian.md) |
| **에너지–운동량 텐서** | $\partial_\mu T^{\mu\nu}=0$, 중력원(→ L4 GR) | [Ch5-05](./ch5-relativistic-em/05-stress-energy-tensor.md) |
| **크라머스–크로니히** | 인과율 → $\mathrm{Re}\,\varepsilon$ 와 $\mathrm{Im}\,\varepsilon$ 의 힐베르트 변환 | [Ch6-04](./ch6-media/04-absorption-causality.md) |
| **플라스마 차단** | $\varepsilon(\omega)=1-\omega_p^2/\omega^2$, $\omega<\omega_p$ 반사 | [Ch6-05](./ch6-media/05-waveguide-plasma.md) |
| **FDTD $c$ 전파** | Yee 격자 펄스가 $c$ 로 전파, Courant 안정성 | [Ch7-01](./ch7-synthesis-numerical/01-fdtd.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 유도 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 장이라는 존재론 | 5 | 40 | 5 | 15 |
> | Ch2 맥스웰 조립 | 6 | 29 | 9 | 18 |
> | Ch3 빛의 필연 | 5 | 41 | 13 | 15 |
> | Ch4 게이지와 퍼텐셜 | 5 | 34 | 6 | 15 |
> | Ch5 상대론적 전자기 | 6 | 69 | 7 | 18 |
> | Ch6 매질 속 전자기 | 5 | 64 | 9 | 15 |
> | Ch7 종합·계산 | 5 | 58 | 16 | 15 |
> | **합계** | **37** | **335** | **65** | **111** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **111개**, 수치 실험은 문서당 1~4개 (`### 실험 N` 형식) 로 총 **65개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
matplotlib==3.8.0
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 matplotlib==3.8.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — c 복원 (Ch3-02)
#   c = 1/√(ε₀μ₀) 를 CODATA 상수로 계산 → 측정된 광속과 대조
import numpy as np
eps0 = 8.8541878128e-12; mu0 = 1.25663706212e-6
print("c =", 1/np.sqrt(eps0*mu0))      # → 2.998e8 m/s

# 대표 실험 ② — 1D 맥스웰 FDTD (Yee 격자) (Ch7-01)
#   E_z, H_y 를 반격자에서 교대 갱신; 진공 펄스가 c 로 전파하는지 확인
import matplotlib.pyplot as plt
def fdtd1d(N=400, steps=600):
    Ez = np.zeros(N); Hy = np.zeros(N)
    snapshots = []
    for t in range(steps):
        Hy[:-1] += 0.5*(Ez[1:] - Ez[:-1])
        Ez[1:]  += 0.5*(Hy[1:] - Hy[:-1])
        Ez[N//2] += np.exp(-((t-30)/10)**2)        # 가우시안 소스
        if t % 120 == 0:
            snapshots.append(Ez.copy())
    return snapshots

for k, s in enumerate(fdtd1d()):
    plt.plot(s, label=f't={k*120}')
plt.xlabel('x (grid)'); plt.ylabel('E_z'); plt.legend(); plt.grid(alpha=0.3)
plt.title('1D Maxwell FDTD: 펄스가 c 로 양방향 전파 (Courant=0.5)')
plt.show()

# ─────────────────────────────────────────────
# 대표 실험 ③ — 정전기 경계값 (라플라스 완화법) (Ch7-02)
#   경계 전위 고정 → 가우스–자이델 반복으로 ∇²φ=0 → 등전위선·E 시각화
#
# 대표 실험 ④ — 게이지 불변량 점검 (Ch4-02)
#   A → A + ∇χ 변환 후 B=∇×A, E=−∇φ−∂A/∂t 가 불변임을 수치로 확인
#   → "게이지 자유도는 측정 불가, 장은 관측 가능" 시연 (→ L0 measurement)
#
# 대표 실험 ⑤ — 쌍극자 복사 패턴 (Ch7-03)
#   진동 쌍극자의 원거리장 ∝ sin θ / r 를 극좌표로 플롯 (도넛)
#   → 라모 총복사 전력 확인
#
# 대표 실험 ⑥ — 플라스마 분산관계 (Ch6-05)
#   ε(ω)=1−ω_p²/ω² 에서 차단 진동수 ω_p 아래 반사를 수치 확인
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "전자기의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  원격작용 vs 장
       Ch1-03  전기장과 가우스 법칙
Day 2  Ch2-02  변위전류
       Ch2-03  패러데이 법칙
Day 3  Ch2-04  네 방정식의 완성
       Ch3-01  파동방정식의 출현
Day 4  Ch3-02  c 의 정체
       Ch3-03  전자기파의 구조
Day 5  Ch4-02  게이지 자유도
       Ch4-04  게이지 원리 예고
Day 6  Ch5-01  전기와 자기는 하나
       Ch5-02  4-퍼텐셜과 장텐서
Day 7  Ch3-05  복사
       Ch7-05  종합
```

</details>

<details>
<summary><b>🟡 "맥스웰·게이지의 유도를 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 장·맥스웰·빛
  Day 1  Ch1 전체            장의 존재론 + 쿨롱 + 가우스 + 퍼텐셜 + ∇·B=0
  Day 2  Ch2-01~03           앙페르 결함 + 변위전류 + 패러데이
  Day 3  Ch2-04~06           네 방정식 + 전하 보존 + 경계조건
  Day 4  Ch3-01~02           파동방정식 + c 의 정체
  Day 5  Ch3-03~05           구조·편광 + 에너지·운동량 + 복사
  Day 6  Ch4-01~03           퍼텐셜 + 게이지 자유도 + 게이지 고정
  Day 7  Ch4-04~05           게이지 원리 + 아로노프–봄

2주차 — 상대성·매질·종합
  Day 1  Ch5-01~02           전기=자기 + 4-퍼텐셜·F_μν
  Day 2  Ch5-03~04           로런츠 변환 장 + 전자기 라그랑지안
  Day 3  Ch5-05~06           에너지–운동량 텐서 + 복사의 상대론
  Day 4  Ch6-01~03           유전체 + 자성체 + 분산·굴절률
  Day 5  Ch6-04~05           크라머스–크로니히 + 도파관·플라스마
  Day 6  Ch7-01~03           FDTD + 경계값 + 복사 패턴
  Day 7  Ch7-04~05           QED 다리 + 종합
```

</details>

<details>
<summary><b>🔴 "전자기를 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 12~15시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 장이라는 존재론
        → 가우스 법칙 ↔ 역제곱 동치 손 증명
        → 대칭(구·원통·평면)으로 E 계산
        → ∇·B=0 의 의미와 자기홀극 부재

2주차  Chapter 2 — 맥스웰의 조립
        → 앙페르 법칙의 모순(축전기) 진단
        → 변위전류를 전하 보존에서 손 유도
        → 전하 보존이 맥스웰에 내장됨 증명

3주차  Chapter 3 — 빛의 필연
        → 진공 맥스웰 → 파동방정식 한 줄씩 유도
        → c=1/√(ε₀μ₀) 수치 복원
        → 포인팅·응력텐서로 복사압 정량화

4주차  Chapter 4 — 게이지와 퍼텐셜
        → 게이지 변환 불변성 손·수치 확인
        → 쿨롱 vs 로런츠 게이지 비교
        → 국소 U(1) → 공변미분 D_μ 유도

5주차  Chapter 5 — 상대론적 전자기
        → E·B 의 로런츠 변환 손 계산
        → F_μν 공변 맥스웰 + 비앙키
        → -¼F² 변분 → 맥스웰 유도

6주차  Chapter 6 — 매질 속 전자기
        → 로런츠 진동자 모델 → n(ω)
        → 크라머스–크로니히 인과율 유도
        → 플라스마 차단 진동수 + 도파관 모드

7주차  Chapter 7 — 종합·계산
        → Yee 격자 FDTD Courant 안정성 실측
        → 라플라스 완화법 + 분리변수 대조
        → "네 방정식이 빛·상대성·게이지를 낳는다" 종합
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [symmetry-conservation-distilled](https://github.com/iq-ai-lab) | 게이지 대칭 · $U(1)$ · 전하 보존 | **Ch2-05, Ch4-04** (전하 보존·게이지 원리) — **필수 선행** |
| [variational-principles-distilled](https://github.com/iq-ai-lab) | 최소작용 · $-\tfrac14 F^2$ 변분 | **Ch5-04** (전자기 라그랑지안) — 선행 |
| [measurement-uncertainty-distilled](https://github.com/iq-ai-lab) | 측정 가능성 · 관측 불가 | **Ch4-02** (게이지 자유도=측정 불가) — 선행 |
| [oscillations-waves-distilled](https://github.com/iq-ai-lab) | 파동방정식 · 분산 | **Ch3-01·03, Ch6-03** (파동·편광·분산) — 시너지 (L1) |
| [classical-field-theory-distilled](https://github.com/iq-ai-lab) | 전자기장의 장론적 형식 | **Ch5 전체** (공변 형식·작용) — 시너지 (L1) |
| [classical-mechanics-distilled](https://github.com/iq-ai-lab) | 로런츠 힘 · 하전입자 동역학 | **Ch3-05, Ch5-06** (복사·궤도) — 시너지 (L1) |
| [special-relativity-distilled](https://github.com/iq-ai-lab) | 로런츠 변환 · 4-벡터 | **Ch5 전체** (전기=자기) — 창발 (L4) |
| [general-relativity-distilled](https://github.com/iq-ai-lab) | 에너지–운동량 텐서 · 중력원 | **Ch5-05** ($T^{\mu\nu}$) — 창발 (L4) |
| [quantum-field-theory-distilled](https://github.com/iq-ai-lab) | QED · 광자 · 장의 양자화 | **Ch4-04, Ch7-04** (게이지 원리·QED) — 창발 (L3) |
| [standard-model-distilled](https://github.com/iq-ai-lab) | $SU(2)\times U(1)\times SU(3)$ | **Ch4-04** (게이지 원리 일반화) — 창발 (L3) |
| [emergent-quantum-matter-distilled](https://github.com/iq-ai-lab) | 자성 · 초전도 · 창발 게이지장 | **Ch6-02** (강자성=대칭 깨짐) — 창발 (L3) |
| [symmetry-everywhere](https://github.com/iq-ai-lab) | $U(1)$ 게이지가 회수되는 곳 | **Ch4 전체** — 창발 (L6) |

> 💡 이 레포는 **"네 방정식이 빛을 예언하고, 장은 실재이며, 게이지가 전자기를 지정하고, 전기와 자기는 하나다"** 에 집중합니다. L0 의 **symmetry-conservation**(게이지)·**measurement**(게이지 자유도)·**variational**(작용)을 먼저 익히면 Chapter 4(게이지)·Chapter 5(변분·통합)가 자연스럽습니다. 그리고 이 레포에서 만난 $F_{\mu\nu}$·게이지 원리·$T^{\mu\nu}$ 는 위 레이어(**L4 상대성·GR · L3 QED·표준모형 · L6 symmetry-everywhere**)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 전자기의 고전
- **Introduction to Electrodynamics** (David J. Griffiths, 2017) — 전자기의 표준 입문, *이 레포의 골격*
- **Classical Electrodynamics** (J.D. Jackson, 1998) — 깊이의 기준(상대론·복사·매질)
- **The Feynman Lectures on Physics, Vol. II** (Feynman, 특히 Ch.15, 25–28) — 장의 존재론과 게이지의 직관
- **Modern Electrodynamics** (Andrew Zangwill, 2013) — 현대적 표준

### 📐 상대성·게이지
- **Gauge Theories in Particle Physics** (Aitchison & Hey, 2012) — $U(1)$ 게이지가 표준모형으로(→ L3)
- **A Student's Guide to Maxwell's Equations** (Daniel Fleisch, 2008) — 네 방정식의 직관

### 🧮 수학·수치
- **Div, Grad, Curl, and All That** (H.M. Schey, 2004) — 벡터 미적분 직관
- **Computational Electrodynamics: The FDTD Method** (Taflove & Hagness, 2005) — Yee 격자·FDTD의 표준
- **Mathematical Methods for Physicists** (Arfken, Weber, Harris, 2012)

### 🔬 응용·심화
- **Optics** (Eugene Hecht, 2017) — 편광·분산·간섭
- **Principles of Plasma Physics** (Krall & Trivelpiece) — 플라스마 분산·차단

---

<div align="center">

**⚛️ The Knowledge Tetrad**

*Physis 의 모든 문서는 지식이 제 자리를 얻는 네 가지 방식으로 검증된다 —*

**🧩 Derive** (제1원리에서 유도되는가) · **🔬 Boundary** (경계에서 살아남는가) · **🪜 Emergence** (위 레이어에서 창발하는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with ⚛️ by [IQ AI Lab](https://github.com/iq-ai-lab) · **Physis** Layer 1

<br/>

***Derive, don't accept. From the fewest principles, the widest world.***

<br/>

*"맥스웰 방정식을 외워서 푸는 것과 — 진공 맥스웰에서 파동방정식과 $c=1/\sqrt{\varepsilon_0\mu_0}$ 를 손으로 유도하고 · 포인팅 벡터와 응력텐서로 장이 에너지·운동량을 나르는 실재임을 보이며 · 게이지 변환 $\mathbf A\to\mathbf A+\nabla\chi$ 가 $\mathbf E,\mathbf B$ 를 안 바꾼다는 데서 "측정 불가는 물리 아님" 을 읽고 · 국소 $U(1)$ 대칭이 공변미분 $D_\mu$ 를 강제해 전자기를 지정함을 유도하며 · 한 계의 전기장이 다른 계에선 자기장이 되어 $F_{\mu\nu}$ 하나로 통합됨을 로런츠 변환으로 확인하는 것 — 이 모든 '왜' 와 '어떻게' 를 직접 유도할 수 있는 것은 다르다."*

</div>
