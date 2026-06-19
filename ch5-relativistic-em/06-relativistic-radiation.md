# 복사의 상대론

*가속하는 전하가 빛을 낸다 — 그런데 전하가 거의 빛의 속도로 움직이면, 그 빛은 진행 방향으로 좁은 원뿔로 집중되고, 매질에서는 충격파(체렌코프)를 만들며, 자기장 속 원운동은 싱크로트론 광선을 쏜다.*

---

## 🎯 핵심 질문

Ch3-05에서 우리는 천천히 움직이는 전하의 쌍극자 복사($\sin\theta$ 도넛, 라모 공식)를 봤다. 그런데 전하가 *상대론적으로* 빠르면 무엇이 달라지는가?

이 문서의 질문: **임의로 운동하는 점전하의 퍼텐셜(리에나르-비헤르트)을 지연 시간에서 끌어내고 — 그 장에서 왜 상대론적 전하의 복사가 전방으로 $1/\gamma$ 각폭으로 집중되는지(빔 패턴) 유도하며 — 매질 속 초광속 전하의 체렌코프 복사와 자기장 속 싱크로트론 복사를 예측한다.** 복사 공식을 외우는 것과, 지연 퍼텐셜에서 빔 집중·체렌코프 각·싱크로트론 스펙트럼을 끌어내는 것은 다르다.

## 🌍 어디서 나타나나

- **싱크로트론 광원**: 방사광 가속기(포항 PLS, 유럽 ESRF)에서 상대론적 전자를 자기장으로 휘어 강력한 X선 생성. 빔 집중이 밝기의 원천.
- **체렌코프 검출기**: 입자물리 검출기(IceCube, 슈퍼-가미오칸데)에서 매질 속 초광속 하전입자가 내는 푸른 빛으로 입자 속도·방향 측정. 원자로 수조의 푸른 빛도 체렌코프.
- **천체물리 싱크로트론**: 전파은하, 펄사 성운(게성운), 활동은하핵 제트의 전파~X선 복사가 상대론적 전자의 싱크로트론. 편광·스펙트럼으로 자기장 진단.
- **방사 손실 한계**: 원형 전자가속기(LEP)에서 싱크로트론 복사 손실이 에너지 상한을 정함 — 그래서 고에너지는 선형가속기나 양성자로.

## 🔍 직관의 함정

**함정 1: "빠른 전하의 복사는 그냥 쌍극자 패턴이 커진 것이다."** 아니다. 정성적으로 다르다. 비상대론에서 $\sin\theta$ 도넛(가속 방향 수직 최대)이던 것이, 상대론에서는 *진행 방향* 앞으로 좁은 원뿔($\sim1/\gamma$)로 쏠린다. 도넛이 앞으로 찌그러진 헤드라이트 빔이 된다 — 관성계 변환(전조등 효과)의 결과.

**함정 2: "체렌코프는 입자가 빛보다 빠르니 상대성을 위반한다."** 아니다. 매질 속 *빛의 속도* 는 $c/n<c$ 다. 입자가 $c/n<v<c$ 면 매질광속보다 빠를 뿐, 진공광속 $c$ 는 넘지 않는다. 상대성은 멀쩡하다 — 음속을 넘는 비행기의 소닉붐과 정확히 같은 충격파 현상.

**함정 3: "지연 시간은 단순한 거리/속도 보정이다."** 아니다. 관측 시점의 장은 *지연 시점* 의 입자 상태에 의존하는데, 입자가 관측자를 향해 움직이면 지연 효과가 비선형적으로 누적된다. 리에나르-비헤르트 퍼텐셜의 분모 $(1-\hat{\mathbf n}\cdot\boldsymbol\beta)$ 가 이 효과를 담으며, 이것이 빔 집중과 도플러 청색이동의 근원이다.

## ⚙️ 제1원리 유도

**□ 1단계: 지연 퍼텐셜.** 임의 원천의 퍼텐셜은 지연 그린 함수로:
$$\phi(\mathbf r,t)=\frac1{4\pi\varepsilon_0}\int\frac{\rho(\mathbf r',t_r)}{|\mathbf r-\mathbf r'|}d^3r',\quad t_r=t-\frac{|\mathbf r-\mathbf r'|}{c}$$
지연 시간 $t_r$ 은 신호가 빛으로 도달하는 데 걸린 시간을 뺀 것.

**□ 2단계: 점전하 — 야코비안의 함정.** 점전하 $\rho=q\delta(\mathbf r'-\mathbf r_q(t'))$ 를 대입할 때, 지연 조건 때문에 적분에 야코비안이 생긴다. $\delta$ 함수의 변수변환에서:
$$\int\delta(t'-t_r)\,dt'\to\frac1{|1-\hat{\mathbf n}\cdot\boldsymbol\beta|}$$
여기서 $\boldsymbol\beta=\mathbf v/c$ (지연 시점), $\hat{\mathbf n}$ 은 전하→관측자 방향. 이 분모가 핵심.

**□ 3단계: 리에나르-비헤르트 퍼텐셜.** 결과:
$$\boxed{\phi=\frac1{4\pi\varepsilon_0}\frac{q}{(1-\hat{\mathbf n}\cdot\boldsymbol\beta)R}\bigg|_{t_r},\quad \mathbf A=\frac{\mu_0}{4\pi}\frac{q\mathbf v}{(1-\hat{\mathbf n}\cdot\boldsymbol\beta)R}\bigg|_{t_r}}$$
$R=|\mathbf r-\mathbf r_q|$. 분모 $(1-\hat{\mathbf n}\cdot\boldsymbol\beta)$ 가 전하가 관측자를 향할 때($\hat{\mathbf n}\cdot\boldsymbol\beta\to1$) 작아져 퍼텐셜이 *증폭* — 전방 집중의 씨앗. $\square$

**□ 4단계: 복사장.** 퍼텐셜을 미분해 가속도 의존 복사장($\propto1/R$)을 얻으면:
$$\mathbf E_{\text{rad}}=\frac{q}{4\pi\varepsilon_0 c}\frac{\hat{\mathbf n}\times[(\hat{\mathbf n}-\boldsymbol\beta)\times\dot{\boldsymbol\beta}]}{(1-\hat{\mathbf n}\cdot\boldsymbol\beta)^3 R}\bigg|_{t_r}$$
분모에 $(1-\hat{\mathbf n}\cdot\boldsymbol\beta)^3$ — 전방에서 폭발적 증강.

**□ 5단계: 빔 집중 각도.** 복사 세기 $\propto|\mathbf E_{\text{rad}}|^2\propto(1-\beta\cos\theta)^{-6}$ (전방 가속 시, $\theta$ 는 진행 방향 각). $\beta\to1$ 에서 분모가 $\theta=0$ 근처에서만 작다. $1-\beta\cos\theta\approx\frac12(1/\gamma^2+\theta^2)$ 로 전개하면, 세기가 반으로 떨어지는 각:
$$\theta_{1/2}\sim\frac1\gamma$$
**복사가 $1/\gamma$ 각폭의 전방 원뿔로 집중** — 상대론적 빔 패턴. $\gamma=10^4$ 면 각폭 $\sim10^{-4}$ rad. $\square$

**□ 6단계: 체렌코프 복사.** 매질(굴절률 $n$) 속에서 전하가 $v>c/n$ 로 움직이면, 각 지점에서 방출된 구면파가 *결맞게 간섭* 해 충격파면을 만든다(소닉붐의 빛 버전). 보강 조건(호이겐스):
$$\cos\theta_c=\frac{c/n}{v}=\frac1{n\beta}$$
$\theta_c$ 는 체렌코프 원뿔 각. $v>c/n$ 일 때만 ($\cos\theta_c\le1$) 존재. 측정된 $\theta_c$ 가 입자 속도를 준다 — 검출기의 원리. $\square$

**□ 7단계: 싱크로트론 복사.** 자기장 $\mathbf B$ 속 상대론적 전자는 원운동(가속도 $\perp v$)한다. 5단계 빔 집중으로, 관측자는 전자가 자신을 향하는 $1/\gamma$ 순간에만 짧은 펄스를 본다. 펄스 지속시간 $\Delta t\sim1/(\gamma^3\omega_c)$ ($\omega_c$ 사이클로트론 진동수). 푸리에 변환하면 임계 진동수까지 넓은 스펙트럼:
$$\omega_{\text{crit}}\sim\gamma^3\omega_c=\gamma^3\frac{eB}{\gamma m}=\gamma^2\frac{eB}{m}$$
$\gamma^2$ 증강 — GeV 전자가 자기장에서 X선·감마선을 낸다. 편광은 궤도면 내. $\square$

## 🧪 실험·관측 증거

- **싱크로트론 광원 스펙트럼**: 방사광 시설의 측정 스펙트럼이 임계 진동수 $\omega_{\text{crit}}\propto\gamma^2 B$ 예측과 정밀 일치. 빔 발산각 $\sim1/\gamma$ 직접 측정.
- **체렌코프 각 측정**: RICH 검출기에서 체렌코프 원뿔 각 $\cos\theta_c=1/(n\beta)$ 로 입자 속도 결정 → 질량 식별. 매일 입자물리 실험에서 작동.
- **게성운 편광**: 게성운의 싱크로트론 복사가 강하게 편광됨(궤도면 내) — 자기장 방향 진단. 상대론적 전자 + 자기장 그림의 천체적 확인.
- **방사 손실**: LEP에서 100 GeV 전자의 회당 에너지 손실 $\sim$ GeV, $P\propto\gamma^4$ 예측과 일치 — 원형 가속기 에너지 한계의 실측.

## 🔬 경계

- **복사반작용(아브라함-로런츠-디랙)**: 복사하는 전하가 자신의 장에서 받는 반작용력 $\propto\dddot{\mathbf r}$ 가 전선행해(pre-acceleration)·무모순해를 낳는 병리. 고전 이론의 근본 결함(→ Ch3-05, → L3).
- **양자 보정**: 임계 진동수의 광자 에너지가 전자 에너지에 근접하면($\hbar\omega\sim\gamma mc^2$) 고전 싱크로트론이 깨지고 양자 전기역학(비선형 콤프턴)이 필요(→ L3).
- **점전하 자기에너지 발산**: 모든 복사 계산의 배경에 점전하 장 에너지 발산 문제가 도사림 — 재규격화 요구.

## 🧬 횡단 원리

- **상대성·전조등 효과(L4)**: 빔 집중은 관성계 변환(애버레이션)의 직접 결과. 전하 정지계의 등방 쌍극자가 실험실계에서 전방 집중으로 보인다.
- **간섭·결맞음(L1 waves)**: 체렌코프는 구면파의 결맞은 보강간섭(호이겐스). 소닉붐·마하 원뿔과 같은 충격파 수학.
- **푸리에·시간-진동수 쌍대(L1)**: 싱크로트론의 짧은 펄스 → 넓은 스펙트럼은 시간-진동수 불확정성의 고전판. $\Delta t\cdot\Delta\omega\sim1$.

## 🪜 창발

- **L4 일반상대성**: 가속 전하 복사의 등가원리 미묘함(균일 가속 전하가 복사하는가) — 시공간 곡률과 복사의 관계로(→ L4).
- **L3 QED**: 싱크로트론·체렌코프의 양자 버전(광자 방출 확률, 비선형 콤프턴). 슈윙거의 강한 장 복사 공식으로.
- **L3 가속기·강한 장 물리**: $\gamma^4$ 방사 손실이 미래 가속기 설계(뮤온 충돌기, 선형가속기)를 강제. 극강 레이저장 속 복사가 QED 진공을 탐색.

## 📐 예측·반증

- **빔 각폭 예측**: 복사 원뿔 각폭 $\theta_{1/2}\sim1/\gamma$. 측정된 발산각이 이를 벗어나면 리에나르-비헤르트 형식 오류.
- **체렌코프 각 예측(반증)**: $\cos\theta_c=1/(n\beta)$, $v<c/n$ 이면 복사 없음(임계 속도). 임계 속도 이하에서 체렌코프 빛이 관측되면 이론 붕괴.
- **싱크로트론 스케일링**: $\omega_{\text{crit}}\propto\gamma^2$, 총 전력 $P\propto\gamma^4$. 다른 거듭제곱이 측정되면 복사장 형식 수정 필요.
- **수치 점검**: 아래에서 상대론적 가속 전하의 복사 각분포가 $\beta$ 증가에 따라 전방으로 집중됨을 확인.

### 실험 6: 상대론적 빔 패턴 — 전방 집중

```python
import numpy as np
import matplotlib.pyplot as plt

# 전방 가속(가속도 ∥ 속도) 시 복사 각분포 ∝ sin^2θ / (1 - β cosθ)^6  (가속∥속도 근사)
# 횡가속(싱크로트론, 가속⊥속도)은 다른 분포지만 둘 다 β→1에서 전방 집중
theta = np.linspace(-np.pi, np.pi, 1000)

def pattern_parallel(theta, beta):
    return np.sin(theta)**2 / (1 - beta*np.cos(theta))**6

fig = plt.figure(figsize=(12,5))

ax1 = fig.add_subplot(121, projection='polar')
for beta in [0.0, 0.5, 0.9, 0.99]:
    P = pattern_parallel(theta, beta)
    P = P/np.max(P)  # 정규화
    ax1.plot(theta, P, label=f'β={beta} (γ={1/np.sqrt(1-beta**2):.1f})')
ax1.set_title('복사 각분포: β↑ → 전방(θ=0) 집중')
ax1.legend(loc='lower right', fontsize=8)

# 빔 반각폭 ~ 1/γ 확인
ax2 = fig.add_subplot(122)
betas = np.linspace(0.5, 0.999, 60)
half_angles = []
for beta in betas:
    P = pattern_parallel(theta[theta>0], beta)
    th_pos = theta[theta>0]
    pk = np.argmax(P)
    half = np.max(P)/2
    # 피크 이후 반값 떨어지는 각
    after = th_pos[pk:]
    Pa = P[pk:]
    idx = np.argmin(np.abs(Pa - half))
    half_angles.append(after[idx])
gammas = 1/np.sqrt(1-betas**2)
ax2.loglog(gammas, half_angles, 'o', ms=3, label='수치 반각폭')
ax2.loglog(gammas, 1/gammas, '--', label='1/γ')
ax2.set_xlabel('γ'); ax2.set_ylabel('빔 반각폭 [rad]')
ax2.set_title('빔 각폭 ∝ 1/γ'); ax2.legend(); ax2.grid(alpha=0.3, which='both')
plt.tight_layout(); plt.show()
```

$\beta$ 가 1에 가까워질수록 복사가 전방($\theta=0$)으로 쏠리고, 빔 반각폭이 $1/\gamma$ 로 스케일됨을 확인한다 — 비상대론적 도넛이 상대론적 헤드라이트로 변하는 전조등 효과를 본다.

### 실험 7: 체렌코프 원뿔 각과 임계 속도

```python
import numpy as np
import matplotlib.pyplot as plt

c = 1.0
n = 1.33   # 물의 굴절률

beta = np.linspace(0.01, 0.999, 500)
v_thresh = 1/n   # 임계 속도 (β = 1/n)

# 체렌코프 각: cosθc = 1/(nβ), β > 1/n 일 때만 존재
cos_tc = 1/(n*beta)
valid = cos_tc <= 1.0
theta_c = np.full_like(beta, np.nan)
theta_c[valid] = np.degrees(np.arccos(cos_tc[valid]))

print(f"임계 속도 β_thresh = 1/n = {v_thresh:.4f}")
print(f"β=0.99 에서 체렌코프 각 = {np.degrees(np.arccos(1/(n*0.99))):.2f}°")

plt.figure(figsize=(8,4.5))
plt.plot(beta, theta_c, lw=2)
plt.axvline(v_thresh, ls='--', c='red', label=f'임계 β=1/n={v_thresh:.3f}')
plt.fill_betweenx([0,50], 0, v_thresh, alpha=0.1, color='gray')
plt.text(0.2, 25, '복사 없음\n(v < c/n)', ha='center')
plt.xlabel('β = v/c'); plt.ylabel('체렌코프 각 θc [도]')
plt.title('체렌코프 원뿔: v > c/n 에서만 발생, 각이 속도를 알려준다')
plt.legend(); plt.grid(alpha=0.3); plt.ylim(0, 50)
plt.show()
```

입자 속도가 매질광속 $c/n$ 을 넘는 순간($\beta>1/n$)부터 체렌코프 원뿔이 열리고, 그 각 $\cos\theta_c=1/(n\beta)$ 가 속도를 직접 알려줌을 확인한다 — 검출기가 입자를 식별하는 원리다.

## 🤔 다음 질문

상대론적 전자기를 모두 보았다 — 전기·자기의 통합, $F_{\mu\nu}$, 변환, 작용, $T^{\mu\nu}$, 복사. 그런데 지금까지는 모두 *진공* 이었다. 빛이 *매질* 속에 들어가면 무엇이 달라지는가? 유전체의 분극은 어떻게 $\mathbf D$ 장을 정의하고, 속박전하와 자유전하를 어떻게 분리하는가? 다음 챕터에서 매질 속 전자기를 본다 — 빛이 느려지고, 굴절하고, 분산하는 세계로.

---

🧩 **Principle** — 리에나르-비헤르트 퍼텐셜의 분모 $(1-\hat{\mathbf n}\cdot\boldsymbol\beta)$ 가 상대론적 빔 집중($\theta\sim1/\gamma$)을 낳고, 매질 속 $v>c/n$ 이 체렌코프 원뿔($\cos\theta_c=1/n\beta$)을, 자기장 속 원운동이 싱크로트론($\omega_{\text{crit}}\propto\gamma^2 B$, $P\propto\gamma^4$)을 만든다.

🔬 **Boundary** — 복사반작용(아브라함-로런츠-디랙)의 전선행해 병리, 양자 보정($\hbar\omega\sim\gamma mc^2$), 점전하 자기에너지 발산.

🪜 **Emergence** — 가속 전하 복사의 등가원리 미묘함(L4 GR), 비선형 콤프턴·강한 장 복사(L3 QED), $\gamma^4$ 손실이 미래 가속기·극강 레이저 물리를 강제(L3).

## 📝 연습문제

<details>
<summary><b>[기초] 체렌코프 임계 속도</b></summary>

물($n=1.33$)과 공기($n\approx1.0003$)에서 체렌코프 복사가 시작되는 입자의 최소 속도(에너지)를 비교하라. 왜 원자로 수조는 푸르게 빛나지만 공기 중에서는 거의 안 보이는가?

**해설**: 임계 속도 $\beta_{\min}=1/n$. 물: $\beta_{\min}=1/1.33\approx0.75$ → $\gamma\approx1.5$, 전자라면 운동에너지 $\sim0.26$ MeV. 베타선(MeV급)이 쉽게 초과 → 강한 체렌코프, 푸른 빛. 공기: $\beta_{\min}=1/1.0003\approx0.9997$ → $\gamma\approx40$, 전자 $\sim20$ MeV 이상 필요. 게다가 공기는 밀도가 낮아 단위거리당 광자 수가 적다. 따라서 원자로 수조(물, 낮은 임계, 많은 베타선)는 뚜렷한 푸른 빛, 공기 중에서는 극히 고에너지 우주선에서만 미약하게(대기 체렌코프 망원경이 이를 검출). 푸른 색은 체렌코프 스펙트럼이 단파장(청색)으로 갈수록 강하기 때문($dN/d\lambda\propto1/\lambda^2$).

</details>

<details>
<summary><b>[심화] 싱크로트론 방사 손실의 $\gamma^4$ 스케일링</b></summary>

상대론적 라모 공식에서 횡가속(원운동) 시 복사 전력이 $P\propto\gamma^4$ 임을 유도하고, 이것이 왜 원형 전자가속기의 에너지 한계를 정하는지 논하라.

**해설**: 상대론적 라모: $P=\frac{q^2\gamma^6}{6\pi\varepsilon_0c^3}[\dot{\boldsymbol\beta}^2-(\boldsymbol\beta\times\dot{\boldsymbol\beta})^2]$. 횡가속(원운동)에서 $\dot{\boldsymbol\beta}\perp\boldsymbol\beta$ 이므로 $(\boldsymbol\beta\times\dot{\boldsymbol\beta})^2=\beta^2\dot\beta^2$, 괄호 $=\dot\beta^2(1-\beta^2)=\dot\beta^2/\gamma^2$. 따라서 $P\propto\gamma^6\cdot\gamma^{-2}\dot\beta^2=\gamma^4\dot\beta^2$. 원운동 구심가속도 $a=v^2/r\approx c^2/r$ (고정 반지름)에서 $P\propto\gamma^4/r^2$. 손실은 회당 $\Delta E\propto\gamma^4/r=E^4/(m^4r)$. 의미: 에너지의 *4제곱* 으로 손실이 폭증하고, 전자는 가벼워($m$ 작아) 같은 에너지에서 양성자보다 $\sim10^{13}$ 배 더 손실. 그래서 (1) 고에너지 전자는 선형가속기(원운동 없음)로, (2) 원형은 무거운 양성자(LHC)로, (3) 또는 거대한 반지름 $r$ 로 손실을 줄인다. 싱크로트론 손실이 입자물리 가속기 설계의 근본 제약이다.

</details>

<details>
<summary><b>[논문 비평] 균일 가속 전하는 복사하는가 — 등가원리의 역설</b></summary>

"등가속도로 움직이는 전하가 복사하는가?"는 한 세기 넘게 논쟁이다. 자유낙하(중력장 속 정지)와 등가속(중력 없는 가속)이 등가원리로 같다면, 정지 전하는 복사 안 하니 자유낙하 전하도 안 해야 하지 않는가? 이 역설을 비평하라.

**해설**: *역설의 구조* — 등가원리: 등가속 관성계 ≈ 균일 중력장. 정지 전하는 복사 안 함 → 자유낙하(국소 관성계에서 정지) 전하도 복사 안 함? 그러나 등가속 전하는 라모 공식상 $P\ne0$ 으로 복사하는 듯. 모순? *해소* — (1) 복사는 관성계 의존적 개념이다. 등가속 전하와 *함께 가속하는* 좌표계(린들러 좌표)에서는 복사장이 가속 지평선 너머로 가버려 동행 관측자는 복사를 못 본다. 정지 관성 관측자는 복사를 본다. (2) "복사"는 원거리장의 $1/r$ 항이 에너지를 무한대로 나르는가로 정의되며, 이는 전체 시공간 구조(지평선 포함)에 의존. (3) 등가원리는 *국소적* (한 점, 한 순간)이지만 복사는 *비국소적* (전 공간의 장)이라, 국소 등가원리를 비국소 복사에 곧장 적용하면 안 된다. *비평* — 이 역설은 "복사가 절대적 사실이 아니라 관측자·좌표 의존적"이라는 깊은 진실을 드러낸다. Fulling-Davies-Unruh 효과(가속 관측자가 진공을 열복사로 봄)와 같은 뿌리. 고전적으로도 미묘하고, 양자(언루 온도)에서 더 깊어진다. 교훈: "전하가 복사하는가"는 "누가 보는가"를 명시해야 답할 수 있는 질문이며, 등가원리의 국소성과 복사의 비국소성이 충돌하는 지점이다.

</details>

---
<div align="center">

[◀ 이전](./05-stress-energy-tensor.md) · [📚 README](../README.md) · [다음 ▶](../ch6-media/01-dielectrics-polarization.md)

</div>
