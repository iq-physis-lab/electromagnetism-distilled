# 전기장과 가우스 법칙

*"역제곱과 가우스 법칙은 같은 진술의 두 얼굴이다 — 입체각이 그 동치를 증명한다."*

## 🎯 핵심 질문

쿨롱의 역제곱은 점전하 하나에 대한 진술이다. 가우스 법칙

$$\oint_{S}\mathbf E\cdot d\mathbf A=\frac{Q_{\text{enc}}}{\varepsilon_0}\qquad\Longleftrightarrow\qquad \nabla\cdot\mathbf E=\frac{\rho}{\varepsilon_0}$$

는 *임의의 폐곡면* 과 *임의의 전하 분포* 에 대한 진술이다. 핵심 질문:

> **역제곱(쿨롱)과 가우스 법칙은 정말 동치인가? 그 동치는 어디서 오는가(입체각)? 그리고 가우스 법칙은 적분형과 미분형으로 어떻게 오가며, 대칭이 있을 때 장을 *손쉽게* 푸는 무기가 되는가?**

이 문서는 (1) 역제곱 ⇔ 가우스 적분형을 입체각으로, (2) 적분형 ⇔ 미분형을 발산정리로 증명하고, (3) 구·원통·평면 대칭으로 장을 푼다.

## 🌍 어디서 나타나나

- **도체 내부 전기장 = 0**: 가우스 법칙의 직접 귀결(전하는 표면에만). 패러데이 새장, 차폐.
- **번개 피뢰침·고전압 장비**: 표면 전하 밀도와 장의 관계.
- **원자핵·입자물리**: 구대칭 전하 분포의 장(원자 모형, 산란).
- **커패시터**: 평행판 사이 균일장 $E=\sigma/\varepsilon_0$ — 평면 대칭 가우스 법칙.

## 🔍 직관의 함정

**함정 1 — "가우스 법칙은 역제곱보다 더 강한 새 법칙이다."**
아니다. 가우스 법칙(적분형)은 역제곱 + 중첩과 *완전히 동치* 다. 단, 가우스 법칙은 더 *일반적으로 보이는* 형태일 뿐이며, 진짜 새 정보는 "역제곱의 지수가 정확히 2" 라는 데 있다.

**함정 2 — "$\oint\mathbf E\cdot d\mathbf A=Q/\varepsilon_0$ 이면 곡면 위 어디서나 $E$ 가 같다."**
틀렸다. 가우스 법칙은 *선속(적분)* 만 고정한다. $E$ 의 국소값을 끄집어내려면 **대칭** 으로 $E$ 가 곡면 위에서 상수이고 곡면에 수직임을 *따로* 알아야 한다.

**함정 3 — "곡면 안에 없는 전하는 장에 기여 안 한다."**
미묘하다. 외부 전하는 *선속* 에는 기여하지 않는다(들어온 만큼 나감). 그러나 곡면 위 각 점의 *국소 $\mathbf E$* 에는 분명히 기여한다. 선속 0 과 장 0 을 혼동하면 안 된다.

## ⚙️ 제1원리 유도

### 1단계 — 입체각으로 역제곱 ⇒ 가우스(점전하, 내부)

점전하 $q$ 가 폐곡면 $S$ 내부에 있다. 곡면 위 미소 면적 $d\mathbf A$ 를 통과하는 전기 선속은

$$\mathbf E\cdot d\mathbf A=\frac{q}{4\pi\varepsilon_0 r^2}\,\hat{\mathbf r}\cdot d\mathbf A.$$

여기서 $\hat{\mathbf r}\cdot d\mathbf A=dA\cos\theta$ 는 전하에서 본 면적의 *투영* 이고, **입체각** 의 정의에 따라

$$d\Omega=\frac{\hat{\mathbf r}\cdot d\mathbf A}{r^2}=\frac{dA\cos\theta}{r^2}.$$

따라서 $1/r^2$ 가 정확히 상쇄되어

$$\mathbf E\cdot d\mathbf A=\frac{q}{4\pi\varepsilon_0}\,d\Omega.$$

폐곡면 전체로 적분하면 입체각의 합은 $4\pi$(전하를 한 번 감싸므로):

$$\oint_S\mathbf E\cdot d\mathbf A=\frac{q}{4\pi\varepsilon_0}\oint d\Omega=\frac{q}{4\pi\varepsilon_0}\cdot 4\pi=\frac{q}{\varepsilon_0}.\qquad\square$$

**$r$ 이 사라진 것이 핵심** — 이는 오로지 $1/r^2$ 때문이다. 지수가 2 가 아니면 $r$ 이 남아 선속이 곡면 모양에 의존하게 된다.

### 2단계 — 외부 전하의 선속은 0

전하가 곡면 *밖* 에 있으면, 전하에서 나온 선속선은 곡면을 들어왔다(음의 선속) 나가며(양의 선속) 짝을 이룬다. 입체각으로 보면 같은 $d\Omega$ 가 한 번은 $+$, 한 번은 $-$ 로 두 번 곡면을 지나 상쇄. 따라서

$$\oint_S\mathbf E\cdot d\mathbf A=0\quad(\text{전하가 외부}).\qquad\square$$

### 3단계 — 중첩으로 일반화

여러 전하 $\{q_i\}$ 에 대해 중첩으로 $\mathbf E=\sum_i\mathbf E_i$. 선속은 선형이므로

$$\oint_S\mathbf E\cdot d\mathbf A=\sum_i\oint_S\mathbf E_i\cdot d\mathbf A=\sum_{i\,\text{내부}}\frac{q_i}{\varepsilon_0}=\frac{Q_{\text{enc}}}{\varepsilon_0}.$$

내부 전하만 살아남는다. 이것이 **가우스 법칙(적분형)** 이며, 역제곱 + 중첩과 동치다. $\square$

### 4단계 — 적분형 ⇒ 미분형(발산정리)

발산정리(가우스–오스트로그라드스키)

$$\oint_S\mathbf E\cdot d\mathbf A=\int_V\nabla\cdot\mathbf E\,dV,$$

그리고 우변 전하를 밀도로 $Q_{\text{enc}}=\int_V\rho\,dV$. 두 적분이 *임의의 부피 $V$* 에 대해 같으므로 피적분함수가 같아야 한다:

$$\boxed{\ \nabla\cdot\mathbf E=\frac{\rho}{\varepsilon_0}\ }.\qquad\square$$

이것이 맥스웰 제1방정식. 역으로 미분형에 발산정리를 적용하면 적분형이 회복된다 — 둘은 완전히 동치다.

### 5단계 — 대칭으로 장 풀기

**구 대칭**(전하 $Q$, 반경 $r$ 의 가우스 구면): $\mathbf E=E(r)\hat{\mathbf r}$ 이고 곡면 위 $E$ 상수.
$$E(r)\cdot 4\pi r^2=\frac{Q_{\text{enc}}(r)}{\varepsilon_0}\ \Rightarrow\ E(r)=\frac{Q_{\text{enc}}(r)}{4\pi\varepsilon_0 r^2}.$$
균일 대전 구(반경 $R$) 외부는 점전하처럼, 내부는 $E\propto r$. $\square$

**원통(선) 대칭**(선전하밀도 $\lambda$, 가우스 원통 반경 $s$, 길이 $\ell$):
$$E(s)\cdot 2\pi s\,\ell=\frac{\lambda\ell}{\varepsilon_0}\ \Rightarrow\ E(s)=\frac{\lambda}{2\pi\varepsilon_0 s}.$$
선전하의 장은 $1/s$ 로 감쇠. $\square$

**평면 대칭**(면전하밀도 $\sigma$, 가우스 약통(pillbox) 단면적 $A$):
양쪽 면으로 선속이 나가므로 $E\cdot 2A=\sigma A/\varepsilon_0$:
$$E=\frac{\sigma}{2\varepsilon_0}\quad(\text{무한 평면}),\qquad E=\frac{\sigma}{\varepsilon_0}\quad(\text{도체 표면, 한쪽만}).\qquad\square$$

## 🧪 실험·관측 증거

- **도체 내부 장 = 0**: 가우스 법칙 + 도체 정의 → 캐번디시·맥스웰의 동심구 실험으로 역제곱 정밀 검증(→ Ch1-02).
- **평행판 커패시터**: $E=\sigma/\varepsilon_0$, $C=\varepsilon_0 A/d$ 측정과 일치.
- **러더퍼드 산란**: 구대칭 핵 쿨롱장의 직접 결과.

### 실험 1: 가우스 법칙 수치 검증 — 임의 곡면 선속이 내부 전하만 센다

점전하 둘(하나는 안, 하나는 밖)을 두고 구면 위 선속을 수치 적분하여 $Q_{\text{enc}}/\varepsilon_0$ 와 비교한다.

```python
import numpy as np

eps0 = 8.8541878128e-12
k = 1.0/(4*np.pi*eps0)

# 전하: (q, 위치)  — 하나는 가우스 구(중심 원점, 반경 R=1) 안, 하나는 밖
charges = [(+3e-9, np.array([0.2, 0.0, 0.0])),   # 내부
           (-5e-9, np.array([3.0, 0.0, 0.0]))]   # 외부
R = 1.0
Q_enc = sum(q for q, p in charges if np.linalg.norm(p) < R)

# 구면 위 표면 적분 (위도-경도 격자)
Nth, Nph = 400, 400
th = np.linspace(0, np.pi, Nth)
ph = np.linspace(0, 2*np.pi, Nph)
TH, PH = np.meshgrid(th, ph, indexing='ij')
# 구면 위 점과 바깥 법선
nx = np.sin(TH)*np.cos(PH); ny = np.sin(TH)*np.sin(PH); nz = np.cos(TH)
px, py, pz = R*nx, R*ny, R*nz

Ex = np.zeros_like(px); Ey = np.zeros_like(py); Ez = np.zeros_like(pz)
for q, c in charges:
    dx, dy, dz = px-c[0], py-c[1], pz-c[2]
    r3 = (dx**2 + dy**2 + dz**2)**1.5
    Ex += k*q*dx/r3; Ey += k*q*dy/r3; Ez += k*q*dz/r3

# 선속 = ∮ E·n dA,  dA = R² sinθ dθ dφ
En = Ex*nx + Ey*ny + Ez*nz
dA = R**2 * np.sin(TH)
flux = np.trapz(np.trapz(En*dA, ph, axis=1), th, axis=0)

print(f"수치 선속        = {flux:.6e}")
print(f"Q_enc / eps0     = {Q_enc/eps0:.6e}")
print(f"상대오차         = {abs(flux - Q_enc/eps0)/abs(Q_enc/eps0):.2e}")
```

예상 결과: 수치 선속이 $Q_{\text{enc}}/\varepsilon_0$ 와 소수점 여러 자리까지 일치. 외부 전하(−5 nC)는 선속에 기여하지 않음이 확인된다.

## 🔬 경계

- **점전하 발산**: $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 에서 점전하는 $\rho=q\delta^3(\mathbf r)$ — 디랙 델타. 장 자체와 자기 에너지가 원점에서 발산(→ Ch1-02, L3).
- **고차 다극·비대칭**: 대칭이 없으면 가우스 법칙만으로 $E$ 를 못 푼다 — 라플라스/푸아송 방정식의 경계값 문제로 넘어간다(→ Ch7-02).
- **정적 가정**: 가우스 법칙은 시간 의존 상황에서도 *성립* 하나, 그것만으로 동역학(파동)을 못 준다 — 패러데이·앙페르가 필요(→ Ch2).

## 🧬 횡단 원리

- **보존(선속)**: "원천에서 나온 선속은 보존된다" — 발산이 원천을 측정. 같은 구조가 자기($\nabla\cdot\mathbf B=0$, 원천 없음, → Ch1-05)·유체·열에서 반복(→ L0 conservation).
- **대칭 → 단순화**: 대칭이 곡면 위 $E$ 를 상수로 만들어 적분을 대수로 환원(→ L0 symmetry).
- **국소 ⇔ 비국소**: 미분형(국소)과 적분형(비국소)이 발산정리로 연결 — 근접작용 사상의 수학적 심장(→ Ch1-01).

## 🪜 창발

- **L4 공변 형식**: $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 와 가우스–패러데이는 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 의 시간 성분으로 통합(→ Ch5-02).
- **L4 GR**: 가우스 법칙의 곡면 적분 사상은 일반상대성의 ADM 질량·뉴먼–펜로즈 전하로 일반화.
- **L3 게이지**: $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 는 정준 양자화에서 가우스 *구속(constraint)* 으로, 물리적 상태를 게이지 불변 상태로 제한(→ L3).

## 📐 예측·반증

- **반증 가능한 예측**: 역제곱 지수 편차 $\delta\neq0$ 이면 동심구 내부 전위가 0 이 아니다 → $|\delta|<10^{-16}$ 측정(→ Ch1-02).
- **예측**: 임의 형태 도체의 내부 빈 공간에는 외부 전하·장과 무관하게 $\mathbf E=0$(패러데이 차폐).
- **예측**: 균일 대전 구 내부 $E\propto r$ — 중심에서 0, 표면에서 최대. 지구 내부 중력장의 전기적 유비.

## 🤔 다음 질문

정전기장은 발산($\nabla\cdot\mathbf E=\rho/\varepsilon_0$)으로 원천을 드러냈다. 그렇다면 그 *회전(curl)* 은 무엇인가? 정전기에서 $\nabla\times\mathbf E=0$ 이 성립한다면, 이는 무엇을 허락하는가 — 스칼라 퍼텐셜? 그리고 장에 담긴 에너지는 어떻게 세는가? 다음 문서 [04. 전위와 보존성](./04-potential-conservative.md) 에서 $\nabla\times\mathbf E=0\Rightarrow\mathbf E=-\nabla\phi$ 를 유도하고 정전 에너지 $U=\frac{\varepsilon_0}{2}\int E^2dV$ 를 끌어낸다.

---
🧩 **Principle** — 입체각이 역제곱 ⇔ 가우스 적분형을, 발산정리가 적분형 ⇔ 미분형을 동치로 묶는다.
🔬 **Boundary** — 대칭 부재(경계값 문제)와 점전하 델타 원천의 발산에서 가우스 법칙 단독으로는 부족하다.
🪜 **Emergence** — 가우스 법칙은 공변 ∂_μF^μν(L4)와 정준 가우스 구속(L3 게이지)으로 일반화된다.

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 균일 대전 구의 내·외부 전기장</b></summary>

**문제**: 총전하 $Q$ 가 반경 $R$ 의 구에 균일하게(부피전하) 분포한다. $r<R$ 와 $r>R$ 에서 $E(r)$ 를 가우스 법칙으로 구하라.

**풀이**:
구 대칭이므로 $\mathbf E=E(r)\hat{\mathbf r}$, 반경 $r$ 의 가우스 구면에서 $\oint\mathbf E\cdot d\mathbf A=E(r)\,4\pi r^2$.

*외부 ($r>R$)*: 감싼 전하 $Q_{\text{enc}}=Q$.
$$E(r)\,4\pi r^2=\frac{Q}{\varepsilon_0}\ \Rightarrow\ E=\frac{Q}{4\pi\varepsilon_0 r^2}\quad(\text{점전하와 동일}).$$

*내부 ($r<R$)*: 부피전하밀도 $\rho=\frac{Q}{\frac43\pi R^3}$, 감싼 전하 $Q_{\text{enc}}=\rho\cdot\frac43\pi r^3=Q\frac{r^3}{R^3}$.
$$E(r)\,4\pi r^2=\frac{Q r^3/R^3}{\varepsilon_0}\ \Rightarrow\ E=\frac{Q r}{4\pi\varepsilon_0 R^3}\propto r.$$
표면 $r=R$ 에서 두 식이 $\frac{Q}{4\pi\varepsilon_0 R^2}$ 로 연속. $\square$

</details>

<details>
<summary><b>🟡 심화 — 도체 표면 장이 σ/ε₀ 인 이유(약통 논증)</b></summary>

**문제**: 도체 표면 바로 바깥의 전기장이 $\sigma/\varepsilon_0$ 임을 가우스 약통(pillbox)으로 유도하라. 무한 평면판의 $\sigma/(2\varepsilon_0)$ 와 왜 인자 2 가 다른가?

**풀이**:
도체 표면에 걸친 작은 약통(단면 $A$, 두께→0)을 잡는다. 도체 *내부* 에서 $\mathbf E=0$(정전 평형). 표면 바깥에서 $\mathbf E$ 는 표면에 수직(도체 표면은 등전위, 접선 성분 0). 약통의 선속:
- 바깥 면: $E\cdot A$,
- 안쪽 면(도체 내부): $0$,
- 옆면: 두께→0 이라 0.

감싼 전하 $=\sigma A$. 가우스 법칙:
$$E\cdot A=\frac{\sigma A}{\varepsilon_0}\ \Rightarrow\ E=\frac{\sigma}{\varepsilon_0}.$$

무한 평면판은 *양쪽* 으로 장이 나가므로 약통의 두 면 모두 기여($E\cdot 2A=\sigma A/\varepsilon_0$) → $E=\sigma/(2\varepsilon_0)$. 도체는 한쪽(내부) 장이 0 이라 모든 선속이 바깥 한 면으로만 나가 인자 2 가 사라진다. 물리적으로, 도체 표면 전하가 만드는 $\sigma/(2\varepsilon_0)$ 와 *나머지 모든 전하* 가 그 자리에 만드는 $\sigma/(2\varepsilon_0)$ 가 바깥에서 더해지고 안에서 상쇄되어 합이 $\sigma/\varepsilon_0$ 와 0 이 된다. $\square$

</details>

<details>
<summary><b>🔴 논문 비평 — 가우스 법칙은 역제곱만의 결과인가, 아니면 더 일반적인가</b></summary>

**문제**: "가우스 법칙은 $1/r^2$ 힘에서만 성립한다" 와 "가우스 법칙은 발산정리만 있으면 임의 장에 성립한다" 라는 두 진술의 긴장을 비평하라.

**풀이**:
혼동의 근원은 *적분형 가우스 법칙* 과 *맥스웰 방정식으로서의 가우스 법칙* 을 구분하지 않는 데 있다.

(1) **순수 수학적 항등식**: 발산정리 $\oint\mathbf F\cdot d\mathbf A=\int\nabla\cdot\mathbf F\,dV$ 는 *임의의* 매끄러운 벡터장 $\mathbf F$ 에 성립한다. 이것은 물리가 아니라 미적분이다.

(2) **물리 법칙으로서의 가우스 법칙**: $\oint\mathbf E\cdot d\mathbf A=Q_{\text{enc}}/\varepsilon_0$ 가 *모든* 폐곡면에 대해 성립한다는 것은 비자명한 물리 주장이며, 이는 정확히 "$\mathbf E$ 가 $1/r^2$ 점전하 장의 중첩" 이라는 데서 나온다(1단계의 입체각 논증에서 $1/r^2$ 가 결정적). 만약 힘이 $1/r^{2+\delta}$ 라면, 입체각의 $r^2$ 와 상쇄되지 않아 선속이 곡면 모양·크기에 의존하고, 단순한 형태의 가우스 법칙이 깨진다.

따라서 정확한 비평: **발산정리는 수학적으로 항상 참**이지만, 그것이 "$\oint\mathbf E\cdot d\mathbf A=Q/\varepsilon_0$" 라는 *깔끔한 물리 법칙* 이 되는 것은 역제곱(지수 2) 덕분이다. 일반 차원 $d$ 에서는 $1/r^{d-1}$ 힘이 $d$ 차원 가우스 법칙을 준다 — 즉 "가우스 법칙 ⇔ 거리 의존성이 공간 차원과 정합" 이다.

심화: 광자 질량(프로카)이 있으면 $\nabla\cdot\mathbf E=\rho/\varepsilon_0-\mu^2\phi/c^2$ 로 수정되어 가우스 법칙 자체가 깨진다. 따라서 가우스 법칙의 엄밀성은 게이지 불변성·광자 무질량의 검증이기도 하다(→ Ch1-02, Ch4). $\square$

</details>

---
<div align="center">

[◀ 이전](./02-charge-and-coulomb.md) · [📚 README](../README.md) · [다음 ▶](./04-potential-conservative.md)

</div>
