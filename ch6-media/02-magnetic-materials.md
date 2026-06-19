# 자성체 — 속박전류와 자발 대칭 깨짐

*"매질 속 자기" 는 전기 분극의 거울상이다 — 속박전하 대신 속박전류, $\mathbf D$ 대신 $\mathbf H$. 그러나 강자성에는 거울이 깨뜨리는 것이 하나 있다: 외부 장 없이 스스로 정렬하는 능력.*

---

## 🎯 핵심 질문

앞 문서에서 우리는 *제어 가능한 자유전하* 와 *제어 불가능한 속박전하* 를 분리해 $\mathbf D$ 를 얻었다. 자기에도 완벽한 평행 구조가 있다.

물질 속에는 두 종류의 전류가 있다. 우리가 전선에 흘리는 **자유전류** $\mathbf J_f$, 그리고 각 원자 내부에서 전자가 돌며 만드는 **속박(분자)전류** $\mathbf J_b$ — 우리가 직접 제어할 수 없다. 자성은 후자의 거시적 효과다.

> **핵심 질문:** 자유전류와 속박전류를 어떻게 분리하는가? 그 분리가 어떻게 자기장 $\mathbf H=\mathbf B/\mu_0-\mathbf M$ 를 *강제* 하는가? 상자성·반자성·강자성의 차이는 무엇인가? 그리고 강자성은 *왜* 단순한 "강한 자성" 이 아니라 **자발 대칭 깨짐** 이라는 근본적으로 다른 현상인가?

마지막 질문이 이 문서의 심장이다. 상자성·반자성은 외부 장에 대한 *수동적 응답* 이지만, 강자성은 외부 장이 0 이어도 시스템이 *스스로* 한 방향을 골라 정렬한다. 이것은 분극에는 (강유전체를 제외하면) 없던 질적으로 새로운 물리다.

---

## 🌍 어디서 나타나나

- **냉장고 자석·하드디스크**: 강자성체의 잔류 자화가 정보·접착력을 만든다. HDD 의 각 비트는 자구(domain)의 방향.
- **변압기·전동기**: 철심의 높은 투자율 $\mu_r\sim10^3$ 이 자속을 집중시켜 효율을 올린다. 히스테리시스 손실이 발열의 주범.
- **MRI**: 초전도 자석의 강한 $\mathbf B$ + 조직 내 양성자(상자성)의 스핀 정렬. 반자성인 물과의 대비.
- **자기 부상**: 초전도체의 완전 반자성(마이스너 효과)이 자석을 띄운다.
- **나침반·지자기**: 지구 핵의 강자성·다이나모. 자성의 일상적 발현.
- **스핀트로닉스**: 강자성 박막의 자화 방향으로 정보를 처리 — 차세대 메모리.

---

## 🔍 직관의 함정

**함정 1 — "$\mathbf H$ 가 진짜 자기장이다."** 전기에서 $\mathbf D$ 의 오해와 똑같다. 입자에 힘을 주고 회전을 일으키는 것은 $\mathbf B$ ($\mathbf F=q\mathbf v\times\mathbf B$)다. $\mathbf H$ 는 자유전류만 원천으로 갖는 보조장. 역사적 이름("자기장" 이 $\mathbf H$ 에 붙은 것)이 혼란의 원천일 뿐.

**함정 2 — "반자성은 약한 상자성이다."** 부호가 반대다. 상자성($\chi_m>0$)은 장 방향으로 자화돼 *끌리고*, 반자성($\chi_m<0$)은 장에 *반대로* 자화돼 *밀린다*. 반자성은 모든 물질에 보편적으로 존재하며(렌츠 법칙의 원자판), 상자성·강자성이 그것을 압도할 뿐.

**함정 3 — "강자성은 그냥 매우 강한 상자성이다."** 절대 아니다. 상자성은 $\mathbf M\propto\mathbf B$ 선형 응답이고 $\mathbf B=0$ 이면 $\mathbf M=0$. 강자성은 *비선형, 비가역, 이력(히스테리시스)* 을 가지며 $\mathbf B=0$ 에서도 $\mathbf M\ne0$ (잔류 자화). 강자성은 상전이를 거친 **새로운 상(phase)** 이다.

**함정 4 — "자기 쌍극자는 작은 막대자석(자기 홀극 쌍)이다."** 자기 홀극은 존재하지 않는다($\nabla\cdot\mathbf B=0$, → Ch1-05). 자기 쌍극자는 *전류 고리* 다. 이 차이가 분극과 자화의 수학에 미묘한 부호 차이를 낳는다.

---

## ⚙️ 제1원리 유도

전기와 평행하게, **진공 맥스웰 + 모든 전류** 에서 $\mathbf H,\chi_m,\mu$ 를 끌어낸다.

**1단계 — 자화 $\mathbf M$ 의 정의 (□)**
각 원자가 자기 쌍극자 모멘트 $\mathbf m_i$ (전류 고리)를 가진다. 단위 부피의 알짜 자기 모멘트:
$$\mathbf M\equiv\lim_{\Delta V\to0}\frac{1}{\Delta V}\sum_{i\in\Delta V}\mathbf m_i$$
$\square$

**2단계 — 자화된 물체의 벡터퍼텐셜 (□)**
자기 쌍극자 $\mathbf m$ 의 벡터퍼텐셜은 $\mathbf A=\frac{\mu_0}{4\pi}\frac{\mathbf m\times\hat{\mathbf r}}{r^2}$. 분포 $\mathbf M(\mathbf r')$ 의 중첩:
$$\mathbf A(\mathbf r)=\frac{\mu_0}{4\pi}\int\frac{\mathbf M(\mathbf r')\times(\mathbf r-\mathbf r')}{|\mathbf r-\mathbf r'|^3}\,dV'
=\frac{\mu_0}{4\pi}\int \mathbf M(\mathbf r')\times\nabla'\frac{1}{|\mathbf r-\mathbf r'|}\,dV'$$
$\square$

**3단계 — 부분적분으로 속박전류 추출 (□)**
벡터 항등식 $\nabla'\times(\mathbf M/|\mathbf r-\mathbf r'|)=\frac{\nabla'\times\mathbf M}{|\mathbf r-\mathbf r'|}-\mathbf M\times\nabla'\frac{1}{|\mathbf r-\mathbf r'|}$ 을 적용하고 회전 적분을 표면으로 보내면:
$$\mathbf A(\mathbf r)=\frac{\mu_0}{4\pi}\int\frac{\nabla'\times\mathbf M}{|\mathbf r-\mathbf r'|}\,dV'
+\frac{\mu_0}{4\pi}\oint\frac{\mathbf M\times\hat{\mathbf n}}{|\mathbf r-\mathbf r'|}\,dA'$$
이것은 부피전류 $\mathbf J_b=\nabla\times\mathbf M$ 와 표면전류 $\mathbf K_b=\mathbf M\times\hat{\mathbf n}$ 가 만드는 벡터퍼텐셜과 *정확히* 동일하다. **자화된 매질은 속박전류 분포와 동등하다.** $\square$

$$\boxed{\;\mathbf J_b=\nabla\times\mathbf M,\qquad \mathbf K_b=\mathbf M\times\hat{\mathbf n}\;}$$

**4단계 — 앙페르 법칙에 대입, $\mathbf H$ 의 출현 (□)**
정자기 앙페르 법칙 $\nabla\times\mathbf B=\mu_0\mathbf J$ 에서 전류를 자유·속박으로 나눈다: $\mathbf J=\mathbf J_f+\mathbf J_b=\mathbf J_f+\nabla\times\mathbf M$.
$$\nabla\times\mathbf B=\mu_0(\mathbf J_f+\nabla\times\mathbf M)
\;\Rightarrow\;\nabla\times\left(\frac{\mathbf B}{\mu_0}-\mathbf M\right)=\mathbf J_f$$
괄호 안을 **자기장 세기** $\mathbf H$ 로 정의:
$$\boxed{\;\mathbf H\equiv\frac{\mathbf B}{\mu_0}-\mathbf M,\qquad \nabla\times\mathbf H=\mathbf J_f\;}$$
전기의 $\mathbf D=\varepsilon_0\mathbf E+\mathbf P$ 와 정확히 평행하다. $\mathbf H$ 의 회전은 *우리가 제어하는* 자유전류만 본다. $\square$

**5단계 — 구성관계: $\chi_m$ 과 $\mu$ (□)**
선형 매질(상자성·반자성)에서 $\mathbf M=\chi_m\mathbf H$. 그러면:
$$\mathbf B=\mu_0(\mathbf H+\mathbf M)=\mu_0(1+\chi_m)\mathbf H\equiv\mu\mathbf H,
\quad \mu=\mu_0\mu_r,\quad \mu_r=1+\chi_m$$
- **상자성**: $\chi_m>0$ (작음, $\sim10^{-3}$). 영구 모멘트가 장 방향으로 부분 정렬.
- **반자성**: $\chi_m<0$ (작음, $\sim-10^{-5}$). 렌츠 법칙적 유도 모멘트가 장에 반대.
- **강자성**: $\chi_m\gg1$, **비선형·비단일값** — 선형 구성관계가 깨진다. $\square$

**6단계 — 강자성: 자발 대칭 깨짐 (□)**
이웃 스핀 사이의 **교환 상호작용**(양자역학적, 파울리 배타 + 쿨롱) 에너지를 이징/하이젠베르크 모형으로 쓰면:
$$E=-J\sum_{\langle i,j\rangle}\mathbf S_i\cdot\mathbf S_j$$
$J>0$ 이면 스핀이 *정렬* 할 때 에너지가 낮다. 온도가 퀴리 온도 $T_c$ 아래로 내려가면, 평균장 자기일관 방정식
$$M=M_s\tanh\!\left(\frac{J z\, M}{k_BT}\right)$$
이 $M=0$ 외에 $M\ne0$ 해를 가진다($Jz/k_BT>1$ 일 때). 즉 외부 장 $\mathbf H=0$ 인데도 시스템이 *스스로* 한 방향을 골라 $\mathbf M\ne0$ 를 만든다. 해밀토니안은 회전 대칭이지만 *바닥 상태는 한 방향을 선택* — 이것이 자발 대칭 깨짐이다. $\square$

> 평행: 강유전체(→ Ch6-01 경계)는 이것의 *전기* 짝. 둘 다 같은 평균장·란다우 이론으로 기술된다.

---

## 🧪 실험·관측 증거

- **퀴리 법칙**: 상자성 자화율 $\chi_m=C/T$ — 온도에 반비례. 실측이 정확히 일치.
- **퀴리–바이스 법칙**: 강자성체 위 상태($T>T_c$)에서 $\chi_m=C/(T-T_c)$ — $T\to T_c$ 에서 발산. 상전이의 직접 신호.
- **히스테리시스 곡선**: $B$–$H$ 평면에서 닫힌 고리. 잔류 자화 $B_r$, 보자력 $H_c$ 측정. 면적 = 한 사이클당 손실 에너지.
- **마이스너 효과**: 초전도체가 $T_c$ 아래에서 완전 반자성($\chi_m=-1$) — 자기장을 완전히 밀어냄.
- **바크하우젠 잡음**: 자화 과정에서 자구벽이 *불연속적으로* 점프하는 소리/전기신호 — 자구 구조의 직접 증거.
- **중성자 산란**: 강자성체의 스핀 정렬을 직접 영상화.

---

## 🔬 경계

- **자기성은 본질적으로 양자다**: 보어–판 레이우언 정리 — 고전 통계역학에서 평형 자화는 *정확히 0* 이다. 모든 자성(상자성·반자성·강자성)은 양자역학(스핀, 페르미 통계, 교환 상호작용)을 요구한다. **고전 전자기는 자성을 설명할 수 없다.** 이것이 매질 자기의 근본 경계.
- **교환 상호작용은 자기력이 아니다**: 강자성 정렬을 만드는 교환 에너지는 자기 쌍극자–쌍극자 상호작용이 아니라 *쿨롱 + 파울리 배타* 의 양자 효과다. 자기력은 너무 약해 $T_c\sim1000$ K 를 만들 수 없다.
- **선형 구성관계 붕괴**: 강자성에서 $\mathbf M=\chi_m\mathbf H$ 는 무의미 — 다값 함수, 이력 의존.
- **$\nabla\cdot\mathbf B=0$ 의 불가침**: 자기 홀극이 없으므로 자기 "전하" 회계는 전기와 비대칭. 디랙 홀극이 존재한다면 전하 양자화가 나온다(→ L3).

---

## 🧬 횡단 원리

- **자발 대칭 깨짐(→ L0 symmetry)**: 강자성은 SSB 의 교과서 사례다. 대칭적 해밀토니안 + 비대칭 바닥 상태. 골드스톤 정리에 의해 스핀파(마그논)라는 무질량 들뜸이 나온다 — 힉스 메커니즘·초전도·표준모형과 *같은 구조*.
- **측정 가능성(→ L0 measurement)**: 자유 vs 속박 전류의 구분도 제어 가능성 기준. $\mathbf H$ 는 $\mathbf D$ 와 같은 회계 철학.
- **상전이·보편성**: 퀴리 점 근처 임계 지수는 물질 무관(이징 보편성류). 재규격화 군의 고정점(→ L3·L6).
- **유효장 이론**: 평균장 근사는 $10^{23}$ 스핀을 하나의 자기일관 방정식으로 압축 — 분극의 클라우지우스–모소티와 동일한 논리.

---

## 🪜 창발

- **창발 양자물질(→ L3)**: 강자성·반강자성·스핀유리·스핀액체는 **emergent-quantum-matter** 의 핵심 주제. 자구·스커미온은 위상학적 들뜸.
- **자발 대칭 깨짐의 보편성(→ L0/L3/L6)**: 강자성에서 배운 SSB 가 초전도(게이지 대칭 깨짐), 힉스(전약 대칭 깨짐), 카이랄 대칭 깨짐으로 *그대로* 일반화된다.
- **창발 게이지장(→ L3)**: 강상관 자성체(스핀액체)에서 창발 $U(1)$ 게이지장과 분수화된 들뜸이 나타난다 — Ch4 의 게이지 원리가 매질에서 *창발* 한다.
- **스핀파(→ L1)**: 정렬된 스핀의 집단 진동은 파동방정식(→ oscillations-waves)으로 기술되는 마그논.

---

## 📐 예측·반증

1. **퀴리–바이스 발산**: $1/\chi_m$ vs $T$ 가 직선이고 $T_c$ 에서 0 을 지나야 한다. **반증**: 직선이 아니거나 $T_c$ 가 음수면 단순 강자성 모형 실패(반강자성·스핀유리 의심).
2. **보어–판 레이우언**: 고전 시뮬레이션(고전 스핀 + 볼츠만)에서 평형 자화가 항상 0 이어야 한다 — 양자 없이는 자성 없음.
3. **히스테리시스 면적 = 손실**: 한 사이클 $\oint H\,dB$ = 단위 부피당 발열. 변압기 효율 예측.

### 실험 1: 평균장 강자성 — 자발 자화와 퀴리 온도

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import brentq

# 평균장 이징: M = tanh( (Tc/T) * M )  (무차원화, M in [-1,1])
# H=0 에서 자발 자화 해를 온도별로 찾는다
def selfconsistent_M(Tratio):  # Tratio = T/Tc
    # f(M) = M - tanh(M/Tratio) = 0, M>0 해
    f = lambda M: M - np.tanh(M/Tratio)
    if Tratio >= 1.0:
        return 0.0            # T>=Tc: 오직 M=0
    # T<Tc: 0 과 1 사이 비자명 해
    try:
        return brentq(f, 1e-6, 1.0)
    except ValueError:
        return 0.0

Ts = np.linspace(0.05, 1.5, 200)
Ms = np.array([selfconsistent_M(t) for t in Ts])

plt.figure(figsize=(7,5))
plt.plot(Ts, Ms, 'b', lw=2)
plt.axvline(1.0, color='r', ls='--', label=r'$T_c$ (퀴리 온도)')
plt.xlabel(r'$T/T_c$'); plt.ylabel(r'자발 자화 $M/M_s$')
plt.title('평균장 강자성: $T<T_c$ 에서 $H=0$ 인데도 $M\\neq0$\n(자발 대칭 깨짐)')
plt.legend(); plt.grid(alpha=0.3); plt.tight_layout(); plt.show()

print(f"T=0.5Tc 에서 M/Ms = {selfconsistent_M(0.5):.3f}")
print(f"T=1.2Tc 에서 M/Ms = {selfconsistent_M(1.2):.3f} (상자성, 0)")
```

이 실험은 강자성의 핵심을 눈으로 보여준다: $T<T_c$ 에서 외부 장이 0 인데도 자기일관 방정식이 $M\ne0$ 해를 가진다. 대칭적 방정식이 비대칭 해를 — 부호 $\pm M$ 둘 중 하나를 *선택* — 갖는 것이 자발 대칭 깨짐이다.

### 실험 2: 히스테리시스 곡선과 손실 에너지

```python
import numpy as np
import matplotlib.pyplot as plt

# 간단한 이력 모형 (Langevin + 보자력 이동)
def hysteresis_loop(Hc=1.0, Ms=1.0, a=0.5, n=400):
    H = np.concatenate([np.linspace(-3, 3, n), np.linspace(3, -3, n)])
    M = np.zeros_like(H)
    # 상승 가지(+Hc 이동), 하강 가지(-Hc 이동)
    M[:n] = Ms*np.tanh((H[:n] - Hc)/a)
    M[n:] = Ms*np.tanh((H[n:] + Hc)/a)
    return H, M

H, M = hysteresis_loop()
# 손실 = 닫힌 고리 면적 = ∮ H dM  (사다리꼴 적분)
loss = -np.trapz(M, H)   # 부호: 시계방향 고리

plt.figure(figsize=(6.5,5.5))
plt.plot(H, M, 'b', lw=1.5)
plt.axhline(0, color='k', lw=0.5); plt.axvline(0, color='k', lw=0.5)
plt.xlabel('H (자유전류 장)'); plt.ylabel('M (자화)')
plt.title(f'강자성 히스테리시스\n고리 면적(사이클당 손실) ≈ {abs(loss):.3f}')
plt.grid(alpha=0.3); plt.tight_layout(); plt.show()
```

히스테리시스 고리의 면적이 사이클당 발열 에너지다 — 변압기 철심 선택의 핵심 지표. $H=0$ 에서 $M\ne0$(잔류 자화)와 $M=0$ 으로 만드는 데 필요한 보자력 $H_c$ 가 곡선에서 직접 읽힌다.

---

## 🤔 다음 질문

지금까지(Ch6-01·02) 우리는 매질을 *정적* 으로 다뤘다 — $\varepsilon,\mu$ 를 상수로 봤다. 그러나 빛은 진동하는 장이다. 매질의 전자가 진동하는 장을 *따라가는 데 시간이 걸린다면*, 응답은 주파수에 의존한다: $\varepsilon\to\varepsilon(\omega)$. 이 한 걸음이 굴절률 $n(\omega)=\sqrt{\varepsilon_r\mu_r}$ 를 *주파수의 함수* 로 만들고, 프리즘이 빛을 펴는 이유(분산), 빛이 매질에서 *왜* 느려지는지를 설명한다. 다음 문서에서 로런츠 진동자 모델로 $\varepsilon(\omega)$ 를 *유도* 한다.

---

🧩 **Principle** — 정자기 앙페르 법칙에서 속박전류 $\mathbf J_b=\nabla\times\mathbf M$ 를 흡수하면 $\nabla\times\mathbf H=\mathbf J_f$ 가 강제된다($\mathbf H=\mathbf B/\mu_0-\mathbf M$). 전기의 $\mathbf D$ 와 완전 평행. 강자성은 교환 상호작용 + 평균장이 낳는 *자발 대칭 깨짐*.

🔬 **Boundary** — 보어–판 레이우언 정리: 모든 자성은 양자다. 고전 전자기는 자성을 설명 못 한다. 강자성에서 선형 구성관계 $\mathbf M=\chi_m\mathbf H$ 가 붕괴(다값·이력). 교환 상호작용은 자기력이 아닌 쿨롱+파울리.

🪜 **Emergence** — 강자성의 SSB 는 초전도·힉스·표준모형(→ L0/L3)으로 일반화되고, 강상관 자성체는 창발 게이지장·스핀액체(→ L3)를 낳으며, 스핀파는 마그논(→ L1)으로 나타난다.

---

## 📝 연습문제

<details>
<summary><b>[기초] 균일 자화 막대의 속박전류</b></summary>

<br/>

반지름 $R$, 길이 $L$ 의 원기둥이 축 방향으로 균일 자화 $\mathbf M=M_0\hat{\mathbf z}$ 를 가진다. (a) 부피 속박전류 $\mathbf J_b$, (b) 측면 표면전류 $\mathbf K_b$ 를 구하고, (c) 이것이 어떤 친숙한 장치와 같은지 답하라.

**해설:**
(a) $\mathbf J_b=\nabla\times\mathbf M=\nabla\times(M_0\hat{\mathbf z})=0$ (균일). 부피전류 없음.

(b) 측면($\hat{\mathbf n}=\hat{\boldsymbol\rho}$): $\mathbf K_b=\mathbf M\times\hat{\mathbf n}=M_0\hat{\mathbf z}\times\hat{\boldsymbol\rho}=M_0\hat{\boldsymbol\phi}$. 표면을 따라 원주 방향으로 도는 전류.

(c) **솔레노이드**! 균일 자화 막대자석은 표면에 단위 길이당 $M_0$ 의 원주 전류가 흐르는 솔레노이드와 자기적으로 동일하다. 내부 $\mathbf B=\mu_0 M_0$ (이상 솔레노이드). 막대자석 = 분자전류 솔레노이드. 이것이 "자석 = 전류 고리" 의 거시적 증명.

</details>

<details>
<summary><b>[심화] 퀴리 법칙 유도</b></summary>

<br/>

자기 모멘트 $\mu$ 를 가진 $N$ 개의 독립 스핀(상자성)이 장 $B$, 온도 $T$ 에 있다. 고온·약장 극한($\mu B\ll k_BT$)에서 자화율이 $\chi_m=C/T$ 임을 보여라.

**해설:**
한 모멘트의 에너지 $E=-\mu B\cos\theta$. 볼츠만 분포로 평균 자화:
$$\langle\mu_z\rangle=\mu\,\mathcal L(x),\quad x=\frac{\mu B}{k_BT},\quad \mathcal L(x)=\coth x-\frac1x$$
(랑주뱅 함수, 고전). 약장 극한 $x\ll1$ 에서 $\mathcal L(x)\approx x/3$:
$$\langle\mu_z\rangle\approx\frac{\mu^2 B}{3k_BT}$$
자화 $M=N\langle\mu_z\rangle=\frac{N\mu^2 B}{3k_BT}$. $B=\mu_0 H$ 로 $M=\chi_m H$ 라 하면:
$$\chi_m=\frac{\mu_0 N\mu^2}{3k_BT}=\frac{C}{T},\quad C=\frac{\mu_0 N\mu^2}{3k_B}$$
**퀴리 법칙** $\chi_m\propto1/T$ 가 나온다. 물리: 고온일수록 열운동이 정렬을 방해해 자화율이 떨어진다. (주의: 진짜 양자 계산은 $\mu^2\to g^2\mu_B^2 J(J+1)$ 로 바뀌지만 $1/T$ 의존성은 동일.)

</details>

<details>
<summary><b>[논문 비평] "강자성은 자기 쌍극자-쌍극자 상호작용 때문"이라는 주장</b></summary>

<br/>

19세기적 직관: "막대자석들이 서로 끌려 정렬하듯, 원자 자석들이 자기 쌍극자 힘으로 서로 정렬해 강자성이 생긴다." 이 주장이 왜 *정량적으로* 틀렸는지, 강자성의 진짜 기원이 무엇인지 논하라.

**해설:**
**자릿수가 안 맞는다.** 두 원자 자기 쌍극자($\mu\sim\mu_B$) 사이 거리 $r\sim2$ Å 에서 쌍극자–쌍극자 상호작용 에너지:
$$E_{dd}\sim\frac{\mu_0\mu_B^2}{4\pi r^3}\sim k_B\times(\text{몇 K})$$
이것이 정렬을 만든다면 퀴리 온도가 *몇 켈빈* 이어야 한다. 그러나 철의 $T_c=1043$ K — 자릿수가 100~1000배 어긋난다. 자기력은 강자성을 *결코* 설명 못 한다.

**진짜 기원: 교환 상호작용(하이젠베르크, 1928).** 전자는 페르미온이라 파동함수가 반대칭이어야 한다(파울리). 두 전자 스핀이 평행하면 공간 파동함수가 반대칭 → 전자가 서로 멀리 떨어짐 → *쿨롱 반발 에너지가 낮아짐*. 즉 스핀 정렬이 쿨롱 에너지를 절약한다. 이 에너지 절약 $J$ 가 $k_B\times1000$ K 규모 — 쿨롱은 자기력보다 $\alpha^{-2}\sim10^4$ 배 강하므로 자릿수가 맞는다.

**핵심 통찰**: 강자성은 *자기* 현상이 아니라 *전기(쿨롱) + 양자통계(파울리)* 현상이다. 자기 모멘트는 *결과* 일 뿐 원인이 아니다. 이것이 보어–판 레이우언 정리(고전적으로 자성 불가능)와 정합한다 — 파울리 배타는 본질적으로 양자적이므로. 19세기 직관의 오류는 "자성을 자기력으로 설명하려 한 것" 자체에 있었다(→ L3 emergent-quantum-matter).

</details>

---
<div align="center">

[◀ 이전](./01-dielectrics-polarization.md) · [📚 README](../README.md) · [다음 ▶](./03-dispersion-refraction.md)

</div>
