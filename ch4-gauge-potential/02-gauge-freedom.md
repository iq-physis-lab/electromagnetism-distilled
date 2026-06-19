# 게이지 자유도 — "측정 불가능한 것은 물리가 아니다"

*퍼텐셜을 유일한 양으로 여기는 것과, $\mathbf A\to\mathbf A+\nabla\chi$ 의 임의성이 측정량을 절대 바꾸지 않음을 깨닫고 "관측 가능한 것만 물리" 라는 교과서를 읽는 것은 다르다.*

---

## 🎯 핵심 질문

앞 문서(→ 01)에서 6 성분 장 $\mathbf E,\mathbf B$ 를 4 성분 퍼텐셜 $(\phi,\mathbf A)$ 로 압축했다. 그런데 한 가지가 찜찜하다: **같은 $\mathbf E,\mathbf B$ 를 주는 $(\phi,\mathbf A)$ 가 유일한가?** 아니다. 무한히 많다. 핵심 질문은 이것이다.

> **$(\phi,\mathbf A)$ 를 어떻게 바꿔야 $\mathbf E,\mathbf B$ 가 변하지 않는가? 그 임의성(게이지 자유도)의 정확한 형태는 무엇이고, 이것이 물리에 대해 무엇을 말하는가?**

답: 임의의 매끄러운 스칼라 함수 $\chi(\mathbf r,t)$ 에 대해

$$\mathbf A\to\mathbf A'=\mathbf A+\nabla\chi,\qquad \phi\to\phi'=\phi-\frac{\partial\chi}{\partial t}$$

는 $\mathbf E,\mathbf B$ 를 **정확히 불변** 으로 둔다. $\chi$ 는 완전히 자유 — 함수 하나만큼의 무한 자유도다. 이는 단순한 수학적 사실이 아니라 깊은 원리의 사례다: **측정 가능한 것($\mathbf E,\mathbf B$, 그리고 게이지 불변량)만이 물리이고, 측정 불가능한 것(국소 $\phi,\mathbf A$ 의 절대값)은 물리가 아니다**(→ L0 measurement). 그리고 이 "잉여 자유도" 야말로 국소 $U(1)$ 게이지 대칭이며, 게이지 원리(→ 04)와 표준모형의 씨앗이다.

---

## 🌍 어디서 나타나나

- **회로 해석의 기준점 임의성**: 전위 $\phi$ 의 영점(접지 기준)을 어디로 잡든 전압차(측정량)는 불변. 이것이 게이지 자유의 가장 친숙한 형태($\chi$ 가 공간 상수인 특수 경우).
- **계산 단순화**: 같은 문제를 쿨롱 게이지 $\nabla\cdot\mathbf A=0$ 로도, 로런츠 게이지 $\partial_\mu A^\mu=0$ 로도 풀 수 있다 — 둘은 다른 $\chi$ 선택일 뿐, 결과(장)는 같다(→ 03).
- **양자역학의 위상**: 게이지 변환은 파동함수의 국소 위상 변환 $\psi\to e^{iq\chi/\hbar}\psi$ 과 짝을 이뤄야 슈뢰딩거 방정식이 불변(→ 04). 게이지 자유도와 위상 자유도는 같은 동전의 양면.
- **수치 시뮬레이션**: FDTD·복사 계산에서 게이지를 잘못 고정하면 비물리적 모드가 생긴다. 게이지 불변량만 결과로 인정해야 한다.

---

## 🔍 직관의 함정

**함정 1 — "퍼텐셜이 다르면 물리가 다르다."** 틀렸다. $\phi$ 의 절대값, $\mathbf A$ 의 국소값은 측정 불가다. 측정 가능한 것은 $\mathbf E,\mathbf B$ 와 게이지 불변 조합($\oint\mathbf A\cdot d\boldsymbol\ell$ 등) 뿐.

**함정 2 — "게이지 자유도는 결함이다 — 우리가 이론을 과하게 기술했다."** 부분적으로만 맞다. 잉여 기술이긴 하나, 이 잉여를 *국소 대칭으로 승격* 하면 상호작용 자체를 *지정* 하는 강력한 원리가 된다(→ 04). 결함이 아니라 구조의 깊은 신호다.

**함정 3 — "게이지를 고정하면 자유도가 사라지니 게이지는 안 중요하다."** 고정해도 *물리적 결과는 게이지 무관* 해야 한다는 요구(게이지 불변성)가 이론을 강하게 제약한다. 또 양자화에서 게이지 고정은 미묘한 비물리 자유도(고스트)를 부른다(→ L3).

**함정 4 — "$\chi$ 는 시간에 무관해야 한다."** 아니다. $\chi(\mathbf r,t)$ 는 시공간의 임의 함수. 단 $\phi\to\phi-\partial_t\chi$ 의 시간 도함수가 $\mathbf A$ 의 변화와 정확히 짝맞춰져 $\mathbf E$ 를 보존하는 것이 핵심.

---

## ⚙️ 제1원리 유도

**1단계 — $\mathbf A$ 의 임의성을 $\mathbf B$ 불변에서 끌어낸다.**

$\mathbf B=\nabla\times\mathbf A$. 두 퍼텐셜 $\mathbf A,\mathbf A'$ 이 같은 $\mathbf B$ 를 주려면

$$\nabla\times\mathbf A'=\nabla\times\mathbf A\ \Rightarrow\ \nabla\times(\mathbf A'-\mathbf A)=0.$$

회전이 0 인 장(단순 연결 영역)은 어떤 스칼라의 그래디언트(→ 01, 3단계). 따라서

$$\mathbf A'-\mathbf A=\nabla\chi\ \Rightarrow\ \boxed{\mathbf A'=\mathbf A+\nabla\chi}$$

임의의 $\chi$ 에 대해. 이것이 $\mathbf A$ 의 모든 자유도를 소진한다. $\square$

**2단계 — $\phi$ 의 변환을 $\mathbf E$ 불변에서 강제한다.**

$\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 가 불변이려면, $\mathbf A\to\mathbf A+\nabla\chi$ 로 인한 변화

$$\Delta\mathbf E=-\frac{\partial}{\partial t}(\nabla\chi)=-\nabla\frac{\partial\chi}{\partial t}$$

를 $\phi$ 의 변화가 상쇄해야 한다. $\phi\to\phi'=\phi+\delta\phi$ 로 두면 $\mathbf E$ 의 추가 변화는 $-\nabla(\delta\phi)$. 총 변화가 0:

$$-\nabla(\delta\phi)-\nabla\frac{\partial\chi}{\partial t}=0\ \Rightarrow\ \nabla\!\left(\delta\phi+\frac{\partial\chi}{\partial t}\right)=0.$$

이 조건을 모든 점에서 만족하는 가장 단순한(그리고 표준적인) 선택은 괄호 안 = 0, 즉

$$\boxed{\phi'=\phi-\frac{\partial\chi}{\partial t}}\quad\square$$

**3단계 — $\mathbf E$ 불변 명시 검증.**

$$\mathbf E'=-\nabla\phi'-\frac{\partial\mathbf A'}{\partial t}=-\nabla\!\left(\phi-\frac{\partial\chi}{\partial t}\right)-\frac{\partial}{\partial t}(\mathbf A+\nabla\chi)$$
$$=-\nabla\phi+\nabla\frac{\partial\chi}{\partial t}-\frac{\partial\mathbf A}{\partial t}-\nabla\frac{\partial\chi}{\partial t}=-\nabla\phi-\frac{\partial\mathbf A}{\partial t}=\mathbf E.$$

두 $\nabla\partial_t\chi$ 항이 정확히 소거된다(미분 교환 $\nabla\partial_t=\partial_t\nabla$ 가 결정적). $\mathbf E$ 완전 불변. $\mathbf B'=\nabla\times(\mathbf A+\nabla\chi)=\nabla\times\mathbf A=\mathbf B$ ($\nabla\times\nabla\chi=0$). $\square$

**4단계 — 4-벡터 형식으로의 압축.**

$A^\mu=(\phi/c,\mathbf A)$, $\partial_\mu=(\tfrac1c\partial_t,\nabla)$ 로 쓰면 두 변환은 하나로:

$$\boxed{A_\mu\to A_\mu+\partial_\mu\chi}\quad(\text{부호 관례에 따라})$$

이 한 줄이 게이지 변환의 공변 형태다. $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 가 $\partial_\mu\partial_\nu\chi-\partial_\nu\partial_\mu\chi=0$ 으로 불변임이 즉시 보인다 — 장텐서 = 게이지 불변량(→ Ch5-02). $\square$

**5단계 — 무엇이 물리인가의 진단.**

물리적 관측량 $O$ 는 **게이지 변환에 불변** 이어야 한다: 임의의 $\chi$ 에 대해 $O[\mathbf A+\nabla\chi,\phi-\partial_t\chi]=O[\mathbf A,\phi]$. 이를 만족하는 양: $\mathbf E$, $\mathbf B$, 닫힌 경로 순환 $\oint\mathbf A\cdot d\boldsymbol\ell$, 위상차 $\tfrac{q}{\hbar}\oint\mathbf A\cdot d\boldsymbol\ell$ (→ 05). 만족 못 하는 양: $\phi$ 의 절대값, $\mathbf A$ 의 국소 성분, $\mathbf A$ 의 열린 경로 선적분. **후자는 측정 불가 = 물리 아님**(→ L0 measurement). $\square$

---

## 🧪 실험·관측 증거

- **전압의 상대성**: 모든 전압계는 *차이* 만 측정한다. 절대 전위는 어떤 실험으로도 잴 수 없다 — 게이지 자유의 직접 관측.
- **게이지 무관 복사 패턴**: 동일 복사 문제를 쿨롱·로런츠 게이지로 풀어도 측정되는 복사 패턴·전력이 동일(→ 03).
- **아로노프–봄의 게이지 불변성**: 관측되는 위상 이동은 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi$ (게이지 불변)에만 의존하고, $\mathbf A$ 의 국소 게이지 선택에는 무관 — 실험적으로 확인(→ 05).
- **양자 위상의 게이지 공변성**: 분자·고체 계산에서 게이지를 바꿔도 에너지 준위·전이율이 불변임이 수치·실험으로 일관 확인.

---

## 🔬 경계

- **다중 연결·위상학**: $\oint\mathbf A\cdot d\boldsymbol\ell$ 는 단순 연결 영역에서는 0 이지만, 구멍이 있으면(솔레노이드 바깥) 게이지 불변 잔여가 남는다 — 아로노프–봄(→ 05). 게이지 자유도가 위상학과 만나는 곳.
- **대형 게이지 변환**: $\chi$ 가 무한대에서 비자명하게 감기는 경우(대형 게이지 변환)는 작은 변환과 물리적으로 다를 수 있다 — 비가환 게이지 이론의 순간자·$\theta$-진공에서 핵심(→ L3).
- **양자화의 고스트**: 게이지를 공변적으로 고정해 양자화하면 비물리적 자유도(파데예프–포포프 고스트)가 등장하며, 게이지 불변 관측량에서만 소거된다(→ L3 QED·양–밀스).

---

## 🧬 횡단 원리

- **측정 가능성 = 물리 (→ L0 measurement)**: "절대적으로 측정 불가능한 양은 물리적 의미가 없다" 는 양자역학(파동함수 전역 위상)·일반상대성(좌표 선택)·게이지 이론 전반의 통일 원리. 게이지 자유도는 그 전자기 버전.
- **국소 대칭 (→ L0 symmetry)**: $\chi(\mathbf r,t)$ 가 시공간 점마다 독립이므로 게이지 변환은 *국소* 대칭. 국소 대칭은 잉여 기술이 아니라 상호작용을 *지정* 하는 원리로 승격된다(→ 04).
- **여분 자유도 → 동역학 제약**: 게이지 자유도는 진정한 동역학적 자유도(광자 편광 2 개)와 비물리 자유도를 분리한다. 이는 일반상대성(좌표 게이지)·끈 이론(공형 게이지)에서 반복.

---

## 🪜 창발

- **L0 → 게이지 원리 (→ 04)**: 게이지 자유도를 "주어진 대칭" 에서 "요구하는 대칭" 으로 뒤집으면, $U(1)$ 국소 불변성이 공변미분 $D_\mu=\partial_\mu+iqA_\mu$ 와 전자기 상호작용을 *낳는다*.
- **L3 QED**: 게이지 불변성이 광자의 무질량성과 전하 보존을 보장. 게이지 고정·고스트가 재규격화의 핵심.
- **L3 표준모형**: $U(1)$ 의 비가환 일반화 $SU(2)\times U(1)\times SU(3)$ — 게이지 자유도가 약·강 상호작용까지 지정.
- **L6 symmetry-everywhere**: 게이지 원리가 모든 기본 힘의 공통 언어로 회수된다.

---

## 📐 예측·반증

- **예측 1**: 어떤 측정도 절대 전위 $\phi$ 나 국소 $\mathbf A$ 에 의존하지 않는다 — 오직 게이지 불변량에만. 반증 = 게이지 의존 측정 발견(지금까지 없음).
- **예측 2**: 양자 위상 효과는 $\tfrac{q}{\hbar}\oint\mathbf A\cdot d\boldsymbol\ell$ (게이지 불변)에만 의존 → 아로노프–봄 주기성 $\Phi_0=h/q$ 예측, 실험 검증(→ 05).
- **반증 가능성**: 만약 두 게이지에서 같은 물리 문제가 다른 측정 결과를 준다면 게이지 불변성 원리가 붕괴 — 전자기·QED 의 정밀 검증(예: 전자 $g-2$)이 이를 부정.

---

## 🤔 다음 질문

게이지 자유도가 무한 자유($\chi$ 함수 하나)라면, 계산을 위해 그 자유를 *고정* 하는 똑똑한 방법이 있는가? 쿨롱 게이지 $\nabla\cdot\mathbf A=0$ 와 로런츠 게이지 $\partial_\mu A^\mu=0$ 는 각각 무엇에 쓸모 있고 어떤 한계가 있는가(→ 03)?

---

🧩 **Principle** — $\mathbf A\to\mathbf A+\nabla\chi$, $\phi\to\phi-\partial_t\chi$ (공변형 $A_\mu\to A_\mu+\partial_\mu\chi$) 는 임의의 $\chi$ 에 대해 $\mathbf E,\mathbf B$ 를 불변으로 둔다. 측정 가능한 것($\mathbf E,\mathbf B$·게이지 불변량)만 물리, 국소 퍼텐셜은 아니다.

🔬 **Boundary** — 다중 연결 위상학(아로노프–봄)·대형 게이지 변환($\theta$-진공)·양자화 고스트에서 단순한 게이지 자유 그림은 확장된다.

🪜 **Emergence** — 게이지 자유를 *요구* 로 뒤집으면 게이지 원리(→ 04); QED 의 광자 무질량·전하 보존(→ L3); 표준모형 게이지 군(→ L3); symmetry-everywhere(→ L6).

---

## 📝 연습문제

<details>
<summary><b>[기초] 게이지 변환 후 불변 직접 확인</b></summary>

<br/>

**문제.** $\chi=\alpha\, xyz\, t$ ($\alpha$ 상수)로 게이지 변환할 때 $\mathbf E,\mathbf B$ 가 불변임을 보여라(원래 $\phi=\phi_0$, $\mathbf A=\mathbf A_0$).

**풀이.**
$\nabla\chi=\alpha t(yz, xz, xy)$, $\partial_t\chi=\alpha xyz$.
$$\mathbf A'=\mathbf A_0+\alpha t(yz,xz,xy),\quad \phi'=\phi_0-\alpha xyz.$$
$\mathbf B'=\nabla\times\mathbf A'=\nabla\times\mathbf A_0+\alpha t\,\nabla\times(yz,xz,xy)$. 후자:
$$[\nabla\times(yz,xz,xy)]_x=\partial_y(xy)-\partial_z(xz)=x-x=0,$$
마찬가지로 모든 성분 0. 따라서 $\mathbf B'=\mathbf B_0.\ \checkmark$
$\mathbf E'=-\nabla\phi'-\partial_t\mathbf A'=-\nabla\phi_0+\alpha\nabla(xyz)-\partial_t\mathbf A_0-\alpha(yz,xz,xy)$. $\nabla(xyz)=(yz,xz,xy)$ 이므로 $+\alpha(yz,xz,xy)-\alpha(yz,xz,xy)=0$. 따라서 $\mathbf E'=\mathbf E_0.\ \checkmark$

</details>

<details>
<summary><b>[심화] 게이지 변환이 라그랑지안에 주는 효과</b></summary>

<br/>

**문제.** 하전입자 라그랑지안 $L=\tfrac12 m\dot{\mathbf r}^2+q\dot{\mathbf r}\cdot\mathbf A-q\phi$ 가 게이지 변환에서 전미분만큼만 변함을 보이고, 운동방정식이 불변임을 논하라.

**풀이.**
변환 후:
$$L'=\tfrac12 m\dot{\mathbf r}^2+q\dot{\mathbf r}\cdot(\mathbf A+\nabla\chi)-q(\phi-\partial_t\chi)$$
$$=L+q\big(\dot{\mathbf r}\cdot\nabla\chi+\partial_t\chi\big)=L+q\frac{d\chi}{dt}.$$
(전미분 $\tfrac{d\chi}{dt}=\partial_t\chi+\dot{\mathbf r}\cdot\nabla\chi$.) 라그랑지안에 전미분 $\tfrac{d}{dt}(q\chi)$ 를 더하는 것은 작용에 경계항만 추가 → 오일러–라그랑주 방정식(운동방정식) 불변. 따라서 입자 동역학은 게이지 무관. $\square$ 양자역학에서 이 $q\chi$ 는 파동함수 위상 $e^{iq\chi/\hbar}$ 으로 나타난다(→ 04).

</details>

<details>
<summary><b>[논문 비평] "게이지 대칭은 실재 대칭이 아니다"</b></summary>

<br/>

**문제.** "게이지 대칭은 물리적 대칭이 아니라 기술의 잉여(redundancy)일 뿐" 이라는 견해를 평가하라.

**논점.**
- **찬성 측**: 게이지 변환은 물리적 상태를 *바꾸지 않는다*. 회전·병진 같은 전역 대칭(노터 보존류 생성)과 달리, 게이지 변환은 동일 물리 상태의 다른 *기술*. 이 의미에서 "잉여" 가 맞다.
- **반대 측**: 그 잉여가 *국소* 라는 사실이 상호작용을 강제한다(→ 04). 게이지 원리는 물질장에 전자기를 *지정* 하는 생성 원리. 단순 잉여라면 그런 예측력이 없다.
- **균형**: 현대적 관점은 "물리적 상태 공간에서는 잉여이나, 동역학을 구조화하는 원리로서는 근본적" 이다. 게이지 불변량(홀로노미·자속·$F_{\mu\nu}$)은 진짜 물리. 따라서 "실재 대칭이 아니다" 는 부분적으로 옳지만, 게이지 원리의 생성적 역할을 폄하하면 오도. 비판적으로 보면, 전역 대칭과 국소(게이지) 대칭을 같은 단어 "대칭" 으로 부르는 것이 혼란의 근원이다.

</details>

---

### 실험 2: 게이지 불변량 점검 — $\mathbf A\to\mathbf A+\nabla\chi$ 후 $\mathbf E,\mathbf B$ 재계산

임의 $\chi$ 로 퍼텐셜을 변환한 뒤 $\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 를 다시 계산해, 장이 격자 오차 수준에서 불변임을 수치로 보인다. "게이지 자유도는 측정 불가, 장은 관측 가능"(→ L0 measurement)의 시연.

```python
import numpy as np

n = 48; L = 2*np.pi; h = L/n
x = np.linspace(0, L, n, endpoint=False)
X, Y, Z = np.meshgrid(x, x, x, indexing='ij')

def grad(f):
    return [np.gradient(f, h, axis=a) for a in range(3)]
def curl(F):
    Fx, Fy, Fz = F
    return [np.gradient(Fz,h,axis=1)-np.gradient(Fy,h,axis=2),
            np.gradient(Fx,h,axis=2)-np.gradient(Fz,h,axis=0),
            np.gradient(Fy,h,axis=0)-np.gradient(Fx,h,axis=1)]

# 원래 퍼텐셜 (시간 t에서)
def fields(Ax, Ay, Az, phi, dA):
    B = curl([Ax, Ay, Az])
    g = grad(phi)
    E = [-g[i]-dA[i] for i in range(3)]
    return E, B

t, dt = 0.3, 1e-4
def A_phi(t):
    Ax = np.sin(Y)*np.cos(Z)*np.cos(t)
    Ay = np.cos(X)*np.sin(Z)
    Az = np.sin(X)*np.cos(Y)
    phi = np.cos(X)*np.cos(Y)
    return Ax, Ay, Az, phi

Ax, Ay, Az, phi = A_phi(t)
Ax2, Ay2, Az2, _ = A_phi(t+dt)
dA = [(Ax2-Ax)/dt, (Ay2-Ay)/dt, (Az2-Az)/dt]
E0, B0 = fields(Ax, Ay, Az, phi, dA)

# 임의 게이지 함수 chi(r,t)
def chi(t):  return np.sin(X)*np.sin(Y)*np.sin(Z)*np.cos(2*t)
chi_t  = chi(t); chi_t2 = chi(t+dt)
gchi = grad(chi_t)
dchi_dt = (chi_t2-chi_t)/dt

# 게이지 변환: A -> A+∇χ,  φ -> φ-∂χ/∂t
Axp, Ayp, Azp = Ax+gchi[0], Ay+gchi[1], Az+gchi[2]
phip = phi - dchi_dt
# 변환된 퍼텐셜의 ∂A'/∂t
gchi2 = grad(chi(t+dt))
Axp2 = Ax2+gchi2[0]; Ayp2 = Ay2+gchi2[1]; Azp2 = Az2+gchi2[2]
dAp = [(Axp2-Axp)/dt, (Ayp2-Ayp)/dt, (Azp2-Azp)/dt]
Ep, Bp = fields(Axp, Ayp, Azp, phip, dAp)

s = (slice(2,-2),)*3
for name, f0, fp in [("E", E0, Ep), ("B", B0, Bp)]:
    diff = sum(np.max(np.abs(fp[i][s]-f0[i][s])) for i in range(3))
    print(f"max|{name}' - {name}| =", diff)
```

두 차이 모두 0 으로 수렴 — 퍼텐셜은 게이지마다 달라도 장은 동일하다.

---
<div align="center">

[◀ 이전](./01-vector-scalar-potential.md) · [📚 README](../README.md) · [다음 ▶](./03-gauge-fixing.md)

</div>
