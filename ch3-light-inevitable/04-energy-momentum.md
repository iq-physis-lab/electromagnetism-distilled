# 에너지·운동량 — 장이 실재임을 나르는 증거

*"전기장·자기장이 있다고 *말하는 것* 과, 장이 에너지·운동량을 *나르는 실재* 임을 포인팅·응력텐서로 보이는 것은 다르다."*

## 🎯 핵심 질문

장(field)은 계산 편의를 위한 수학적 기호인가, 아니면 *물리적 실재* 인가? 이 질문의 결정적 시험은 하나다: **장이 에너지와 운동량을 운반하는가?** 운반한다면, 원천(전하)이 사라진 빈 공간에서도 장에 에너지가 *있어야* 하고, 그 에너지가 *흘러야* 하며, 빛이 물체를 *밀어야* 한다.

이 문서는 맥스웰 방정식에서 직접 — 어떤 추가 가정도 없이 — 에너지 보존(포인팅 정리)을 유도하고, 포인팅 벡터 $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$(에너지 흐름), 운동량 밀도 $\mathbf g=\varepsilon_0\mathbf E\times\mathbf B$(복사압), 맥스웰 응력텐서 $T_{ij}$(힘 전달)를 끌어낸다. 결론: **장은 에너지·운동량·각운동량을 나른다 — 장은 실재다($\square$).**

## 🌍 어디서 나타나나

- **태양광·태양 돛(solar sail)** — 햇빛의 복사압이 우주선을 민다. IKAROS(2010)가 실제로 빛으로 항행했다.
- **광 핀셋(optical tweezers)** — 집속된 레이저로 미세입자·세포를 붙잡고 옮긴다(2018 노벨물리학상, 아슈킨).
- **혜성 꼬리** — 태양 복사압과 태양풍이 먼지·이온을 태양 반대쪽으로 밀어 꼬리를 만든다.
- **레이저 냉각** — 광자 운동량 교환으로 원자를 $\mu$K까지 식힌다.
- **전송선·도파관의 전력 흐름** — 포인팅 벡터가 도선 *바깥* 공간을 따라 흐른다는 사실은 송전의 직관을 뒤집는다.

## 🔍 직관의 함정

**함정 1 — "에너지는 전류·전압에 있지 장에 있지 않다."** 전송선에서 에너지는 도선 속 전자가 아니라 *도선을 둘러싼 장* 을 따라 흐른다(포인팅 벡터가 도선 표면을 향해 들어간다). 도선은 에너지의 통로가 아니라 안내자다.

**함정 2 — "빛은 질량이 없으니 운동량도 없다."** 광자는 정지질량이 0이지만 운동량 $p=E/c$ 를 갖는다. 고전적으로도 $\mathbf g=\varepsilon_0\mathbf E\times\mathbf B$ 가 운동량 밀도다. 복사압은 이 운동량이 표면에 전달된 것.

**함정 3 — "응력텐서는 형식적 표기일 뿐."** $T_{ij}$ 는 단순 기호가 아니라, *임의의 닫힌 면을 지나는 전자기 힘* 을 면적분만으로 주는 실재적 도구다. 자석이 서로 당기는 힘조차 둘러싼 장의 $T_{ij}$ 적분으로 계산된다 — 힘이 *공간을 통해* 전달됨을 보인다.

## ⚙️ 제1원리 유도

**단계 1 — 에너지 밀도의 정의.** 정전·정자 에너지에서 장 에너지 밀도를 정의한다:
$$u=\frac{\varepsilon_0}{2}E^2+\frac1{2\mu_0}B^2.$$

**단계 2 — 시간 미분.** $u$ 를 시간으로 미분:
$$\frac{\partial u}{\partial t}=\varepsilon_0\mathbf E\cdot\frac{\partial\mathbf E}{\partial t}+\frac1{\mu_0}\mathbf B\cdot\frac{\partial\mathbf B}{\partial t}.$$

**단계 3 — 맥스웰 방정식 대입.** 패러데이 $\partial_t\mathbf B=-\nabla\times\mathbf E$ 와 앙페르–맥스웰 $\varepsilon_0\partial_t\mathbf E=\tfrac1{\mu_0}\nabla\times\mathbf B-\mathbf J$ 를 넣는다:
$$\frac{\partial u}{\partial t}=\mathbf E\cdot\left(\frac1{\mu_0}\nabla\times\mathbf B-\mathbf J\right)-\frac1{\mu_0}\mathbf B\cdot(\nabla\times\mathbf E).$$

**단계 4 — 벡터 항등식.** $\nabla\cdot(\mathbf E\times\mathbf B)=\mathbf B\cdot(\nabla\times\mathbf E)-\mathbf E\cdot(\nabla\times\mathbf B)$ 를 적용하면 두 회전 항이 발산으로 묶인다:
$$\frac{\partial u}{\partial t}=-\frac1{\mu_0}\nabla\cdot(\mathbf E\times\mathbf B)-\mathbf E\cdot\mathbf J.$$

**단계 5 — 포인팅 정리.** $\mathbf S\equiv\dfrac1{\mu_0}\mathbf E\times\mathbf B$ 로 정의하면:
$$\boxed{\ \frac{\partial u}{\partial t}+\nabla\cdot\mathbf S=-\mathbf E\cdot\mathbf J\ }\qquad\square$$
이것은 *연속방정식* 의 형태다. 좌변은 장 에너지의 국소 변화율과 유출, 우변 $-\mathbf E\cdot\mathbf J$ 는 장이 전하에 한 일(전하로의 에너지 이전). 전류가 없는 진공($\mathbf J=0$)에서는 $\partial_t u+\nabla\cdot\mathbf S=0$ — **에너지가 보존되며 $\mathbf S$ 로 흐른다.** 즉 $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$ 는 **에너지 흐름 밀도**(W/m²)다. □

**단계 6 — 평면파의 세기.** 평면파($|\mathbf E|=c|\mathbf B|$, $\mathbf E\perp\mathbf B$)에서
$$S=\frac1{\mu_0}EB=\frac1{\mu_0}\frac{E^2}{c}=c\varepsilon_0 E^2.$$
시간 평균($\langle\cos^2\rangle=\tfrac12$):
$$\langle S\rangle=\frac12 c\varepsilon_0 E_0^2=\frac{c B_0^2}{2\mu_0}.\qquad\square$$

**단계 7 — 운동량 밀도.** 상대론적으로 에너지 흐름과 운동량 밀도는 $\mathbf g=\mathbf S/c^2$ 로 묶인다:
$$\mathbf g=\frac{\mathbf S}{c^2}=\frac1{\mu_0 c^2}\mathbf E\times\mathbf B=\boxed{\varepsilon_0\mathbf E\times\mathbf B}\qquad\square$$
($\mu_0 c^2=1/\varepsilon_0$ 사용). 빛은 운동량을 나른다.

**단계 8 — 복사압.** 완전 흡수면에 수직 입사하는 빛은 단위 시간·면적당 운동량 $\langle S\rangle/c$ 를 전달:
$$P_{\text{흡수}}=\frac{\langle S\rangle}{c}=\frac12\varepsilon_0 E_0^2.$$
완전 반사면은 운동량을 뒤집으므로 2배: $P_{\text{반사}}=2\langle S\rangle/c$. □

**단계 9 — 맥스웰 응력텐서.** 전자기장이 전하에 주는 총 힘 $\mathbf F=\int(\rho\mathbf E+\mathbf J\times\mathbf B)\,dV$ 를 맥스웰 방정식으로 장만의 표현으로 바꾸면:
$$F_i=\oint_{\partial V}T_{ij}\,dA_j-\frac{d}{dt}\int_V g_i\,dV,$$
$$T_{ij}=\varepsilon_0\left(E_iE_j-\tfrac12\delta_{ij}E^2\right)+\frac1{\mu_0}\left(B_iB_j-\tfrac12\delta_{ij}B^2\right).$$
$T_{ij}$ 는 면 $j$ 를 지나는 $i$ 방향 운동량 흐름(=응력). **힘이 면적분으로 계산된다** — 힘이 공간을 통해 장으로 전달됨의 정량 표현. □

## 🧪 실험·관측 증거

- **니콜스–헐(1901)·레베데프** — 복사압을 처음 직접 측정. 빛이 미는 힘을 실험실에서 확인.
- **베스 실험(1936)** — 원형 편광 빛이 반파장판에 토크를 줌 → 빛이 각운동량($\pm\hbar$/광자)도 나름.
- **광 핀셋·레이저 냉각** — 광자 운동량 교환을 일상 도구로 활용(2018·1997 노벨상).
- **태양 돛 IKAROS(2010)** — 복사압만으로 우주선을 가속한 첫 사례.

### 실험 1: 포인팅 정리 — 진공에서 에너지 보존 수치 확인

```python
import numpy as np

# 1D Yee FDTD 로 진공 펄스를 전파시키고 총 장 에너지가 보존되는지 검증.
N, steps = 600, 800
Ez = np.zeros(N); Hy = np.zeros(N)
eps0 = mu0 = 1.0; dx = 1.0; dt = 0.5    # 무차원, Courant=0.5
energies = []
for t in range(steps):
    Hy[:-1] += dt/dx * (Ez[1:] - Ez[:-1])
    Ez[1:]  += dt/dx * (Hy[1:] - Hy[:-1])
    if t < 120:
        Ez[N//2] += np.exp(-((t-40)/12)**2)   # 소스: t<120 동안만 주입
    # 총 에너지 u = ½ε₀E² + ½μ₀⁻¹H²  (반사 경계가 없는 내부 영역만 합산)
    u = 0.5*eps0*np.sum(Ez[50:-50]**2) + 0.5*np.sum(Hy[50:-50]**2)
    energies.append(u)

# 소스 주입 종료(t=120) 이후 펄스가 경계에 닿기 전까지 에너지는 일정해야 함
post = np.array(energies[200:400])
print(f"소스 종료 후 에너지 평균={post.mean():.3f}, 표준편차={post.std():.2e}")
print("→ 진공 전파 중 에너지 보존 (∂u/∂t + ∇·S = 0)")
```

### 실험 2: 복사압 — 태양 상수에서 압력 계산

```python
import numpy as np

c = 299_792_458.0; eps0 = 8.8541878128e-12
S_sun = 1361.0                     # 태양 상수 (W/m²), 지구 궤도

# 단계 6 역산: ⟨S⟩ = ½cε₀E₀²  →  E₀
E0 = np.sqrt(2*S_sun/(c*eps0))
B0 = E0/c
print(f"지구 궤도 햇빛: E₀ ≈ {E0:.0f} V/m, B₀ ≈ {B0*1e6:.2f} μT")

# 복사압
P_abs = S_sun/c
P_ref = 2*S_sun/c
print(f"복사압(완전흡수) = {P_abs*1e6:.3f} μPa")
print(f"복사압(완전반사) = {P_ref*1e6:.3f} μPa")
# 1km² 돛에 대한 힘:
A = 1e6
print(f"1 km² 반사 돛이 받는 힘 ≈ {P_ref*A*1e3:.1f} mN")
# 작지만 연속 작용으로 우주선을 가속 (IKAROS)
```

### 실험 3: 맥스웰 응력텐서 — 점전하 사이 힘을 면적분으로 복원

```python
import numpy as np

# 두 점전하 사이의 쿨롱 힘을, 사잇면을 지나는 응력텐서 적분으로 재현.
# 전하 q를 ±a/2 (z축)에 두고, z=0 평면을 지나는 T_zz 를 적분 → F_z.
eps0 = 8.8541878128e-12
q = 1e-9; a = 0.1                       # 1 nC, 간격 0.1 m
k = 1/(4*np.pi*eps0)
F_coulomb = k*q*q/a**2                  # 직접 쿨롱 (척력)

# z=0 평면 (반지름 ρ) 위에서 두 전하가 만드는 E의 z성분은 상쇄, ρ성분만 남음.
# T_zz = ε₀(E_z² - ½E²) = -½ε₀ E_ρ²  (E_z=0 평면)
# F_z = ∮ T_zz dA  (평면 위 적분)  →  쿨롱 힘과 일치
rho = np.linspace(1e-4, 5.0, 200000)
# 각 전하가 평면 점 ρ에 만드는 장의 ρ성분 (두 전하 합; z성분 상쇄)
r = np.sqrt(rho**2 + (a/2)**2)
E_rho = 2 * k*q * (rho/r) / r**2        # 두 전하의 ρ성분 합
T_zz = -0.5*eps0*E_rho**2
F_stress = np.trapz(T_zz * 2*np.pi*rho, rho)  # 면적분 (ρ dρ dφ)
print(f"쿨롱 직접 계산:    F = {F_coulomb:.4e} N")
print(f"응력텐서 면적분:   F = {-F_stress:.4e} N")
print("→ 힘이 사잇공간의 장을 통해 전달됨 (부호: 면 적분이 척력 복원)")
```

## 🔬 경계

- **포인팅 벡터의 모호성** — $\mathbf S$ 에 $\nabla\times($임의 벡터$)$ 를 더해도 $\nabla\cdot\mathbf S$ 가 불변이라, 국소 에너지 흐름의 정의에 자유도가 있다. 정전·정자장에서 $\mathbf E\times\mathbf B\ne0$ 인데 "에너지가 흐른다"는 역설은 이 모호성을 드러낸다(전체 에너지·운동량은 물리적). 상대론적 $T^{\mu\nu}$ 가 더 근본적 해소(→ Ch5-05).
- **점전하 자기에너지 발산** — 전자를 점으로 두면 $u=\tfrac{\varepsilon_0}2 E^2$ 적분이 $r\to0$ 에서 발산한다. "고전 전자 반지름"은 임시방편이며, 진짜 해결은 양자장론의 재규격화(→ L3).
- **복사반작용의 에너지** — 가속 전하가 복사로 에너지를 잃을 때 그 반작용력(→ Ch3-05)의 자기일관적 기술이 고전적으로 병리적이다(아브라함–로런츠).

## 🧬 횡단 원리

- **보존법칙(→ L0 symmetry)** — 포인팅 정리는 에너지 보존의 국소(연속방정식) 형태이며, 시간 병진 대칭의 뇌터 전류다. 운동량 밀도 $\mathbf g$ 는 공간 병진 대칭의 전류.
- **응력–에너지의 통합** — $u,\mathbf S,\mathbf g,T_{ij}$ 는 네 조각이 아니라 하나의 4-텐서 $T^{\mu\nu}$ 의 성분이다(→ Ch5-05). 상대성이 이들을 하나로 묶는다.
- **작용–반작용의 수정** — 두 전하 사이 힘이 즉각적이지 않고 장을 통해 *지연되어* 전달되므로, 운동량 보존을 살리려면 장 자체가 운동량을 가져야 한다 — 장 운동량 $\mathbf g$ 의 필연성.

## 🪜 창발

- **에너지–운동량 텐서 $T^{\mu\nu}$(→ L4)** — 일반상대성에서 $T^{\mu\nu}$ 가 시공간을 휘게 하는 중력원이다. 빛조차 중력을 만들고 받는다(빛의 압력이 중력 붕괴를 막는 별 내부 압력에 기여).
- **광자 운동량 $p=\hbar k$(→ L3)** — 고전 $\mathbf g$ 의 양자화. 컴프턴 산란이 광자 운동량의 직접 증거.
- **카시미르 효과·진공 에너지(→ L3)** — 장 에너지가 진공에도 있다는 고전적 직관이 양자장론에서 영점 에너지로 이어진다. 진공은 비어 있지 않다.

## 📐 예측·반증

- **복사압의 정량** — 태양 상수 1361 W/m²에서 흡수면 압력 $\approx4.5\,\mu$Pa, 반사면 $\approx9.1\,\mu$Pa(실험 2). 니콜스–헐 측정과 일치. **반증 가능**: 측정 압력이 $S/c$ 와 다르면 운동량 밀도 공식이 틀린 것.
- **흡수 vs 반사 2배 관계** — 반사면 압력이 흡수면의 정확히 2배라는 예측은 거울·흑체 실험으로 검증.
- **각운동량 토크** — 원형 편광 빛이 $\tau=\langle S\rangle/\omega$ 의 토크를 줌(베스). 선형 편광은 0. 측정으로 편광–각운동량 관계 검증.

## 🤔 다음 질문

지금까지는 *이미 존재하는* 빛의 에너지·운동량을 다뤘다. 그런데 빛은 어떻게 *만들어지는가*? 진동수 $\omega$ 의 정상파가 갑자기 생겨날 리 없다. 무엇이 새 전자기파를 우주로 내보내는가? 답은 **가속하는 전하** 다. 정지하거나 등속인 전하는 복사하지 않지만, 가속하면 빛을 낸다. 다음 문서에서 쌍극자 복사장 $\propto\sin\theta/r$ 와 라모 공식 $P=q^2a^2/(6\pi\varepsilon_0 c^3)$ 을 유도하고, 그 자기일관성의 경계(복사반작용)를 진단한다.

---

🧩 **Principle** — 맥스웰에서 직접 $\partial_t u+\nabla\cdot\mathbf S=-\mathbf E\cdot\mathbf J$(포인팅 정리)가 나온다. $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$(에너지 흐름), $\mathbf g=\varepsilon_0\mathbf E\times\mathbf B$(운동량 밀도, 복사압), $T_{ij}$(힘 전달)가 모두 유도된다. 장은 에너지·운동량을 나르는 실재다.

🔬 **Boundary** — 포인팅 벡터에 국소 모호성($\nabla\times$ 자유도), 점전하 자기에너지 발산, 복사반작용의 병리. 해소는 상대론적 $T^{\mu\nu}$(→ L4)와 양자장론 재규격화(→ L3).

🪜 **Emergence** — $u,\mathbf S,\mathbf g,T_{ij}$ 는 하나의 $T^{\mu\nu}$ 로 통합되어 일반상대성의 중력원이 되고(→ L4), 운동량 밀도는 광자 운동량 $\hbar k$ 로 양자화되며(→ L3), 장 에너지는 진공 영점 에너지·카시미르 효과로 이어진다(→ L3).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 레이저 포인터의 복사압</b></summary>

<br/>

**문제.** 5 mW, 빔 반지름 1 mm의 레이저가 완전 반사 거울에 수직 입사한다. 거울이 받는 힘은?

**풀이.** 빔 면적 $A=\pi(10^{-3})^2\approx3.14\times10^{-6}$ m². 세기 $\langle S\rangle=P/A=5\times10^{-3}/3.14\times10^{-6}\approx1592$ W/m². 반사면 복사압 $=2\langle S\rangle/c$. 총 힘은
$$F=\frac{2\langle S\rangle A}{c}=\frac{2P}{c}=\frac{2\times5\times10^{-3}}{3\times10^8}\approx3.3\times10^{-11}\ \text{N}.$$
$\sim33$ pN — 모래알 무게의 100만분의 1. 작지만 광 핀셋에서는 충분하다. □ (면적이 상쇄되어 $F=2P/c$ 로 단순화됨에 주목.)

</details>

<details>
<summary><b>🟡 심화 — 도선 속 에너지는 어디로 흐르는가</b></summary>

<br/>

**문제.** 반지름 $a$, 길이 $L$, 저항 $R$ 의 도선에 전류 $I$ 가 흐른다. 도선 표면에서 포인팅 벡터를 구하고, 유입 전력이 줄 열 $I^2R$ 과 같음을 보여라.

**풀이.** 표면에서 $E=V/L=IR/L$(축 방향), $B=\mu_0 I/(2\pi a)$(원주 방향). $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$ 는 도선 *안쪽* 을 향하고 크기
$$S=\frac1{\mu_0}\frac{IR}{L}\frac{\mu_0 I}{2\pi a}=\frac{I^2R}{2\pi a L}.$$
측면적 $2\pi a L$ 을 곱하면 유입 전력 $=S\cdot2\pi aL=I^2R$. $\square$ **에너지는 도선 속 전자가 아니라 둘러싼 장을 통해 표면으로 들어온다** — 포인팅 벡터의 가장 반직관적 교훈.

</details>

<details>
<summary><b>🔴 논문 비평 — "정전기장에 $\mathbf E\times\mathbf B\ne0$ 이면 에너지가 영원히 흐른다"</b></summary>

<br/>

**문제.** 막대자석 옆에 점전하를 두면 $\mathbf E\times\mathbf B\ne0$ 이라 포인팅 벡터가 0이 아니다. 어떤 글이 "그러면 정적 상황에서 에너지가 영구히 흐르니 에너지 보존 위반"이라 주장한다. 비평하라.

**비평.** $\mathbf S\ne0$ 자체는 모순이 아니다. 정적 장에서 포인팅 벡터는 닫힌 *순환* 을 이루어 $\nabla\cdot\mathbf S=0$ — 어느 부피에서도 알짜 유출입이 0이라 에너지는 *축적되지도 소모되지도* 않는다(흐름이 들어온 만큼 나간다). 보존법칙은 $\partial_t u+\nabla\cdot\mathbf S=0$ 이며 정적 상황에서 $\partial_t u=0,\ \nabla\cdot\mathbf S=0$ 둘 다 만족 — 위반 없음. 더구나 포인팅 벡터에는 $\nabla\times($임의$)$ 만큼의 게이지 자유도가 있어 *국소* 흐름의 절대적 의미는 약하다(물리적인 것은 발산과 면적분). 흥미롭게도 이 순환하는 운동량 밀도 $\mathbf g=\varepsilon_0\mathbf E\times\mathbf B$ 는 *각운동량* 을 담고 있어, 자기장을 끄면 그것이 전하의 역학적 각운동량으로 전환된다(파인만 원반 역설) — 장 운동량의 실재성을 오히려 입증한다. 따라서 주장은 "흐름이 있음"과 "축적이 있음"을 혼동했다.

</details>

---
<div align="center">

[◀ 이전](./03-em-wave-structure.md) · [📚 README](../README.md) · [다음 ▶](./05-radiation.md)

</div>
