# 📜 네 방정식의 완성

*"맥스웰 방정식은 네 개" 라고 나열하는 것과 — 왜 둘은 원천 방정식이고 둘은 구조 방정식인지, 미분형과 적분형이 각각 무엇을 말하는지 그 *조직 원리* 를 보는 것은 다르다.*

## 🎯 핵심 질문

이제 네 조각이 모두 손에 있다. 이들을 미분형으로 모으면:

$$
\begin{aligned}
\nabla\cdot\mathbf E&=\frac{\rho}{\varepsilon_0} &&\text{(가우스 — 전기)}\\
\nabla\cdot\mathbf B&=0 &&\text{(가우스 — 자기)}\\
\nabla\times\mathbf E&=-\frac{\partial\mathbf B}{\partial t} &&\text{(패러데이)}\\
\nabla\times\mathbf B&=\mu_0\mathbf J+\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t} &&\text{(앙페르–맥스웰)}
\end{aligned}
$$

이 문서의 질문은 둘이다. (1) 네 방정식은 어떤 *구조* 로 조직되는가 — 왜 가우스(전기)와 앙페르–맥스웰은 우변에 원천($\rho,\mathbf J$)을 갖는 "**원천 방정식**" 이고, $\nabla\cdot\mathbf B=0$ 과 패러데이는 우변에 원천이 없는 "**구조 방정식**" 인가? (2) 미분형과 적분형은 각각 무엇을 보여주며, 둘은 어떻게 동치인가?

## 🌍 어디서 나타나나

- **정전기/정자기**: $\partial_t=0$ 이면 네 방정식이 $\nabla\cdot\mathbf E=\rho/\varepsilon_0$, $\nabla\times\mathbf B=\mu_0\mathbf J$ 등으로 분리되어 전기·자기가 독립한다.
- **진공 전자기파**: $\rho=0,\mathbf J=0$ 이면 원천 방정식의 우변이 사라지고, 네 식이 결합해 파동방정식을 낳는다(→ Ch3-01).
- **회로 이론**: 적분형이 키르히호프 법칙·인덕턴스·커패시턴스로 환원된다.
- **수치 시뮬레이션(FDTD)**: 미분형의 회전 두 식을 시공간 격자에서 교대로 갱신한다(→ Ch7-01).

## 🔍 직관의 함정

**함정 1 — "네 방정식은 독립적인 네 사실이다."** 아니다. 구조 방정식 둘($\nabla\cdot\mathbf B=0$, 패러데이)은 퍼텐셜의 존재를 *허락* 하는 항등식적 성격을 갖고, 원천 방정식 둘만이 진정한 동역학을 담는다. 게다가 두 발산 식은 두 회전 식 + 전하 보존에서 부분적으로 따라 나온다(아래 유도).

**함정 2 — "적분형과 미분형은 다른 법칙이다."** 같은 법칙의 두 표현이다. 가우스·스토크스 정리가 둘을 정확히 잇는다. 미분형은 *점마다의 국소* 관계, 적분형은 *영역 전체의 회계* 다.

**함정 3 — "$\nabla\cdot\mathbf B=0$ 은 자기장이 0 이라는 뜻이다."** 아니다. 자기장의 *발산* 이 0, 즉 자기력선이 끊기지 않고 닫힌 고리를 이룬다는 뜻이다. 자기 원천(홀극)이 없다.

**함정 4 — "전기와 자기는 대칭이다."** 거의 대칭이지만 원천 항에서 깨진다 — 전기 원천($\rho,\mathbf J$)은 있고 자기 원천(자하·자류)은 없다($\nabla\cdot\mathbf B=0$, 패러데이 우변 무원천). 이 비대칭은 자기홀극 부재의 표현(→ Ch1-05).

## ⚙️ 제1원리 유도

### 1단계 — 적분형 ↔ 미분형 (가우스 정리)

가우스(전기)의 미분형에 부피 적분과 발산 정리를 적용:

$$\int_V(\nabla\cdot\mathbf E)\,dV=\frac{1}{\varepsilon_0}\int_V\rho\,dV\;\Longrightarrow\;\oint_{\partial V}\mathbf E\cdot d\mathbf A=\frac{Q_{\text{enc}}}{\varepsilon_0}.$$

마찬가지로 $\nabla\cdot\mathbf B=0$ 은 $\oint_{\partial V}\mathbf B\cdot d\mathbf A=0$(닫힌 면을 지나는 순 자속은 0). 발산 정리가 점마다의 미분형을 영역 회계인 적분형으로 옮긴다. □

### 2단계 — 적분형 ↔ 미분형 (스토크스 정리)

패러데이·앙페르–맥스웰의 회전 식에 곡면 적분과 스토크스 정리를 적용:

$$\oint_{\partial\Sigma}\mathbf E\cdot d\boldsymbol\ell=-\frac{d}{dt}\int_\Sigma\mathbf B\cdot d\mathbf A,$$
$$\oint_{\partial\Sigma}\mathbf B\cdot d\boldsymbol\ell=\mu_0 I_{\text{enc}}+\mu_0\varepsilon_0\frac{d}{dt}\int_\Sigma\mathbf E\cdot d\mathbf A.$$

스토크스 정리가 회전의 곡면 적분을 경계 고리 순환으로 바꾼다. 미분형과 적분형의 동치가 두 적분 정리에 의해 완전하다. □

### 3단계 — 원천 방정식 vs 구조 방정식

네 방정식을 우변으로 분류한다.

**원천 방정식**(우변에 $\rho,\mathbf J$ — 물질이 장을 만든다):
$$\nabla\cdot\mathbf E=\frac{\rho}{\varepsilon_0},\qquad\nabla\times\mathbf B-\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}=\mu_0\mathbf J.$$

**구조 방정식**(우변에 원천 없음 — 장 자체의 기하):
$$\nabla\cdot\mathbf B=0,\qquad\nabla\times\mathbf E+\frac{\partial\mathbf B}{\partial t}=0.$$

이 분류는 공변 형식에서 선명해진다. 원천 방정식 둘 = $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$, 구조 방정식 둘 = 비앙키 항등식 $\partial_{[\mu}F_{\nu\rho]}=0$(→ Ch5-02). 구조 방정식은 $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 로 두면 *항등적으로* 만족되므로, 퍼텐셜의 존재를 허락한다(→ Ch4-01). □

### 4단계 — 구조 방정식은 퍼텐셜을 낳는다

$\nabla\cdot\mathbf B=0$ 은 헬름홀츠 정리에 의해 $\mathbf B=\nabla\times\mathbf A$ 를 허락한다(발산 없는 장은 회전으로 쓸 수 있음). 이를 패러데이에 대입:

$$\nabla\times\mathbf E=-\frac{\partial}{\partial t}(\nabla\times\mathbf A)=-\nabla\times\frac{\partial\mathbf A}{\partial t}\;\Rightarrow\;\nabla\times\!\left(\mathbf E+\frac{\partial\mathbf A}{\partial t}\right)=0.$$

회전이 0 인 장은 스칼라 퍼텐셜로 쓸 수 있으므로 $\mathbf E+\partial_t\mathbf A=-\nabla\phi$, 즉

$$\boxed{\mathbf B=\nabla\times\mathbf A,\qquad\mathbf E=-\nabla\phi-\frac{\partial\mathbf A}{\partial t}}$$

구조 방정식 둘이 *자동* 만족된다. 6 성분 장 $(\mathbf E,\mathbf B)$ 이 4 성분 퍼텐셜 $(\phi,\mathbf A)$ 로 줄어든다(→ Ch4-01). □

### 5단계 — 방정식 수 세기와 전하 보존의 내장

네 벡터/스칼라 방정식은 성분으로 $3+3+1+1=8$ 개의 스칼라 식. 미지장은 $\mathbf E,\mathbf B$ 의 6 성분. 식이 더 많아 보이지만, 두 발산 식은 두 회전 식 + 전하 보존과 정합적으로 묶여 *과결정이 아니다*. 실제로 앙페르–맥스웰에 발산을 취하면 전하 보존이 자동으로 나온다(다음 문서 Ch2-05 에서 상세). 네 방정식은 자기정합적인 최소 집합이다. □

## 🧪 실험·관측 증거

- **정전기·정자기의 분리**: 시간 무관 상황에서 전기·자기가 독립하고, 각 적분형(가우스·앙페르)이 모든 정적 측정을 설명한다.
- **진공 빛의 존재**: 원천이 0 인 곳에서도 네 방정식이 비자명한 해(전자기파)를 갖는다 — 구조 + 변위전류의 협업(→ Ch3-01).
- **퍼텐셜의 관측 가능한 효과**: 아로노프–봄 효과는 구조 방정식이 낳는 퍼텐셜 $\mathbf A$ 가 물리적 효과를 가짐을 보인다(→ Ch4-05).

### 실험 1: 네 방정식의 정합성 — 무작위 장의 항등식 점검

```python
import numpy as np

# 격자 위에서 퍼텐셜(φ, A)로부터 E, B를 만들면
# 구조 방정식 ∇·B=0, ∇×E+∂B/∂t=0 이 자동으로(수치 오차 내) 만족됨을 확인한다.
np.random.seed(0)
N = 24
L = 1.0
h = L/N
x = np.linspace(0, L, N, endpoint=False)
X, Y, Z = np.meshgrid(x, x, x, indexing='ij')

# 부드러운 임의 벡터 퍼텐셜 A(x,y,z,t) 와 스칼라 φ
def A_field(t):
    Ax = np.sin(2*np.pi*X)*np.cos(2*np.pi*Y)*np.cos(t)
    Ay = np.cos(2*np.pi*Z)*np.sin(2*np.pi*X)*np.cos(t)
    Az = np.cos(2*np.pi*Y)*np.sin(2*np.pi*Z)*np.cos(t)
    return np.array([Ax, Ay, Az])

phi = np.cos(2*np.pi*X)*np.cos(2*np.pi*Y)

def curl(F):
    Fx, Fy, Fz = F
    dFz_dy = np.gradient(Fz, h, axis=1); dFy_dz = np.gradient(Fy, h, axis=2)
    dFx_dz = np.gradient(Fx, h, axis=2); dFz_dx = np.gradient(Fz, h, axis=0)
    dFy_dx = np.gradient(Fy, h, axis=0); dFx_dy = np.gradient(Fx, h, axis=1)
    return np.array([dFz_dy-dFy_dz, dFx_dz-dFz_dx, dFy_dx-dFx_dy])

def div(F):
    Fx, Fy, Fz = F
    return np.gradient(Fx,h,axis=0)+np.gradient(Fy,h,axis=1)+np.gradient(Fz,h,axis=2)

t, dt = 0.3, 1e-4
A = A_field(t); A2 = A_field(t+dt)
dAdt = (A2 - A)/dt
grad_phi = np.array(np.gradient(phi, h))

B = curl(A)                       # B = ∇×A
E = -grad_phi - dAdt              # E = -∇φ - ∂A/∂t

# 구조 방정식 1: ∇·B = 0
print("max|∇·B|        =", np.abs(div(B)).max(), " (→ 0, 구조방정식)")

# 구조 방정식 2: ∇×E + ∂B/∂t = 0
B2 = curl(A_field(t+dt)); dBdt = (B2 - B)/dt
resid = curl(E) + dBdt
print("max|∇×E+∂B/∂t|  =", np.abs(resid).max(), " (→ 0, 패러데이 자동만족)")
print("→ 퍼텐셜로 쓰면 구조 방정식 둘이 항등적으로 성립")
```

퍼텐셜 $(\phi,\mathbf A)$ 로 장을 구성하면 $\nabla\cdot\mathbf B=0$ 과 패러데이가 수치 오차 내에서 자동 성립한다 — 구조 방정식이 퍼텐셜의 존재 조건임을 보인다.

## 🔬 경계

- **자기홀극을 포함한 대칭 확장.** 만약 자하 $\rho_m$·자류 $\mathbf J_m$ 이 존재하면 $\nabla\cdot\mathbf B=\mu_0\rho_m$, $\nabla\times\mathbf E=-\partial_t\mathbf B-\mu_0\mathbf J_m$ 으로 대칭화된다. 홀극이 발견되면 "구조 방정식" 도 원천을 갖게 된다(→ L3 디랙 양자화).
- **고전 장으로서의 한계.** 네 방정식은 *고전* 장을 기술한다. 광자(장의 양자), 진공 요동, 강한 장 비선형성은 QED 를 요구한다(→ L3).
- **매질 속의 형태.** 물질 안에서는 $\mathbf D,\mathbf H$ 를 도입한 거시적 맥스웰 방정식으로 다시 써야 한다(→ Ch6, → Ch2-06 경계조건).

## 🧬 횡단 원리

- **원천/구조의 분리 = 변분/기하의 분리.** 원천 방정식은 작용의 변분(오일러–라그랑주)에서 나오고, 구조 방정식은 $F=dA$ 의 기하적 항등식(비앙키)이다(→ L0 variational, → Ch5-04).
- **퍼텐셜과 게이지.** 구조 방정식이 퍼텐셜을 허락하고, 퍼텐셜의 비유일성이 게이지 자유도를 낳는다(→ L0 measurement, → Ch4).
- **전하 보존의 내장.** 원천 방정식의 정합성이 $U(1)$ 보존류를 강제한다(→ L0 symmetry, → Ch2-05).

## 🪜 창발

- **공변 형식(→ Ch5-02).** 네 방정식이 단 둘로: $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$(원천) + $\partial_{[\mu}F_{\nu\rho]}=0$(구조/비앙키). 시공간 4차원에서 전기·자기 비대칭이 해소된다.
- **빛(→ Ch3-01).** 원천 0 영역에서 네 방정식이 파동방정식으로 합쳐진다.
- **변분 원리(→ Ch5-04).** 작용 $S=-\tfrac14\int F^2-\int J^\mu A_\mu$ 의 변분이 원천 방정식 둘을, $F=dA$ 가 구조 둘을 준다.

## 📐 예측·반증

- **정합성 예측**: 네 방정식은 임의의 초기 $\mathbf E,\mathbf B$(발산 제약 만족)에 대해 유일한 시간 발전을 준다. 이 결정론적 발전이 모든 전자기 현상을 예측한다.
- **반증**: 만약 $\oint\mathbf B\cdot d\mathbf A\ne0$ 인(순 자속이 0 이 아닌) 닫힌 면이 발견되면 $\nabla\cdot\mathbf B=0$ 이 깨지고 자기홀극의 증거다 — 정밀 탐색에서 아직 발견 안 됨.
- **수치 검증**: 퍼텐셜로 구성한 장은 구조 방정식을 자동 만족(실험 1) — 위반이 측정되면 헬름홀츠 분해나 미분형이 틀린 것.

## 🤔 다음 질문

네 방정식을 한 구조로 조립했고, 앙페르–맥스웰의 변위전류가 전하 보존을 회복함을 보았다. 그렇다면 이 정합성은 *우연* 인가, 아니면 네 방정식 안에 전하 보존이 *수학적으로 내장* 되어 있는가? 앙페르–맥스웰에 발산을 취하면 연속방정식이 정말 자동으로 나오는가? 그리고 이 보존은 더 깊은 원리($U(1)$ 대칭의 노에터 류)와 어떻게 연결되는가? 다음 문서가 전하 보존의 내장을 증명한다.

---

🧩 **Principle** — 네 방정식은 원천 방정식 둘($\nabla\cdot\mathbf E=\rho/\varepsilon_0$, 앙페르–맥스웰)과 구조 방정식 둘($\nabla\cdot\mathbf B=0$, 패러데이)로 조직된다. 구조 방정식은 $\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 로 자동 만족되어 퍼텐셜을 허락한다. 미분형과 적분형은 가우스·스토크스 정리로 동치다.

🔬 **Boundary** — 자기홀극이 발견되면 구조 방정식도 원천을 얻어 대칭화되고, 매질 속에서는 $\mathbf D,\mathbf H$ 형식으로 다시 써야 하며, 고전 장의 틀은 QED 에서 양자화된다(→ L3).

🪜 **Emergence** — 네 방정식이 공변 형식 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ + 비앙키로 둘로 줄고(→ Ch5-02), 원천 0 영역에서 빛을 낳으며(→ Ch3-01), 작용 $-\tfrac14\int F^2$ 의 변분에서 유도된다(→ Ch5-04).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 미분형 ↔ 적분형</b></summary>

<br/>

**문제**: 가우스 법칙 미분형 $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 으로부터 적분형 $\oint\mathbf E\cdot d\mathbf A=Q_{\text{enc}}/\varepsilon_0$ 을 유도하고, 점전하 $q$ 주위 반지름 $r$ 구면에 적용해 $E=q/(4\pi\varepsilon_0 r^2)$ 을 얻어라.

**풀이**: 미분형을 부피 $V$ 에서 적분하고 발산 정리 적용:

$$\int_V(\nabla\cdot\mathbf E)dV=\oint_{\partial V}\mathbf E\cdot d\mathbf A=\frac{1}{\varepsilon_0}\int_V\rho\,dV=\frac{Q_{\text{enc}}}{\varepsilon_0}.$$

구 대칭이므로 구면에서 $\mathbf E$ 는 반지름 방향·균일 크기 $E$. $\oint\mathbf E\cdot d\mathbf A=E\cdot4\pi r^2=q/\varepsilon_0$, 따라서 $E=q/(4\pi\varepsilon_0 r^2)$. 쿨롱 역제곱 회복.

</details>

<details>
<summary><b>🟡 심화 — 구조 방정식이 퍼텐셜을 낳는다</b></summary>

<br/>

**문제**: $\nabla\cdot\mathbf B=0$ 과 패러데이 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 로부터 $\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 가 따라옴을 단계적으로 보여라.

**풀이**: 
(1) $\nabla\cdot\mathbf B=0$ → 발산 없는 장이므로 헬름홀츠 정리에 의해 벡터 퍼텐셜 존재: $\mathbf B=\nabla\times\mathbf A$.
(2) 패러데이에 대입: $\nabla\times\mathbf E=-\partial_t(\nabla\times\mathbf A)=-\nabla\times\partial_t\mathbf A$, 따라서 $\nabla\times(\mathbf E+\partial_t\mathbf A)=0$.
(3) 회전 0 장은 스칼라 퍼텐셜의 그래디언트: $\mathbf E+\partial_t\mathbf A=-\nabla\phi$, 즉 $\mathbf E=-\nabla\phi-\partial_t\mathbf A$.

결론: 구조 방정식 둘은 이 퍼텐셜 표현으로 *항등적* 만족되므로, 진정한 동역학은 원천 방정식 둘에만 담긴다. 6 성분이 4 성분으로(→ Ch4-01).

</details>

<details>
<summary><b>🔴 논문 비평 — "맥스웰 방정식은 네 개인가"</b></summary>

<br/>

**문제**: "맥스웰 방정식은 정확히 네 개의 독립적인 법칙이다" 라는 통념을 비판하라. 방정식의 개수가 형식(미분/적분, 3D/공변)과 관점에 따라 어떻게 달라지는지, 그리고 무엇이 진정으로 독립적인지 논하라.

**풀이 요지**: 
"네 개" 는 3D 벡터 표기의 인공물이다. 관점에 따라:
- **성분 세기**: $3+3+1+1=8$ 개 스칼라 식, 미지장 6 성분 — 두 발산 식이 회전 식 + 보존과 묶여 과결정 아님.
- **공변 형식**: 단 *두* 개의 텐서 방정식 — $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$(원천)와 $\partial_{[\mu}F_{\nu\rho]}=0$(비앙키). 후자는 $F=dA$ 의 *항등식* 이므로 "법칙" 이라기보다 기하.
- **미분형식(form) 언어**: $dF=0$(구조), $d\star F=\mu_0\star J$(원천) — 단 두 식.
- **퍼텐셜 + 변분**: $-\tfrac14\int F^2$ 의 변분 *하나* 가 원천 방정식 둘을 낳고, 구조 둘은 정의상 따라옴.

진정으로 독립적인 동역학은 원천 방정식 둘이며, 구조 방정식 둘은 $F=dA$ 의 기하적 귀결이다. 좋은 비평은 "네 개" 를 *역사적·교육적 분해* 로 보고, 더 깊은 구조(공변·변분·미분형식)에서 그 수가 줄어듦을 인식한다. "개수" 는 표기의 함수이지 물리의 본질이 아니다.

</details>

---
<div align="center">

[◀ 이전](./03-faraday-law.md) · [📚 README](../README.md) · [다음 ▶](./05-charge-conservation.md)

</div>
