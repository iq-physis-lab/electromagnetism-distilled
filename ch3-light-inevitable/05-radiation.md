# 복사 — 가속하는 전하는 왜 빛을 내는가

*"전하가 빛을 낸다고 *말하는 것* 과, 쌍극자 복사장 $\propto\sin\theta/r$ 와 라모 공식을 *유도하고* 그 한계를 진단하는 것은 다르다."*

## 🎯 핵심 질문

진공 파동방정식은 빛이 *전파* 함을 말하지만, 빛이 어떻게 *생겨나는가* 는 말하지 않았다. 무엇이 새 전자기파를 우주로 내보내는가?

답은 단호하다: **가속하는 전하.** 정지한 전하는 정전기장만, 등속으로 움직이는 전하는 (수축된) 정적 패턴만 가질 뿐 복사하지 않는다. 그러나 전하가 *가속* 하면, 장의 정보가 $c$ 로만 전파한다는 제약(지연) 때문에 장선이 "꺾이고", 이 꺾임이 $1/r$ 로만 약해지는 **복사장** 으로 떨어져 나간다.

이 문서는 진동 쌍극자의 복사장이 $\mathbf E_{\text{rad}}\propto\dfrac{\sin\theta}{r}\ddot{p}$ 임과, 총 복사 전력의 라모 공식

$$P=\frac{q^2 a^2}{6\pi\varepsilon_0 c^3}$$

을 유도($\square$)하고, 가속의 *반작용*(복사반작용, 아브라함–로런츠)이 왜 고전적으로 병리적인지를 — **고전 전자기의 경계** 로서 — 진단한다.

## 🌍 어디서 나타나나

- **안테나** — 라디오·휴대폰·와이파이. 도선 속 전자를 진동(가속)시켜 전파를 송신한다. $\sin\theta$ 패턴이 안테나 지향성의 기초.
- **싱크로트론·X선원** — 자기장 속에서 원운동(구심 가속)하는 상대론적 전자가 강한 X선을 낸다. 물질 구조 분석의 표준 광원.
- **별빛·제동복사(bremsstrahlung)** — 플라스마 속 전자가 이온에 의해 휘면서(가속) X선을 낸다. 의료 X선관도 같은 원리.
- **하늘이 파란 이유** — 공기 분자의 전자가 햇빛에 흔들려(가속) 재복사하는 레일리 산란. $\omega^4$ 의존성이 파란빛을 강조.
- **펄사·전파은하** — 자기장 속 상대론적 전자의 싱크로트론 복사가 우주 전파의 주원.

## 🔍 직관의 함정

**함정 1 — "전하가 움직이면 빛을 낸다."** 아니다. *등속* 운동 전하는 복사하지 않는다(어느 관성계에서는 정지해 있으니 당연). 복사하는 것은 *가속* 뿐이다. 핵심은 속도가 아니라 가속도.

**함정 2 — "복사장은 정적 쿨롱장이 흔들린 것."** 쿨롱장(근접장)은 $1/r^2$ 로 떨어져 멀리서 빠르게 사라진다. 복사장은 $1/r$ 로만 떨어져 무한히 멀리 에너지를 나른다($\oint S\,dA\propto(1/r)^2\cdot r^2=$ 상수). 둘은 *질적으로 다른* 항이다.

**함정 3 — "복사 방향이 가속 방향이다."** 정반대다. 쌍극자 복사는 가속 *방향* ($\theta=0$)으로는 0이고, 가속에 *수직* ($\theta=90°$)으로 최대다($\sin\theta$). 안테나가 자기 축을 따라서는 신호를 안 보내는 이유.

## ⚙️ 제1원리 유도

**단계 1 — 지연 퍼텐셜.** 맥스웰 방정식(로런츠 게이지)의 해는 지연 퍼텐셜이다:
$$\phi(\mathbf r,t)=\frac1{4\pi\varepsilon_0}\int\frac{\rho(\mathbf r',t_r)}{|\mathbf r-\mathbf r'|}d^3r',\quad \mathbf A(\mathbf r,t)=\frac{\mu_0}{4\pi}\int\frac{\mathbf J(\mathbf r',t_r)}{|\mathbf r-\mathbf r'|}d^3r',$$
지연시각 $t_r=t-|\mathbf r-\mathbf r'|/c$. **원천의 정보가 $c$ 로 늦게 도달** 한다는 것이 복사의 씨앗이다. □

**단계 2 — 진동 쌍극자.** 원점 부근에서 진동하는 쌍극자 모멘트 $\mathbf p(t)=p_0\cos(\omega t)\hat{\mathbf z}$ 를 생각한다. 원천이 파장보다 작다고 가정(쌍극자 근사). 벡터 퍼텐셜은
$$\mathbf A(\mathbf r,t)=\frac{\mu_0}{4\pi r}\dot{\mathbf p}(t_r),\qquad t_r=t-r/c.$$

**단계 3 — 원거리장(복사대) 추출.** $\mathbf B=\nabla\times\mathbf A$ 를 계산할 때, $1/r$ 항(복사)과 $1/r^2$ 항(근접)이 나온다. $r$ 미분이 $\dot{\mathbf p}(t-r/c)$ 에 작용하면 $-\tfrac1c\ddot{\mathbf p}$ 가 나와 $1/r$ 항을 만든다. 원거리($kr\gg1$)에서 $1/r$ 항만 살리면:
$$\mathbf B_{\text{rad}}=\frac{\mu_0}{4\pi c\,r}\,\ddot{\mathbf p}(t_r)\times\hat{\mathbf r}=-\frac{\mu_0\,\ddot p\,\sin\theta}{4\pi c\,r}\,\hat{\boldsymbol\phi}.$$
구면좌표에서 $\hat{\mathbf z}\times\hat{\mathbf r}$ 의 크기가 $\sin\theta$ 임을 썼다. □

**단계 4 — 전기장.** 복사대에서 전자기파의 구조(문서 03)가 그대로 성립: $\mathbf E_{\text{rad}}=c\,\mathbf B_{\text{rad}}\times\hat{\mathbf r}$, 즉
$$\mathbf E_{\text{rad}}=-\frac{\mu_0\,\ddot p\,\sin\theta}{4\pi r}\,\hat{\boldsymbol\theta}=\frac{\ddot p\,\sin\theta}{4\pi\varepsilon_0 c^2 r}\,\hat{\boldsymbol\theta}.$$
**핵심**: $\mathbf E_{\text{rad}}\propto\dfrac{\sin\theta}{r}\ddot p$ — 가속($\ddot p$)에 비례, $\sin\theta$ 각분포, $1/r$ 감쇠. $\mathbf E\perp\mathbf B\perp\hat{\mathbf r}$, $|\mathbf E|=c|\mathbf B|$ 모두 만족. □

**단계 5 — 포인팅 벡터(각분포).** $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$, 시간 평균:
$$\langle S\rangle=\frac{1}{c\mu_0}\langle E_{\text{rad}}^2\rangle=\frac{\mu_0\,\langle\ddot p^2\rangle\,\sin^2\theta}{16\pi^2 c\,r^2}.$$
**$\sin^2\theta$ 의 "도넛" 패턴** — 적도에서 최대, 축($\theta=0,\pi$)에서 0. □

**단계 6 — 라모 공식(총 전력).** 구면에서 적분한다. $\int\sin^2\theta\,d\Omega=\int_0^\pi\sin^2\theta\cdot\sin\theta\,d\theta\int_0^{2\pi}d\phi=\tfrac{8\pi}{3}$:
$$P=\oint\langle S\rangle\,r^2 d\Omega=\frac{\mu_0\langle\ddot p^2\rangle}{16\pi^2 c}\cdot\frac{8\pi}{3}=\frac{\mu_0\langle\ddot p^2\rangle}{6\pi c}.$$
점전하 $p=qx$, $\ddot p=q a$ ($a$=가속도), $\mu_0=1/(\varepsilon_0 c^2)$ 를 넣으면:
$$\boxed{\ P=\frac{q^2 a^2}{6\pi\varepsilon_0 c^3}\ }\qquad\square$$
이것이 라모 공식. 복사 전력은 **가속도의 제곱** 에 비례한다.

**단계 7 — 복사반작용(아브라함–로런츠).** 복사로 에너지를 잃으니 전하에 반작용력이 있어야 한다. 한 주기 평균 에너지 손실을 운동방정식에 넣으면(아브라함–로런츠):
$$\mathbf F_{\text{rad}}=\frac{q^2}{6\pi\varepsilon_0 c^3}\dot{\mathbf a}=m\tau\dot{\mathbf a},\qquad \tau=\frac{q^2}{6\pi\varepsilon_0 m c^3}.$$
**여기서 병리가 시작된다**: 힘이 가속도의 *시간 미분* ($\dot{\mathbf a}$, 저크)에 비례한다. 이것은 (다음 절에서 보듯) 비물리적 해를 낳는다. □

## 🧪 실험·관측 증거

- **헤르츠 쌍극자(1887)** — 진동 쌍극자 안테나의 $\sin^2\theta$ 패턴을 직접 측정. 축 방향 0, 적도 최대.
- **싱크로트론 복사** — 가속기에서 휘어지는 전자의 X선 스펙트럼이 라모(상대론 확장)와 정량 일치. 빔 에너지를 복사 손실로 잃는 것이 가속기 설계의 제약.
- **레일리 산란의 $\omega^4$** — 라모에서 $a=\omega^2 x_0$ 이므로 $P\propto\omega^4$. 하늘이 파랗고 노을이 붉은 정량 설명.
- **원자 안정성 위기** — 고전적으로 궤도 전자는 가속하므로 복사해 $\sim10^{-11}$ s 만에 핵으로 추락해야 한다. 추락하지 않음 → 양자역학의 필요성(경계 참조).

### 실험 1: 쌍극자 복사 패턴 — $\sin^2\theta$ 도넛

```python
import numpy as np
import matplotlib.pyplot as plt

theta = np.linspace(0, 2*np.pi, 720)
power = np.sin(theta)**2          # 복사 세기 ∝ sin²θ (단면)

fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, power, lw=2)
ax.fill(theta, power, alpha=0.25)
ax.set_title('쌍극자 복사 패턴 ⟨S⟩ ∝ sin²θ\n(가속 축 θ=0,π 에서 0 — 도넛)')
plt.show()

# 3D 도넛으로도 확인
from mpl_toolkits.mplot3d import Axes3D
th = np.linspace(0, np.pi, 80); ph = np.linspace(0, 2*np.pi, 120)
TH, PH = np.meshgrid(th, ph)
R = np.sin(TH)**2
X = R*np.sin(TH)*np.cos(PH); Y = R*np.sin(TH)*np.sin(PH); Z = R*np.cos(TH)
fig = plt.figure(); ax3 = fig.add_subplot(111, projection='3d')
ax3.plot_surface(X, Y, Z, cmap='viridis', alpha=0.8)
ax3.set_title('쌍극자 복사 3D 패턴 (z축 = 가속/쌍극자 축)')
plt.show()
```

### 실험 2: 라모 공식 — 각적분으로 총 전력 복원

```python
import numpy as np
from scipy import integrate

# 각분포 dP/dΩ ∝ sin²θ 를 구면 적분 → ∮ = 8π/3 인지 확인,
# 그리고 라모 P = q²a²/(6πε₀c³) 수치 평가.
eps0 = 8.8541878128e-12; c = 299_792_458.0
q = 1.602176634e-19; a = 1e22        # 전자 전하, 큰 가속도 (m/s²)

# 각적분 ∫ sin²θ dΩ
ang, _ = integrate.quad(lambda th: np.sin(th)**2 * np.sin(th), 0, np.pi)
ang *= 2*np.pi
print(f"∫ sin²θ dΩ = {ang:.6f}  (해석값 8π/3 = {8*np.pi/3:.6f})")

P_larmor = q**2 * a**2 / (6*np.pi*eps0*c**3)
print(f"라모 복사 전력 P = {P_larmor:.3e} W")
# 각분포의 prefactor × (8π/3) 가 라모와 일치함을 확인하는 구조
```

### 실험 3: 복사반작용의 병리 — 폭주 해(runaway)

```python
import numpy as np
import matplotlib.pyplot as plt

# 아브라함-로런츠: m a = m τ ȧ  (외력 0).  해: a(t) = a₀ exp(t/τ)
# → 외력 없이 가속도가 지수적으로 폭발(runaway). 비물리.
tau = 6.27e-24       # 전자 (q²/6πε₀mc³), s
t = np.linspace(0, 30*tau, 300)
a_runaway = np.exp(t/tau)         # a₀=1 규격화

plt.semilogy(t/tau, a_runaway)
plt.xlabel('t / τ'); plt.ylabel('a(t)/a₀  (log)')
plt.title('아브라함-로런츠 폭주 해: 외력 0인데 가속도가 지수 폭발\n→ 고전 전자기의 병리 (경계: L3 QED 필요)')
plt.grid(alpha=0.3); plt.show()
# τ ≈ 6×10⁻²⁴ s 는 빛이 전자 고전반지름을 지나는 시간 규모.
# 이 규모에서 고전 점전하 묘사가 무너진다.
print(f"전자 τ = {tau:.2e} s — 고전 전자기가 자기일관성을 잃는 시간 척도")
```

## 🔬 경계

- **복사반작용의 병리(→ L3)** — 아브라함–로런츠 방정식 $m\dot v=F+m\tau\dot a$ 는 두 가지 비물리를 낳는다: (1) **폭주 해** — 외력이 0인데 $a\propto e^{t/\tau}$ 로 가속도가 지수 폭발(실험 3). (2) **선행가속(preacceleration)** — 폭주를 버리도록 적분하면 전하가 힘이 가해지기 *전에* 움직이기 시작(인과율 위반, $\sim\tau$ 만큼). 두 병리 모두 고전 점전하 묘사의 한계이며, 란다우–리프시츠 축소나 결국 양자전기역학(QED)이 필요하다.
- **점전하 자기에너지 발산** — $\tau$ 에 등장하는 "전자 반지름"은 자기에너지 발산($\int E^2$이 $r\to0$에서 무한)을 가린 임시방편. 진짜 해소는 재규격화(→ L3).
- **원자 붕괴 역설** — 고전 라모로는 원자가 $10^{-11}$ s 만에 무너진다. 양자역학의 정상상태(에너지 양자화)가 이를 막는다(→ L3 양자역학).
- **비상대론 한계** — 라모 공식은 $v\ll c$ 에서만. 상대론적 일반화(리에나르)는 다음 챕터(→ Ch5-06)에서 전방 집중 빔 패턴·싱크로트론으로 확장.

## 🧬 횡단 원리

- **인과율과 지연(→ L0 measurement)** — 복사의 근원은 "정보가 $c$ 로만 전파"라는 인과 제약. 지연 퍼텐셜이 이를 구현. 복사반작용의 병리는 이 인과율을 고전적으로 어기는 데서 온다.
- **에너지 보존(→ L0 symmetry)** — 복사된 에너지(라모)는 반드시 전하의 역학적 에너지에서 와야 한다 → 복사반작용력의 필연성(아무리 병리적이어도).
- **차원·스케일 분석** — $\tau=q^2/(6\pi\varepsilon_0 mc^3)$ 는 전자에서 $\sim10^{-24}$ s. 이 극미 시간 척도가 곧 고전 묘사의 한계 스케일임을 차원만으로 시사.

## 🪜 창발

- **상대론적 복사(→ L4)** — 리에나르–비헤르트 퍼텐셜로 일반화하면, 상대론적 전하의 복사는 전방으로 집중되고($1/\gamma$ 원뿔), 싱크로트론·체렌코프가 나온다(→ Ch5-06).
- **QED·재규격화(→ L3)** — 복사반작용·점전하 발산의 진짜 해소는 양자전기역학. 발산은 재규격화로 흡수되고, 전자의 "옷 입은(dressed)" 질량·전하가 관측량이 된다. 자기에너지는 무한이 아니라 측정된 질량에 묻힌다.
- **자발복사(→ L3)** — 라모의 양자 후예는 들뜬 원자의 자발복사. 진공 요동이 복사를 유도하며, 고전 라모는 큰 양자수 극한.

## 📐 예측·반증

- **$\sin^2\theta$ 패턴** — 실험 1의 도넛. 축 방향 정확히 0, 적도 최대. 안테나 측정으로 검증. **반증 가능**: 축 방향에 복사가 있으면 쌍극자 근사가 틀렸거나 사극자 성분 존재.
- **라모 $P\propto a^2$** — 가속도 두 배면 복사 네 배. 싱크로트론에서 빔 에너지 손실로 정량 검증.
- **레일리 $\propto\omega^4$** — 산란 세기가 진동수 4제곱. 파란 하늘·붉은 노을의 정량. 자외선이 가시광보다 $\sim10$배 강하게 산란.
- **선행가속의 부재** — 아브라함–로런츠가 예측하는 $\sim\tau\sim10^{-24}$ s의 선행가속은 *관측되지 않는다* — 이것이 고전 이론의 반증이자 QED의 필요성을 가리키는 증거.

## 🤔 다음 질문

Chapter 3은 "빛은 네 방정식의 필연"을 완성했다 — 파동방정식, $c$, 횡파·편광, 에너지·운동량, 복사. 그러나 지연 퍼텐셜 $\phi,\mathbf A$ 를 도구로 *쓰기만* 했다. **퍼텐셜이란 무엇인가?** $\mathbf B=\nabla\times\mathbf A$ 로 두면 무엇이 보이며, $\mathbf A$ 를 바꿔도 장이 안 변한다는 자유도(게이지)는 "측정 불가능한 것은 물리가 아니다"의 무슨 교과서 사례인가? 그리고 그 게이지 자유도가 어떻게 전자기 자체를 *지정* 하는가? 다음 챕터에서 벡터·스칼라 퍼텐셜과 게이지 원리로 들어간다.

---

🧩 **Principle** — 가속 전하의 지연 퍼텐셜에서 복사장 $\mathbf E_{\text{rad}}\propto\dfrac{\sin\theta}{r}\ddot p$ 가 떨어져 나오고($1/r$, 가속에 비례, 가속 축에 수직 최대), 구면 적분이 라모 공식 $P=q^2a^2/(6\pi\varepsilon_0 c^3)$ 을 준다. 가속이 빛을 낳는다.

🔬 **Boundary** — 복사반작용(아브라함–로런츠)이 폭주 해·선행가속(인과율 위반)의 병리를 낳고, 점전하 자기에너지가 발산하며, 고전 라모는 원자를 붕괴시킨다. 모두 고전 전자기의 경계 — 양자전기역학·재규격화가 필요(→ L3).

🪜 **Emergence** — 리에나르–비헤르트로 상대론적 복사(싱크로트론·체렌코프, 전방 집중, → L4·Ch5-06)가 나오고, QED 재규격화가 발산을 흡수하며(→ L3), 라모는 들뜬 원자 자발복사의 고전 극한이 된다(→ L3).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 레일리 산란의 진동수 의존</b></summary>

<br/>

**문제.** 진동수 $\omega$ 의 빛이 원자 전자를 진폭 $x_0$ 로 흔든다($x=x_0\cos\omega t$). 라모로 재복사 전력의 $\omega$ 의존성을 구하고, 파란 하늘을 설명하라.

**풀이.** 가속도 $a=\ddot x=-\omega^2 x_0\cos\omega t$, $\langle a^2\rangle=\tfrac12\omega^4 x_0^2$. 라모:
$$\langle P\rangle=\frac{q^2\langle a^2\rangle}{6\pi\varepsilon_0 c^3}\propto\omega^4.$$
파란빛($\omega$ 큼)이 빨간빛보다 $(\omega_{\text{blue}}/\omega_{\text{red}})^4\approx(700/450)^4\approx5.8$배 강하게 산란 → 하늘이 파랗다. 노을은 파란빛이 산란으로 빠지고 남은 붉은빛. □

</details>

<details>
<summary><b>🟡 심화 — 고전 원자의 붕괴 시간</b></summary>

<br/>

**문제.** 보어 반지름 $a_0=5.29\times10^{-11}$ m의 원형 궤도 전자가 라모로 복사하며 나선 추락한다. 붕괴 시간을 추정하라.

**풀이.** 구심 가속 $a=v^2/r$, 에너지 $E=-\tfrac{e^2}{8\pi\varepsilon_0 r}$. 에너지 손실률 $dE/dt=-P_{\text{Larmor}}$. $a=\dfrac{e^2}{4\pi\varepsilon_0 m r^2}$ 를 라모에 넣고 $\dfrac{dE}{dr}\dfrac{dr}{dt}=-P$ 를 적분하면
$$t\sim\frac{a_0^3}{4}\cdot\frac{(4\pi\varepsilon_0)^2 m^2 c^3}{e^4}\approx1.6\times10^{-11}\ \text{s}.$$
**원자는 고전적으로 $\sim10^{-11}$ s 만에 무너진다.** 무너지지 않는다는 사실이 양자역학을 요구한다. □ (경계: 정상상태의 에너지 양자화가 복사를 막는다, → L3.)

</details>

<details>
<summary><b>🔴 논문 비평 — "복사반작용 병리는 수학적 인공물일 뿐"</b></summary>

<br/>

**문제.** 어떤 글이 "아브라함–로런츠의 폭주 해는 부적절한 해를 버리면 되니 진짜 문제가 아니다"라고 주장한다. 비평하라.

**비평.** 폭주 해를 버리는 처방(미래 경계조건으로 적분)은 *선행가속* 이라는 또 다른 병리를 낳는다 — 전하가 힘이 가해지기 $\sim\tau$ 전에 움직이기 시작해 *인과율을 어긴다*. 즉 두 병리는 동전의 양면이라 한쪽을 버리면 다른 쪽이 나타난다. 더 근본적으로, $\dot a$ 에 비례하는 힘은 운동방정식을 3계 미분으로 만들어 초기조건이 하나 더 필요해지는데, 그 추가 자유도가 곧 비물리적 모드다. 이는 "수학적 선택의 문제"가 아니라 *점전하* 라는 고전 모형 자체의 무모순적 자기일관성이 없다는 신호다. 진짜 해소는 (a) 유한 크기 모형(여전히 인과율·상대성과 긴장), 또는 (b) 양자전기역학 — 발산을 재규격화로 흡수하고 전자의 자기상호작용을 일관되게 다룬다. 더구나 $\tau\sim10^{-24}$ s, 즉 빛이 고전 전자반지름을 지나는 시간은 이미 양자 효과가 지배하는 척도다. 따라서 "인공물"이라는 주장은 고전 전자기가 자신의 경계를 정직하게 가리키고 있음을 놓친 것이다.

</details>

---
<div align="center">

[◀ 이전](./04-energy-momentum.md) · [📚 README](../README.md) · [다음 ▶](../ch4-gauge-potential/01-vector-scalar-potential.md)

</div>
