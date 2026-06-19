# 도파관과 플라스마 — 차단 진동수, 빛이 통과하지 못하는 곳

*두 개의 닮은 벽이 빛을 막는다 — 도파관은 *기하* 가, 플라스마는 *자유전자* 가. 둘 다 같은 형태의 분산관계와 차단 진동수 $\omega_c$ 를 낳고, $\omega<\omega_c$ 의 빛은 진행하지 못하고 *반사* 된다.*

---

## 🎯 핵심 질문

지금까지의 매질은 빛을 *느리게* 하거나 *흡수* 했다. 이제 가장 극적인 일을 본다: 어떤 주파수의 빛을 *통째로 막아 되돌려보내기*. 신기하게도 전혀 다른 두 시스템 — 금속 벽으로 둘러싼 도파관과, 자유전자로 가득 찬 플라스마 — 이 **같은 수학** 으로 이것을 한다.

> **핵심 질문:** 도파관은 *왜* 차단 진동수 $\omega_c$ 보다 낮은 주파수를 전송하지 못하는가? 플라스마의 유전율은 *왜* $\varepsilon(\omega)=1-\omega_p^2/\omega^2$ 이고, $\omega<\omega_p$ 에서 빛이 *왜* 반사되는가? 두 시스템의 분산관계 $\omega^2=\omega_c^2+c^2k^2$ 가 같은 형태인 것은 우연인가? 그리고 차원 분석(→ L0 dimensional)만으로 $\omega_p$ 의 형태를 *유도* 할 수 있는가?

마지막 질문이 이 문서의 우아함이다 — 복잡한 계산 전에, 차원 논증만으로 플라스마 진동수가 $\sqrt{Ne^2/\varepsilon_0 m}$ 일 *수밖에 없음* 을 본다.

---

## 🌍 어디서 나타나나

- **단파 라디오·장거리 통신**: 전리층(플라스마)이 $\omega_p$(~수 MHz) 이하 전파를 반사 → 지구 반대편까지 전파. 그 위 주파수(FM·TV)는 통과해 우주로.
- **금속의 광택과 자외선 투과**: 금속은 가시광($\omega<\omega_p$)을 반사(은빛), 자외선($\omega>\omega_p$)은 투과. 알칼리 금속의 "자외선 투명성".
- **전자레인지·마이크로파 도파관**: 직사각형 금속관이 특정 모드만 전송. 차단 진동수 아래는 전파 안 됨.
- **블랙아웃**: 우주선 재진입 시 주변 플라스마가 통신 전파를 차단.
- **광섬유**: 유전체 도파관 — 전반사로 모드를 가둠.
- **플라스마 진단**: 차단 주파수 측정으로 전자 밀도 역산.

---

## 🔍 직관의 함정

**함정 1 — "차단 아래 빛은 흡수돼 사라진다."** 아니다. *반사* 된다(에너지 보존). 차단 영역에서 파수 $k$ 가 순허수가 되어 파동이 진행 못 하고 지수적으로 감쇠(증발파, evanescent)하지만, 정상상태에서 흡수 없이 전부 되돌아간다. 손실 없는 거울.

**함정 2 — "$\varepsilon<0$ 이면 굴절률이 허수라 비물리적이다."** 허수 굴절률은 완벽히 물리적 — 진행파가 없고 증발파만 있다는 뜻. 금속이 빛을 반사하는 정확한 이유.

**함정 3 — "도파관 차단과 플라스마 차단은 무관한 별개 현상이다."** 같은 수학 구조다. 둘 다 분산관계 $\omega^2=\omega_c^2+c^2k^2$. 도파관은 횡방향 경계조건이, 플라스마는 전자 관성이 $\omega_c$ 를 만들 뿐. 차단의 본질은 동일.

**함정 4 — "플라스마 진동수는 복잡한 유체역학으로만 나온다."** 차원 분석만으로 형태가 거의 결정된다. 관련 변수($N,e,m,\varepsilon_0$)로 진동수 차원을 만드는 유일한 조합이 $\sqrt{Ne^2/\varepsilon_0 m}$.

---

## ⚙️ 제1원리 유도

### A. 플라스마 유전율

**1단계 — 차원 논증으로 $\omega_p$ 예측 (□, → L0 dimensional)**
자유전자 기체의 고유 진동수는 무엇에 의존할까? 후보: 수밀도 $N\,[\text{m}^{-3}]$, 전하 $e\,[\text{C}]$, 질량 $m\,[\text{kg}]$, $\varepsilon_0\,[\text{C}^2\text{s}^2\text{kg}^{-1}\text{m}^{-3}]$. 진동수 $[\text{s}^{-1}]$ 를 만드는 조합을 찾자. $\omega_p^2\sim N^a e^b m^c\varepsilon_0^d$ 의 차원을 맞추면 유일하게:
$$\omega_p^2\sim\frac{Ne^2}{\varepsilon_0 m}$$
계산 전에 *형태가 결정* 됐다 — 남은 건 무차원 상수(=1)뿐. $\square$

**2단계 — 자유전자 운동방정식 (□)**
플라스마는 복원력이 없는 자유전자($\omega_0=0$, 무충돌 $\gamma\approx0$). 로런츠 모형(→ Ch6-03)에서 $\omega_0=0$ 대입:
$$m\ddot{\mathbf x}=-e\mathbf E_0e^{-i\omega t}\;\Rightarrow\;\mathbf x_0=\frac{e}{m\omega^2}\mathbf E_0$$
$\square$

**3단계 — 분극과 유전율 (□)**
$\mathbf P=-Ne\mathbf x_0=-\frac{Ne^2}{m\omega^2}\mathbf E$. 그러면:
$$\boxed{\;\varepsilon_r(\omega)=1-\frac{\omega_p^2}{\omega^2},\qquad \omega_p^2=\frac{Ne^2}{\varepsilon_0 m}\;}$$
차원 논증이 맞았다(상수=1). $\square$

**4단계 — 차단과 반사 (□)**
분산관계 $k^2=\frac{\omega^2}{c^2}\varepsilon_r=\frac{\omega^2-\omega_p^2}{c^2}$:
- $\omega>\omega_p$: $\varepsilon_r>0$, $k$ 실수 → 진행파, **투과**.
- $\omega<\omega_p$: $\varepsilon_r<0$, $k$ 허수 → 증발파, **전반사** (손실 없이).
- $\omega=\omega_p$: $k=0$ → 차단. 종방향 플라스마 진동(랑뮈어 진동)의 진동수.

$\square$

### B. 도파관

**5단계 — 경계조건과 모드 (□)**
완전도체 벽($E_\parallel=0$)으로 둘러싼 폭 $a$ 직사각형 관. 진공 파동방정식 $\nabla^2\mathbf E=\frac1{c^2}\partial_t^2\mathbf E$ 의 해를 $\mathbf E\propto\sin(k_x x)e^{i(k_z z-\omega t)}$ 로 둔다. 벽에서 $E=0$ 요구:
$$k_x=\frac{n\pi}{a}\quad(n=1,2,\dots)$$
횡방향 파수가 *양자화* 된다(경계조건). $\square$

**6단계 — 도파관 분산관계와 차단 (□)**
파동방정식에 대입: $-k_x^2-k_z^2+\frac{\omega^2}{c^2}=0$, 즉
$$\boxed{\;k_z^2=\frac{\omega^2}{c^2}-\left(\frac{n\pi}{a}\right)^2=\frac{\omega^2-\omega_c^2}{c^2},\quad \omega_c=\frac{n\pi c}{a}\;}$$
- $\omega>\omega_c$: $k_z$ 실수 → 전송.
- $\omega<\omega_c$: $k_z$ 허수 → 증발, **차단**.

플라스마와 *동일한 형태* $\omega^2=\omega_c^2+c^2k^2$! $\square$

**7단계 — 위상속도·군속도 (□)**
$v_p=\omega/k_z=c/\sqrt{1-\omega_c^2/\omega^2}>c$ (위상속도가 $c$ 초과 — 정보 안 나름), $v_g=d\omega/dk_z=c\sqrt{1-\omega_c^2/\omega^2}<c$ (군속도, 에너지 전송, 항상 $<c$). 곱 $v_pv_g=c^2$. 차단에서 $v_g\to0$ (정지). $\square$

> **통합 통찰**: 도파관의 $\omega_c=n\pi c/a$ 는 *기하*(횡방향 가둠)가, 플라스마의 $\omega_p$ 는 *전자 관성* 이 만든다. 둘 다 "횡방향 자유도가 에너지를 떼어가" 종방향 진행에 최소 진동수를 강제하는 같은 메커니즘. 수학적으로 분간 불가.

---

## 🧪 실험·관측 증거

- **전리층 반사**: 단파 라디오가 지구 반대편에 도달. 차단 주파수(임계 주파수) 측정 → 전자 밀도 $N$ 역산. 이오노존데 일상 관측.
- **금속 반사율 한계**: 알칼리 금속의 반사율이 자외선 플라스마 진동수에서 급락 → 투명해짐. 측정 $\omega_p$ 가 $\sqrt{Ne^2/\varepsilon_0 m}$ 와 일치.
- **도파관 차단**: 마이크로파 도파관에서 $\omega<\omega_c$ 신호가 지수 감쇠. 차단 파장 = $2a$ ($n=1$).
- **랑뮈어 진동**: 플라스마의 전자 밀도 요동이 $\omega_p$ 로 진동 — 직접 관측.
- **우주선 블랙아웃**: 재진입 플라스마층이 통신 차단 — 차단 주파수 예측과 일치.

---

## 🔬 경계

- **무충돌 가정**: $\varepsilon_r=1-\omega_p^2/\omega^2$ 는 충돌($\gamma$) 무시. 실제 플라스마·금속에서 $\varepsilon_r=1-\frac{\omega_p^2}{\omega^2+i\gamma\omega}$ → 약간의 흡수(드루드 모형).
- **자기화 플라스마**: 외부 $\mathbf B$ 가 있으면 유전율이 텐서가 되고 편광 의존(패러데이 회전, 휘슬러 모드).
- **온도·운동론**: 차가운 플라스마 근사. 뜨거운 플라스마는 란다우 감쇠·보른-마이어 분산 — 유체가 아닌 운동론(블라소프 방정식) 필요.
- **비선형·강한 장**: 강한 레이저에서 상대론적 질량 증가 → $\omega_p$ 변화, 자기집속.
- **완전도체 이상화**: 도파관 유도는 무손실 벽 가정. 실제 금속의 유한 전도도 → 벽 손실, 표피 효과.
- **양자 플라스마**: 고밀도(축퇴) 전자 기체에서 양자 효과·페르미 압력(→ L3).

---

## 🧬 횡단 원리

- **차원 분석(→ L0 dimensional)**: $\omega_p\sim\sqrt{Ne^2/\varepsilon_0 m}$ 가 계산 전 차원만으로 결정 — "관련 변수 + 차원 = 형태" 의 보편 도구. 플랑크 단위·레이놀즈 수와 같은 논리.
- **경계조건 → 양자화(→ L1 oscillations-waves)**: 도파관 모드의 $k_x=n\pi/a$ 는 끈의 정상파·우물 속 입자와 *동일한* 수학. 가둠이 이산 스펙트럼을 낳는다.
- **분산관계의 보편 형태**: $\omega^2=\omega_c^2+c^2k^2$ 는 클라인–고든 방정식($E^2=m^2c^4+p^2c^2$)과 같은 꼴! 차단 진동수 $\omega_c$ ↔ 질량 $m$. 도파관 광자가 "질량을 얻은" 것처럼 거동(→ L3 게이지 보손 질량).
- **위상 vs 정보**: $v_p>c$ 이어도 $v_g<c$ — 분산·인과율(→ Ch6-03·04, L4)과 정합.

---

## 🪜 창발

- **게이지 보손 질량(→ L3)**: 도파관/플라스마의 차단 = 광자가 *유효 질량* 을 얻는 것. 초전도체 안 광자가 질량을 얻는 것(앤더슨–힉스 메커니즘)의 고전 선조. $\omega_c\leftrightarrow mc^2/\hbar$.
- **플라스몬·표면 플라스몬(→ L3)**: $\omega_p$ 의 양자 = 플라스몬(집단 전자 진동의 양자). 나노포토닉스·SERS 의 기반.
- **광자 결정·메타물질(→ L1/L6)**: 인공 주기 구조가 광자 밴드갭(차단의 일반화)을 만든다 — 도파관 차단의 설계적 확장.
- **천체 플라스마(→ L4/우주론)**: 펄서·은하간 매질의 분산 측정(DM)으로 전자 밀도·거리 추정.

---

## 📐 예측·반증

1. **밀도-차단 관계**: $\omega_p\propto\sqrt{N}$ — 전자 밀도를 4배 늘리면 차단 주파수 2배. **반증**: $\sqrt{N}$ 의존성이 깨지면 차가운 무충돌 모형 실패(충돌·온도·자기화 의심).
2. **무손실 반사**: $\omega<\omega_p$ 에서 반사율 $R=1$(무충돌 극한). 흡수가 보이면 충돌/손실 존재.
3. **도파관 곱 규칙**: $v_pv_g=c^2$ 가 모든 주파수에서 성립.
4. **차단=클라인–고든 질량**: 도파관 광자의 군속도 $v_g=c\sqrt{1-(\omega_c/\omega)^2}$ 가 상대론적 입자 속도식과 동형.

### 실험 1: 플라스마 유전율과 차단 반사

```python
import numpy as np
import matplotlib.pyplot as plt

# 플라스마: eps_r = 1 - wp^2/w^2.  w<wp 차단(반사), w>wp 투과
wp = 1.0
w = np.linspace(0.1, 3.0, 1000)
eps_r = 1 - wp**2/w**2

# 진공/플라스마 경계 수직입사 반사율 (프레넬)
n = np.sqrt(eps_r.astype(complex))     # w<wp 면 허수
R = np.abs((1 - n)/(1 + n))**2          # 반사율

fig, ax = plt.subplots(1, 2, figsize=(12, 4.5))
ax[0].plot(w, eps_r, 'b'); ax[0].axhline(0, color='k', lw=0.5)
ax[0].axvline(wp, color='r', ls='--', label=r'$\omega_p$ (차단)')
ax[0].fill_between(w, eps_r.min(), 0, where=(eps_r<0), alpha=0.15,
                   color='red', label=r'$\varepsilon_r<0$ (반사 영역)')
ax[0].set_xlabel(r'$\omega/\omega_p$'); ax[0].set_ylabel(r'$\varepsilon_r$')
ax[0].set_title('플라스마 유전율'); ax[0].legend(); ax[0].grid(alpha=0.3)

ax[1].plot(w, R, 'b', lw=2)
ax[1].axvline(wp, color='r', ls='--', label=r'$\omega_p$')
ax[1].set_xlabel(r'$\omega/\omega_p$'); ax[1].set_ylabel('반사율 R')
ax[1].set_title(r'$\omega<\omega_p$: 완전 반사(R=1) / $\omega>\omega_p$: 투과')
ax[1].legend(); ax[1].grid(alpha=0.3)
plt.tight_layout(); plt.show()

print(f"ω=0.5ωp 반사율: {R[np.argmin(abs(w-0.5))]:.3f} (≈1, 거울)")
print(f"ω=2.0ωp 반사율: {R[np.argmin(abs(w-2.0))]:.3f} (투과)")
```

이 실험이 차단의 핵심을 보여준다: $\omega<\omega_p$ 에서 $\varepsilon_r<0$, 굴절률이 허수가 되어 반사율 $R=1$ (손실 없는 거울). 이것이 전리층이 라디오를, 금속이 가시광을 반사하는 이유. $\omega>\omega_p$ 에서 투과(금속의 자외선 투명성).

### 실험 2: 도파관 분산관계와 군속도 — 차단 위 펄스 전파

```python
import numpy as np
import matplotlib.pyplot as plt

# 도파관 분산: omega^2 = omega_c^2 + c^2 k^2
c = 1.0; wc = 1.0
k = np.linspace(0, 3, 500)
omega = np.sqrt(wc**2 + (c*k)**2)

vp = omega/np.where(k==0, np.nan, k)        # 위상속도
vg = (c**2 * k)/omega                         # 군속도

fig, ax = plt.subplots(1, 2, figsize=(12, 4.5))
ax[0].plot(c*k, omega, 'b', lw=2, label=r'$\omega=\sqrt{\omega_c^2+c^2k^2}$')
ax[0].plot(c*k, c*k, 'k--', alpha=0.5, label=r'$\omega=ck$ (진공/빛원뿔)')
ax[0].axhline(wc, color='r', ls=':', label=r'$\omega_c$ (차단)')
ax[0].set_xlabel('ck'); ax[0].set_ylabel(r'$\omega$')
ax[0].set_title('도파관 분산관계\n(클라인-고든 $E^2=m^2c^4+p^2c^2$ 와 동형)')
ax[0].legend(fontsize=8); ax[0].grid(alpha=0.3)

ax[1].plot(omega, vp, 'b', label=r'$v_p>c$ (위상)')
ax[1].plot(omega, vg, 'r', label=r'$v_g<c$ (군, 에너지)')
ax[1].axhline(c, color='k', ls='--', alpha=0.5, label='c')
ax[1].axvline(wc, color='gray', ls=':')
ax[1].set_ylim(0, 3); ax[1].set_xlim(wc, omega.max())
ax[1].set_xlabel(r'$\omega$'); ax[1].set_ylabel('속도')
ax[1].set_title(r'$v_p v_g = c^2$, 차단에서 $v_g\to0$')
ax[1].legend(fontsize=8); ax[1].grid(alpha=0.3)
plt.tight_layout(); plt.show()

# 곱 규칙 검증
i = 200
print(f"v_p * v_g = {vp[i]*vg[i]:.4f}  (c^2={c**2} 이어야)")
```

도파관 분산관계 $\omega^2=\omega_c^2+c^2k^2$ 가 상대론적 에너지-운동량 관계 $E^2=m^2c^4+p^2c^2$ 와 *정확히 동형* 임을 보여준다 — 차단 진동수 $\omega_c$ 가 "광자 질량" 처럼 작용. 위상속도 $>c$, 군속도 $<c$, 곱이 $c^2$. 이것이 도파관 광자가 질량을 얻은 입자처럼 거동하는 이유이며, 초전도체·힉스 메커니즘의 고전 선조(→ L3).

---

## 🤔 다음 질문

이로써 Chapter 6 — 매질 속 전자기 — 가 닫힌다. 우리는 진공 맥스웰에 *셀 수 없이 많은 속박전하·전류* 를 회계 정리해 $\mathbf D,\mathbf H,\varepsilon,\mu$ 를 얻었고($\to$ 01·02), 그것을 동역학화해 분산·굴절($\to$ 03), 인과율이 분산·흡수를 묶음($\to$ 04), 그리고 빛이 통과하지 못하는 차단($\to$ 05)을 봤다. 모든 것이 진공 맥스웰의 *재정리* 였다 — 새 법칙은 없었다.

이제 마지막 장으로 간다: 이 모든 구조를 *컴퓨터로 직접 풀기*. 다음 챕터의 첫 문서는 Yee 격자 FDTD 로 진공에서 펄스가 *정말* $c$ 로 전파하는지를 수치 분산·Courant 안정성과 함께 시뮬레이션한다 — 종이 위 유도를 코드로 검증하는 종합의 시작.

---

🧩 **Principle** — 차원 분석만으로 $\omega_p\sim\sqrt{Ne^2/\varepsilon_0 m}$ 이 결정된다. 자유전자가 $\varepsilon_r=1-\omega_p^2/\omega^2$ 를, 경계조건이 $\omega_c=n\pi c/a$ 를 만든다. 둘 다 같은 분산관계 $\omega^2=\omega_c^2+c^2k^2$, $\omega<\omega_c$ 에서 $k$ 허수 → 손실 없는 전반사.

🔬 **Boundary** — 무충돌·차가운·비자기화 근사. 충돌(드루드 흡수), 자기장(텐서 유전율), 온도(란다우 감쇠), 강한 장(상대론적 보정), 유한 전도도 벽에서 수정. 양자·축퇴 플라스마는 별도.

🪜 **Emergence** — 차단=광자 유효 질량(클라인–고든 동형)은 앤더슨–힉스·게이지 보손 질량(→ L3)의 선조, $\omega_p$ 의 양자는 플라스몬(→ L3), 주기 구조는 광자 밴드갭(→ L1/L6), 천체 플라스마 분산은 우주론적 거리 측정(→ L4).

---

## 📝 연습문제

<details>
<summary><b>[기초] 전리층 임계 주파수와 전자 밀도</b></summary>

<br/>

전리층의 전자 밀도가 $N=10^{12}\,\text{m}^{-3}$ 일 때 플라스마(임계) 주파수 $f_p=\omega_p/2\pi$ 를 구하라. 이보다 높은/낮은 주파수의 전파는 어떻게 되는가? ($e=1.6\times10^{-19}$ C, $m=9.1\times10^{-31}$ kg, $\varepsilon_0=8.85\times10^{-12}$.)

**해설:**
$$\omega_p=\sqrt{\frac{Ne^2}{\varepsilon_0 m}}=\sqrt{\frac{10^{12}\times(1.6\times10^{-19})^2}{8.85\times10^{-12}\times9.1\times10^{-31}}}$$
분자 $=10^{12}\times2.56\times10^{-38}=2.56\times10^{-26}$. 분모 $=8.05\times10^{-42}$. 비 $=3.18\times10^{15}$, 제곱근 $\omega_p\approx5.6\times10^7$ rad/s.
$$f_p=\frac{\omega_p}{2\pi}\approx9.0\,\text{MHz}$$
(편리한 공식: $f_p[\text{Hz}]\approx9\sqrt{N[\text{m}^{-3}]}$.) **$f<9$ MHz**(단파 라디오): 반사 → 지구 반대편 통신 가능. **$f>9$ MHz**(FM·TV·위성): 통과 → 우주로 빠져나감. 이것이 아마추어 무선이 단파를, 위성통신이 GHz 를 쓰는 이유.

</details>

<details>
<summary><b>[심화] 도파관 군속도와 곱 규칙</b></summary>

<br/>

도파관 분산관계 $\omega^2=\omega_c^2+c^2k_z^2$ 에서 (a) 위상속도 $v_p$, (b) 군속도 $v_g$ 를 구하고, (c) $v_pv_g=c^2$ 임을 보여라. (d) 차단 근처에서 두 속도의 거동을 논하라.

**해설:**
(a) $v_p=\omega/k_z$. 분산관계에서 $k_z=\frac1c\sqrt{\omega^2-\omega_c^2}$, 따라서
$$v_p=\frac{\omega c}{\sqrt{\omega^2-\omega_c^2}}=\frac{c}{\sqrt{1-\omega_c^2/\omega^2}}>c$$
(b) $v_g=\frac{d\omega}{dk_z}$. $\omega^2=\omega_c^2+c^2k_z^2$ 를 미분: $2\omega\,d\omega=2c^2k_z\,dk_z$, 즉
$$v_g=\frac{c^2k_z}{\omega}=\frac{c\sqrt{\omega^2-\omega_c^2}}{\omega}=c\sqrt{1-\omega_c^2/\omega^2}<c$$
(c) $v_pv_g=\frac{c}{\sqrt{1-\omega_c^2/\omega^2}}\cdot c\sqrt{1-\omega_c^2/\omega^2}=c^2$. ✓

(d) $\omega\to\omega_c^+$: $v_g\to0$ (에너지가 거의 정지 — 차단에서 파동이 갇힘), $v_p\to\infty$ (위상속도 발산하지만 정보 안 나름). $\omega\gg\omega_c$: 둘 다 $\to c$ (진공 빛처럼). 정보는 $v_g$ 로 가므로 상대성 위반 없음.

</details>

<details>
<summary><b>[논문 비평] "도파관 안에서 신호가 빛보다 빠르다"는 초광속 주장</b></summary>

<br/>

일부 실험(에반센트 모드 터널링, 차단 도파관)이 "신호가 $c$ 보다 빠르게 전파됐다"(초광속, superluminal)고 보고한다. 위상속도 $v_p>c$ 와 음의 군속도까지 측정됐다. 이것이 상대성 인과율을 위반하는지 분석하라.

**해설:**
**위반하지 않는다.** 핵심은 "무엇이 정보를 나르는가" 다.

1. **위상속도 $v_p>c$ 는 정보를 나르지 않는다**: 무한히 긴 단색파의 위상점은 측정 가능한 정보를 운반하지 않는다. 도파관에서 $v_p=c/\sqrt{1-\omega_c^2/\omega^2}>c$ 는 늘 그렇다 — 신기할 것 없음.

2. **군속도도 정보속도가 아닐 수 있다**: 이상 분산/차단 영역에서 $v_g>c$ 또는 음수가 될 수 있다. 그러나 $v_g$ 는 펄스 *봉우리* 의 속도이고, 강한 분산·흡수가 있으면 봉우리가 정보를 충실히 대표하지 못한다(펄스 재형성). 봉우리가 빨리 도착해도 그 정보는 이미 펄스의 *앞쪽 가장자리* 에 있었다.

3. **진짜 정보속도 = 전선속도(front velocity)**: 손머펠트–브릴루앙(1914)이 증명 — 펄스의 *불연속 전선(front)* 은 어떤 매질·도파관에서든 *정확히 $c$* 로 도착한다. 이것은 $\varepsilon(\omega\to\infty)\to1$ (고주파에서 매질이 진공처럼)에서 나오며, KK/인과율(→ Ch6-04)의 직접 결과. 전선은 결코 $c$ 를 못 넘는다.

4. **에반센트 모드 "터널링"**: 차단 영역의 증발파는 진행파가 아니라 지수 감쇠 정상장이다. 그 "도착 시간" 은 봉우리 재형성의 착시이지 신호의 초광속 전파가 아니다.

**결론**: 측정된 $v_p>c$, $v_g>c$ 는 실재하지만 *정보를 나르지 않는다*. 측정 가능한 신호(전선, 새 정보의 첫 도착)는 항상 $\le c$. 상대성 인과율은 안전하다. 이 사례는 "속도" 라는 단어가 위상·군·전선·에너지·신호로 다의적임을, 그리고 *어느 것이 측정 가능한 인과적 정보를 나르는가* 를 묻는 것이 핵심임을 보여준다(→ L0 measurement, L4 relativity). 초광속 주장은 거의 항상 정보 안 나르는 속도를 정보속도로 오인한 것이다.

</details>

---
<div align="center">

[◀ 이전](./04-absorption-causality.md) · [📚 README](../README.md) · [다음 ▶](../ch7-synthesis-numerical/01-fdtd.md)

</div>
