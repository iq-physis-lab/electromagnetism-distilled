# 🌊 변위전류

*"맥스웰이 $\varepsilon_0\partial_t\mathbf E$ 를 더했다" 고 외우는 것과 — 전하 보존이 *이 항을 요구함* 을 손으로 유도하고, 이 항이 진공에서 빛을 가능케 함을 보는 것은 다르다.*

## 🎯 핵심 질문

앞 문서에서 정상전류 앙페르 법칙 $\nabla\times\mathbf B=\mu_0\mathbf J$ 는 발산을 취하면 $\nabla\cdot\mathbf J=0$ 을 강제해 전하 보존과 충돌함을 보았다. 맥스웰의 해답은 우변의 전류를

$$\mathbf J\;\longrightarrow\;\mathbf J+\varepsilon_0\frac{\partial\mathbf E}{\partial t}$$

로 바꾸는 것이다. 두 번째 항 $\mathbf J_d\equiv\varepsilon_0\partial_t\mathbf E$ 를 **변위전류(displacement current)** 라 부른다.

이 문서의 질문은 셋이다. (1) 변위전류는 *왜* 정확히 $\varepsilon_0\partial_t\mathbf E$ 여야 하는가 — 전하 보존이 이 형태를 어떻게 *요구* 하는가? (2) 변위전류는 진짜 전류처럼 자기장을 만드는가 — 축전기 틈에서 검증할 수 있는가? (3) 변위전류가 있으면 변하는 $\mathbf E$ 가 $\mathbf B$ 를 만들고, 변하는 $\mathbf B$ 가 $\mathbf E$ 를 만드는 *되먹임* 이 생겨 — 빛이 가능해지는가?

## 🌍 어디서 나타나나

- **축전기 틈**: 전도전류는 없지만 변하는 전기장이 자기장을 만든다. 변위전류의 정의적 무대.
- **모든 전자기파**: 진공에는 전하도 전류도 없다($\mathbf J=0$). 빛이 전파하는 *유일한* 동력은 변위전류 $\varepsilon_0\partial_t\mathbf E$ 다. 변위전류가 없으면 진공에 빛이 없다(→ Ch3).
- **유전체 내부**: 분극 전하의 진동도 $\partial_t\mathbf D$ 형태의 변위전류로 기술된다(→ Ch6-01).
- **고주파 전송선·도파관**: 도선 사이 변하는 전기장이 자기장을 유지시켜 에너지를 나른다.

## 🔍 직관의 함정

**함정 1 — "변위전류는 진짜 전류다, 전하가 움직인다."** 아니다. 변위전류는 *전하의 이동이 아니다* — 진공에서도 흐른다. 그것은 "변하는 전기장이 전류와 똑같이 자기장을 만든다" 는 동역학적 등가성의 이름일 뿐이다. "변위(displacement)" 라는 이름은 맥스웰의 에테르 모형에서 온 역사적 잔재이며, 오해를 부른다.

**함정 2 — "맥스웰이 임의로 항을 끼워 넣었다."** 정반대다. 전하 보존이 보정항의 *발산* 을 완전히 지정한다. 가장 단순하고 가우스 법칙과 정합하는 보정이 $\varepsilon_0\partial_t\mathbf E$ 로 *강제* 된다(보정의 최소성은 Ch2-01 의 논문 비평 참조).

**함정 3 — "변위전류는 축전기에만 쓰는 보조 개념이다."** 정반대로, 변위전류는 전자기학에서 가장 깊은 항이다. 이것이 빛을 낳는다. 축전기는 그 존재를 가장 쉽게 *검증* 하는 장치일 뿐이다.

**함정 4 — "$\partial_t\mathbf E$ 는 작으니 무시해도 된다."** 정자기·저주파에서는 작다. 그러나 광학 주파수($\sim10^{15}$ Hz)에서는 $\varepsilon_0\partial_t\mathbf E$ 가 전도전류를 압도하며, 이 항 없이는 빛 자체가 존재할 수 없다.

## ⚙️ 제1원리 유도

### 1단계 — 보정항의 발산을 전하 보존이 지정한다

앙페르 법칙을 $\nabla\times\mathbf B=\mu_0(\mathbf J+\mathbf J_d)$ 로 일반화하고, 양변에 발산을 취한다.

$$\underbrace{\nabla\cdot(\nabla\times\mathbf B)}_{\equiv\,0}=\mu_0\big(\nabla\cdot\mathbf J+\nabla\cdot\mathbf J_d\big)$$

좌변이 항등적으로 0 이므로

$$\nabla\cdot\mathbf J_d=-\nabla\cdot\mathbf J.$$

전하 보존 $\nabla\cdot\mathbf J=-\partial_t\rho$ 를 대입하면

$$\boxed{\nabla\cdot\mathbf J_d=\frac{\partial\rho}{\partial t}}$$

보정항의 발산이 정확히 전하 밀도 변화율로 지정된다. □

### 2단계 — 가우스 법칙이 $\mathbf J_d$ 의 형태를 준다

가우스 법칙 $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 의 양변을 시간 미분한다.

$$\frac{\partial\rho}{\partial t}=\varepsilon_0\frac{\partial}{\partial t}(\nabla\cdot\mathbf E)=\nabla\cdot\!\left(\varepsilon_0\frac{\partial\mathbf E}{\partial t}\right)$$

(공간·시간 미분의 교환). 이것을 1단계 결과와 비교하면

$$\nabla\cdot\mathbf J_d=\nabla\cdot\!\left(\varepsilon_0\frac{\partial\mathbf E}{\partial t}\right).$$

발산이 같다는 것은 회전항만큼의 자유도를 남기지만, *가장 단순하고 국소적인* 선택은

$$\boxed{\mathbf J_d=\varepsilon_0\frac{\partial\mathbf E}{\partial t}}$$

이다. 이것이 변위전류다 — 전하 보존이 발산을 지정하고, 가우스 법칙이 그것을 $\varepsilon_0\partial_t\mathbf E$ 로 옷 입힌다. □

### 3단계 — 앙페르–맥스웰 법칙

완성된 법칙:

$$\boxed{\nabla\times\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}}$$

이제 발산을 취하면 정의에 의해 $\partial_t\rho+\nabla\cdot\mathbf J=0$ 이 *자동으로* 만족된다. 모순이 사라졌다(상세 증명은 Ch2-05). □

### 4단계 — 축전기 틈에서 변위전류가 자기장을 만든다

평행판 축전기(극판 면적 $A$, 전하 $Q(t)$, 간격 $d$)의 균일 전기장은 $E=Q/(\varepsilon_0 A)$. 극판 사이를 지나는 자루 곡면에 앙페르–맥스웰의 적분형을 적용하면, 전도전류는 0 이지만 변위전류는

$$I_d=\int_\Sigma\mathbf J_d\cdot d\mathbf A=\varepsilon_0\frac{\partial E}{\partial t}A=\varepsilon_0\cdot\frac{1}{\varepsilon_0 A}\frac{dQ}{dt}\cdot A=\frac{dQ}{dt}=I.$$

즉 변위전류는 정확히 도선 전류와 *같다*. 두 곡면(원판·자루) 모두 우변이 $\mu_0 I$ 가 되어 곡면 무관성이 회복된다. □

### 5단계 — 축으로부터 거리 $r$ 에서의 자기장

극판 사이(반지름 $R$ 의 원판, $r<R$)에서 대칭에 의해 $\mathbf B$ 는 방위각 방향이고, 반지름 $r$ 의 원형 고리에 앙페르–맥스웰을 적용한다.

$$\oint\mathbf B\cdot d\boldsymbol\ell=B\cdot2\pi r=\mu_0\varepsilon_0\frac{\partial E}{\partial t}\cdot\pi r^2$$

$$\boxed{B(r)=\frac{\mu_0\varepsilon_0 r}{2}\frac{\partial E}{\partial t}=\frac{\mu_0 r}{2\pi R^2}\frac{dQ}{dt}\quad(r<R)}$$

전도전류가 *전혀 없는* 진공 영역에 자기장이 있다 — 변위전류의 직접 증거다. □

## 🧪 실험·관측 증거

- **축전기 틈 자기장의 직접 측정**: 4단계·5단계 예측 $B(r)=\mu_0 r/(2\pi R^2)\cdot dQ/dt$ 가 정밀하게 검증되었다. 전도전류 0 인 곳의 자기장은 변위전류 외에 설명할 길이 없다.
- **빛의 존재 자체**: 진공($\mathbf J=0$)에서 전자기파가 전파한다는 사실이 변위전류의 가장 거대한 증거다. 변위전류가 없으면 $\nabla\times\mathbf B=0$(진공)이 되어 파동이 성립하지 않는다(→ Ch3-01).
- **$c=1/\sqrt{\varepsilon_0\mu_0}$ 의 정확성**: 변위전류 계수 $\mu_0\varepsilon_0$ 가 정전기·정자기 상수만으로 빛의 속도를 정확히 준다. 이 일치가 "빛=전자기파" 를 못박는다(→ Ch3-02).

### 실험 1: 축전기 틈의 변위전류 = 도선전류 검증

```python
import numpy as np

eps0 = 8.8541878128e-12
A = 0.01          # 극판 면적 [m^2]
I = 0.5           # 도선 전류 [A] (일정하게 충전)
dt = 1e-6
T = 100

Q = 0.0
records = []
for n in range(T):
    Q += I * dt                      # 전하 축적: dQ/dt = I
    E = Q / (eps0 * A)               # 극판 사이 균일 전기장
    # 변위전류 = ε0 (dE/dt) A.  dE/dt = (1/(ε0 A)) dQ/dt = I/(ε0 A)
    dEdt = I / (eps0 * A)
    Jd = eps0 * dEdt                 # 변위전류 밀도
    Id = Jd * A                      # 변위전류 (총)
    records.append((Q, Id))

Q_f, Id_f = records[-1]
print(f"전도전류 I        = {I:.4f} A")
print(f"변위전류 I_d      = {Id_f:.4f} A")
print(f"두 전류 일치?     {np.isclose(Id_f, I)}")
print(f"→ 자루 곡면의 ∮B·dl = μ0·I_d = μ0·I = 원판 곡면과 동일 (모순 해소)")
```

### 실험 2: 축전기 틈 자기장 B(r)의 반지름 의존성

```python
import numpy as np
import matplotlib.pyplot as plt

mu0 = 1.25663706212e-6
R = 0.05          # 극판 반지름 [m]
dQdt = 0.5        # = I [A]

r = np.linspace(0, 2*R, 400)
B = np.where(r < R,
             mu0 * r / (2*np.pi*R**2) * dQdt,        # 내부: B ∝ r
             mu0 * dQdt / (2*np.pi*r))               # 외부: B ∝ 1/r (도선처럼)

plt.plot(r*100, B*1e9)
plt.axvline(R*100, ls='--', color='gray', label='극판 가장자리 r=R')
plt.xlabel('r [cm]'); plt.ylabel('B [nT]')
plt.title('충전 중 축전기 틈의 자기장: 내부 B∝r, 외부 B∝1/r')
plt.legend(); plt.grid(alpha=0.3)
plt.show()

# 검증: r=R 에서 내부·외부 식이 연속이어야 한다
B_in  = mu0 * R / (2*np.pi*R**2) * dQdt
B_out = mu0 * dQdt / (2*np.pi*R)
print(f"r=R 에서 내부식 B={B_in:.3e}, 외부식 B={B_out:.3e}, 연속? {np.isclose(B_in,B_out)}")
```

내부에서 $B\propto r$, 외부에서 $B\propto1/r$(보통 도선과 동일) 이고 $r=R$ 에서 매끄럽게 연결됨이 변위전류가 *실제 전류처럼* 행동함을 보인다.

## 🔬 경계

- **보정의 비유일성.** 발산 제약만으로는 $\mathbf J_d=\varepsilon_0\partial_t\mathbf E+\nabla\times\mathbf W$ 의 회전 자유도가 남는다. 변위전류는 *물리적 최소성·공변성·실험* 으로 선택될 뿐, 순수 수학적으로 유일하지 않다(→ Ch2-01 논문 비평).
- **고전 진공의 한계.** 변위전류는 고전 진공을 "변할 수 있는 전기장의 매질" 로 본다. 양자전기역학에서 진공은 영점요동을 가진 더 풍부한 구조이며, 강한 장에서는 빛-빛 산란 같은 비선형성이 나타난다(→ L3 QED). 변위전류의 *선형* 형태는 그 경계까지만 유효하다.
- **"변위" 라는 이름.** 맥스웰의 에테르 변형 모형에서 온 명칭이라 물리적 실체를 오도한다. 현대적으로는 "전기선속 변화율" 로 읽는 편이 정확하다.

## 🧬 횡단 원리

- **보존이 동역학을 짓는다.** 전하 보존이 앙페르 법칙의 형태를 *완성* 했다. 보존 법칙(→ L0 symmetry-conservation 의 $U(1)$ 노에터 류)이 운동 방정식을 강제하는 또 하나의 사례.
- **대칭의 미학 → 빛.** 변위전류는 패러데이 법칙 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 와 거의 거울 대칭이다. 이 $\mathbf E\leftrightarrow\mathbf B$ 의 짝짓기가 진공 되먹임(파동)을 가능케 한다.
- **국소 정합성.** 모든 수선이 점마다의 미분 관계($\nabla\cdot,\nabla\times$)로 이뤄진다 — 전역 회계가 아니라 국소 장 이론의 정신.

## 🪜 창발

- **파동방정식과 빛(→ Ch3-01).** 진공에서 $\nabla\times\mathbf B=\mu_0\varepsilon_0\partial_t\mathbf E$ 와 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 를 결합하면 $\nabla^2\mathbf E=\mu_0\varepsilon_0\partial_t^2\mathbf E$ 가 나온다. 변위전류가 *바로 그 결합 고리* 다.
- **빛의 속도(→ Ch3-02).** 변위전류 계수 $\mu_0\varepsilon_0=1/c^2$. 정전기·정자기 상수가 빛의 속도를 낳는다.
- **공변 형식(→ Ch5-02).** $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 의 시간 성분이 가우스 법칙, 공간 성분이 변위전류를 *포함한* 앙페르–맥스웰. 4차원에서 변위전류는 시공간 미분의 한 조각일 뿐이다.

## 📐 예측·반증

- **정량 예측**: 충전 중 축전기 틈에서 $B(r)=\mu_0 r/(2\pi R^2)\cdot dQ/dt$($r<R$). 측정값이 이 곡선을 벗어나면 변위전류 형태가 틀린 것.
- **반증 가능성**: 만약 진공에서 변하는 $\mathbf E$ 가 *자기장을 만들지 않는다면*, 변위전류는 거짓이고 빛도 존재할 수 없다. 빛의 존재가 매 순간 이 예측을 통과시키고 있다.
- **계수의 검증**: 변위전류 계수가 $\mu_0\varepsilon_0$ 가 *아니라면* 진공 파동 속도가 $1/\sqrt{\varepsilon_0\mu_0}$ 에서 벗어난다. 광속 측정이 이를 $10^{-9}$ 수준으로 확인.

## 🤔 다음 질문

변위전류로 앙페르 법칙이 완성됐다. 그런데 패러데이 법칙 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 는 그 거울상처럼 보인다 — 변하는 $\mathbf B$ 가 $\mathbf E$ 를 만든다. 이 둘은 정말 대칭인가, 아니면 부호와 구조에 깊은 비대칭이 있는가? 운동하는 도선의 기전력과 변하는 자기장의 기전력은 같은 법칙인가 다른 법칙인가? 다음 문서가 패러데이 법칙을 해부한다.

---

🧩 **Principle** — 전하 보존이 보정항의 발산 $\nabla\cdot\mathbf J_d=\partial_t\rho$ 를 지정하고, 가우스 법칙이 그것을 $\mathbf J_d=\varepsilon_0\partial_t\mathbf E$ 로 옷 입힌다. 완성된 앙페르–맥스웰 $\nabla\times\mathbf B=\mu_0\mathbf J+\mu_0\varepsilon_0\partial_t\mathbf E$ 는 전하 보존을 자동 만족하고 곡면 무관성을 회복한다.

🔬 **Boundary** — 변위전류의 *형태* 는 발산 제약만으로 유일하지 않고(회전 자유도), 그 *선형성* 은 고전 진공까지만 유효하다 — 강한 장의 빛-빛 산란·진공 요동은 QED 를 요구한다(→ L3).

🪜 **Emergence** — 변위전류는 진공 $\mathbf E\leftrightarrow\mathbf B$ 되먹임의 고리로서 파동방정식(→ Ch3-01)과 $c=1/\sqrt{\varepsilon_0\mu_0}$(→ Ch3-02)를 낳고, 공변 형식 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 의 한 성분으로 통합된다(→ Ch5-02).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 변위전류 = 전도전류</b></summary>

<br/>

**문제**: 평행판 축전기(면적 $A$)가 일정 전류 $I$ 로 충전된다. 극판 사이 변위전류 $I_d=\varepsilon_0(\partial E/\partial t)A$ 가 도선 전류 $I$ 와 같음을 보여라.

**풀이**: 균일장 $E=Q/(\varepsilon_0 A)$ 이므로 $\partial E/\partial t=(1/\varepsilon_0 A)\,dQ/dt$. 따라서

$$I_d=\varepsilon_0\frac{\partial E}{\partial t}A=\varepsilon_0\cdot\frac{1}{\varepsilon_0 A}\frac{dQ}{dt}\cdot A=\frac{dQ}{dt}=I.\qquad\square$$

변위전류는 정확히 도선 전류와 같고, 따라서 자루 곡면과 원판 곡면이 같은 $\mu_0 I$ 를 주어 모순이 해소된다.

</details>

<details>
<summary><b>🟡 심화 — 변위전류에서 출발한 자기장</b></summary>

<br/>

**문제**: 반지름 $R$ 의 원형 평행판 축전기가 $dQ/dt=I$ 로 충전될 때, 극판 사이 축으로부터 거리 $r$ ($r<R$)에서의 자기장 $B(r)$ 을 앙페르–맥스웰 법칙으로 유도하라. $r>R$ 영역의 $B$ 와 가장자리에서 연속인지도 확인하라.

**풀이**: 변위전류 밀도 $J_d=\varepsilon_0\partial_t E=I/(\pi R^2)$ (균일). 반지름 $r<R$ 의 고리에 적용:

$$B\cdot2\pi r=\mu_0\,J_d\cdot\pi r^2=\mu_0\frac{I}{\pi R^2}\pi r^2\ \Rightarrow\ B(r)=\frac{\mu_0 I r}{2\pi R^2}.$$

$r>R$ 에서는 전체 변위전류 $I$ 가 둘러싸이므로 $B\cdot2\pi r=\mu_0 I$, 즉 $B(r)=\mu_0 I/(2\pi r)$ — 보통 도선과 동일. 가장자리 $r=R$ 에서 내부식 $\mu_0 I/(2\pi R)$ = 외부식 $\mu_0 I/(2\pi R)$ 로 **연속**. 내부 $B\propto r$, 외부 $B\propto1/r$.

</details>

<details>
<summary><b>🔴 논문 비평 — "변위전류는 진짜 전류인가"</b></summary>

<br/>

**문제**: "변위전류는 전하의 실제 흐름이 아니므로 '전류' 라 부르는 것은 부적절하고, 단지 앙페르 법칙을 고치기 위한 수학적 인공물이다" 라는 주장을 평가하라. 변위전류의 물리적 실재성을 어떤 의미에서 인정하고 어떤 의미에서 부정할 수 있는지 논하라.

**풀이 요지**: 
*부정의 측면*: 변위전류는 전하의 수송이 아니다. 진공에서도 흐르므로 $\mathbf J$ 와 존재론적으로 다르다. "전류" 라는 명칭과 맥스웰의 에테르 변위 모형은 오해를 부른다.

*인정의 측면*: 그러나 변위전류는 자기장을 만드는 *동역학적 원천* 으로서 전도전류와 완전히 등가다(축전기 틈의 $B(r)$ 이 실측됨). "물리적 실재" 를 "관측 가능한 효과의 원천" 으로 정의하면 변위전류는 실재한다 — 그 자기장은 측정된다(→ L0 measurement: 측정 가능한 것이 물리).

*깊은 측면*: 공변 형식에서 $\mathbf J$ 와 $\varepsilon_0\partial_t\mathbf E$ 는 더 이상 분리되지 않는다. $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 에서 변위전류는 장텐서 시공간 미분의 일부일 뿐, 별개의 "전류" 가 아니다. 따라서 "진짜 전류인가" 라는 질문 자체가 비상대론적 분해에 묶인 의사 문제다. 좋은 비평은 명명의 부적절성을 인정하면서도 그 *물리적 효과의 실재성* 과 *상대론적 통합* 을 분리해 본다.

</details>

---
<div align="center">

[◀ 이전](./01-ampere-law-flaw.md) · [📚 README](../README.md) · [다음 ▶](./03-faraday-law.md)

</div>
