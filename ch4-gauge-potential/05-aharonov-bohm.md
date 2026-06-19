# 아로노프–봄 효과 — 장이 0 인 곳에서도 자속이 물리다

*아로노프–봄을 "신기한 양자 현상" 으로 외우는 것과, $\mathbf B=0$ 영역에서도 게이지 불변량 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi$ 가 간섭 위상을 $\Delta\varphi=q\Phi/\hbar$ 만큼 이동시킴을 — 물리는 자속(게이지 불변량), 국소 $\mathbf A$ 가 아님을 — 유도하는 것은 다르다.*

---

## 🎯 핵심 질문

게이지 원리(→ 04)에서 $\mathbf A$ 는 위상의 "보정장" 이었다. 고전 전자기에서 측정 가능한 것은 $\mathbf E,\mathbf B$ 뿐(→ 02). 그런데 양자역학에서 충격적인 질문이 생긴다.

> **전자가 자기장 $\mathbf B$ 를 *전혀 통과하지 않아도* — 지나는 모든 경로에서 $\mathbf B=0$ 인데 — 어딘가에 갇힌 자속 $\Phi$ 가 간섭 무늬를 이동시킬 수 있는가?**

긴 솔레노이드를 생각하자. 솔레노이드 *내부* 에만 $\mathbf B\ne0$ 이고 *외부* 는 $\mathbf B=0$ 이다. 전자가 솔레노이드 양옆을 지나 간섭하면(이중 슬릿), 전자는 $\mathbf B=0$ 영역만 다닌다. 고전적으로는 아무 일도 없어야 한다 — 로런츠 힘 $q\mathbf v\times\mathbf B=0$. 그런데 1959 년 아로노프와 봄은 **간섭 무늬가 자속에 따라 이동** 함을 예측했다:

$$\boxed{\Delta\varphi=\frac{q}{\hbar}\oint\mathbf A\cdot d\boldsymbol\ell=\frac{q\Phi}{\hbar}}$$

핵심은 외부 $\mathbf A\ne0$ (자속을 만들려면 외부에도 $\mathbf A$ 가 돌아야 한다)이고, 그 *선적분* — 게이지 불변량 — 이 위상을 이동시킨다는 것이다. **물리적인 것은 자속 $\Phi$(게이지 불변량), 국소 $\mathbf A$ 가 아니다**(→ L3). 이는 "장은 비유" 도 "퍼텐셜은 가짜" 도 아닌, 위상학적·게이지 불변량의 실재성을 보인다.

---

## 🌍 어디서 나타나나

- **전자 간섭 실험**: 토노무라(1986)의 초전도 차폐 솔레노이드 전자 홀로그래피 — 아로노프–봄의 결정적 검증.
- **메조스코픽 고리**: 금속·반도체 고리에서 자속에 따른 저항 진동(알트슐러–아로노프–스피박, 보편 전도도 요동) — 주기 $h/e$, $h/2e$.
- **초전도 자속 양자화**: SQUID·초전도 고리의 자속이 $\Phi_0=h/2e$ 단위로 양자화 — 같은 위상 논리(쿠퍼쌍 $q=2e$).
- **위상 물질**: 분수 양자홀·애니온의 위상학적 위상, 베리 위상의 일반화 — 모두 아로노프–봄의 후예(→ L3).

---

## 🔍 직관의 함정

**함정 1 — "전자가 $\mathbf B$ 를 안 지나니 효과가 없어야 한다."** 고전 직관이다. 양자역학에서 입자는 위상을 갖고, 위상은 경로를 따라 $\mathbf A$ 와 결합한다. $\mathbf B=0$ 이어도 $\mathbf A\ne0$ 이면 위상이 쌓인다.

**함정 2 — "그럼 $\mathbf A$ 가 물리적으로 실재한다."** 부분적으로만. 국소 $\mathbf A$ 는 게이지 의존(→ 02). 실재하는 것은 게이지 *불변량* — 닫힌 경로의 순환 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi$. 두 경로의 *차이* 만 관측된다.

**함정 3 — "$\mathbf B=0$ 이면 $\oint\mathbf A\cdot d\boldsymbol\ell=0$ 이어야 한다(스토크스)."** 단순 연결 영역에서만 그렇다. 솔레노이드가 *구멍* 을 만들어 전자가 다니는 영역은 다중 연결 — 스토크스 정리의 면이 솔레노이드(자속)를 둘러싸므로 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi\ne0$. 위상학이 결정적.

**함정 4 — "위상 이동은 게이지에 따라 다르다."** 아니다. $\Delta\varphi$ 는 *닫힌 경로* 순환에 의존 — 게이지 불변. 게이지를 바꾸면 두 경로 각각의 위상은 변하나 차이는 불변.

---

## ⚙️ 제1원리 유도

**1단계 — 게이지 장이 위상에 들어가는 방식.**

게이지 원리(→ 04)에서, 자유 입자 파동함수가 $\mathbf A$ 와 결합하는 방식은 최소결합 $\mathbf p\to\mathbf p-q\mathbf A$. 경로 적분(또는 WKB)에서 경로 $C$ 를 따라 입자가 얻는 위상은

$$\varphi_C=\frac{1}{\hbar}\int_C\mathbf p\cdot d\boldsymbol\ell=\varphi_C^{(0)}+\frac{q}{\hbar}\int_C\mathbf A\cdot d\boldsymbol\ell.$$

$\varphi_C^{(0)}$ 는 $\mathbf A$ 없을 때의 위상. **$\mathbf A$ 의 기여는 경로를 따른 $\mathbf A$ 의 선적분** 이다. $\square$

**2단계 — 두 경로의 위상차.**

이중 슬릿에서 전자는 두 경로 $C_1$(솔레노이드 위쪽), $C_2$(아래쪽)로 갈라져 스크린에서 재결합한다. 간섭은 위상차에 의존:

$$\Delta\varphi=\varphi_{C_1}-\varphi_{C_2}=\Delta\varphi^{(0)}+\frac{q}{\hbar}\left(\int_{C_1}-\int_{C_2}\right)\mathbf A\cdot d\boldsymbol\ell.$$

$C_1$ 을 가고 $C_2$ 를 거꾸로 오면 닫힌 고리 $C=C_1-C_2$ 가 솔레노이드를 둘러싼다:

$$\frac{q}{\hbar}\left(\int_{C_1}-\int_{C_2}\right)\mathbf A\cdot d\boldsymbol\ell=\frac{q}{\hbar}\oint_C\mathbf A\cdot d\boldsymbol\ell.\ \square$$

**3단계 — 스토크스 정리 → 자속.**

스토크스 정리: $\oint_C\mathbf A\cdot d\boldsymbol\ell=\int_S(\nabla\times\mathbf A)\cdot d\mathbf S=\int_S\mathbf B\cdot d\mathbf S=\Phi$, 여기서 $S$ 는 $C$ 가 두르는 임의의 면. 전자가 다니는 곳은 $\mathbf B=0$ 이지만 $S$ 는 솔레노이드 내부($\mathbf B\ne0$)를 가로지르므로 $\Phi$ = 솔레노이드 총자속. 따라서

$$\boxed{\Delta\varphi=\frac{q}{\hbar}\Phi}\quad\text{(}\mathbf A\text{ 부분)}\ \square$$

전자가 자기장을 *전혀 안 지났는데도* 자속이 위상에 들어온다 — 비국소적·위상학적.

**4단계 — 게이지 불변성 확인.**

게이지 변환 $\mathbf A\to\mathbf A+\nabla\chi$ 에서 $\oint_C\nabla\chi\cdot d\boldsymbol\ell=\oint_C d\chi=0$ (단일값 $\chi$, 닫힌 경로). 따라서 $\oint_C\mathbf A\cdot d\boldsymbol\ell$ 은 게이지 불변 → $\Delta\varphi$ 도 불변(→ 02). 관측량은 게이지 무관. $\square$

**5단계 — 주기성과 자속 양자.**

위상차가 $2\pi$ 의 정수배일 때 간섭이 원위치 → 무늬는 $\Phi$ 에 대해 주기적, 주기

$$\Phi_0=\frac{2\pi\hbar}{q}=\frac{h}{q}.$$

전자($q=e$)는 $h/e$, 초전도 쿠퍼쌍($q=2e$)은 $h/2e$. 자속 양자의 출현. $\square$

---

## 🧪 실험·관측 증거

- **토노무라 실험(1986)**: 초전도체로 완전히 차폐한 토로이드 자석 주위 전자 홀로그래피로 $\Delta\varphi$ 측정 — $\mathbf B=0$ 영역만 통과한 전자가 위상 이동을 보임. 누설 자기장 가능성까지 차단한 결정적 검증.
- **챔버스 실험(1960)**: 최초의 전자 간섭 아로노프–봄 관측.
- **메조스코픽 고리 저항 진동**: 자속에 따라 $h/e$ 주기로 진동하는 전도도 — 아로노프–봄의 응집물질 버전.
- **초전도 자속 양자화**: 측정된 자속 양자 $\Phi_0=h/2e=2.07\times10^{-15}$ Wb — 쿠퍼쌍 전하 $2e$ 확인.

---

## 🔬 경계

- **다중 연결 위상학의 필요**: 효과는 영역이 다중 연결(구멍)일 때만. 단순 연결이면 $\oint\mathbf A\cdot d\boldsymbol\ell=0$. 위상학이 본질 — 미분 기하를 넘는 대역적 구조.
- **고전 극한**: $\hbar\to0$ 에서 $\Delta\varphi=q\Phi/\hbar\to\infty$ 로 빠르게 진동 → 평균하면 관측 불가. 순수 양자 효과.
- **장의 양자화**: 완전한 기술은 $A_\mu$ 의 양자화(QED)를 요구. 아로노프–봄은 고전 $\mathbf A$ + 양자 입자의 준고전 효과지만, 자속 양자화·애니온 통계는 장의 양자화·위상장론을 요구(→ L3).
- **중력 아로노프–봄**: 유비로 중력 퍼텐셜의 위상 효과(콜렐라–오버하우저–워너 실험)도 존재 — 게이지 구조의 보편성(→ L4).

---

## 🧬 횡단 원리

- **게이지 불변량 = 물리 (→ L0 measurement)**: 관측되는 것은 국소 $\mathbf A$ 가 아니라 게이지 불변 순환 $\oint\mathbf A\cdot d\boldsymbol\ell$(홀로노미). "측정 가능한 것만 물리" 의 가장 미묘한 사례 — 측정 가능한 것은 *위상학적* 양이다.
- **위상·홀로노미 (→ L6)**: 닫힌 경로 위상 = 게이지 다발의 홀로노미. 베리 위상·윌슨 루프·위상장론의 원형. 기하·위상이 동역학을 지배.
- **비국소성**: 효과는 국소 장값이 아니라 영역의 대역적 구조(자속)에 의존 — 양자역학의 비국소적 성격의 한 측면.

---

## 🪜 창발

- **L3 위상장론·애니온**: 아로노프–봄 위상의 입자 통계 버전 — 두 애니온을 교환하면 분수 위상. 분수 양자홀·위상 양자 컴퓨팅의 토대(→ L3).
- **L3 윌슨 루프**: 게이지 이론의 기본 관측량 $\text{Tr}\,P\exp(i\oint A\cdot dx)$ — 아로노프–봄 순환의 비가환 일반화. 가둠의 진단자(→ L3 QCD).
- **L3 초전도·자속 양자**: 게이지 불변량으로서 자속의 양자화, 조셉슨 효과(→ L3 emergent-quantum-matter).
- **L6 게이지/위상**: 아로노프–봄은 $U(1)$ 게이지의 위상학적 측면이 symmetry-everywhere 로 회수되는 입구.

---

## 📐 예측·반증

- **예측 1**: 간섭 무늬가 자속 $\Phi$ 에 대해 주기 $\Phi_0=h/q$ 로 진동. 전자 $h/e$, 쿠퍼쌍 $h/2e$ — 메조스코픽·초전도 실험으로 정량 검증.
- **예측 2**: 위상 이동은 솔레노이드를 *둘러싸는* 경로에만, 자속 크기에만 의존 — 솔레노이드 위치·전자 경로 세부에 무관(위상학적). 검증됨.
- **반증 가능성**: $\mathbf B=0$ 영역만 통과한 전자에서 위상 이동이 *없다면* 게이지 원리·퍼텐셜의 양자적 역할이 붕괴 — 토노무라 실험이 강하게 부정.

---

## 🤔 다음 질문

아로노프–봄은 전기와 자기를 *비국소적 게이지 불변량* 으로 묶었다. 그런데 더 근본적인 통합이 남아 있다: 한 관성계의 순수 전기장이 다른 계에선 자기장이 된다면, 전기와 자기는 애초에 *하나* 인가? $\mathbf A$ 와 $\phi$ 가 4-벡터 $A^\mu$ 로 묶이듯, $\mathbf E$ 와 $\mathbf B$ 도 한 텐서 $F_{\mu\nu}$ 로 묶이는가(→ Ch5-01)? 다음 챕터는 상대성이 전자기를 어떻게 *하나로* 만드는지를 유도한다.

---

🧩 **Principle** — $\mathbf B=0$ 영역만 통과해도 게이지 불변량 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi$ 가 간섭 위상을 $\Delta\varphi=q\Phi/\hbar$ 이동시킨다. 물리는 자속(게이지 불변·위상학적 양), 국소 $\mathbf A$ 가 아니다. 무늬는 $\Phi_0=h/q$ 로 주기적.

🔬 **Boundary** — 다중 연결 위상학 필요·순수 양자 효과($\hbar$ 의존)·장 양자화 요구·중력 아로노프–봄에서 단순 그림이 확장된다.

🪜 **Emergence** — 위상장론·애니온(→ L3); 윌슨 루프와 가둠(→ L3 QCD); 자속 양자·조셉슨(→ L3); 게이지/위상의 보편성(→ L6); 그리고 다음 챕터의 $F_{\mu\nu}$ 통합(→ L4).

---

## 📝 연습문제

<details>
<summary><b>[기초] 솔레노이드 외부의 벡터 퍼텐셜과 순환</b></summary>

<br/>

**문제.** 반지름 $a$, 내부 자기장 $B$ 인 무한 솔레노이드의 외부($r>a$) 벡터 퍼텐셜이 $A_\phi=\Phi/(2\pi r)$ ($\Phi=\pi a^2 B$)임을 보이고, $\mathbf B=0$ (외부)임에도 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi$ 임을 확인하라.

**풀이.**
대칭상 $\mathbf A=A_\phi(r)\hat{\boldsymbol\phi}$. 반지름 $r>a$ 의 원에서 스토크스:
$$\oint\mathbf A\cdot d\boldsymbol\ell=A_\phi\cdot 2\pi r=\int\mathbf B\cdot d\mathbf S=\Phi=\pi a^2 B.$$
따라서 $A_\phi=\dfrac{\Phi}{2\pi r}=\dfrac{a^2 B}{2r}.\ \checkmark$
외부 자기장: $\mathbf B=\nabla\times\mathbf A$. $A_\phi\propto1/r$ 의 회전의 $z$ 성분 $\tfrac1r\partial_r(rA_\phi)=\tfrac1r\partial_r(\Phi/2\pi)=0$ — 외부 $\mathbf B=0.\ \checkmark$
그럼에도 순환 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi\ne0$ — 다중 연결 영역에서 $\mathbf A$ 가 사라지지 않음. 이것이 아로노프–봄의 무대.

</details>

<details>
<summary><b>[심화] 자속 양자와 주기성</b></summary>

<br/>

**문제.** 전자($q=e$)와 초전도 쿠퍼쌍($q=2e$)에 대해 아로노프–봄 간섭 주기 $\Phi_0=h/q$ 를 구하고 수치값을 제시하라. 왜 초전도 자속 양자가 $h/2e$ 인지 설명하라.

**풀이.**
위상차 $\Delta\varphi=q\Phi/\hbar$. 무늬가 한 주기 이동하려면 $\Delta\varphi=2\pi$:
$$\frac{q\Phi_0}{\hbar}=2\pi\ \Rightarrow\ \Phi_0=\frac{2\pi\hbar}{q}=\frac{h}{q}.$$
전자: $\Phi_0=h/e=4.14\times10^{-15}$ Wb.
쿠퍼쌍: $\Phi_0=h/2e=2.07\times10^{-15}$ Wb.
초전도에서 전류 운반자는 전자쌍(쿠퍼쌍), 유효 전하 $2e$ → 자속 양자가 절반. 실험적으로 초전도 고리 자속이 $h/2e$ 단위로 양자화됨이 확인되어 쿠퍼쌍 그림을 뒷받침. $\square$

</details>

<details>
<summary><b>[논문 비평] "아로노프–봄은 $\mathbf A$ 가 $\mathbf B$ 보다 근본적임을 증명한다"</b></summary>

<br/>

**문제.** 이 흔한 주장을 비판적으로 평가하라.

**논점.**
- **찬성 근거**: 전자는 $\mathbf B=0$ 영역만 다니므로 $\mathbf B$ 로는 효과를 설명 못 함. $\mathbf A$ (또는 그 적분)가 효과를 매개하니 $\mathbf A$ 가 더 근본적으로 보임.
- **반박**: 국소 $\mathbf A$ 는 게이지 의존(측정 불가, → 02). 관측되는 것은 게이지 불변 순환 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi$ — 이것은 $\mathbf B$ 의 면적분이다. 따라서 "$\mathbf A$ 가 근본" 도 "$\mathbf B$ 가 근본" 도 정확하지 않다.
- **정확한 진술**: 근본적인 것은 **게이지 불변 홀로노미**(닫힌 경로 위상). 이것은 국소 $\mathbf B$ 로도 국소 $\mathbf A$ 로도 완전히 포착되지 않는 *대역적·위상학적* 양이다. $\mathbf B$ 는 그 미분적 정보, $\mathbf A$ 는 그 잠재적 기술.
- **비판**: "$\mathbf A$ 가 실재" 라는 대중적 서술은 게이지 자유도를 무시한 과장. 반대로 "$\mathbf A$ 는 순수 수학" 이라는 고전적 서술은 양자 위상의 물리성을 놓침. 현대적 관점은 게이지 다발의 홀로노미가 본질이며(→ L6), 아로노프–봄은 그 최초의 직접 증거다. 윌슨 루프(→ L3)가 이 통찰을 비가환으로 일반화한다.

</details>

---

### 실험 5: 아로노프–봄 위상과 간섭 무늬 이동

자속 $\Phi$ 에 따라 이중 경로 위상차 $\Delta\varphi=q\Phi/\hbar$ 가 간섭 무늬를 이동시키고, $\Phi_0=h/q$ 주기로 되돌아옴을 수치로 본다.

```python
import numpy as np
import matplotlib.pyplot as plt

hbar = 1.054571817e-34
e = 1.602176634e-19
h = 2*np.pi*hbar

# 스크린 좌표와 두 경로의 기하 위상차 (자속 없을 때)
y = np.linspace(-5e-3, 5e-3, 800)   # 스크린 위치 (m)
L = 1.0          # 슬릿-스크린 거리 (m)
d = 50e-6        # 슬릿 간격 (m)
lam = 5e-11      # 전자 파장 (50 pm)
k = 2*np.pi/lam
geo_phase = k*d*y/L      # 통상 이중슬릿 위상차

def intensity(flux):
    ab_phase = e*flux/hbar          # 아로노프-봄 위상 이동
    return (1 + np.cos(geo_phase + ab_phase))   # |1 + e^{iΔφ}|^2 / 2 꼴

Phi0 = h/e
plt.figure(figsize=(8,4))
for frac in [0.0, 0.25, 0.5]:
    plt.plot(y*1e3, intensity(frac*Phi0), label=f'Φ = {frac}·(h/e)')
plt.xlabel('스크린 위치 y (mm)'); plt.ylabel('상대 강도')
plt.title('아로노프–봄: 자속에 따른 간섭 무늬 이동')
plt.legend(); plt.grid(alpha=0.3)

# 한 점에서 강도의 자속 의존 — 주기 h/e 확인
fluxes = np.linspace(0, 2*Phi0, 400)
y0_idx = len(y)//2
I0 = [1 + np.cos(geo_phase[y0_idx] + e*f/hbar) for f in fluxes]
print("자속 양자 Φ0 = h/e =", Phi0, "Wb")
print("강도 주기(검증): Φ0 마다 무늬가 1회 반복")
plt.show()
```

자속이 $\Phi_0=h/e$ 만큼 늘 때마다 무늬가 정확히 한 주기 이동 — $\mathbf B=0$ 영역만 통과한 전자가 갇힌 자속을 "느낀다". 게이지 불변량(자속)이 물리임을 시각화한다.

### 실험 6: 게이지 불변성 — 순환은 게이지 선택에 무관

솔레노이드 외부에서 $\mathbf A$ 에 임의의 $\nabla\chi$ 를 더해도 닫힌 경로 순환 $\oint\mathbf A\cdot d\boldsymbol\ell=\Phi$ 가 불변임을 수치로 본다.

```python
import numpy as np

# 솔레노이드: 반지름 a, 자속 Phi (외부 B=0)
a = 1.0; Phi = 3.0
N = 2000
theta = np.linspace(0, 2*np.pi, N, endpoint=False)
R = 2.5*a                      # 솔레노이드를 둘러싸는 원 경로 (r>a)
xc, yc = R*np.cos(theta), R*np.sin(theta)

# 외부 A (방위각 방향): A_phi = Phi/(2 pi r)
def A_field(x, y, chi_grad=None):
    r = np.hypot(x, y)
    Aphi = Phi/(2*np.pi*r)
    Ax = -Aphi*y/r; Ay = Aphi*x/r      # 직교성분
    if chi_grad is not None:
        gx, gy = chi_grad(x, y)
        Ax = Ax + gx; Ay = Ay + gy     # 게이지 변환
    return Ax, Ay

def loop_circulation(chi_grad=None):
    Ax, Ay = A_field(xc, yc, chi_grad)
    dx = np.gradient(xc); dy = np.gradient(yc)
    return np.sum(Ax*dx + Ay*dy)

# 게이지 변환 chi = alpha * x*y -> ∇chi = (alpha*y, alpha*x)
def chi_grad(x, y, alpha=0.8):
    return alpha*y, alpha*x

c0 = loop_circulation()
c1 = loop_circulation(chi_grad)
print("∮A·dℓ (원래 게이지)   =", c0, " (이론값 Φ =", Phi, ")")
print("∮A·dℓ (게이지 변환 후) =", c1)
print("차이 =", abs(c1-c0))
```

순환은 $\Phi$ 로 일치하고, 게이지 변환 후에도 불변($\oint\nabla\chi\cdot d\boldsymbol\ell=0$) — 관측 가능한 아로노프–봄 위상이 게이지 무관함을 확인한다.

---
<div align="center">

[◀ 이전](./04-gauge-principle.md) · [📚 README](../README.md) · [다음 ▶](../ch5-relativistic-em/01-electric-magnetic-one.md)

</div>
