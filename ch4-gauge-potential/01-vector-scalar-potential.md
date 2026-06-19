# 벡터·스칼라 퍼텐셜 — 6 성분 장을 4 성분으로 압축하기

*"$\mathbf B=\nabla\times\mathbf A$ 로 두면 편하다" 와, 맥스웰의 구조 방정식 둘이 퍼텐셜을 **강제** 하며 자유도가 6에서 4로 줄어듦을 아는 것은 다르다.*

---

## 🎯 핵심 질문

맥스웰 네 방정식은 두 벡터장 $\mathbf E(\mathbf r,t)$ 와 $\mathbf B(\mathbf r,t)$ — 합쳐서 **6 개의 스칼라 성분** — 을 다룬다. 그런데 이 6 성분은 서로 독립이 아니다. 네 방정식 중 둘, 즉 **원천이 없는 구조 방정식**

$$\nabla\cdot\mathbf B=0,\qquad \nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}$$

은 $\mathbf E,\mathbf B$ 사이의 **항등적 구속(constraint)** 이다. 핵심 질문은 이것이다.

> **이 두 구조 방정식을 "방정식" 이 아니라 "자동으로 풀린 항등식" 으로 바꿀 수는 없는가?** 그렇게 하면 6 성분 장은 몇 개의 더 적은 함수로 표현되는가, 그리고 무엇이 그 표현을 *강제* 하는가?

답은 벡터 퍼텐셜 $\mathbf A$ 와 스칼라 퍼텐셜 $\phi$ 다. $\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 로 두면 구조 방정식 둘이 **벡터 항등식으로 자동 만족** 되고, 6 성분 장은 **4 성분 퍼텐셜** $(\phi,\mathbf A)$ 으로 압축된다. 이 4 라는 숫자는 우연이 아니다 — 그것은 $A^\mu=(\phi/c,\mathbf A)$ 라는 4-벡터의 그림자이며, 결국 $U(1)$ 게이지 대칭의 첫 신호다(→ L0 symmetry).

---

## 🌍 어디서 나타나나

- **회로와 인덕턴스**: 변압기·인덕터의 유도기전력은 $\oint\mathbf E\cdot d\boldsymbol\ell=-d\Phi/dt$ 인데, 이를 $\mathbf A$ 로 쓰면 $\mathbf E=-\partial_t\mathbf A$ (정전 부분 제외) 가 되어 "벡터 퍼텐셜의 시간 변화가 기전력" 이라는 그림이 나온다.
- **복사 계산**: 안테나·쌍극자 복사장을 직접 $\mathbf E,\mathbf B$ 로 풀면 6 성분 연립이 지옥이다. 지연 퍼텐셜 $\phi,\mathbf A$ 로 풀면 적분 두 개로 끝난다(→ Ch3-05, Ch5-06).
- **양자역학**: 슈뢰딩거·디랙 방정식에 전자기장이 들어오는 유일한 방법은 $\mathbf E,\mathbf B$ 가 아니라 $\phi,\mathbf A$ 를 통해서다. 최소결합 $\mathbf p\to\mathbf p-q\mathbf A$, $E\to E-q\phi$. 아로노프–봄 효과(→ 05) 가 이를 극적으로 보인다.
- **장의 양자화**: QED 에서 광자는 $\mathbf E,\mathbf B$ 가 아니라 $A_\mu$ 의 양자다. 퍼텐셜이 *기본 변수* 다(→ L3).

---

## 🔍 직관의 함정

**함정 1 — "퍼텐셜은 그냥 계산 편의다."** 고전 전자기에서만 보면 그럴듯하다. 하지만 양자역학에서는 $\mathbf A$ 가 장이 0 인 영역에서도 입자 위상에 직접 들어간다(아로노프–봄). 퍼텐셜은 *편의 이상* 이다 — 단, 그 *게이지 불변 조합* 만 물리다(→ 02, 05).

**함정 2 — "$\mathbf B=\nabla\times\mathbf A$ 는 정의일 뿐, 내용이 없다."** 아니다. 임의의 벡터장 $\mathbf B$ 가 어떤 $\mathbf A$ 의 회전으로 쓰일 수 있다는 보장은 $\nabla\cdot\mathbf B=0$ 이 성립할 때뿐이다(헬름홀츠 정리). 즉 퍼텐셜의 *존재 자체* 가 구조 방정식의 내용이다.

**함정 3 — "6 성분을 4 성분으로 줄였으니 정보가 손실됐다."** 손실이 아니라 **구속의 해소** 다. 원래 6 성분은 두 구조 방정식으로 묶여 독립 자유도가 적었다. 퍼텐셜은 그 구속을 자동으로 만족하는 *매개변수화* 일 뿐, 물리적 자유도는 보존된다(진공에서 실제 동역학적 자유도는 광자 편광 2 개).

**함정 4 — "$\phi$ 와 $\mathbf A$ 는 유일하게 결정된다."** 결정적으로 틀렸다. 같은 $\mathbf E,\mathbf B$ 를 주는 $(\phi,\mathbf A)$ 는 무한히 많다 — 이것이 게이지 자유도다(→ 02).

---

## ⚙️ 제1원리 유도

출발점은 **맥스웰의 두 구조(원천 없는) 방정식** 뿐이다. 원천 방정식(가우스·앙페르–맥스웰)은 쓰지 않는다 — 그것들은 나중에 $\phi,\mathbf A$ 의 *운동방정식* 이 된다.

**1단계 — $\nabla\cdot\mathbf B=0$ 이 벡터 퍼텐셜을 허락한다.**

벡터 미적분의 항등식 하나를 떠올린다. 임의의 충분히 매끄러운 벡터장 $\mathbf A$ 에 대해

$$\nabla\cdot(\nabla\times\mathbf A)\equiv 0.$$

발산의 회전은 항등적으로 0 이다(성분으로 쓰면 $\partial_i\epsilon_{ijk}\partial_j A_k=\epsilon_{ijk}\partial_i\partial_j A_k=0$, 대칭 $\partial_i\partial_j$ 와 반대칭 $\epsilon_{ijk}$ 의 축약). 역으로 **헬름홀츠 정리** 는 $\nabla\cdot\mathbf B=0$ 인 장은 (단순 연결 영역에서) 반드시 어떤 $\mathbf A$ 의 회전으로 쓸 수 있음을 보장한다. 따라서

$$\boxed{\;\mathbf B=\nabla\times\mathbf A\;}$$

라 두면 $\nabla\cdot\mathbf B=\nabla\cdot(\nabla\times\mathbf A)=0$ 이 **항등적으로** 만족된다. $\nabla\cdot\mathbf B=0$ 은 더 이상 풀어야 할 방정식이 아니라 $\mathbf A$ 의 *형태에 내장* 됐다. $\square$

**2단계 — 패러데이 법칙에 대입한다.**

$$\nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}=-\frac{\partial}{\partial t}(\nabla\times\mathbf A)=-\nabla\times\frac{\partial\mathbf A}{\partial t}.$$

(시간·공간 미분은 교환된다.) 우변을 좌변으로 옮기면

$$\nabla\times\left(\mathbf E+\frac{\partial\mathbf A}{\partial t}\right)=0.$$

**3단계 — 회전이 0 인 장은 그래디언트다.**

또 하나의 항등식: 임의의 스칼라 $\phi$ 에 대해 $\nabla\times(\nabla\phi)\equiv 0$ (그래디언트의 회전은 0; $\epsilon_{ijk}\partial_j\partial_k\phi=0$). 역으로 회전이 0 인 장(단순 연결 영역)은 어떤 스칼라의 그래디언트로 쓸 수 있다. 그러므로

$$\mathbf E+\frac{\partial\mathbf A}{\partial t}=-\nabla\phi$$

라 둘 수 있고(음부호는 정전기 $\mathbf E=-\nabla\phi$ 와의 일관성을 위한 관례), 정리하면

$$\boxed{\;\mathbf E=-\nabla\phi-\frac{\partial\mathbf A}{\partial t}\;}$$

이 표현을 패러데이 법칙에 다시 넣으면 $\nabla\times(-\nabla\phi-\partial_t\mathbf A)=-\partial_t(\nabla\times\mathbf A)$, 즉 $0-\partial_t(\nabla\times\mathbf A)=-\partial_t(\nabla\times\mathbf A)$ 로 **자동 성립**. 패러데이 법칙도 항등식이 됐다. $\square$

**4단계 — 성분 세기: 6 → 4.**

이제 장은 4 개의 함수 $(\phi,A_x,A_y,A_z)$ 로 완전히 매개변수화된다. $\mathbf E,\mathbf B$ 의 6 성분은 이 4 함수의 미분으로 모두 결정되고, 두 구조 방정식은 자동 만족. 남은 두 원천 방정식(가우스·앙페르–맥스웰)이 $\phi,\mathbf A$ 의 *동역학* 을 준다. 이를 $\mathbf E,\mathbf B$ 표현으로 대입하면(쿨롱·로런츠 게이지로 정리, → 03):

$$\nabla^2\phi+\frac{\partial}{\partial t}(\nabla\cdot\mathbf A)=-\frac{\rho}{\varepsilon_0},\qquad \Box\mathbf A+\nabla\left(\nabla\cdot\mathbf A+\frac{1}{c^2}\frac{\partial\phi}{\partial t}\right)=-\mu_0\mathbf J.$$

여기서 $\Box=\tfrac1{c^2}\partial_t^2-\nabla^2$. 이 결합은 게이지 고정으로 분리된다(→ 03). $\square$

**5단계 — 4 라는 숫자의 의미.**

성분 4 는 시공간 차원 4 와 같다. 이는 우연이 아니다: $\phi$ 와 $\mathbf A$ 는 4-벡터 $A^\mu=(\phi/c,\mathbf A)$ 의 성분으로 묶이고(→ Ch5-02), 로런츠 변환에서 한 덩어리로 변환한다. **6 성분(장)이 구속을 갖는 텐서 $F_{\mu\nu}$ 의 6 독립 성분이고, 4 성분(퍼텐셜)이 그것을 생성하는 게이지 장** — 이 구조 전체가 $U(1)$ 대칭의 발현이다(→ L0 symmetry). $\square$

---

## 🧪 실험·관측 증거

- **인덕턴스 측정**: 솔레노이드 내부 $\mathbf B$ 가 변할 때 외부 코일에 유도되는 기전력은 $\mathbf A$ 의 시간 변화로 정량 설명되며, 측정된 상호 인덕턴스가 $\mathbf A$ 적분과 일치한다.
- **지연 퍼텐셜과 복사**: 안테나 복사 패턴이 지연 퍼텐셜 $\mathbf A(\mathbf r,t)=\tfrac{\mu_0}{4\pi}\int\tfrac{\mathbf J(\mathbf r',t-|\mathbf r-\mathbf r'|/c)}{|\mathbf r-\mathbf r'|}d^3r'$ 로 계산한 값과 일치(→ Ch5-06).
- **아로노프–봄**: $\mathbf A$ 가 (장이 아니라) 직접 관측 가능한 위상을 만든다는 1960 년 이후 수많은 전자 간섭 실험(→ 05). 이는 퍼텐셜 표현이 단순 편의가 아님을 보이는 가장 강력한 증거다.

---

## 🔬 경계

- **다중 연결 영역**: 3단계의 "회전이 0 ⇒ 그래디언트" 와 1단계의 "발산이 0 ⇒ 회전" 은 **단순 연결 영역에서만** 성립한다. 솔레노이드 바깥처럼 구멍이 있는 영역에서는 $\mathbf A$ 가 단일값 스칼라로 정리되지 않고, $\oint\mathbf A\cdot d\boldsymbol\ell\ne 0$ 의 위상학적 잔여가 남는다 — 바로 아로노프–봄(→ 05).
- **자기홀극**: $\nabla\cdot\mathbf B=0$ 이 깨지면(홀극 존재) $\mathbf B=\nabla\times\mathbf A$ 가 전역적으로 불가능. 디랙은 이를 **양자화된 자하** 와 끈(string) 으로 우회했다(디랙 양자화 → L3).
- **양자화·고전 붕괴**: 고전적으로 $\phi,\mathbf A$ 는 연속장이지만, 광자 에너지 척도에서는 $A_\mu$ 가 양자장이 되어야 한다(→ L3 QED).

---

## 🧬 횡단 원리

- **구속 → 매개변수화 (대칭)**: "구속이 있는 방정식을 자동 만족하는 변수로 갈아끼우기" 는 물리 전반의 기법이다. 유체의 비압축 조건 $\nabla\cdot\mathbf v=0\Rightarrow\mathbf v=\nabla\times\boldsymbol\psi$(흐름함수), 일반상대성의 게이지 등. 전자기의 $\mathbf B=\nabla\times\mathbf A$ 는 그 전형이다.
- **잉여 자유도 = 게이지 (→ L0 symmetry)**: 6→4 로 줄였지만 4 도 과잉이다. $(\phi,\mathbf A)$ 의 무한히 많은 선택이 같은 물리를 준다 — 게이지 자유도(→ 02). 잉여 기술 자유도는 항상 대칭으로 나타난다.
- **측정 가능성 (→ L0 measurement)**: 무엇이 물리인가는 무엇이 측정 가능한가로 정해진다. 장 $\mathbf E,\mathbf B$ (와 게이지 불변량)는 측정 가능, 국소 $\mathbf A$ 자체는 아니다(→ 02).

---

## 🪜 창발

- **L4 상대성**: $(\phi,\mathbf A)\to A^\mu$ 4-벡터, $\mathbf E,\mathbf B\to F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$. 6 성분 장의 구속이 텐서의 반대칭성으로, 4 성분 퍼텐셜이 게이지 장으로 자연스럽게 통합(→ Ch5-02).
- **L3 QED**: $A_\mu$ 가 기본 양자장. 광자 = $A_\mu$ 의 들뜸. $\mathbf E,\mathbf B$ 가 아니라 $A_\mu$ 가 라그랑지안의 변수다(→ Ch5-04, L3).
- **L3 표준모형**: $\mathbf A=\nabla\times$ 의 비가환 일반화가 양–밀스 장 $A^a_\mu$, 게이지 장이 곧 힘의 전달자(→ L3).

---

## 📐 예측·반증

- **예측 1**: $\nabla\cdot\mathbf B=0$ 이 정확하면, 모든 영역(단순 연결)에서 $\mathbf A$ 가 존재. 반증 = 자기홀극 검출 시 전역 $\mathbf A$ 불가 → 디랙 양자화 조건 $qg=2\pi n\hbar$ 검증.
- **예측 2**: 시변 회로에서 유도 $\mathbf E$ 의 비보존 부분은 정확히 $-\partial_t\mathbf A$ 와 같다 — 자기장 변화율로부터 정량 예측, LCR 회로로 검증.
- **반증 가능성**: 만약 어떤 측정이 $(\phi,\mathbf A)$ 의 게이지 불변 조합으로 환원되지 않는 절대값에 의존한다면, 퍼텐셜 매개변수화의 전제가 깨진다 — 지금까지 그런 측정은 없다.

---

## 🤔 다음 질문

같은 $\mathbf E,\mathbf B$ 를 주는 $(\phi,\mathbf A)$ 가 무한히 많다면 — 그 *임의성* 의 정확한 형태는 무엇이고, 왜 측정량은 그에 무관한가? 이것이 **게이지 자유도**(→ 02) 이며, "측정 불가능한 것은 물리가 아니다" 의 교과서 사례다.

---

🧩 **Principle** — 맥스웰의 두 구조 방정식 $\nabla\cdot\mathbf B=0$, $\nabla\times\mathbf E=-\partial_t\mathbf B$ 는 벡터 항등식 $\nabla\cdot(\nabla\times)=0$, $\nabla\times(\nabla)=0$ 을 통해 $\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 를 *강제* 한다. 6 성분 장이 4 성분 퍼텐셜로 압축된다.

🔬 **Boundary** — 다중 연결 영역(아로노프–봄)·자기홀극(디랙 양자화)·광자 척도(QED 양자화)에서 고전 퍼텐셜 표현은 수정·확장된다.

🪜 **Emergence** — $(\phi,\mathbf A)\to A^\mu$, $\mathbf E,\mathbf B\to F_{\mu\nu}$ 로 상대론적 통합(→ L4); $A_\mu$ 가 QED 의 기본 양자장(→ L3); 게이지 장이 표준모형 힘의 전달자(→ L3).

---

## 📝 연습문제

<details>
<summary><b>[기초] 벡터 항등식 직접 확인</b></summary>

<br/>

**문제.** $\nabla\cdot(\nabla\times\mathbf A)=0$ 과 $\nabla\times(\nabla\phi)=0$ 을 성분(아인슈타인 합 규약·레비–치비타 $\epsilon_{ijk}$)으로 증명하라.

**풀이.**
발산의 회전:
$$\nabla\cdot(\nabla\times\mathbf A)=\partial_i(\epsilon_{ijk}\partial_j A_k)=\epsilon_{ijk}\partial_i\partial_j A_k.$$
$\partial_i\partial_j$ 는 $i\leftrightarrow j$ 대칭, $\epsilon_{ijk}$ 는 반대칭. 대칭 텐서와 반대칭 텐서의 축약은 0 이다. 따라서 0. $\square$

그래디언트의 회전:
$$[\nabla\times(\nabla\phi)]_i=\epsilon_{ijk}\partial_j\partial_k\phi.$$
같은 논리로 $\partial_j\partial_k$ 대칭, $\epsilon_{ijk}$ 반대칭 → 0. $\square$

이 두 항등식이 각각 $\nabla\cdot\mathbf B=0$ 과 패러데이 법칙을 자동 만족시키는 기계다.

</details>

<details>
<summary><b>[심화] 균일 자기장의 벡터 퍼텐셜</b></summary>

<br/>

**문제.** 균일 자기장 $\mathbf B=B_0\hat{\mathbf z}$ 에 대해 (a) 대칭 게이지 $\mathbf A=\tfrac12\mathbf B\times\mathbf r$, (b) 란다우 게이지 $\mathbf A=B_0 x\,\hat{\mathbf y}$ 가 모두 $\nabla\times\mathbf A=\mathbf B$ 를 줌을 보이고, 두 표현이 게이지 변환으로 연결됨을 보여라.

**풀이.**
(a) $\mathbf A=\tfrac12 B_0(\mathbf{\hat z}\times\mathbf r)=\tfrac12 B_0(-y,x,0)$. 회전:
$$(\nabla\times\mathbf A)_z=\partial_x A_y-\partial_y A_x=\tfrac12 B_0-(-\tfrac12 B_0)=B_0.\ \checkmark$$
(b) $\mathbf A=(0,B_0 x,0)$: $(\nabla\times\mathbf A)_z=\partial_x(B_0 x)=B_0.\ \checkmark$

차이: $\mathbf A_b-\mathbf A_a=(\tfrac12 B_0 y,\ \tfrac12 B_0 x,\ 0)=\nabla\chi$ 이려면 $\chi=\tfrac12 B_0 xy$. 확인: $\nabla\chi=(\tfrac12 B_0 y,\tfrac12 B_0 x,0).\ \checkmark$ 즉 $\mathbf A_b=\mathbf A_a+\nabla\chi$ — 게이지 변환(→ 02). 같은 $\mathbf B$ 를 주는 두 다른 $\mathbf A$.

</details>

<details>
<summary><b>[논문 비평] 퍼텐셜은 "실재" 인가?</b></summary>

<br/>

**문제.** "벡터 퍼텐셜은 단지 수학적 도구이며 물리적 실재가 아니다" 라는 주장과 "아로노프–봄 효과는 $\mathbf A$ 가 실재임을 증명한다" 는 주장을 비판적으로 평가하라.

**논점.**
- 고전 전자기 한정으로 보면 첫 주장은 일리가 있다: 모든 *고전적* 관측량은 $\mathbf E,\mathbf B$ (게이지 불변량)로 환원된다.
- 그러나 양자역학에서 $\mathbf A$ 는 위상에 직접 들어가고, 장이 0 인 영역에서도 간섭에 영향(→ 05). 이는 국소적으로 $\mathbf A$ 가 정보를 나름을 시사.
- **균형 잡힌 결론**: 실재인 것은 국소 $\mathbf A$ 자체가 아니라 그 **게이지 불변 조합** — 닫힌 경로의 순환 $\oint\mathbf A\cdot d\boldsymbol\ell$ (자속). 아로노프–봄이 보이는 것은 "퍼텐셜의 국소값" 이 아니라 "위상학적·게이지 불변량" 의 실재성이다. 따라서 두 극단 모두 부정확하며, 정확한 진술은 "**게이지 불변량만 물리**"(→ 02, L0 measurement) 다.
- 비판: $\mathbf A$ 를 무비판적으로 "실재" 라 부르는 대중적 서술은 게이지 자유도를 간과한다. 반대로 "순수 도구" 라는 주장은 양자 위상의 비국소적 구조를 놓친다.

</details>

---

### 실험 1: 구조 방정식 자동 만족 수치 확인

임의의 매끄러운 $\mathbf A,\phi$ 에서 $\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 를 만들면, 이산 미분으로도 $\nabla\cdot\mathbf B\approx 0$ 과 $\nabla\times\mathbf E+\partial_t\mathbf B\approx 0$ 이 격자 오차 수준에서 성립함을 본다.

```python
import numpy as np

# 3D 격자
n = 40; L = 2*np.pi; h = L/n
x = np.linspace(0, L, n, endpoint=False)
X, Y, Z = np.meshgrid(x, x, x, indexing='ij')

# 임의의 매끄러운 퍼텐셜 (시간 의존)
def potentials(t):
    Ax = np.sin(Y)*np.cos(Z) + 0.3*np.cos(t)*np.sin(X)
    Ay = np.cos(X)*np.sin(Z)
    Az = np.sin(X)*np.cos(Y)
    phi = np.cos(X)*np.cos(Y)*np.cos(Z)
    return Ax, Ay, Az, phi

def curl(Fx, Fy, Fz):
    dFz_dy = np.gradient(Fz, h, axis=1); dFy_dz = np.gradient(Fy, h, axis=2)
    dFx_dz = np.gradient(Fx, h, axis=2); dFz_dx = np.gradient(Fz, h, axis=0)
    dFy_dx = np.gradient(Fy, h, axis=0); dFx_dy = np.gradient(Fx, h, axis=1)
    return dFz_dy-dFy_dz, dFx_dz-dFz_dx, dFy_dx-dFx_dy

def div(Fx, Fy, Fz):
    return (np.gradient(Fx, h, axis=0) + np.gradient(Fy, h, axis=1)
            + np.gradient(Fz, h, axis=2))

def grad(f):
    return (np.gradient(f, h, axis=0), np.gradient(f, h, axis=1),
            np.gradient(f, h, axis=2))

t, dt = 0.5, 1e-4
Ax, Ay, Az, phi = potentials(t)
Ax2, Ay2, Az2, _ = potentials(t+dt)
dAx = (Ax2-Ax)/dt; dAy = (Ay2-Ay)/dt; dAz = (Az2-Az)/dt

# B = ∇×A
Bx, By, Bz = curl(Ax, Ay, Az)
# E = -∇φ - ∂A/∂t
gx, gy, gz = grad(phi)
Ex, Ey, Ez = -gx-dAx, -gy-dAy, -gz-dAz

# 구조 방정식 1: ∇·B = 0
divB = div(Bx, By, Bz)
print("max|∇·B| =", np.max(np.abs(divB[2:-2,2:-2,2:-2])))

# 구조 방정식 2: ∇×E + ∂B/∂t = 0
Bx2, By2, Bz2 = curl(Ax2, Ay2, Az2)
dBx = (Bx2-Bx)/dt; dBy = (By2-By)/dt; dBz = (Bz2-Bz)/dt
cEx, cEy, cEz = curl(Ex, Ey, Ez)
res = np.abs(cEx+dBx) + np.abs(cEy+dBy) + np.abs(cEz+dBz)
print("max|∇×E + ∂B/∂t| =", np.max(res[2:-2,2:-2,2:-2]))
```

두 잔차 모두 격자 간격 $h^2$ 수준으로 0 에 수렴한다. 구조 방정식이 *방정식이 아니라 항등식* 임을 수치로 확인한다.

---
<div align="center">

[◀ 이전](../ch3-light-inevitable/05-radiation.md) · [📚 README](../README.md) · [다음 ▶](./02-gauge-freedom.md)

</div>
