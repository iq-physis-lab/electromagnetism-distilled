# 🔒 전하 보존과 연속방정식

*"전하는 보존된다" 고 가정하는 것과 — 앙페르–맥스웰 방정식에 발산을 취하면 연속방정식이 *자동으로* 튀어나옴을, 그리고 그것이 $U(1)$ 대칭의 노에터 류임을 보는 것은 다르다.*

## 🎯 핵심 질문

전하 보존(연속방정식)은

$$\frac{\partial\rho}{\partial t}+\nabla\cdot\mathbf J=0$$

이다 — 한 영역의 전하가 줄면 정확히 그만큼이 경계를 통해 빠져나간다. 흔히 이것을 *별도의 가정* 으로 취급한다. 그러나 맥스웰 방정식이 완성되면 전하 보존은 더 이상 가정이 아니라 *정리* 다 — 네 방정식 안에 수학적으로 **내장(built-in)** 되어 있다.

이 문서의 질문은 셋이다. (1) 앙페르–맥스웰 + 가우스 법칙에 발산을 취하면 연속방정식이 *어떻게* 자동으로 나오는가? (2) 변위전류가 *없으면* 이 보존이 어떻게 깨지는가 — 보존이 변위전류를 *요구* 한 것과 변위전류가 보존을 *낳는* 것은 어떤 의미에서 같은 동전의 양면인가? (3) 전하 보존은 더 깊은 원리, 즉 국소 $U(1)$ 게이지 대칭의 노에터 보존류와 어떻게 연결되는가(→ L0 symmetry)?

## 🌍 어디서 나타나나

- **모든 회로**: 키르히호프 전류 법칙(접점에 들어온 전류 = 나간 전류)이 연속방정식의 적분형이다.
- **충전·방전**: 축전기 극판의 전하 변화는 정확히 도선 전류의 시간 적분이다.
- **플라스마·이온 수송**: 하전 입자의 밀도 변화가 전류 발산과 정확히 균형.
- **입자물리**: 전하 보존은 입자 반응에서 절대적 선택 규칙 — 양변의 총 전하가 항상 같다(→ L3).

## 🔍 직관의 함정

**함정 1 — "전하 보존은 독립적인 실험 사실/공리다."** 부분적으로만 맞다. 실험적으로 확립됐지만, *완성된* 맥스웰 방정식 안에서는 가정이 아니라 정리다 — 앙페르–맥스웰에 발산을 취하면 강제로 따라 나온다.

**함정 2 — "변위전류와 전하 보존은 별개 주제다."** 정반대로 *동치* 다. Ch2-02 에서는 전하 보존이 변위전류 $\varepsilon_0\partial_t\mathbf E$ 를 *요구* 했고, 여기서는 변위전류가 전하 보존을 *낳는다*. 둘은 같은 정합성의 양면이다.

**함정 3 — "보존은 전역(global) 회계다."** 아니다. 연속방정식은 *국소* 식이다 — 전하가 한 점에서 사라져 멀리서 나타나는 일은 없고, 반드시 경계를 통한 *흐름* 으로만 이동한다. 전역 보존은 국소 보존의 약한 귀결일 뿐이다.

**함정 4 — "노에터 정리는 역학에만 적용된다."** 아니다. 전하 보존은 국소 $U(1)$ 위상 대칭의 노에터 류이며, 이것이 전자기 게이지 원리의 출발점이다(→ Ch4-04).

## ⚙️ 제1원리 유도

### 1단계 — 앙페르–맥스웰에 발산을 취한다

완성된 앙페르–맥스웰 법칙

$$\nabla\times\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}$$

의 양변에 발산을 취한다.

$$\underbrace{\nabla\cdot(\nabla\times\mathbf B)}_{\equiv\,0}=\mu_0\nabla\cdot\mathbf J+\mu_0\varepsilon_0\frac{\partial}{\partial t}(\nabla\cdot\mathbf E).$$

좌변은 회전의 발산이므로 항등적으로 0. □

### 2단계 — 가우스 법칙을 대입한다

가우스 법칙 $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 을 우변 마지막 항에 대입:

$$0=\mu_0\nabla\cdot\mathbf J+\mu_0\varepsilon_0\frac{\partial}{\partial t}\!\left(\frac{\rho}{\varepsilon_0}\right)=\mu_0\nabla\cdot\mathbf J+\mu_0\frac{\partial\rho}{\partial t}.$$

$\mu_0$ 로 나누면

$$\boxed{\frac{\partial\rho}{\partial t}+\nabla\cdot\mathbf J=0}$$

연속방정식이 — 추가 가정 없이 — 앙페르–맥스웰 + 가우스 법칙에서 *자동으로* 나왔다. 전하 보존은 맥스웰 방정식에 내장되어 있다. □

### 3단계 — 변위전류 없이는 깨진다

만약 변위전류를 떼고 정상전류 앙페르 법칙 $\nabla\times\mathbf B=\mu_0\mathbf J$ 만 쓴다면, 발산을 취할 때 $\partial_t(\nabla\cdot\mathbf E)$ 항이 없으므로

$$0=\mu_0\nabla\cdot\mathbf J\;\Rightarrow\;\nabla\cdot\mathbf J=0\;\Rightarrow\;\frac{\partial\rho}{\partial t}=0.$$

즉 전하 밀도가 절대 변할 수 없다는 *틀린* 결론. 변위전류 항이 정확히 $\partial_t\rho$ 를 살려내어 보존을 회복시킨다. **변위전류가 곧 전하 보존의 메커니즘이다.** □

### 4단계 — 적분형: 전역 전하 보존

연속방정식을 부피 $V$ 에서 적분하고 발산 정리:

$$\frac{d}{dt}\int_V\rho\,dV=-\oint_{\partial V}\mathbf J\cdot d\mathbf A.$$

좌변은 $V$ 안 총 전하의 변화율, 우변은 경계를 통해 *빠져나가는* 전류. 전하는 생성·소멸하지 않고 오직 *흐름* 으로만 이동한다. $V$ 를 전 우주로 키우고 경계에서 $\mathbf J\to0$ 이면 $\frac{d}{dt}Q_{\text{tot}}=0$ — 총 전하 불변. □

### 5단계 — $U(1)$ 대칭의 노에터 류

전자기 작용 $S=-\tfrac14\int F_{\mu\nu}F^{\mu\nu}d^4x-\int J^\mu A_\mu d^4x$ 는 게이지 변환 $A_\mu\to A_\mu+\partial_\mu\chi$ 아래 불변이다(원천 항의 변화 $-\int J^\mu\partial_\mu\chi\,d^4x=\int(\partial_\mu J^\mu)\chi\,d^4x$ 이 부분적분으로 사라지려면 $\partial_\mu J^\mu=0$ 필요). 즉

$$\partial_\mu J^\mu=\frac{\partial\rho}{\partial t}+\nabla\cdot\mathbf J=0$$

은 곧 작용의 게이지 불변성의 요구다. 노에터 정리: *국소 $U(1)$ 위상 대칭* ↔ *전하의 국소 보존*. 전하 보존은 대칭의 그림자다(→ L0 symmetry, → Ch4-04). □

## 🧪 실험·관측 증거

- **키르히호프 전류 법칙**: 모든 회로 노드에서 들어온 전류 = 나간 전류. 연속방정식 적분형의 일상적 검증.
- **전하 보존의 극한 검증**: 전자 붕괴($e^-\to\nu+\gamma$ 등 전하 비보존 과정)의 수명 하한은 $>10^{26}$ 년으로 측정됨 — 전하 보존은 알려진 가장 정확한 보존 법칙 중 하나.
- **입자 반응의 선택 규칙**: 가속기에서 모든 반응의 양변 총 전하가 일치. 위반 사례 0 건.

### 실험 1: 맥스웰에 내장된 전하 보존 — 수치 항등식 확인

```python
import numpy as np

# 임의의 부드러운 E(x,y,z,t), B(x,y,z,t) 를 잡고
# ρ ≡ ε0 ∇·E, J ≡ (1/μ0)∇×B - ε0 ∂E/∂t 로 정의하면
# ∂ρ/∂t + ∇·J = 0 이 (수치 오차 내) 자동 성립함을 보인다.
np.random.seed(1)
eps0, mu0 = 8.8541878128e-12, 1.25663706212e-6
N, L = 20, 1.0
h = L/N
x = np.linspace(0, L, N, endpoint=False)
X, Y, Z = np.meshgrid(x, x, x, indexing='ij')

def E_field(t):
    Ex = np.sin(2*np.pi*X)*np.cos(2*np.pi*Y)*np.cos(t)
    Ey = np.cos(2*np.pi*Z)*np.sin(2*np.pi*Y)*np.cos(t)
    Ez = np.sin(2*np.pi*Z)*np.cos(2*np.pi*X)*np.cos(t)
    return np.array([Ex, Ey, Ez])

def B_field(t):
    Bx = np.cos(2*np.pi*Y)*np.sin(2*np.pi*Z)*np.sin(t)
    By = np.sin(2*np.pi*X)*np.cos(2*np.pi*Z)*np.sin(t)
    Bz = np.cos(2*np.pi*X)*np.sin(2*np.pi*Y)*np.sin(t)
    return np.array([Bx, By, Bz])

def curl(F):
    Fx,Fy,Fz = F
    return np.array([
        np.gradient(Fz,h,axis=1)-np.gradient(Fy,h,axis=2),
        np.gradient(Fx,h,axis=2)-np.gradient(Fz,h,axis=0),
        np.gradient(Fy,h,axis=0)-np.gradient(Fx,h,axis=1)])

def div(F):
    Fx,Fy,Fz = F
    return (np.gradient(Fx,h,axis=0)+np.gradient(Fy,h,axis=1)
            +np.gradient(Fz,h,axis=2))

t, dt = 0.5, 1e-4
E, E2 = E_field(t), E_field(t+dt)
B = B_field(t)
dEdt = (E2 - E)/dt

rho = eps0 * div(E)                        # 가우스 법칙으로 ρ 정의
J   = curl(B)/mu0 - eps0*dEdt              # 앙페르-맥스웰로 J 정의

# ∂ρ/∂t
rho2 = eps0*div(E_field(t+dt))
drhodt = (rho2 - rho)/dt
divJ = div(J)
resid = drhodt + divJ

print("max|∂ρ/∂t|     =", np.abs(drhodt).max())
print("max|∇·J|       =", np.abs(divJ).max())
print("max|∂ρ/∂t+∇·J| =", np.abs(resid).max(), " (→ 0, 보존이 내장됨)")
print("\n상대 잔차 =", np.abs(resid).max()/max(np.abs(drhodt).max(),1e-30))
```

가우스 법칙으로 $\rho$ 를, 앙페르–맥스웰로 $\mathbf J$ 를 정의하면 $\partial_t\rho+\nabla\cdot\mathbf J$ 가 수치 오차 수준으로 0 이 된다 — 보존이 맥스웰에 *수학적으로 내장* 되어 있음의 직접 시연.

### 실험 2: 변위전류를 빼면 보존이 깨진다

```python
import numpy as np

# 위와 같은 장에서, 변위전류 항을 뺀 "정상전류" J_wrong 으로 정의하면
# ∂ρ/∂t + ∇·J_wrong ≠ 0 이 됨을 보인다.
eps0, mu0 = 8.8541878128e-12, 1.25663706212e-6
N, L = 20, 1.0; h = L/N
x = np.linspace(0, L, N, endpoint=False)
X, Y, Z = np.meshgrid(x, x, x, indexing='ij')

def E_field(t):
    return np.array([np.sin(2*np.pi*X)*np.cos(2*np.pi*Y)*np.cos(t),
                     np.cos(2*np.pi*Z)*np.sin(2*np.pi*Y)*np.cos(t),
                     np.sin(2*np.pi*Z)*np.cos(2*np.pi*X)*np.cos(t)])
def B_field(t):
    return np.array([np.cos(2*np.pi*Y)*np.sin(2*np.pi*Z)*np.sin(t),
                     np.sin(2*np.pi*X)*np.cos(2*np.pi*Z)*np.sin(t),
                     np.cos(2*np.pi*X)*np.sin(2*np.pi*Y)*np.sin(t)])
def curl(F):
    Fx,Fy,Fz=F
    return np.array([np.gradient(Fz,h,axis=1)-np.gradient(Fy,h,axis=2),
                     np.gradient(Fx,h,axis=2)-np.gradient(Fz,h,axis=0),
                     np.gradient(Fy,h,axis=0)-np.gradient(Fx,h,axis=1)])
def div(F):
    Fx,Fy,Fz=F
    return (np.gradient(Fx,h,axis=0)+np.gradient(Fy,h,axis=1)+np.gradient(Fz,h,axis=2))

t,dt=0.5,1e-4
E=E_field(t); rho=eps0*div(E)
rho2=eps0*div(E_field(t+dt)); drhodt=(rho2-rho)/dt

J_correct = curl(B_field(t))/mu0 - eps0*(E_field(t+dt)-E)/dt   # 변위전류 포함
J_wrong   = curl(B_field(t))/mu0                                # 변위전류 제거

r_ok    = np.abs(drhodt + div(J_correct)).max()
r_wrong = np.abs(drhodt + div(J_wrong)).max()
print(f"변위전류 포함: max|∂ρ/∂t+∇·J| = {r_ok:.3e}   (보존 성립)")
print(f"변위전류 제거: max|∂ρ/∂t+∇·J| = {r_wrong:.3e}   (보존 깨짐!)")
print(f"비율 = {r_wrong/max(r_ok,1e-30):.1f}배 — 변위전류가 보존의 핵심")
```

변위전류를 제거하면 연속방정식 잔차가 폭발한다 — 변위전류가 곧 전하 보존의 메커니즘임을 정량적으로 보인다.

## 🔬 경계

- **국소 보존 vs 전역 보존.** 연속방정식은 *국소* 보존을 보장한다. 일반상대성의 휘어진 시공간에서는 $\partial_\mu J^\mu=0$ 이 $\nabla_\mu J^\mu=0$(공변 미분)으로 바뀌고, *전역* 전하의 정의가 미묘해진다(→ L4 GR).
- **양자 이상(anomaly).** 고전적으로 보존되는 류가 양자화 후 깨질 수 있다(카이럴 이상). 전기 전하의 $U(1)$ 은 이상이 상쇄되도록 표준모형의 입자 내용이 정교하게 짜여 있다(→ L3).
- **자기 전하.** 자기홀극이 존재한다면 자기 전하의 보존도 별도로 성립해야 하며, 디랙 양자화 조건이 따라온다(→ Ch1-05, → L3).

## 🧬 횡단 원리

- **대칭 → 보존 (노에터).** 국소 $U(1)$ 위상 대칭 ↔ 전하 보존. 이것이 게이지 원리의 핵심이며, 모든 게이지 이론의 원형이다(→ L0 symmetry, → Ch4-04).
- **정합성 = 보존.** 운동 방정식(앙페르–맥스웰)의 내부 정합성이 보존 법칙을 *강제* 한다 — 보존은 동역학의 부산물이 아니라 동역학을 짓는 제약(→ L0 variational).
- **국소성.** 보존이 국소 미분식으로 표현됨은, 전하가 비국소적으로 점프하지 않고 매끄러운 흐름으로만 이동함을 뜻한다 — 장 이론의 정신.

## 🪜 창발

- **게이지 원리(→ Ch4-04, → L3).** 전하 보존을 *국소* $U(1)$ 대칭으로 격상하면 공변미분 $D_\mu=\partial_\mu+iqA_\mu$ 가 강제되고 전자기 상호작용이 *지정* 된다. 보존이 상호작용을 낳는다.
- **공변 형식(→ Ch5-02).** $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 에 $\partial_\nu$ 를 취하면 $\partial_\nu\partial_\mu F^{\mu\nu}\equiv0$(반대칭) 이므로 $\partial_\nu J^\nu=0$ 이 *자동*. 4차원에서 보존은 장텐서 반대칭성의 직접 귀결.
- **표준모형(→ L3).** 전하 보존의 $U(1)$ 이 $SU(2)\times U(1)\times SU(3)$ 의 일부로 일반화되고, 색·약전하 보존도 같은 노에터 구조로 나온다.

## 📐 예측·반증

- **정량 예측**: 임의의 닫힌 면에서 $\frac{d}{dt}\int_V\rho\,dV=-\oint_{\partial V}\mathbf J\cdot d\mathbf A$ 가 정확히 성립. 위반 측정 = 맥스웰 방정식 또는 가우스 법칙의 붕괴.
- **반증**: 전자 붕괴(전하 비보존)의 관측 — 현재 수명 하한 $>6.6\times10^{28}$ 년, 위반 0 건. 단 한 건이라도 관측되면 $U(1)$ 게이지 대칭이 깨진 증거.
- **수치 반증**: 변위전류를 뺀 방정식은 보존을 위반한다(실험 2) — 이론적 일관성의 반증 시연.

## 🤔 다음 질문

전하 보존이 맥스웰에 내장됨을 보았다. 그런데 지금까지는 모두 *진공* 또는 매끄러운 영역의 이야기였다. 두 매질이 만나는 *계면* — 도체와 진공, 유전체와 유전체 — 에서 장은 어떻게 거동하는가? $\mathbf E,\mathbf B,\mathbf D,\mathbf H$ 의 어떤 성분이 연속이고 어떤 성분이 면전하·면전류 때문에 점프하는가? 이 경계조건이 굴절·반사·도파의 토대다. 다음 문서가 계면에서의 장을 유도한다.

---

🧩 **Principle** — 앙페르–맥스웰에 발산을 취하면 $\nabla\cdot(\nabla\times\mathbf B)\equiv0$ 와 가우스 법칙이 결합해 연속방정식 $\partial_t\rho+\nabla\cdot\mathbf J=0$ 이 *자동으로* 나온다. 전하 보존은 가정이 아니라 맥스웰에 내장된 정리이며, 국소 $U(1)$ 대칭의 노에터 류다.

🔬 **Boundary** — 국소 보존은 휘어진 시공간에서 공변 미분으로 수정되고(전역 전하 정의가 미묘, → L4 GR), 고전적으로 보존되는 류가 양자 이상으로 깨질 수 있으며(→ L3), 자기홀극이 있다면 별도의 자기 전하 보존이 따라온다.

🪜 **Emergence** — 전하 보존을 국소 $U(1)$ 로 격상하면 공변미분 $D_\mu$ 가 강제되어 전자기 상호작용을 지정하고(→ Ch4-04), 공변 형식 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 의 반대칭성에서 $\partial_\nu J^\nu=0$ 이 자동으로 나오며(→ Ch5-02), 표준모형으로 일반화된다(→ L3).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 보존의 적분형</b></summary>

<br/>

**문제**: 연속방정식 $\partial_t\rho+\nabla\cdot\mathbf J=0$ 을 부피 $V$ 에 적분해 $\frac{dQ_V}{dt}=-\oint_{\partial V}\mathbf J\cdot d\mathbf A$ 를 유도하고, 충전 중인 축전기 극판($dQ/dt=I$)에 적용해 도선 전류와의 관계를 설명하라.

**풀이**: 부피 적분 + 발산 정리:

$$\int_V\frac{\partial\rho}{\partial t}dV+\int_V(\nabla\cdot\mathbf J)dV=0\ \Rightarrow\ \frac{d}{dt}\int_V\rho\,dV=-\oint_{\partial V}\mathbf J\cdot d\mathbf A.$$

극판을 둘러싼 면에서 도선만 면을 관통하므로 우변 $=-(-I)=I$(전류가 극판으로 들어옴). 따라서 $dQ/dt=I$ — 극판 전하 증가율 = 도선 전류. 전하는 흐름으로만 이동한다.

</details>

<details>
<summary><b>🟡 심화 — 변위전류가 보존을 살린다</b></summary>

<br/>

**문제**: 앙페르–맥스웰에 발산을 취해 연속방정식을 유도하라. 그리고 변위전류 항을 제거했을 때 어떤 *틀린* 결론이 나오는지 보이고, 변위전류가 전하 보존의 메커니즘임을 설명하라.

**풀이**: 앙페르–맥스웰 $\nabla\times\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\partial_t\mathbf E$ 에 발산:

$$0=\nabla\cdot(\nabla\times\mathbf B)=\mu_0\nabla\cdot\mathbf J+\mu_0\varepsilon_0\partial_t(\nabla\cdot\mathbf E)=\mu_0\nabla\cdot\mathbf J+\mu_0\partial_t\rho$$

(가우스 법칙 사용). 따라서 $\partial_t\rho+\nabla\cdot\mathbf J=0$.

변위전류를 빼면: $0=\mu_0\nabla\cdot\mathbf J$ → $\nabla\cdot\mathbf J=0$ → $\partial_t\rho=0$. 전하가 절대 변할 수 없다는 틀린 결론. 변위전류 항 $\partial_t(\nabla\cdot\mathbf E)=\partial_t\rho/\varepsilon_0$ 이 정확히 $\partial_t\rho$ 를 살려 보존을 회복시킨다. *변위전류 = 전하 보존의 메커니즘.*

</details>

<details>
<summary><b>🔴 논문 비평 — "전하 보존은 가정인가 정리인가"</b></summary>

<br/>

**문제**: "전하 보존은 맥스웰 방정식의 *귀결* 이므로 별도의 공리가 아니다" 와 "전하 보존은 게이지 대칭에서 나오는 *입력* 이므로 더 근본적이다" — 두 입장을 비교하고, 어느 것이 더 근본적인지 논하라.

**풀이 요지**: 
*"귀결" 입장*: 완성된 맥스웰 방정식(특히 앙페르–맥스웰 + 가우스)을 공리로 두면 연속방정식은 발산을 취하는 것만으로 따라온다 — 추가 가정 불필요. 이 관점에서 보존은 정리.

*"입력" 입장*: 그러나 *왜* 앙페르 법칙에 변위전류가 있는가? Ch2-02 에서 보았듯, 전하 보존을 *먼저* 요구해야 변위전류 형태가 지정된다. 또한 변분 관점(→ Ch5-04)에서는 작용의 게이지 불변성 $A_\mu\to A_\mu+\partial_\mu\chi$ 이 $\partial_\mu J^\mu=0$ 을 *요구* 한다 — 보존이 대칭의 입력.

*해소*: 두 입장은 순환이 아니라 *상호 정합* 의 두 진입점이다. 논리적으로:
- 맥스웰을 공리로 → 보존은 정리.
- 게이지 대칭(작용)을 공리로 → 보존은 노에터 정리, 맥스웰의 원천 항 구조도 따라옴.

*더 근본적인 것*: 현대적 관점(→ L0 symmetry)에서는 **국소 $U(1)$ 게이지 대칭** 이 가장 근본이다 — 그것이 (i) 전하 보존, (ii) 변위전류를 포함한 앙페르–맥스웰의 형태, (iii) 공변미분을 통한 상호작용을 *모두* 지정한다. 따라서 "보존은 대칭의 입력" 이 더 깊은 층위다. 좋은 비평은 두 관점이 같은 구조의 서로 다른 단면임을 보이고, 게이지 대칭을 가장 근본 원리로 위치시킨다.

</details>

---
<div align="center">

[◀ 이전](./04-four-equations.md) · [📚 README](../README.md) · [다음 ▶](./06-boundary-conditions.md)

</div>
