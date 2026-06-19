# 게이지 고정 — 쿨롱과 로런츠, 각각의 쓸모와 한계

*"게이지는 고정하면 된다" 와, 쿨롱 게이지가 순간 퍼텐셜의 대가로 비상대론적 편의를 주고 로런츠 게이지가 공변성으로 파동방정식을 분리함을 — 무엇을 얻고 무엇을 잃는지 — 아는 것은 다르다.*

---

## 🎯 핵심 질문

게이지 자유도(→ 02)는 $\chi$ 함수 하나만큼의 무한 자유다. 이 자유는 계산에 **걸림돌이자 자원** 이다. 걸림돌인 이유는 $\phi,\mathbf A$ 의 운동방정식이

$$\nabla^2\phi+\partial_t(\nabla\cdot\mathbf A)=-\rho/\varepsilon_0,\qquad \Box\mathbf A+\nabla\big(\nabla\cdot\mathbf A+\tfrac1{c^2}\partial_t\phi\big)=-\mu_0\mathbf J$$

처럼 $\phi$ 와 $\mathbf A$ 가 **결합되어** 풀기 어렵기 때문이다. 자원인 이유는 $\chi$ 를 잘 골라 조건 하나를 부과하면(게이지 고정) 이 결합이 *분리* 되기 때문이다. 핵심 질문은 이것이다.

> **게이지를 어떻게 고정해야 운동방정식이 단순해지는가? 쿨롱 게이지 $\nabla\cdot\mathbf A=0$ 와 로런츠 게이지 $\partial_\mu A^\mu=0$ 는 각각 무엇을 단순화하고, 그 대가로 무엇을 잃는가?**

답: 쿨롱 게이지는 $\phi$ 를 *순간적인* 푸아송 방정식으로 만들어 정적·비상대론적 문제에 편하지만 명백한 인과율·공변성을 희생한다. 로런츠 게이지는 $\phi,\mathbf A$ 를 각각 독립적인 파동방정식으로 분리하고 로런츠 공변성을 유지해 복사·상대론에 적합하지만 잔여 게이지 자유가 남는다.

---

## 🌍 어디서 나타나나

- **정전기·정자기 (쿨롱)**: 회로·축전기·자기장 분포 계산에서 $\phi$ 를 즉시 푸아송 방정식으로 얻고 싶을 때.
- **복사·안테나 (로런츠)**: 지연 퍼텐셜 $\phi,\mathbf A$ 를 대칭적인 파동방정식으로 분리해 복사장을 계산할 때(→ Ch5-06).
- **양자 광학 (쿨롱)**: 비상대론적 원자–광자 상호작용에서 종(longitudinal) 자유도를 제거하고 횡(transverse) 광자만 남기는 데 쿨롱 게이지가 자연스럽다.
- **QED·공변 양자화 (로런츠)**: 로런츠 공변 형식을 유지해야 파인만 규칙이 깔끔하다. 단, 비물리 자유도는 게이지 고정항·고스트로 처리(→ L3).

---

## 🔍 직관의 함정

**함정 1 — "쿨롱 게이지의 순간 퍼텐셜은 빛보다 빠른 신호다 — 인과율 위반!"** 아니다. $\phi$ 자체는 순간적으로 보이지만, *측정 가능한 장* $\mathbf E,\mathbf B$ 는 항상 빛 속도로 전파한다. 순간 $\phi$ 의 비인과적 부분은 $\mathbf A$ 의 종성분과 정확히 상쇄된다. 게이지 인공물이지 물리 위반이 아니다.

**함정 2 — "게이지를 고정하면 자유도가 완전히 사라진다."** 로런츠 게이지에서는 아니다. $\partial_\mu A^\mu=0$ 를 부과해도 $\Box\chi=0$ 인 잔여 게이지 변환이 남는다. 완전 고정은 추가 조건이 필요.

**함정 3 — "로런츠 게이지가 항상 더 낫다."** 상대론·복사엔 그렇지만, 정전기 문제를 로런츠 게이지로 풀면 불필요하게 복잡하다. 게이지 선택은 *문제 적합성* 의 문제.

**함정 4 — 'Lorenz' vs 'Lorentz'.** 게이지 조건 $\partial_\mu A^\mu=0$ 는 덴마크 물리학자 **Ludvig Lorenz** 의 것이고, 변환은 **Hendrik Lorentz** 의 것이다. 철자가 다르나 흔히 혼동된다(본문은 관례상 '로런츠 게이지' 표기).

---

## ⚙️ 제1원리 유도

**1단계 — 게이지 고정이 가능함을 보인다.**

어떤 게이지 조건 $G[\phi,\mathbf A]=0$ 를 부과하려면, 주어진 $(\phi,\mathbf A)$ 에서 적절한 $\chi$ 를 골라 $(\phi',\mathbf A')$ 이 조건을 만족시킬 수 있어야 한다. 이는 $\chi$ 에 대한 방정식이 풀리는지의 문제다. $\square$ (아래 각 게이지에서 명시.)

**2단계 — 쿨롱 게이지 $\nabla\cdot\mathbf A=0$.**

조건 부과 가능성: 임의 $\mathbf A$ 에서 $\nabla\cdot\mathbf A'=\nabla\cdot\mathbf A+\nabla^2\chi=0$ 이려면 $\nabla^2\chi=-\nabla\cdot\mathbf A$ — 푸아송 방정식, 항상 풀린다. $\square$

운동방정식에 대입. 가우스 법칙 $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 에 $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 넣으면

$$-\nabla^2\phi-\partial_t(\nabla\cdot\mathbf A)=\rho/\varepsilon_0.$$

$\nabla\cdot\mathbf A=0$ 이므로 둘째 항 소멸:

$$\boxed{\nabla^2\phi=-\rho/\varepsilon_0}$$

이것은 **정전기 푸아송 방정식과 똑같다** — 시간 미분이 없다! 해는 즉시

$$\phi(\mathbf r,t)=\frac{1}{4\pi\varepsilon_0}\int\frac{\rho(\mathbf r',t)}{|\mathbf r-\mathbf r'|}d^3r'$$

**같은 시각** $t$ 의 전하 분포로 결정되는 *순간 퍼텐셜*. 비상대론적·정적 문제에 매우 편하다. $\mathbf A$ 의 방정식은 횡전류만 원천으로 갖는 파동방정식 $\Box\mathbf A=\mu_0\mathbf J_\perp$ 가 된다. $\square$

**대가**: $\phi$ 가 순간적 → 명백한 로런츠 공변성·인과율이 깨져 보임(물리적 장은 인과적, 함정 1). 상대론에 부적합.

**3단계 — 로런츠 게이지 $\partial_\mu A^\mu=\tfrac1{c^2}\partial_t\phi+\nabla\cdot\mathbf A=0$.**

조건 부과 가능성: $\partial_\mu A'^\mu=\partial_\mu A^\mu+\Box\chi=0$ ($\Box=\tfrac1{c^2}\partial_t^2-\nabla^2$, 단 부호 관례 주의)이려면 $\Box\chi=-\partial_\mu A^\mu$ — 비동차 파동방정식, 항상 풀린다. $\square$

운동방정식에 대입. $\phi$ 방정식에서 $\nabla\cdot\mathbf A=-\tfrac1{c^2}\partial_t\phi$ 를 쓰면

$$\nabla^2\phi+\partial_t\!\left(-\tfrac1{c^2}\partial_t\phi\right)=-\rho/\varepsilon_0\ \Rightarrow\ \boxed{\Box\phi=\frac{\rho}{\varepsilon_0}}$$

($\Box=\tfrac1{c^2}\partial_t^2-\nabla^2$ 로 정의 시 우변 부호 조정). $\mathbf A$ 방정식에서도 결합항이 정확히 소거되어

$$\boxed{\Box\mathbf A=\mu_0\mathbf J}$$

$\phi$ 와 $\mathbf A$ 가 **완전히 분리된 대칭적 파동방정식**! 4-벡터로 $\Box A^\mu=\mu_0 J^\mu$ — 한 줄. 해는 **지연 퍼텐셜**

$$A^\mu(\mathbf r,t)=\frac{\mu_0}{4\pi}\int\frac{J^\mu(\mathbf r',t-|\mathbf r-\mathbf r'|/c)}{|\mathbf r-\mathbf r'|}d^3r'$$

— 빛 속도로 지연된 인과적 신호. 복사·상대론에 이상적. $\square$

**대가**: 잔여 게이지 자유 $\Box\chi=0$ 가 남는다(4단계).

**4단계 — 로런츠 게이지의 잔여 자유.**

$\partial_\mu A^\mu=0$ 를 만족하는 두 퍼텐셜이 $A_\mu+\partial_\mu\chi$ 로 연결되려면 $\partial_\mu\partial^\mu\chi=\Box\chi=0$ — 동차 파동방정식의 해 만큼 잔여 자유가 있다. 이를 더 고정하면(예: 추가로 $\phi=0$ → 복사 게이지) 진짜 동역학 자유도(횡 편광 2)만 남는다. $\square$

**5단계 — 게이지 선택은 물리를 안 바꾼다.**

두 게이지로 푼 $\phi,\mathbf A$ 는 다르지만, $\mathbf E,\mathbf B$ (게이지 불변량)는 동일(→ 02). 게이지 고정은 *계산 전략* 일 뿐, 물리는 게이지 무관. $\square$

---

## 🧪 실험·관측 증거

- **지연 퍼텐셜의 검증**: 로런츠 게이지 지연 퍼텐셜로 계산한 복사장이 안테나 측정과 일치 — 신호가 정확히 $c$ 로 지연됨을 확인(→ Ch5-06).
- **순간 퍼텐셜의 무해함**: 쿨롱 게이지로 계산한 원자 준위·천이율이 로런츠 게이지·실험과 동일 — 순간 $\phi$ 가 비물리적 인공물임을 보임.
- **게이지 무관성**: 같은 복사 문제를 두 게이지로 풀었을 때 측정 가능한 모든 양이 일치 — 게이지 불변성의 직접 검증.

---

## 🔬 경계

- **명백한 공변성 vs 인과율의 긴장**: 쿨롱 게이지는 공변성을 잃고, 로런츠 게이지는 유지하나 잔여 자유·비물리 모드를 갖는다. 어느 게이지도 "공짜 점심" 은 없다.
- **양자화의 어려움**: 로런츠 게이지 양자화는 비물리 자유도(스칼라·종 광자) 처리를 위해 굽타–블로일러 형식·BRST 대칭이 필요(→ L3).
- **비가환 게이지 이론**: 양–밀스에서는 게이지 고정이 파데예프–포포프 고스트를 부르며, 게이지 불변 관측량에서만 소거(→ L3).
- **그리보프 모호성**: 비가환 이론에서 한 게이지 조건이 여러 게이지 동치류와 교차할 수 있어(그리보프 복사) 전역 게이지 고정이 불가능 — 고전 전자기를 넘어선 경계.

---

## 🧬 횡단 원리

- **대칭 고정 = 좌표 선택 (→ L0 symmetry)**: 게이지 고정은 일반상대성의 좌표 게이지(조화 좌표 등) 선택과 같은 구조. 잉여 자유를 줄여 방정식을 단순화하되 물리는 불변.
- **인과율 (→ L0 measurement)**: 측정 가능한 장은 항상 인과적($c$ 지연). 게이지에 따라 *기술* 은 비인과적으로 보일 수 있으나, 물리적 관측량은 게이지 무관하게 인과율을 지킨다.
- **편의와 본질의 분리**: "어느 게이지로 풀어도 답이 같다" 는 물리(불변량)와 기술(게이지)의 분리를 명확히 한다. 좋은 게이지 선택은 계산 비용을 좌우.

---

## 🪜 창발

- **L4 상대성**: 로런츠 게이지 $\partial_\mu A^\mu=0$ 는 명백히 공변적 — $A^\mu$ 4-벡터, $\Box A^\mu=\mu_0 J^\mu$ 가 상대론적 전자기의 자연스러운 형식(→ Ch5-02, Ch5-04).
- **L3 QED**: 게이지 고정항 $-\tfrac1{2\xi}(\partial_\mu A^\mu)^2$ 이 광자 전파자를 정의($\xi$=게이지 매개변수: 파인만·란다우 게이지). 물리적 진폭은 $\xi$ 무관.
- **L3 양–밀스**: 파데예프–포포프 절차가 게이지 고정을 경로적분으로 일반화, 고스트장 출현.

---

## 📐 예측·반증

- **예측 1**: 로런츠 게이지에서 모든 퍼텐셜 성분은 $c$ 로 지연 전파 → 복사장의 도달 시간 예측, 펄스 안테나로 검증.
- **예측 2**: 쿨롱·로런츠 게이지로 계산한 $\mathbf E,\mathbf B$ 가 동일 → 수치로 직접 대조 가능(아래 실험).
- **반증 가능성**: 두 게이지의 측정 가능한 결과가 다르면 게이지 불변성 붕괴 — 정밀 QED 검증이 부정.

---

## 🤔 다음 질문

게이지 자유도가 단지 *주어진* 대칭이라면 고정해서 없애면 그만이다. 그런데 만약 이 $U(1)$ 대칭을 물질장에 대해 *요구* 한다면 어떻게 되는가? 그 요구가 전자기 상호작용 자체를 *낳는다* — 게이지 원리(→ 04), 표준모형의 문.

---

🧩 **Principle** — 쿨롱 게이지 $\nabla\cdot\mathbf A=0$ 는 $\nabla^2\phi=-\rho/\varepsilon_0$ (순간 푸아송)으로, 로런츠 게이지 $\partial_\mu A^\mu=0$ 는 $\Box A^\mu=\mu_0 J^\mu$ (분리된 파동방정식, 지연 퍼텐셜)로 운동방정식을 단순화한다. 측정 가능한 $\mathbf E,\mathbf B$ 는 게이지 무관.

🔬 **Boundary** — 공변성 vs 인과율의 긴장·잔여 게이지 자유·양자화 고스트·그리보프 모호성에서 단순한 게이지 고정 그림이 확장된다.

🪜 **Emergence** — 로런츠 게이지의 공변성이 상대론적 전자기로(→ L4); 게이지 고정항이 QED 광자 전파자로(→ L3); 파데예프–포포프 고스트가 양–밀스로(→ L3).

---

## 📝 연습문제

<details>
<summary><b>[기초] 게이지 조건의 부과 가능성</b></summary>

<br/>

**문제.** 임의의 $(\phi,\mathbf A)$ 에서 쿨롱 게이지 $\nabla\cdot\mathbf A'=0$ 와 로런츠 게이지 $\partial_\mu A'^\mu=0$ 를 만족시키는 $\chi$ 가 항상 존재함을 보여라.

**풀이.**
쿨롱: $\nabla\cdot\mathbf A'=\nabla\cdot(\mathbf A+\nabla\chi)=\nabla\cdot\mathbf A+\nabla^2\chi$. $=0$ 이려면 $\nabla^2\chi=-\nabla\cdot\mathbf A$ — 푸아송 방정식, 적절한 경계조건에서 항상 유일 해 존재. $\checkmark$

로런츠: $\partial_\mu A'^\mu=\partial_\mu A^\mu+\Box\chi$ (부호 관례). $=0$ 이려면 $\Box\chi=-\partial_\mu A^\mu$ — 비동차 파동방정식, 지연 그린 함수로 항상 해 존재. $\checkmark$

따라서 두 게이지 모두 도달 가능. $\square$

</details>

<details>
<summary><b>[심화] 평면파 점원에서 두 게이지 비교</b></summary>

<br/>

**문제.** 단일 진동 점전하의 복사를 (a) 로런츠 게이지로 풀면 $\phi,\mathbf A$ 둘 다 $c$ 지연; (b) 쿨롱 게이지로 풀면 $\phi$ 가 순간적임을 논하고, 그럼에도 두 게이지의 $\mathbf E$ 가 같음을 설명하라.

**풀이.**
(a) 로런츠: $\Box\phi=\rho/\varepsilon_0$, $\Box\mathbf A=\mu_0\mathbf J$. 둘 다 지연 퍼텐셜 — 인과적, 대칭적.
(b) 쿨롱: $\nabla^2\phi=-\rho/\varepsilon_0$ — $\phi$ 는 현재 전하 분포로 즉시 결정(순간 쿨롱장처럼). 그러나 $\mathbf A$ 의 방정식 $\Box\mathbf A=\mu_0\mathbf J_\perp$ 에는 순간 $\phi$ 의 비인과 부분을 *상쇄* 하는 종성분 기여가 있다.
**핵심**: $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 에서 두 게이지의 $-\nabla\phi$ 와 $-\partial_t\mathbf A$ 는 각각 다르지만, *합* 은 같다. 순간 $\phi$ 의 비인과 부분과 $\mathbf A$ 의 종 부분이 정확히 소거되어 인과적 $\mathbf E$ 가 복원된다. 측정량은 게이지 무관(→ 02). $\square$

</details>

<details>
<summary><b>[논문 비평] 쿨롱 게이지의 "원격작용" 논란</b></summary>

<br/>

**문제.** "쿨롱 게이지의 순간 스칼라 퍼텐셜은 특수상대성과 모순된다" 는 주장을 평가하라.

**논점.**
- **표면적 우려**: $\phi$ 가 같은 시각의 전 공간 전하에 의존 → 정보가 즉시 전달되는 것처럼 보임.
- **해소**: 퍼텐셜은 측정 불가(→ 02). 측정 가능한 $\mathbf E,\mathbf B$ 는 쿨롱 게이지에서도 정확히 $c$ 로 전파(심화 문제). 순간성은 게이지 인공물.
- **방법론적 평가**: 쿨롱 게이지는 *비상대론적* 문제(원자 물리·응집물질)에서 편리하나, 상대론·복사에서는 로런츠 게이지가 명백한 공변성을 줘 오해를 줄인다. "모순" 이라는 주장은 게이지 변수와 물리량을 혼동한 것.
- **비판**: 일부 교재가 순간 퍼텐셜을 충분한 경고 없이 제시해 학습자의 혼란을 유발. 정확한 진술은 "기술은 비인과적으로 보이나 물리는 인과적" 이다. 이는 게이지 이론에서 "측정 가능한 것만 물리"(→ L0 measurement)의 반복.

</details>

---

### 실험 3: 쿨롱 게이지 vs 로런츠 게이지 — 같은 $\mathbf E$

같은 물리 설정(시변 전하·전류)을 두 게이지로 표현했을 때, 비록 $\phi,\mathbf A$ 는 다르나 $\mathbf E,\mathbf B$ 가 동일함을 수치로 본다. 두 게이지는 $\Box\chi=$(상수가 아닌 함수)로 연결된다.

```python
import numpy as np

n = 64; L = 2*np.pi; h = L/n
x = np.linspace(0, L, n, endpoint=False)
X, Y = np.meshgrid(x, x, indexing='ij')

def grad2(f):  # 2D
    return np.gradient(f, h, axis=0), np.gradient(f, h, axis=1)

# 물리 상태를 정의하는 게이지 불변 장을 직접 지정 (예: 단순 시변 장)
# 여기서는 두 게이지 퍼텐셜을 구성하고 E,B가 같은지만 확인한다.
t, dt = 0.4, 1e-4

# "기준" 퍼텐셜 (로런츠 게이지 가깝게)  Az(x,y,t), phi(x,y,t)
def lorenz(t):
    Az = np.sin(X)*np.cos(Y)*np.cos(t)      # 2D에서 Az만, B는 면내
    phi = np.cos(X)*np.cos(Y)*np.sin(t)
    return Az, phi

# 게이지 변환 chi(x,y,t) 로 다른 게이지 만들기
def chi(t):  return 0.7*np.sin(2*X)*np.sin(Y)*np.cos(t)

def E_field_2d(Ax, Ay, phi, dAx, dAy):
    gx, gy = grad2(phi)
    return -gx-dAx, -gy-dAy

# 로런츠 게이지: A = (0,0,Az) -> 면내 E는 -∇φ -∂A/∂t (Ax=Ay=0)
Az1, phi1 = lorenz(t)
Az1b, phi1b = lorenz(t+dt)
Ax1 = np.zeros_like(X); Ay1 = np.zeros_like(X)
dAx1 = np.zeros_like(X); dAy1 = np.zeros_like(X)
Ex1, Ey1 = E_field_2d(Ax1, Ay1, phi1, dAx1, dAy1)
# Bz = ∂x Ay - ∂y Ax = 0 ; (Az는 면외 B를 줌) 여기선 면내 E만 비교

# 변환된 게이지: A' = A+∇χ, φ' = φ-∂χ/∂t
c1 = chi(t); c2 = chi(t+dt)
gcx, gcy = grad2(c1)
gcx2, gcy2 = grad2(c2)
Ax2 = Ax1+gcx; Ay2 = Ay1+gcy
phi2 = phi1 - (c2-c1)/dt
dAx2 = (gcx2-gcx)/dt; dAy2 = (gcy2-gcy)/dt
Ex2, Ey2 = E_field_2d(Ax2, Ay2, phi2, dAx2, dAy2)

s = (slice(2,-2), slice(2,-2))
print("max|Ex_gauge1 - Ex_gauge2| =", np.max(np.abs(Ex1[s]-Ex2[s])))
print("max|Ey_gauge1 - Ey_gauge2| =", np.max(np.abs(Ey1[s]-Ey2[s])))
print("(퍼텐셜 차이) max|Ax2-Ax1| =", np.max(np.abs(Ax2[s]-Ax1[s])))
```

퍼텐셜 $\mathbf A,\phi$ 는 게이지마다 뚜렷이 다른데($\max|A'-A|\ne0$), $\mathbf E$ 의 차이는 0 으로 수렴 — 게이지는 기술, 장은 물리.

---
<div align="center">

[◀ 이전](./02-gauge-freedom.md) · [📚 README](../README.md) · [다음 ▶](./04-gauge-principle.md)

</div>
