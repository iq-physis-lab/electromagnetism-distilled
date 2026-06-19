# 종합 — 네 방정식이 빛·상대성·게이지를 낳는다

*"맥스웰 방정식을 안다" 고 **말하는 것** 과, 네 방정식이 어떻게 빛을 예언하고·장이 실재이며·게이지가 전자기를 지정하고·전기와 자기가 하나임을 — 한 줄의 사슬로 — 꿰는 것은 다르다. 여기가 L1 의 종착이자 L4·L3·L6 의 발사대다.*

---

## 🎯 핵심 질문

이 레포는 한 가지를 금지하며 시작했다 — **"맥스웰 방정식을 안다"**. 대신 네 가지를 *유도*하기로 했다. 빛은 어떻게 필연인가, 장은 어디까지 실재인가, 게이지는 무엇을 지정하는가, 전기와 자기는 왜 하나인가.

이제 종착점에서 묻는다. **네 개의 방정식이 어떻게 — 단 하나의 사슬로 — 빛과 상대성과 게이지를 낳는가?** 그리고 이 사슬은 *어디서 끊기며*, 그 끊긴 자리가 어떻게 위 레이어로 가는 문인가?

이 문서는 새 물리를 유도하지 않는다. 대신 앞선 36 개 문서를 **하나의 논리 구조**로 엮고, L1 의 끝이 L4·L3·L6 의 시작임을 보인다.

세 줄로 압축하면:

$$\boxed{\;\text{네 방정식} \xrightarrow{\nabla\times,\ \rho=J=0} \text{빛}\;}\quad\boxed{\;F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu \Rightarrow \text{전기=자기}\;}\quad\boxed{\;\text{국소 }U(1)\Rightarrow D_\mu \Rightarrow \text{전자기를 지정}\;}$$

---

## 🌍 어디서 나타나나

전자기의 종합은 물리학 전체의 *템플릿*이 되었다.

- **통합의 원형**: 맥스웰이 전기·자기·빛을 하나로 묶은 것은 이후 모든 통합(전약·대통일·중력양자화 시도)의 모범. "서로 다른 현상이 한 구조의 다른 얼굴" 이라는 발상 자체.
- **게이지 원리의 발원**: $U(1)$ 게이지가 표준모형 전체($SU(2)\times U(1)\times SU(3)$)의 청사진(→ L3).
- **장론의 탄생**: "장이 실재" 라는 패러다임이 양자장론·일반상대성의 토대 — 입자가 아니라 장이 근본.
- **상대성의 산파**: 맥스웰이 상대성과 충돌(빛의 속도 불변)한 것이 특수상대성을 *강제*했다(→ L4). 전자기가 상대성을 낳았다.
- **공학의 토대**: 전력·통신·광학·반도체 — 현대 문명의 물질적 기반 전체가 이 네 방정식 위에 있다.

---

## 🔍 직관의 함정

**함정 1 — "맥스웰 방정식은 그냥 실험 요약이다."** 표면적으로는 그렇지만, 이들은 *제약*을 통해 깊은 구조를 드러낸다. 전하 보존이 *내장*되고(→ [Ch2-05](../ch2-maxwell-assembly/05-charge-conservation.md)), 변위전류가 *빛을 가능케 하고*(→ [Ch3-01](../ch3-light-inevitable/01-wave-equation.md)), 게이지 불변이 *형태를 강제*한다(→ [Ch4-04](../ch4-gauge-potential/04-gauge-principle.md)). 우연의 모음이 아니라 한 원리의 표현.

**함정 2 — "전자기는 완결된 죽은 이론이다."** 아니다. 복사반작용의 병리·점전하 발산·강한 장 비선형이 고전 전자기의 *경계*를 그으며, 그 너머에 QED 가 있다(→ [04-qed-bridge](./04-qed-bridge.md)). 완결이 아니라 *지도*다 — 어디까지 맞고 어디서 깨지는지의.

**함정 3 — "전기와 자기는 두 힘이다."** 한 관성계의 전기장이 다른 계에선 자기장이다(→ [Ch5-01](../ch5-relativistic-em/01-electric-magnetic-one.md)). 자기는 전기의 상대론적 효과 — 둘은 $F_{\mu\nu}$ 하나의 다른 성분.

**함정 4 — "퍼텐셜은 가짜, 장만 진짜다."** 게이지 자유도는 퍼텐셜이 임의임을 보이지만(→ [Ch4-02](../ch4-gauge-potential/02-gauge-freedom.md)), 아로노프–봄은 게이지 *불변량*(자속)이 장이 0 인 곳에서도 물리적임을 보인다(→ [Ch4-05](../ch4-gauge-potential/05-aharonov-bohm.md)). 진짜는 장도 국소 퍼텐셜도 아닌 *게이지 불변량*.

---

## ⚙️ 제1원리 유도 — 전체를 하나의 사슬로

L1 전체를 하나의 논리 사슬로 다시 꿴다.

**□ 1단계 — 원천에서 장으로.**
원격작용의 불편함(즉시성·에너지 소재 불명)이 *장* 패러다임을 부른다(→ [Ch1-01](../ch1-field-ontology/01-action-at-distance-vs-field.md)). 쿨롱 역제곱 ↔ 가우스 법칙 $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 동치(→ [Ch1-03](../ch1-field-ontology/03-electric-field-gauss.md)), 정전기 $\nabla\times\mathbf E=0\Rightarrow\mathbf E=-\nabla\phi$(→ [Ch1-04](../ch1-field-ontology/04-potential-conservative.md)), 자기홀극 부재 $\nabla\cdot\mathbf B=0$(→ [Ch1-05](../ch1-field-ontology/05-magnetic-field-mystery.md)).

**□ 2단계 — 네 방정식의 완성과 변위전류.**
정상전류 앙페르 $\nabla\times\mathbf B=\mu_0\mathbf J$ 가 전하 보존과 충돌(→ [Ch2-01](../ch2-maxwell-assembly/01-ampere-law-flaw.md)) → 변위전류 $\varepsilon_0\partial_t\mathbf E$ 가 *전하 보존의 요구*로 추가(→ [Ch2-02](../ch2-maxwell-assembly/02-displacement-current.md)). 패러데이 $\nabla\times\mathbf E=-\partial_t\mathbf B$(→ [Ch2-03](../ch2-maxwell-assembly/03-faraday-law.md))까지 더해 네 방정식 완성:

$$\nabla\cdot\mathbf E=\frac\rho{\varepsilon_0},\quad \nabla\cdot\mathbf B=0,\quad \nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t},\quad \nabla\times\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}.$$

전하 보존 $\partial_t\rho+\nabla\cdot\mathbf J=0$ 이 *자동 내장*(→ [Ch2-05](../ch2-maxwell-assembly/05-charge-conservation.md)).

**□ 3단계 — 빛의 필연.**
진공($\rho=0,\mathbf J=0$)에서 패러데이에 $\nabla\times$ 취하고 앙페르–맥스웰 대입, $\nabla\times(\nabla\times\mathbf E)=\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E$ 와 $\nabla\cdot\mathbf E=0$ 으로

$$\boxed{\nabla^2\mathbf E=\frac1{c^2}\frac{\partial^2\mathbf E}{\partial t^2}},\qquad c=\frac1{\sqrt{\varepsilon_0\mu_0}}.$$

**변위전류가 없으면 파동도 없다** — 빛은 네 방정식의 필연(→ [Ch3-01](../ch3-light-inevitable/01-wave-equation.md), [Ch3-02](../ch3-light-inevitable/02-speed-of-light.md)). 횡파 $\mathbf E\perp\mathbf B\perp\mathbf k$(→ [Ch3-03](../ch3-light-inevitable/03-em-wave-structure.md)). $\square$

**□ 4단계 — 장의 실재.**
포인팅 $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$(에너지 흐름), 운동량밀도 $\mathbf g=\varepsilon_0\mathbf E\times\mathbf B$(복사압), 응력텐서 $T_{ij}$(힘 전달)(→ [Ch3-04](../ch3-light-inevitable/04-energy-momentum.md)). 원천이 사라져도 장은 스스로 전파한다 — FDTD 펄스가 빈 격자를 $c$ 로 가로지름이 그 증거(→ [01-fdtd](./01-fdtd.md)). **장은 비유가 아니라 에너지·운동량을 나르는 실재**. $\square$

**□ 5단계 — 게이지: 측정 불가는 물리 아님 → 전자기를 지정.**
$\nabla\cdot\mathbf B=0\Rightarrow\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$(→ [Ch4-01](../ch4-gauge-potential/01-vector-scalar-potential.md)). 게이지 변환 $\mathbf A\to\mathbf A+\nabla\chi$, $\phi\to\phi-\partial_t\chi$ 가 $\mathbf E,\mathbf B$ 를 안 바꿈 → 퍼텐셜은 임의, 장만 관측(→ [Ch4-02](../ch4-gauge-potential/02-gauge-freedom.md)). 그런데 국소 $U(1)$ 대칭을 *요구*하면 공변미분 $D_\mu=\partial_\mu+iqA_\mu$ 가 강제되어 전자기 상호작용이 *나온다*(→ [Ch4-04](../ch4-gauge-potential/04-gauge-principle.md)). **게이지 자유도는 측정 불가, 게이지 원리는 전자기를 지정.** $\square$

**□ 6단계 — 전기=자기: 상대성이 둘을 잇는다.**
정지 전하는 $\mathbf E$ 만, 운동 전하는 $\mathbf B$ 도 — 한 계의 순수 $\mathbf E$ 가 다른 계에선 $\mathbf E+\mathbf B$(→ [Ch5-01](../ch5-relativistic-em/01-electric-magnetic-one.md)). 공변 형식 $A^\mu=(\phi/c,\mathbf A)$, $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 로 맥스웰이

$$\partial_\mu F^{\mu\nu}=\mu_0 J^\nu\ (\text{원천 둘}),\qquad \partial_{[\lambda}F_{\mu\nu]}=0\ (\text{비앙키, 구조 둘})$$

로 압축(→ [Ch5-02](../ch5-relativistic-em/02-four-potential-field-tensor.md)). 불변량 $E^2-c^2B^2$, $\mathbf E\cdot\mathbf B$(→ [Ch5-03](../ch5-relativistic-em/03-lorentz-transformed-fields.md)). 변분 $S=-\tfrac14\int F_{\mu\nu}F^{\mu\nu}d^4x$ → 맥스웰(→ [Ch5-04](../ch5-relativistic-em/04-em-lagrangian.md)). 에너지–운동량 텐서 $T^{\mu\nu}$ 가 중력원(→ [Ch5-05](../ch5-relativistic-em/05-stress-energy-tensor.md)). **전기와 자기는 $F_{\mu\nu}$ 하나, 자기는 전기의 상대론적 효과.** $\square$

**□ 7단계 — 매질과 경계, 그리고 사슬의 끝.**
매질에서 분극·자화·분산(→ [Ch6](../ch6-media/01-dielectrics-polarization.md)), 인과율이 분산을 구속(크라머스–크로니히, → [Ch6-04](../ch6-media/04-absorption-causality.md)). 그리고 사슬이 *끊기는* 세 곳: 복사반작용 병리, 점전하 자기에너지 발산, 강한 장 — 모두 장의 양자화를 부른다(→ [04-qed-bridge](./04-qed-bridge.md)). **고전 전자기는 완결이 아니라 경계가 있는 지도.** $\square$

---

## 🧪 실험·관측 증거

L1 전체가 기댄 핵심 측정들 — 사슬의 각 고리마다 실측이 있다.

| 사슬의 고리 | 측정 | 문서 |
|---|---|---|
| $c=1/\sqrt{\varepsilon_0\mu_0}$ | CODATA 상수 → $2.998\times10^8$ m/s | [Ch3-02](../ch3-light-inevitable/02-speed-of-light.md) |
| 빛 = 전자기파 | 헤르츠의 전파 발생·검출(1887) | [Ch3-01](../ch3-light-inevitable/01-wave-equation.md) |
| 장이 운동량을 나름 | 복사압(니콜스·헐 1901), 광돛 | [Ch3-04](../ch3-light-inevitable/04-energy-momentum.md) |
| 가속 전하 복사 | 라모·안테나 패턴(무반향실) | [03-radiation-pattern](./03-radiation-pattern.md) |
| 게이지 불변량의 실재 | 아로노프–봄 위상(전자 간섭, 1960) | [Ch4-05](../ch4-gauge-potential/05-aharonov-bohm.md) |
| 전기=자기 | 운동 자석/도선의 상대성(아인슈타인 1905 도입부) | [Ch5-01](../ch5-relativistic-em/01-electric-magnetic-one.md) |
| 진공이 비어있지 않음 | 카시미르·램 이동·$g-2$ | [04-qed-bridge](./04-qed-bridge.md) |
| FDTD $c$ 전파 | 수치 실험 + 도파관 측정 | [01-fdtd](./01-fdtd.md) |

### 실험: 사슬의 두 끝을 한 번에 — $c$ 의 복원

종합 실험으로, 두 정전기·정자기 상수가 빛의 속도를 낳는다는 사슬의 핵심을 다시 확인한다.

```python
import numpy as np

# 정전기 상수 ε0, 정자기 상수 μ0 (CODATA 2018)
eps0 = 8.8541878128e-12     # F/m  (쿨롱 법칙에서)
mu0  = 1.25663706212e-6     # H/m  (앙페르 법칙에서)

c = 1 / np.sqrt(eps0 * mu0)
print(f"c = 1/√(ε0·μ0) = {c:.6e} m/s")
print(f"측정 광속        = 2.99792458e8 m/s")
print(f"상대오차        = {abs(c - 2.99792458e8)/2.99792458e8:.2e}")
# → 정전기·정자기 상수만으로 빛의 속도가 나온다.
#    "전기와 자기가 빛을 낳는다" 의 가장 짧은 증명.

# 미세구조상수: 전자기가 양자와 만나는 곳 (→ L3)
hbar = 1.054571817e-34; e = 1.602176634e-19
alpha = e**2 / (4*np.pi*eps0*hbar*c)
print(f"\n미세구조상수 α = {alpha:.6f}  ≈ 1/{1/alpha:.2f}")
# → α ≈ 1/137: 전자기 결합의 세기, QED 섭동전개의 작은 모수
```

두 정적 상수에서 빛의 속도가, 그리고 거기에 $\hbar$ 가 더해지면 양자전자기학의 결합상수 $\alpha\approx1/137$ 가 나온다 — 고전에서 양자로의 다리가 한 줄에.

---

## 🔬 경계

L1 전체의 경계 — 고전 전자기가 끝나고 위 레이어가 시작되는 자리:

- **복사반작용(아브라함–로런츠)**: 복사하는 전하의 자기력 $\propto\dddot{\mathbf r}$ 가 도주해·전인과 같은 병리를 낳는다 → QED 의 재규격화가 해소(→ L3).
- **점전하 자기에너지 발산**: $\int E^2 dV\to\infty$ — 고전적 전자 반지름의 역설 → 재규격화(→ L3).
- **강한 장 비선형**: 진공이 전자–양전자로 분극(슈윙거 한계), 빛–빛 산란 → 오일러–하이젠베르크·QED(→ L3).
- **빛의 입자성**: 광전효과·흑체복사·단일광자 간섭 → 장의 양자화(→ [04-qed-bridge](./04-qed-bridge.md), L3).
- **중력과의 만남**: $T^{\mu\nu}$ 가 시공간을 휘게 함 → 일반상대성(→ L4); 진공에너지가 중력원이면 우주상수 문제($10^{120}$ 불일치).

**핵심**: 이 경계들은 전자기의 *실패*가 아니라 *지도의 가장자리*다. 가장자리마다 더 깊은 이론으로 가는 화살표가 있다.

---

## 🧬 횡단 원리

L1 전체를 관통한 네 가지 횡단 원리 — 다른 레포에서도 반복될 *지식의 사방위*:

- **🧩 대칭 → 보존·동역학**: $U(1)$ 게이지가 전하 보존(노이터)과 상호작용 형태(게이지 원리)를 *동시에* 낳았다(→ L0 symmetry). 전자기는 게이지 이론의 *원형*.
- **🪜 최소작용 → 운동방정식**: $-\tfrac14\int F^2$ 의 변분이 맥스웰을, 디리클레 에너지 최소화가 라플라스 해를(→ [02-boundary-value](./02-boundary-value.md)) 낳았다(→ L0 variational).
- **🔬 측정 가능한 것만 물리**: 게이지 자유도(국소 $\mathbf A$ 는 측정 불가), 진공에너지 절대값(발산, 비물리)·차이(카시미르, 측정 가능), 격자 단위(임의)·위상속도(불변) — 모두 같은 교훈(→ L0 measurement).
- **📐 인과율**: 신호는 $c$ 이하(상대성), 인과율이 분산을 구속(크라머스–크로니히), CFL 조건은 인과율의 이산판(→ [01-fdtd](./01-fdtd.md)). 인과율이 물리의 골격.

---

## 🪜 창발 — L1 의 종착, 위 레이어의 발사대

이 레포에서 만난 구조가 위 레이어에서 *다시, 더 깊게* 쓰인다.

- **→ L4 special-relativity**: 맥스웰의 $c$ 불변이 특수상대성을 *강제*했다. $F_{\mu\nu}$·로런츠 변환·4-벡터는 L4 의 언어. **전자기가 상대성을 낳았다.**
- **→ L4 general-relativity**: 전자기 $T^{\mu\nu}$ 가 아인슈타인 방정식의 우변(중력원). 빛이 시공간을 휘게 하고 휜 시공간을 따라 휜다.
- **→ L3 quantum-field-theory**: $A_\mu$ 의 양자화 → 광자·QED. 게이지 원리·재규격화·파인만 규칙. 인류 최정밀 검증 이론(→ [04-qed-bridge](./04-qed-bridge.md)).
- **→ L3 standard-model**: $U(1)$ 게이지를 비가환 $SU(2)\times U(1)\times SU(3)$ 로 일반화 → 약력·강력·힉스. 전자기는 그 가장 단순한 조각.
- **→ L3 emergent-quantum-matter**: 초전도·분수양자홀에서 *창발하는* 게이지장 — 게이지 원리가 기본법칙이 아닌 저에너지 창발로도.
- **→ L6 symmetry-everywhere**: $U(1)$ 게이지 대칭이 물리학 전체에서 *다시* 회수되는 곳 — 통합 원리로서의 대칭.
- **→ L0 으로 회귀**: 그리고 이 모든 것의 뿌리 — symmetry-conservation, variational, measurement — 로 사슬이 닫힌다.

---

## 📐 예측·반증

L1 전체가 내놓은, 반증 가능한 핵심 예측들:

- **반증 가능 예측 1**: $c=1/\sqrt{\varepsilon_0\mu_0}$ — 두 정적 상수에서 광속이 정확히 나와야 한다. 어긋나면 맥스웰 방정식 또는 상수 측정 오류(일치).
- **반증 가능 예측 2**: 빛은 모든 관성계에서 같은 속도 $c$ — 에테르 끌림 없음(마이컬슨–몰리, 일치). 어긋나면 상대성·맥스웰 충돌.
- **반증 가능 예측 3**: 자기홀극 부재 $\nabla\cdot\mathbf B=0$ — 단일 자기전하가 검출되면 맥스웰 수정 필요(아직 미검출, 디랙 양자화는 허용).
- **반증 가능 예측 4**: 게이지 불변량(자속)이 장 0 영역에서 위상을 이동(아로노프–봄). 위상 이동이 없으면 게이지 그림 반증(측정으로 확인).
- **반증 가능 예측 5**: 전자 $g-2$ 가 QED 보정($1+\alpha/2\pi+\dots$)과 12 자리 일치. 어긋나면 새 물리(현재까지 일치, 일부 차이는 표준모형 너머 탐색의 단서).

---

## 🤔 다음 질문

L1 전자기의 사슬을 끝까지 꿰었다 — 네 방정식이 빛을, 장의 실재를, 게이지의 지정을, 전기=자기의 통합을 낳았고, 그 사슬이 끊기는 자리마다 위 레이어로 가는 문이 열렸다.

이제 그 문들을 지난다.

- **상대성을 더 깊게** — 맥스웰이 강제한 $c$ 불변에서 시공간 자체로(→ L4 special-relativity), 그리고 $T^{\mu\nu}$ 가 중력이 되는 곳(→ L4 general-relativity).
- **양자를 더 깊게** — $A_\mu$ 양자화에서 QED 의 완전한 계산으로(→ L3 quantum-field-theory), $U(1)$ 의 비가환 일반화에서 표준모형으로(→ L3 standard-model).
- **대칭을 더 깊게** — 게이지 원리가 어디에나 회수되는 곳(→ L6 symmetry-everywhere), 그리고 그 뿌리 L0(symmetry-conservation·variational·measurement)로의 회귀.

**Derive, don't accept. From the fewest principles, the widest world.** 네 개의 방정식에서 — 빛과 상대성과 게이지가, 그리고 그 너머의 물리 전체가.

---

🧩 **Principle** — 네 방정식이 (변위전류를 통해) 빛을 필연으로 낳고, 포인팅·응력텐서가 장의 실재를 보이며, 국소 $U(1)$ 게이지가 전자기를 지정하고, $F_{\mu\nu}$ 가 전기와 자기를 하나로 통합한다 — 하나의 논리 사슬로.

🔬 **Boundary** — 복사반작용·점전하 발산·강한 장·빛의 입자성이 고전 전자기의 경계를 긋고, $T^{\mu\nu}$ 가 중력과 만나며, 진공에너지가 우주상수 문제를 던진다; 각 경계는 실패가 아니라 위 레이어로 가는 문이다.

🪜 **Emergence** — L1 의 종착이 L4(상대성·GR)·L3(QED·표준모형·창발물질)·L6(어디에나 있는 대칭)의 발사대가 되고, 모든 사슬은 L0(대칭·변분·측정)로 닫힌다.

---

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 사슬의 핵심 고리</b></summary>

<br/>

**문제**: (a) 변위전류가 *없으면* 무엇이 깨지는가(두 가지)? (b) "자기는 전기의 상대론적 효과" 를 한 문장으로 설명하라. (c) 게이지 자유도가 "측정 불가는 물리 아님" 의 사례인 이유는?

**풀이**:
(a) (i) 전하 보존이 깨진다 — $\nabla\times\mathbf B=\mu_0\mathbf J$ 에 발산 취하면 $\nabla\cdot\mathbf J=0$ 만 허용되어 충전 중인 축전기에서 모순. (ii) 빛이 사라진다 — 변위전류 $\varepsilon_0\partial_t\mathbf E$ 가 패러데이의 $\partial_t\mathbf B$ 와 짝을 이뤄야 파동방정식이 닫힌다.

(b) 정지 전하는 전기장만 만들지만, 그 전하를 보는 관성계를 바꾸면(로런츠 변환) 같은 전하가 자기장도 만드는 것으로 보인다 — 자기장은 운동하는 전하(=전류)에 대한 상대론적 보정으로 나타난다.

(c) 게이지 변환 $\mathbf A\to\mathbf A+\nabla\chi$ 는 관측 가능한 $\mathbf E,\mathbf B$ 를 전혀 바꾸지 않는다. 즉 국소 퍼텐셜의 절대값은 *측정 불가능*하고, 측정 불가능한 자유도는 물리적 내용이 아니다 — 물리는 게이지 불변량에만 있다.

</details>

<details>
<summary><b>🟡 심화 — 파동방정식 한 줄씩 다시 유도</b></summary>

<br/>

**문제**: 진공 맥스웰($\rho=0,\mathbf J=0$)에서 출발해 $\nabla^2\mathbf E=\tfrac1{c^2}\partial_t^2\mathbf E$ 와 $c=1/\sqrt{\varepsilon_0\mu_0}$ 를 단계별로 유도하라. 어느 단계에서 변위전류가 결정적인지 표시하라.

**풀이**:
1. 패러데이 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 의 양변에 $\nabla\times$:
$\nabla\times(\nabla\times\mathbf E)=-\partial_t(\nabla\times\mathbf B)$.
2. 좌변에 벡터항등식 $\nabla\times(\nabla\times\mathbf E)=\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E$. 진공 가우스 $\nabla\cdot\mathbf E=0$ 이므로 $=-\nabla^2\mathbf E$.
3. 우변의 $\nabla\times\mathbf B$ 에 앙페르–맥스웰 $\nabla\times\mathbf B=\mu_0\varepsilon_0\partial_t\mathbf E$ 대입 **(← 변위전류가 결정적: 이 항이 없으면 우변이 0 이 되어 파동이 안 나옴)**:
$-\partial_t(\mu_0\varepsilon_0\partial_t\mathbf E)=-\mu_0\varepsilon_0\partial_t^2\mathbf E$.
4. 등식: $-\nabla^2\mathbf E=-\mu_0\varepsilon_0\partial_t^2\mathbf E$, 즉
$$\nabla^2\mathbf E=\mu_0\varepsilon_0\frac{\partial^2\mathbf E}{\partial t^2}=\frac1{c^2}\frac{\partial^2\mathbf E}{\partial t^2},\quad c=\frac1{\sqrt{\mu_0\varepsilon_0}}.\ \square$$
$\mathbf B$ 도 대칭적으로 같은 식을 만족. 빛은 네 방정식의 필연이며, 변위전류 없이는 존재하지 않는다.

</details>

<details>
<summary><b>🔴 논문 비평 — 전자기는 "유도된" 것인가 "가정된" 것인가</b></summary>

<br/>

**문제**: 이 레포는 "맥스웰 방정식을 안다" 를 금지하고 모든 것을 *유도*한다고 표방한다. 그러나 어떤 유도든 *무언가*는 가정해야 한다. (a) 이 레포의 사슬이 실제로 가정하는 출발 원리는 무엇인가? (b) "게이지 원리가 전자기를 지정한다" 는 주장은 순환논증인가(전자기를 알아야 $U(1)$ 을 알지 않는가)? (c) 전자기를 "유도"한다는 것의 인식론적 지위를 논하라.

**풀이 요지**:
(a) 사슬은 무에서 나오지 않는다. 가정되는 것: (i) 장 패러다임(국소성·근접작용), (ii) 쿨롱 역제곱(실험), (iii) 전하 보존, (iv) 상대성(로런츠 불변), 또는 등가로 (iv') 변분원리 $-\tfrac14 F^2$ + 게이지 불변 + 로런츠 불변. "유도" 는 *더 적은·더 깊은 원리에서 더 많은 결과로* 의 환원이지 무전제가 아니다. 레포가 금지하는 것은 "네 방정식을 외운 출발점으로 삼는 것" 이지 모든 전제의 제거가 아니다.

(b) 부분적으로 순환이지만 비순환적 내용이 있다. 역사적·발견적 순서로는 전자기 → $U(1)$(전자기를 보고 대칭을 읽음). 그러나 *논리적* 재구성에서 게이지 원리의 힘은: 로런츠 불변 + 국소 $U(1)$ + 최소 차수만 가정하면 상호작용의 *형태*($-j^\mu A_\mu$, 최소결합)가 거의 유일하게 *강제*된다는 것. 즉 "전자기가 존재한다면 이런 형태여야 한다" 는 제약을 준다. 순환을 끊는 비순환적 내용은 이 *유일성/필연성* — 왜 다른 형태가 아닌가에 답한다. (비판: 게이지 원리만으로 $U(1)$ 의 *선택*이나 결합상수 $\alpha$ 값은 안 나온다 — 그것은 입력.)

(c) 인식론적 지위: 물리의 "유도" 는 수학의 증명과 다르다. (i) *공리적 환원* — 더 적은 원리로의 압축(설명력↑), (ii) *제약* — 가능한 이론공간을 좁힘(게이지 원리), (iii) *경험적 정박* — 가정된 원리(상대성·전하 보존) 자체가 실험에 뿌리. 따라서 "전자기를 유도한다" 는 "무전제로 도출한다" 가 아니라 "**더 깊고 적은, 독립적으로 검증된 원리들로부터 필연적으로 따라옴을 보인다**" 이다. 이 레포의 진짜 주장은 "맥스웰 방정식 ⟺ {장·상대성·게이지·변분}" 의 *동치*이며, 그 동치 자체가 깊은 통찰(전자기 = 로런츠 불변 $U(1)$ 게이지 이론)이다. 비판적 마무리: "Derive, don't accept" 의 가치는 무전제 신화가 아니라 *전제를 명시하고 그 필연성을 추적하는 규율*에 있다 — 무엇을 가정했는지 아는 것이 무엇을 외웠는지 모르는 것보다 낫다.

</details>

---
<div align="center">

[◀ 이전](./04-qed-bridge.md) · [📚 README](../README.md) · [다음 ▶](../README.md)

</div>
