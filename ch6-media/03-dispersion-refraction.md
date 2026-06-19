# 분산과 굴절률 — 빛은 왜 매질에서 느려지고, 색에 따라 다르게 꺾이는가

*굴절률은 상수가 아니다. 그것은 매질 속 전자가 진동하는 빛을 *얼마나 늦게 따라가는가* 의 함수 — $n(\omega)=\sqrt{\varepsilon_r(\omega)\mu_r}$ — 이며, 로런츠 진동자 한 줄에서 통째로 나온다.*

---

## 🎯 핵심 질문

앞 두 문서에서 $\varepsilon,\mu$ 를 상수로 다뤘다. 그러나 빛은 진동한다. 매질 속 전자는 그 진동을 따라 흔들리려 하지만, 질량이 있고 복원력이 있어 *위상이 밀린다*. 이 지연이 굴절률을 주파수의 함수로 만든다.

> **핵심 질문:** 빛이 매질에서 *왜* 느려지는가? 굴절률 $n(\omega)$ 는 어디서 오는가? 로런츠 진동자라는 단 하나의 고전 모형(용수철에 묶인 전자)에서 어떻게 $\varepsilon(\omega)$ 전체가 나오는가? 정상 분산($dn/d\omega>0$, 무지개)과 이상 분산($dn/d\omega<0$, 흡수선 근처)은 무엇이 다른가? 그리고 $n<1$ (위상속도 $>c$)은 상대성을 위반하는가?

마지막 질문이 함정이다 — 답을 미리 말하면 위반하지 않는다(신호는 군속도·전선 속도로 가며 항상 $\le c$). 이 문서는 빛이 느려지는 기전을 *미시적으로* 유도한다.

---

## 🌍 어디서 나타나나

- **프리즘·무지개**: 유리·물의 $n$ 이 파란빛에서 크고 빨간빛에서 작아($dn/d\omega>0$) 색이 갈라진다. 정상 분산의 일상.
- **광섬유 분산**: 펄스의 서로 다른 주파수 성분이 다른 속도로 가 신호가 퍼진다 — 통신 대역폭의 근본 한계.
- **렌즈 색수차**: 카메라·망원경에서 색마다 초점이 달라지는 결함. 아크로마트 렌즈로 보정.
- **신기루**: 공기 밀도(→$n$) 기울기가 빛을 휘게 한다.
- **X선의 $n<1$**: X선 영역에서 물질의 굴절률이 1보다 살짝 작다 — 전반사 거울(망원경) 원리.
- **음의 굴절률 메타물질**: $\varepsilon<0,\mu<0$ 을 인공 구조로 만들어 빛을 거꾸로 꺾는다.

---

## 🔍 직관의 함정

**함정 1 — "빛이 매질 원자에 흡수됐다 재방출되며 느려진다."** 흔한 오해. 흡수·재방출은 *비간섭적* 이고 무작위 방향이라 직진 빔을 만들지 못한다. 진짜 메커니즘은 *간섭*: 입사파 + 모든 전자가 *전방으로 재방출한 산란파* 가 코히어런트하게 더해져 위상이 밀린 합성파가 된다(에월드–오신 정리).

**함정 2 — "굴절률은 물질의 고정된 성질이다."** $n=n(\omega)$ 다. "유리의 굴절률 1.5" 는 특정 가시광 주파수에서의 값일 뿐. 주파수가 바뀌면 값이 바뀐다.

**함정 3 — "$n<1$ 이면 빛이 $c$ 보다 빠르다 = 상대성 위반."** 위상속도 $v_p=c/n$ 은 $c$ 를 넘을 수 있지만, *정보* 는 군속도/전선속도로 가며 항상 $\le c$. 위상속도는 정보를 나르지 않는다(→ Ch6-04 인과율에서 엄밀화).

**함정 4 — "분산은 흡수와 별개다."** 정반대. 로런츠 모형에서 $\varepsilon$ 의 실부(분산)와 허부(흡수)는 *같은 진동자의 같은 분모* 에서 나온다. 인과율이 둘을 영구히 묶는다(→ Ch6-04 크라머스–크로니히). 흡수가 없으면 분산도 없다.

---

## ⚙️ 제1원리 유도

**로런츠 진동자 모형**: 매질 속 전자를 핵에 용수철로 묶인 감쇠 진동자로 본다. 단순하지만 분산의 전 구조를 정확히 낳는다.

**1단계 — 운동방정식 (□)**
질량 $m$, 전하 $-e$ 의 전자. 복원력(고유진동수 $\omega_0$), 감쇠($\gamma$), 진동 구동장 $\mathbf E=\mathbf E_0e^{-i\omega t}$:
$$m\ddot{\mathbf x}+m\gamma\dot{\mathbf x}+m\omega_0^2\mathbf x=-e\mathbf E_0e^{-i\omega t}$$
$\square$

**2단계 — 정상 응답 (□)**
정상해 $\mathbf x=\mathbf x_0e^{-i\omega t}$ 를 대입:
$$(-\omega^2-i\gamma\omega+\omega_0^2)\,\mathbf x_0=-\frac{e}{m}\mathbf E_0
\;\Rightarrow\;\mathbf x_0=\frac{-e/m}{\omega_0^2-\omega^2-i\gamma\omega}\mathbf E_0$$
$\square$

**3단계 — 쌍극자 모멘트와 분극 (□)**
한 전자의 쌍극자 $\mathbf p=-e\mathbf x_0$. 수밀도 $N$ 의 분극:
$$\mathbf P=N\mathbf p=\frac{Ne^2/m}{\omega_0^2-\omega^2-i\gamma\omega}\mathbf E$$
$\square$

**4단계 — 유전율 $\varepsilon(\omega)$ (□)**
$\mathbf P=\varepsilon_0\chi_e\mathbf E$ 와 $\varepsilon_r=1+\chi_e$ 에서:
$$\boxed{\;\varepsilon_r(\omega)=1+\frac{\omega_p^2}{\omega_0^2-\omega^2-i\gamma\omega},\qquad \omega_p^2\equiv\frac{Ne^2}{\varepsilon_0 m}\;}$$
$\omega_p$ = 플라스마 진동수(→ Ch6-05). 여러 공명이 있으면 $\sum_j$ 로 합(진동자 강도 $f_j$). 이것이 분산의 *완전한* 식이다. $\square$

**5단계 — 실부·허부 분리 (□)**
분모를 실수화($\times$ 복소켤레):
$$\varepsilon_r'(\omega)=1+\frac{\omega_p^2(\omega_0^2-\omega^2)}{(\omega_0^2-\omega^2)^2+\gamma^2\omega^2},\quad
\varepsilon_r''(\omega)=\frac{\omega_p^2\,\gamma\omega}{(\omega_0^2-\omega^2)^2+\gamma^2\omega^2}$$
- $\varepsilon_r'$ (실부) → 분산(굴절률).
- $\varepsilon_r''$ (허부) → 흡수(공명 $\omega\approx\omega_0$ 에서 최대, 로런츠 선형).

$\square$

**6단계 — 굴절률과 군속도 (□)**
파동방정식에서 매질 속 분산관계 $k=\frac{\omega}{c}\sqrt{\varepsilon_r\mu_r}$, 따라서:
$$\boxed{\;n(\omega)=\sqrt{\varepsilon_r(\omega)\mu_r}\;}\quad(\text{비자성 } \mu_r\approx1)$$
복소 굴절률 $\tilde n=n+i\kappa$: $n$ 은 위상(굴절), $\kappa$ 는 흡수(파의 진폭이 $e^{-\kappa\omega z/c}$ 로 감쇠, 비어–람베르트). 위상속도 $v_p=c/n$, 군속도 $v_g=d\omega/dk=c/(n+\omega\,dn/d\omega)$. $\square$

**7단계 — 정상 vs 이상 분산 (□)**
- **공명에서 멀리($\omega\ll\omega_0$ 또는 $\omega\gg\omega_0$)**: $dn/d\omega>0$ — **정상 분산**. 파란빛이 더 꺾임. 무지개·프리즘.
- **공명 근처($\omega\approx\omega_0$)**: $\varepsilon_r'$ 가 가파르게 떨어져 $dn/d\omega<0$ — **이상 분산**. 동시에 $\varepsilon_r''$(흡수)가 최대. 이상 분산은 *항상 흡수 영역에 있다*. $\square$

---

## 🧪 실험·관측 증거

- **코시·셀마이어 공식**: 유리의 측정된 $n(\lambda)$ 가 로런츠 모형의 저주파 전개 $n^2=1+\sum_j\frac{B_j\lambda^2}{\lambda^2-C_j}$ (셀마이어)와 정확히 일치.
- **나트륨 D선 흡수**: 나트륨 증기가 589 nm 에서 강한 흡수 + 그 근처 이상 분산. 우드의 고전 실험(1904).
- **비어–람베르트 법칙**: 투과율 $I=I_0e^{-\alpha z}$, $\alpha=2\kappa\omega/c$ — $\varepsilon_r''$ 측정.
- **프리즘 분광기**: 색의 분리각이 $dn/d\omega$ 를 직접 측정.
- **X선 굴절**: X선 영역 $n<1$, 전반사 임계각으로 측정.

---

## 🔬 경계

- **고전 모형의 한계**: $\omega_0$, $\gamma$, 진동자 강도 $f_j$ 는 고전적으로 계산되지 않는다 — 양자역학(에너지 준위, 전이 쌍극자, 자발 방출)이 줘야 한다. 로런츠 모형은 *형태는 맞지만 매개변수는 양자가 준다*.
- **국소장 보정**: 조밀 매질에서 클라우지우스–모소티(로런츠–로렌츠) 보정 $\frac{n^2-1}{n^2+2}=\frac{N\alpha}{3}$ 가 필요.
- **비선형**: 강한 빛(레이저)에서 $n=n_0+n_2 I$ (커 효과) — 선형 분산 붕괴, 자기집속·솔리톤.
- **공간 분산**: $\varepsilon(\omega,\mathbf k)$ — 파장이 원자간격에 근접하면 $\mathbf k$ 의존.
- **인과율 구속**: $\varepsilon'$ 와 $\varepsilon''$ 는 독립적으로 만들 수 없다 — 크라머스–크로니히(→ Ch6-04).

---

## 🧬 횡단 원리

- **공명 응답(→ L1 oscillations-waves)**: 로런츠 진동자는 감쇠 강제진동의 정확한 복제. 분산의 모든 정성적 특징(공명 피크, 위상 밀림, 이상 분산)이 단순 진자와 동일.
- **선형 응답·감수율**: $\chi_e(\omega)$ 는 그린 함수/응답 함수. 모든 선형 응답(전도도, 자화율, 역학 임피던스)과 같은 수학.
- **인과율(→ Ch6-04, L0)**: 응답이 원인보다 앞설 수 없다는 요구가 $\varepsilon(\omega)$ 의 해석적 구조를 규정.
- **위상 vs 정보(→ L4 relativity)**: 위상속도가 $c$ 를 넘어도 무방한 이유는 정보가 전선속도로 가기 때문 — 상대론적 인과율과 정합.

---

## 🪜 창발

- **양자 광학(→ L3)**: 진동자 강도·선폭은 양자전기역학의 자발 방출률(아인슈타인 A 계수)에서 나온다. 로런츠 모형은 QED 의 고전 극한.
- **분극자(polariton)(→ L3)**: 빛과 매질 들뜸(포논·엑시톤)의 결합이 새로운 준입자를 만든다 — 빛이 매질에서 *느려지는* 것의 양자 다체 버전.
- **메타물질·변환광학(→ L1/L6)**: $\varepsilon(\omega),\mu(\omega)$ 를 인공 설계해 음의 굴절률·투명망토. 분산의 공학적 일반화.
- **느린 빛·EIT**: 전자기 유도 투명성으로 군속도를 m/s 까지 줄임 — 양자 결맞음의 응용.

---

## 📐 예측·반증

1. **셀마이어 적합**: 측정 $n(\lambda)$ 가 로런츠/셀마이어 형태로 맞아야 한다. **반증**: 맞지 않으면 추가 공명·비선형·공간분산 의심.
2. **이상 분산 = 흡수**: $dn/d\omega<0$ 인 모든 영역은 $\varepsilon''>0$ (흡수)가 동반돼야 한다. 분리되면 모형 실패.
3. **합 규칙**: $\int_0^\infty\omega\,\varepsilon''(\omega)\,d\omega=\frac{\pi}{2}\omega_p^2$ (f-합 규칙) — 모든 진동자 강도의 합이 전자 밀도로 고정.

### 실험 1: 로런츠 진동자 — $\varepsilon(\omega)$ 와 굴절률 $n(\omega)$

```python
import numpy as np
import matplotlib.pyplot as plt

# 단일 공명 로런츠 모형
w0 = 1.0          # 고유진동수 (규격화)
wp = 0.4          # 플라스마 진동수
gamma = 0.05      # 감쇠
w = np.linspace(0.3, 1.8, 2000)

eps = 1 + wp**2 / (w0**2 - w**2 - 1j*gamma*w)   # 복소 유전율
n_complex = np.sqrt(eps)                          # 복소 굴절률
n = n_complex.real     # 굴절률 (분산)
kappa = n_complex.imag # 소쇠계수 (흡수)

fig, ax = plt.subplots(1, 2, figsize=(12, 4.5))
ax[0].plot(w, eps.real, 'b', label=r"$\varepsilon'$ (분산)")
ax[0].plot(w, eps.imag, 'r', label=r"$\varepsilon''$ (흡수)")
ax[0].axvline(w0, color='k', ls='--', alpha=0.5)
ax[0].set_xlabel(r'$\omega/\omega_0$'); ax[0].set_title('복소 유전율')
ax[0].legend(); ax[0].grid(alpha=0.3); ax[0].axhline(0, color='gray', lw=0.5)

ax[1].plot(w, n, 'b', label='n (굴절률)')
ax[1].plot(w, kappa, 'r', label=r'$\kappa$ (흡수)')
ax[1].axvline(w0, color='k', ls='--', alpha=0.5, label='공명')
# 이상 분산 영역 표시 (dn/dw < 0)
dn = np.gradient(n, w)
ax[1].fill_between(w, 0, n.max(), where=(dn<0), alpha=0.15, color='orange',
                   label='이상 분산 (dn/d$\\omega$<0)')
ax[1].set_xlabel(r'$\omega/\omega_0$'); ax[1].set_title('굴절률 $n(\\omega)$')
ax[1].legend(fontsize=8); ax[1].grid(alpha=0.3)
plt.tight_layout(); plt.show()

print("공명 부근에서 이상 분산(주황)이 흡수 피크(빨강)와 겹침을 확인")
```

이 실험이 핵심 메시지를 시각화한다: 이상 분산($dn/d\omega<0$)이 *정확히* 흡수 피크($\varepsilon''$ 최대)와 겹친다. 분산과 흡수는 같은 진동자의 두 얼굴이다 — 다음 문서의 크라머스–크로니히를 예고한다.

### 실험 2: 펄스의 분산 퍼짐 (군속도 vs 위상속도)

```python
import numpy as np
import matplotlib.pyplot as plt

# 분산 매질에서 가우시안 펄스 전파: 서로 다른 주파수가 다른 속도로 감
# k(w) = (w/c) n(w), 정상 분산이면 펄스가 퍼진다
c = 1.0
def n_of_w(w, w0=3.0, wp=0.5, gamma=0.02):
    eps = 1 + wp**2/(w0**2 - w**2 - 1j*gamma*w)
    return np.sqrt(eps).real

# 초기 가우시안 펄스 (반송 주파수 wc)
wc = 1.0; sigma_t = 5.0
t = np.linspace(-50, 150, 4096)
E0 = np.exp(-(t**2)/(2*sigma_t**2)) * np.cos(wc*t)

# 주파수 영역에서 전파 (거리 L)
W = np.fft.fftfreq(len(t), d=t[1]-t[0]) * 2*np.pi
Ew = np.fft.fft(E0)

fig, ax = plt.subplots(figsize=(9, 4.5))
ax.plot(t, E0, 'k', alpha=0.4, label='L=0 (초기)')
for L, col in [(40, 'b'), (80, 'r')]:
    k = (np.abs(W)/c) * n_of_w(np.abs(W)+1e-9)
    phase = np.exp(1j * k * L * np.sign(W))   # 전방 전파
    EL = np.fft.ifft(Ew * phase).real
    ax.plot(t, EL, col, label=f'L={L}')
ax.set_xlabel('시간'); ax.set_ylabel('E'); ax.legend()
ax.set_title('분산 매질: 펄스가 전파하며 퍼진다 (군속도 효과)')
ax.grid(alpha=0.3); plt.tight_layout(); plt.show()
```

분산 매질을 지나며 펄스가 *퍼지고* 봉우리가 군속도로 이동한다. 위상속도($c/n$)가 아니라 군속도가 에너지/정보를 나른다 — 광섬유 통신의 대역폭 한계가 여기서 온다.

---

## 🤔 다음 질문

로런츠 모형에서 $\varepsilon'$(분산)와 $\varepsilon''$(흡수)가 같은 분모에서 나왔다 — 우연이 아니다. 두 실험에서 이상 분산이 흡수 피크와 정확히 겹치는 것을 봤다. 이것은 더 깊은 원리의 그림자다: **인과율** — 응답이 원인보다 앞설 수 없다 — 이 $\varepsilon(\omega)$ 의 실부와 허부를 *영구히 묶는다*. 어느 한쪽만 임의로 만들 수 없다. 다음 문서에서 크라머스–크로니히 관계를 인과율 → 해석성 → 힐베르트 변환으로 *유도* 하고, "측정 가능한 인과율 위반은 없다" 는 명제를 본다.

---

🧩 **Principle** — 로런츠 진동자(용수철에 묶인 감쇠 전자) 운동방정식 한 줄에서 $\varepsilon_r(\omega)=1+\omega_p^2/(\omega_0^2-\omega^2-i\gamma\omega)$ 가 통째로 나온다. 실부=분산($n=\sqrt{\varepsilon_r\mu_r}$), 허부=흡수. 빛이 느려지는 것은 전방 산란파의 간섭.

🔬 **Boundary** — $\omega_0,\gamma,f_j$ 는 양자가 줘야 하는 입력. 강한 빛에서 비선형(커 효과), 조밀 매질에서 국소장 보정, 짧은 파장에서 공간 분산. $n<1$ 은 상대성 위반 아님(위상속도≠정보속도).

🪜 **Emergence** — 진동자 강도·선폭은 QED 자발 방출(→ L3)에서, 빛-매질 결합은 분극자(→ L3)에서, 분산 공학은 메타물질·느린 빛(→ L1/L6)에서 창발.

---

## 📝 연습문제

<details>
<summary><b>[기초] 투명 영역의 정상 분산</b></summary>

<br/>

가시광이 모든 전자 공명($\omega_0$, 자외선)보다 훨씬 낮을 때($\omega\ll\omega_0$, 감쇠 무시), 굴절률이 주파수에 따라 *증가* 함($dn/d\omega>0$, 정상 분산)을 보여라.

**해설:**
$\omega\ll\omega_0$, $\gamma\to0$ 에서:
$$\varepsilon_r=1+\frac{\omega_p^2}{\omega_0^2-\omega^2}\approx1+\frac{\omega_p^2}{\omega_0^2}\left(1+\frac{\omega^2}{\omega_0^2}+\cdots\right)$$
$\omega^2$ 항의 계수가 양수이므로 $\varepsilon_r$ 이 $\omega$ 증가에 따라 *증가*. 따라서 $n=\sqrt{\varepsilon_r}$ 도 증가, $dn/d\omega>0$. **정상 분산.** 결과: 파란빛($\omega$ 큼)의 $n$ 이 빨간빛보다 크다 → 프리즘에서 파란빛이 더 꺾임 → 무지개 색 순서. 유리가 투명한 가시광 영역은 자외선 공명의 *꼬리* 에 있어 항상 정상 분산.

</details>

<details>
<summary><b>[심화] 흡수계수와 침투 깊이</b></summary>

<br/>

복소 굴절률 $\tilde n=n+i\kappa$ 일 때 매질 속 평면파가 $E\propto e^{i(\tilde n\omega z/c-\omega t)}$ 로 전파한다. (a) 세기 $I=|E|^2$ 의 감쇠 법칙(비어–람베르트)을 유도하고, (b) 침투 깊이 $\delta$ ($I$ 가 $1/e$ 로 줄어드는 거리)를 구하라.

**해설:**
(a) $E\propto e^{i(n+i\kappa)\omega z/c}e^{-i\omega t}=e^{in\omega z/c}\,e^{-\kappa\omega z/c}\,e^{-i\omega t}$. 진폭이 $e^{-\kappa\omega z/c}$. 세기:
$$I=|E|^2\propto e^{-2\kappa\omega z/c}=I_0e^{-\alpha z},\quad \boxed{\alpha=\frac{2\kappa\omega}{c}}$$
이것이 **비어–람베르트 법칙**, $\alpha$ = 흡수계수.

(b) 침투 깊이 $\delta=1/\alpha=\frac{c}{2\kappa\omega}$. 공명 근처에서 $\kappa$ 가 크면 $\delta$ 가 작다(불투명). 투명 영역($\kappa\approx0$)에서 $\delta\to\infty$. 금속의 경우 $\kappa$ 가 커서 $\delta\sim$ 수십 nm(표피 깊이)— 빛이 반사되는 이유.

</details>

<details>
<summary><b>[논문 비평] "빛은 매질 원자에 흡수·재방출되며 느려진다"</b></summary>

<br/>

대중 과학·일부 교재의 설명: "빛이 유리를 지날 때 원자가 광자를 흡수했다가 다시 방출하는데, 이 흡수-재방출 지연 때문에 빛이 느려진다." 이 설명의 결함을 지적하고 올바른 메커니즘을 서술하라.

**해설:**
**여러 결함이 있다.** (1) **방향 문제**: 진짜 흡수-재방출(공명 산란)은 *모든 방향* 으로 무작위 재방출한다. 그러면 빔이 사방으로 흩어져 직진 투과빔이 안 생긴다. 유리를 통과한 빛이 *직진* 한다는 사실과 모순. (2) **결맞음 문제**: 흡수-재방출은 위상 정보를 잃는다(비간섭). 그러나 굴절은 명백히 결맞은(간섭하는) 현상이다. (3) **속도 문제**: 가시광은 보통 전자 공명에서 멀리 떨어져 있어 *실제 흡수가 거의 없다*(투명!). 실제 흡수가 없는데 어떻게 흡수 지연으로 느려지나?

**올바른 메커니즘 (에월드–오신 / 파인만 Vol.I Ch.31):** 입사 전기장이 매질의 *모든* 전자를 강제 진동시킨다(흡수 아님 — 강제 진동). 진동하는 각 전자는 미소한 산란파를 *전방으로* 방출한다(쌍극자 복사). 입사파 + 이 모든 전방 산란파가 *코히어런트하게* 중첩되면, 합성파의 위상이 입사파보다 *밀려* 있다. 이 누적 위상 밀림이 거시적으로 "위상속도 $c/n$" 로 보인다. 핵심은 *간섭* 이지 흡수-재방출이 아니다. 산란파들이 후방으로도 가지만 서로 상쇄되고(투명 매질), 전방에서만 코히어런트하게 살아남는다.

**교훈**: "광자가 흡수됐다 나온다" 는 직관은 입자 그림의 과도한 적용이다. 굴절은 본질적으로 *파동의 간섭* 현상이며, 로런츠 모형의 강제진동 + 전방 간섭이 정량적으로 $n(\omega)$ 를 준다. (양자적으로는 전방 결맞은 라일리 산란의 합으로 동일하게 기술됨, → L3.)

</details>

---
<div align="center">

[◀ 이전](./02-magnetic-materials.md) · [📚 README](../README.md) · [다음 ▶](./04-absorption-causality.md)

</div>
