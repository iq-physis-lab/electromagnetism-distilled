# 흡수와 인과율 — 크라머스–크로니히, 미래는 과거를 앞설 수 없다

*분산과 흡수는 독립적으로 선택할 수 없다. 하나를 알면 다른 하나가 *전부* 결정된다. 그 사슬을 묶는 것은 물질의 디테일이 아니라 단 하나의 원리 — **인과율**.*

---

## 🎯 핵심 질문

앞 문서에서 로런츠 진동자의 $\varepsilon'$(분산)와 $\varepsilon''$(흡수)가 같은 분모에서 나왔다. 이것이 그 모형만의 우연일까? 아니다. *어떤* 매질에서든, 어떤 미시 구조든 상관없이, 인과율 하나가 둘을 영구히 묶는다.

> **핵심 질문:** "응답은 원인보다 앞설 수 없다" 는 인과율이 어떻게 $\varepsilon(\omega)$ 를 구속하는가? 인과율 → 시간영역 함수의 형태 → 주파수영역 해석성 → 힐베르트 변환이라는 사슬은 어떻게 닫히는가? 그 결과인 크라머스–크로니히 관계는 무엇을 *예언* 하는가 — 왜 "흡수가 0 인 곳에서도 분산은 0 일 수 없는가", 왜 "메타물질을 임의로 설계할 수 없는가"?

이 문서의 메시지는 README 의 표어 그대로다: **"측정 불가능한 위반은 없다."** 인과율은 측정 가능한 함수($\varepsilon'$)와 또 다른 측정 가능한 함수($\varepsilon''$) 사이의 *검증 가능한* 제약을 낳는다.

---

## 🌍 어디서 나타나나

- **광학 상수 측정**: 흡수 스펙트럼 $\varepsilon''(\omega)$ 만 전 주파수에서 측정하면, 크라머스–크로니히로 굴절률 $\varepsilon'(\omega)$ 전체를 *계산* 할 수 있다 — 반사율 분광에서 표준 기법.
- **회로 임피던스**: 저항(흡수)과 리액턴스(분산)도 같은 KK 관계로 묶인다 — 모든 인과적 선형 시스템에 적용.
- **중력파·LIGO**: 검출기 응답 함수의 인과성 검증.
- **재료 데이터 검증**: 측정된 $\varepsilon(\omega)$ 가 KK 를 만족하는지로 데이터 신뢰성을 점검.
- **느린 빛·메타물질 설계 한계**: 원하는 $n(\omega)$ 를 임의로 만들 수 없음을 KK 가 규정 — 투명망토 대역폭의 근본 한계.

---

## 🔍 직관의 함정

**함정 1 — "분산과 흡수는 별개 성질이라 따로 조절할 수 있다."** 불가능. KK 관계가 둘을 묶는다. 한 주파수의 $\varepsilon'$ 는 *모든* 주파수의 $\varepsilon''$ 의 가중 적분이다. 흡수 스펙트럼을 바꾸면 굴절률 전체가 바뀐다.

**함정 2 — "투명한 물질(흡수=0)은 분산도 없다."** 정반대. 한 영역에서 $\varepsilon''=0$ 이어도 $\varepsilon'(\omega)$ 는 *다른* 영역의 흡수가 결정한다. 유리가 가시광에서 투명하지만 분산(무지개)이 있는 이유 — 자외선 흡수가 가시광 굴절률을 결정.

**함정 3 — "KK 는 로런츠 모형의 결과다."** 아니다. KK 는 *모형 독립* 이다. 인과율 + 선형성 + 적절한 고주파 거동만 가정한다. 어떤 미시 물리든 만족해야 한다 — 그래서 강력하다.

**함정 4 — "인과율은 상대론(빛보다 빠른 신호 금지)에서만 나온다."** 여기서 쓰는 인과율은 더 기본적이다: *응답은 자극보다 시간상 앞설 수 없다*($t<0$ 에서 응답=0). 상대론적 인과율의 비상대론적 사촌.

---

## ⚙️ 제1원리 유도

**1단계 — 시간영역 응답과 인과율 (□)**
선형 매질에서 분극은 과거 전기장의 누적 반응(선형 응답):
$$P(t)=\varepsilon_0\int_{-\infty}^{\infty}\chi(t-t')\,E(t')\,dt'$$
**인과율 요구**: 시각 $t$ 의 응답은 미래 장에 의존할 수 없다 → $\chi(\tau)=0$ for $\tau<0$. 적분 상한이 $t$ 로 잘린다. 이 한 조건이 모든 것을 낳는다. $\square$

**2단계 — 주파수영역과 해석성 (□)**
푸리에 변환 $\chi(\omega)=\int_0^\infty\chi(\tau)e^{i\omega\tau}d\tau$ (인과율 때문에 하한이 0). 복소 $\omega=\omega_r+i\omega_i$ 로 확장하면 피적분에 $e^{-\omega_i\tau}$ 가 붙고, $\tau>0$ 이므로 $\omega_i>0$ (상반평면)에서 *수렴* 한다.
$$\boxed{\;\chi(\omega)\text{ 는 상반 복소평면에서 해석적(analytic)}\;}$$
인과율 = 해석성. 이것이 다리다. $\square$

**3단계 — 코시 정리 (□)**
$\chi(\omega)$ 가 상반평면에서 극이 없으므로, 실축 위 점 $\omega_0$ 에서 코시 적분공식을 쓴다(상반평면 반원 윤곽, $|\chi|\to0$ at $\infty$ 가정):
$$\chi(\omega_0)=\frac{1}{2\pi i}\oint\frac{\chi(\omega)}{\omega-\omega_0}\,d\omega$$
실축 위 극 $\omega=\omega_0$ 를 반원으로 우회하면 주값(principal value)과 반잔류가 나온다. $\square$

**4단계 — 힐베르트 변환 (□)**
실축 적분을 정리하면:
$$\chi(\omega_0)=\frac{1}{\pi i}\,\mathcal P\!\int_{-\infty}^{\infty}\frac{\chi(\omega)}{\omega-\omega_0}\,d\omega$$
$\frac1i=-i$ 를 분리하고 실·허부로 나누면 ($\chi=\chi'+i\chi''$):
$$\boxed{\;\chi'(\omega_0)=\frac{1}{\pi}\mathcal P\!\int_{-\infty}^{\infty}\frac{\chi''(\omega)}{\omega-\omega_0}\,d\omega,\qquad
\chi''(\omega_0)=-\frac{1}{\pi}\mathcal P\!\int_{-\infty}^{\infty}\frac{\chi'(\omega)}{\omega-\omega_0}\,d\omega\;}$$
실부와 허부가 서로의 **힐베르트 변환** 이다. 하나가 다른 하나를 *완전히* 결정한다. $\square$

**5단계 — 물리적 형태 (□)**
$\chi(\tau)$ 가 실수이므로 $\chi(-\omega)=\chi^*(\omega)$ ($\chi'$ 우함수, $\chi''$ 기함수). 이를 써서 양의 주파수 적분으로 정리:
$$\varepsilon_r'(\omega_0)=1+\frac{2}{\pi}\mathcal P\!\int_0^\infty\frac{\omega\,\varepsilon_r''(\omega)}{\omega^2-\omega_0^2}\,d\omega$$
$$\varepsilon_r''(\omega_0)=-\frac{2\omega_0}{\pi}\mathcal P\!\int_0^\infty\frac{\varepsilon_r'(\omega)-1}{\omega^2-\omega_0^2}\,d\omega$$
이것이 **크라머스–크로니히 관계**. 흡수 스펙트럼($\varepsilon''$) 전체를 알면 굴절률($\varepsilon'$) 전체가 *계산* 된다. $\square$

**6단계 — 정적 극한과 합 규칙 (□)**
$\omega_0=0$ 에서 정적 유전율:
$$\varepsilon_r'(0)-1=\frac{2}{\pi}\int_0^\infty\frac{\varepsilon_r''(\omega)}{\omega}\,d\omega$$
**정적 분극 = 모든 흡수의 가중합.** 흡수가 어디에도 없으면 $\varepsilon_r(0)=1$ (진공). 즉 *분극이 있으려면 어딘가에 흡수가 있어야 한다*. 또 고주파 거동에서 f-합 규칙 $\int_0^\infty\omega\varepsilon''d\omega=\frac\pi2\omega_p^2$. $\square$

---

## 🧪 실험·관측 증거

- **반사율 분광 → 굴절률**: 고체의 반사율 $R(\omega)$ 를 전 대역에서 측정하고 KK 로 위상을 복원해 $n(\omega),\kappa(\omega)$ 를 얻는 것이 응집물질 광학의 표준. 직접 측정한 $n$ 과 일치.
- **로런츠 모형이 KK 만족**: $\varepsilon_r=1+\omega_p^2/(\omega_0^2-\omega^2-i\gamma\omega)$ 의 실·허부가 정확히 KK 를 만족(아래 실험에서 수치 확인).
- **데이터 신뢰성 검증**: 측정 $\varepsilon(\omega)$ 가 KK 를 위반하면 측정 오류로 간주 — 산업 표준 검증.
- **광 펄스 인과성**: 손머펠트–브릴루앙 — 매질에서 신호 *전선(front)* 은 항상 $c$ 로 도착(군속도가 $c$ 를 넘어도). 상대론적 인과율과 정합.

---

## 🔬 경계

- **고주파 수렴 가정**: KK 유도는 $\chi(\omega)\to0$ (충분히 빨리) as $|\omega|\to\infty$ 를 가정. 도체처럼 DC 전도가 있으면 $\omega=0$ 에 극이 생겨 *수정된* KK(빼기 처리)가 필요.
- **선형성 한계**: KK 는 선형 응답에만. 강한 빛(비선형 광학)에서는 다른 인과성 관계(비선형 감수율)가 필요.
- **공간 분산**: $\varepsilon(\omega,\mathbf k)$ 에서는 $\mathbf k$ 방향으로도 추가 구조.
- **양자장에서의 인과성**: 미시 인과율(공간꼴 분리 연산자 교환자=0)은 더 깊은 원리이며 KK 의 양자장 버전(분산관계, 산란진폭 해석성)을 낳는다(→ L3).
- **유한 측정 대역**: 실제로는 무한 적분이 불가능 — 측정 안 한 고/저주파 영역의 외삽이 오차원.

---

## 🧬 횡단 원리

- **측정 가능성(→ L0 measurement)**: KK 는 README 표어 "측정 불가능한 위반은 없다" 의 정량적 화신. 인과율 위반은 $\varepsilon'$ 와 $\varepsilon''$ 의 *측정 가능한* 불일치로 나타나므로 검증 가능.
- **인과율(→ L4 relativity)**: 여기 쓴 비상대론적 인과율(응답≥자극)은 상대론적 인과율(신호≤$c$)의 그림자. 둘 다 "미래는 과거를 못 바꾼다".
- **해석성 ↔ 인과성**: "인과적 시간영역 = 상반평면 해석적 주파수영역" 은 신호처리·제어이론·산란이론 전반의 보편 사전. 그린 함수의 해석 구조.
- **합 규칙·보존**: f-합 규칙은 전자 수(전하 보존, → L0)를 흡수 스펙트럼으로 고정 — 적분 불변량.

---

## 🪜 창발

- **분산관계(→ L3 QFT)**: 입자물리의 산란진폭 해석성·분산관계는 KK 의 직접 후예. 광학 정리, 만델스탐 표현이 같은 수학.
- **인과율과 단일성(→ L3)**: 양자장에서 인과율(미시) + 단일성(확률 보존)이 산란진폭의 해석 구조를 규정 — S-행렬 이론.
- **요동–소산 정리(→ L3 통계장론)**: $\varepsilon''$(소산/흡수)가 열요동과 묶이는 FDT 는 KK 의 통계역학 짝.
- **메타물질 한계(→ L1/L6)**: KK 가 "임의의 $n(\omega)$ 불가" 를 규정 — 광대역 음굴절·완전 흡수체 설계의 근본 한계(보드–파노 한계).

---

## 📐 예측·반증

1. **KK 자기일관성**: 측정된 $\varepsilon''(\omega)$ 에 KK 적용 → 예측한 $\varepsilon'(\omega)$ 가 *독립 측정한* $\varepsilon'$ 와 일치해야 한다. **반증**: 불일치하면 측정 오류 또는 비선형/비인과 효과.
2. **정적 합 규칙**: $\varepsilon_r(0)-1=\frac2\pi\int_0^\infty\frac{\varepsilon''}{\omega}d\omega$ — 좌변(저주파 측정)과 우변(흡수 적분)이 같아야.
3. **흡수 없으면 분극 없음**: 전 대역에서 $\varepsilon''=0$ 인 매질은 $\varepsilon_r=1$ (진공)뿐. 굴절하는 투명 매질은 반드시 어딘가에 흡수선이 있다 — 검증 가능.

### 실험 1: 로런츠 모형의 KK 관계 수치 검증

```python
import numpy as np
import matplotlib.pyplot as plt

# 로런츠 모형의 eps''(흡수)에서 KK로 eps'(분산)를 복원,
# 직접 계산한 eps'와 비교
w0, wp, gamma = 1.0, 0.5, 0.08
w = np.linspace(0.01, 5.0, 4000)
dw = w[1]-w[0]

eps = 1 + wp**2/(w0**2 - w**2 - 1j*gamma*w)
eps_re_exact = eps.real
eps_im = eps.imag   # 흡수 (입력)

# KK: eps'(w0) - 1 = (2/pi) P∫ w*eps''(w)/(w^2-w0^2) dw
def kk_real(w_arr, eps_im_arr):
    out = np.empty_like(w_arr)
    for i, w0i in enumerate(w_arr):
        denom = w_arr**2 - w0i**2
        integrand = w_arr * eps_im_arr / denom
        integrand[i] = 0.0           # 주값: 특이점 제외
        out[i] = 1 + (2/np.pi) * np.trapz(integrand, w_arr)
    return out

eps_re_kk = kk_real(w, eps_im)

plt.figure(figsize=(8,5))
plt.plot(w, eps_re_exact, 'b', lw=2.5, label="$\\varepsilon'$ 직접 계산")
plt.plot(w, eps_re_kk, 'r--', lw=1.5, label="$\\varepsilon'$ KK 복원 (흡수로부터)")
plt.plot(w, eps_im, 'g', alpha=0.5, label="$\\varepsilon''$ (입력=흡수)")
plt.axhline(1, color='gray', lw=0.5)
plt.xlabel(r'$\omega/\omega_0$'); plt.ylabel('유전율')
plt.title('크라머스–크로니히: 흡수만으로 분산을 복원')
plt.legend(); plt.grid(alpha=0.3); plt.tight_layout(); plt.show()

err = np.max(np.abs(eps_re_exact - eps_re_kk)[100:-100])
print(f"KK 복원 최대 오차(경계 제외): {err:.4f}  (이산화·유한대역 한계)")
```

이 실험이 KK 의 핵심을 증명한다: **흡수 스펙트럼 $\varepsilon''$ 만 입력했는데 분산 $\varepsilon'$ 전체가 복원된다.** 둘은 독립이 아니다. (경계 오차는 유한 적분 대역·이산화 때문 — 대역을 넓히면 줄어든다.)

### 실험 2: 인과율 → 해석성 직접 시연 (힐베르트 변환)

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import hilbert

# 인과적 시간영역 응답 chi(t) = exp(-t/tau) sin(w0 t), t>0; =0, t<0
# 이것의 FT 실/허부가 서로 힐베르트 변환 쌍임을 확인
t = np.linspace(0, 50, 8192)
tau, w0 = 5.0, 1.5
chi_t = np.where(t >= 0, np.exp(-t/tau)*np.sin(w0*t), 0.0)

# 주파수영역
chi_w = np.fft.fft(chi_t)
freq = np.fft.fftfreq(len(t), d=t[1]-t[0]) * 2*np.pi
idx = np.argsort(freq); freq = freq[idx]; chi_w = chi_w[idx]

re = chi_w.real
im = chi_w.imag
# 힐베르트 변환으로 실부에서 허부 예측 (이산 근사)
im_from_re = -np.imag(hilbert(re))

plt.figure(figsize=(8,5))
plt.plot(freq, re, 'b', label="Re $\\chi(\\omega)$ (분산형)")
plt.plot(freq, im, 'r', label="Im $\\chi(\\omega)$ (흡수형)")
plt.plot(freq, im_from_re, 'k--', alpha=0.7, label="Im (힐베르트 변환 예측)")
plt.xlim(-6, 6); plt.xlabel(r'$\omega$'); plt.ylabel(r'$\chi(\omega)$')
plt.title('인과적 응답: 실부와 허부가 힐베르트 변환 쌍')
plt.legend(); plt.grid(alpha=0.3); plt.tight_layout(); plt.show()
```

인과적 시간영역 응답($t<0$ 에서 0)의 푸리에 변환은 자동으로 실·허부가 힐베르트 변환 쌍이 된다. *인과율이 곧 해석성이고, 해석성이 곧 KK* 라는 사슬을 시간영역에서 직접 본다.

---

## 🤔 다음 질문

인과율이 매질의 응답을 *근본적으로* 구속함을 봤다 — 분산·흡수는 한 동전의 양면이고, 어느 한쪽도 임의로 만들 수 없다. 이제 매질이 빛에게 할 수 있는 가장 극적인 일로 간다: **빛을 완전히 막아 되돌려보내기.** 도파관은 기하(경계)가 차단 진동수를 만들고, 플라스마는 자유전자가 $\varepsilon(\omega)=1-\omega_p^2/\omega^2$ 를 만들어 $\omega<\omega_p$ 의 빛을 *반사* 한다. 다음 문서에서 차단 진동수를 유도하고, 단순한 차원 논증(→ L0 dimensional)만으로 플라스마 진동수의 형태를 예측한다.

---

🧩 **Principle** — 인과율(응답은 자극보다 앞설 수 없다 → $\chi(\tau<0)=0$) → $\chi(\omega)$ 의 상반평면 해석성 → 코시 정리 → 실부·허부가 서로의 힐베르트 변환(크라머스–크로니히). 흡수 스펙트럼이 굴절률 전체를 결정. "측정 불가능한 위반은 없다".

🔬 **Boundary** — 고주파 수렴(도체 DC 전도는 빼기 처리), 선형성(비선형은 별도), 유한 측정 대역의 외삽 오차. 미시 인과율의 양자장 버전은 더 깊다.

🪜 **Emergence** — 입자물리 산란진폭 분산관계·S-행렬 해석성(→ L3), 요동–소산 정리(→ L3 통계장론), 메타물질 설계의 보드–파노 한계(→ L1/L6)가 모두 KK 의 후예.

---

## 📝 연습문제

<details>
<summary><b>[기초] 인과율과 적분 하한</b></summary>

<br/>

선형 응답 $P(t)=\varepsilon_0\int\chi(t-t')E(t')dt'$ 에서, 인과율이 (a) 시간영역에서 $\chi(\tau)$ 에 어떤 조건을 주는지, (b) 그것이 주파수영역 적분의 하한을 왜 0 으로 만드는지 설명하라.

**해설:**
(a) 시각 $t$ 의 분극은 *미래* 의 장 $E(t'>t)$ 에 의존할 수 없다. 변수 $\tau=t-t'$ 로 보면 $t'>t \Leftrightarrow \tau<0$. 따라서 인과율 = $\chi(\tau)=0$ for $\tau<0$. 응답함수는 음의 시간에서 사라진다.

(b) 푸리에 변환 $\chi(\omega)=\int_{-\infty}^\infty\chi(\tau)e^{i\omega\tau}d\tau$ 에서 $\chi(\tau<0)=0$ 이므로 적분이 $\int_0^\infty$ 로 축소. 복소 $\omega=\omega_r+i\omega_i$ 로 보면 피적분에 $e^{-\omega_i\tau}$ 가 붙는데, $\tau>0$ 에서만 적분하므로 $\omega_i>0$(상반평면)에서 지수적으로 수렴 → $\chi(\omega)$ 가 상반평면에서 해석적. 이 해석성이 KK 의 수학적 뿌리다.

</details>

<details>
<summary><b>[심화] 단일 로런츠 진동자의 정적 합 규칙</b></summary>

<br/>

단일 공명 로런츠 모형 $\varepsilon_r''(\omega)=\frac{\omega_p^2\gamma\omega}{(\omega_0^2-\omega^2)^2+\gamma^2\omega^2}$ 에 대해 정적 KK 합 규칙 $\varepsilon_r(0)-1=\frac2\pi\int_0^\infty\frac{\varepsilon''}{\omega}d\omega$ 가 직접 계산한 $\varepsilon_r(0)=1+\omega_p^2/\omega_0^2$ 와 일치함을 (개략적으로) 보여라.

**해설:**
직접 계산: $\varepsilon_r(0)=1+\frac{\omega_p^2}{\omega_0^2-0-0}=1+\frac{\omega_p^2}{\omega_0^2}$.

합 규칙 적분: $\frac2\pi\int_0^\infty\frac{\varepsilon''(\omega)}{\omega}d\omega=\frac2\pi\int_0^\infty\frac{\omega_p^2\gamma}{(\omega_0^2-\omega^2)^2+\gamma^2\omega^2}d\omega$.

$u=\omega^2$ 치환 또는 잔류정리로, 약한 감쇠($\gamma\ll\omega_0$)에서 흡수는 $\omega\approx\omega_0$ 에 폭 $\sim\gamma$ 의 로런츠 봉우리로 집중된다. 봉우리 면적을 평가하면:
$$\frac2\pi\int_0^\infty\frac{\omega_p^2\gamma}{(\omega_0^2-\omega^2)^2+\gamma^2\omega^2}d\omega\to\frac{\omega_p^2}{\omega_0^2}$$
($\int\frac{\gamma\,d\omega}{(\omega_0^2-\omega^2)^2+\gamma^2\omega^2}=\frac{\pi}{2\omega_0^2}$ 의 잔류정리 결과 사용). 따라서 합 규칙 $=\frac{\omega_p^2}{\omega_0^2}=\varepsilon_r(0)-1$. **일치.** 핵심: 정적 분극은 *모든 흡수의 $1/\omega$ 가중합* — 흡수가 분산을 구속한다는 KK 의 정수.

</details>

<details>
<summary><b>[논문 비평] "광대역 완전 흡수체 + 무손실 투명 동시 달성" 메타물질 주장</b></summary>

<br/>

어떤 메타물질 논문이 "넓은 주파수 대역에서 동시에 (i) 완벽히 흡수하고 (ii) 다른 대역에서는 손실 없이 투명하며 (iii) 임의의 굴절률 프로파일을 자유롭게 설계할 수 있다" 고 주장한다. KK 관계의 관점에서 이 주장의 어느 부분이 근본적으로 제약되는지 논하라.

**해설:**
**(iii) 임의 자유 설계가 KK 로 금지된다.** KK 는 *수동적·선형·인과적* 매질이면 무조건 성립한다. 따라서:

1. **흡수와 분산을 독립 설계 불가**: $\varepsilon'(\omega)$ 의 주파수 프로파일을 정하면 $\varepsilon''(\omega)$ 가 (가법 상수 외) 결정된다. "임의 굴절률 + 임의 흡수" 는 불가능.

2. **무손실 강분산 불가(공명 근처)**: 큰 굴절률 변화($dn/d\omega$ 큼)는 KK 상 반드시 그 근처에 흡수($\varepsilon''>0$)를 동반한다(이상 분산 = 흡수, → Ch6-03). "무손실인데 굴절률이 급변" 은 수동 매질에서 불가능.

3. **광대역 흡수의 두께 한계(로전 한계)**: $\int\ln(1/R)d\lambda\le$ 상수$\times$두께 — KK 에서 파생된 광대역 흡수체의 근본 제한. 무한히 얇은 광대역 완전 흡수체는 불가능.

**탈출구 검증**: 만약 논문이 KK 를 "위반" 한다면 매질이 (a) 능동(이득 매질, 외부 에너지 주입), (b) 비선형, 또는 (c) 시변(time-varying)이어야 한다 — 그 경우 수동 KK 가 적용 안 된다. 비평의 핵심: 주장이 *수동·선형* 을 전제하면서 KK 를 위반한다면 그것은 측정 가능한 모순(인과율 위반)이므로 틀렸다. 능동/비선형으로 탈출했다면 "공짜 점심" 이 아니라 에너지·복잡성 대가를 명시해야 한다. KK 는 메타물질 설계의 *물리 법칙적 경계조건* 이다(→ L0 measurement, 보드–파노 한계).

</details>

---
<div align="center">

[◀ 이전](./03-dispersion-refraction.md) · [📚 README](../README.md) · [다음 ▶](./05-waveguide-plasma.md)

</div>
