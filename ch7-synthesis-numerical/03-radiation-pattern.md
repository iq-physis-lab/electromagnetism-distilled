# 복사 패턴 계산 — 쌍극자·라모·배열 안테나

*"안테나가 전파를 쏜다" 고 **말하는 것** 과, 진동 쌍극자의 원거리장 $\propto\sin\theta/r$ 를 극좌표 도넛으로 그리고, 라모 총전력을 입체각 적분으로 복원하며, 배열의 위상을 돌려 빔을 *조향*하는 것은 다르다.*

---

## 🎯 핵심 질문

가속하는 전하는 빛을 낸다 — 라모 공식 $P=\dfrac{q^2a^2}{6\pi\varepsilon_0c^3}$ 가 그것을 말한다(→ [Ch3-05](../ch3-light-inevitable/05-radiation.md)). 진동 쌍극자의 복사장은 거리에 $1/r$ 로 떨어지고, 각도에 $\sin\theta$ 로 분포한다. 우리는 이것을 *유도*했다.

**그 패턴을 어떻게 *그리고*, 정량적으로 검증하며, 여러 원천을 합쳐 설계하는가?**

이 문서는 복사를 계산 가능한 대상으로 만든다.

- **쌍극자 도넛**: $\sin\theta$ 각분포를 극좌표·3D 로 시각화하고, 왜 축($\theta=0$) 방향으로는 복사가 0 인지.
- **라모 적분 복원**: 미분 전력 $dP/d\Omega \propto \sin^2\theta$ 를 전 입체각에 적분해 총전력의 $\sin^2$ 의 평균 $=2/3$ 인자를 수치로 확인.
- **배열 안테나(array factor)**: $N$ 개 원천의 위상차가 만드는 **간섭 → 빔 조향·집속**. 위상배열 레이더·5G 빔포밍의 원리.

---

## 🌍 어디서 나타나나

복사 패턴은 전파를 다루는 모든 곳의 언어다.

- **방송·통신 안테나**: 다이폴·야기·혼·파라볼라의 이득(gain)·방사 패턴. 셀룰러 기지국의 섹터 안테나.
- **위상배열 레이더**: 기계적 회전 없이 *전자적으로* 빔을 돌리는 군용·기상 레이더. 각 소자의 위상만 조절.
- **5G·MIMO 빔포밍**: 수십~수백 안테나 소자가 사용자 방향으로 빔을 집속 — 같은 array factor 수학.
- **전파천문·VLBI**: 분산된 전파망원경 배열이 *수신* 측에서 같은 간섭 원리로 초고해상도 합성.
- **음향·초음파**: 음향 변환기 배열, 의료 초음파 빔포밍 — 파동이면 같은 수학.
- **싱크로트론·자유전자레이저**: 상대론적 전자의 복사 패턴이 전방 집중(→ [Ch5-06](../ch5-relativistic-em/06-relativistic-radiation.md)).

공통 구조: **개별 원천의 복사장 × 배열의 간섭 = 전체 패턴**(element pattern × array factor).

---

## 🔍 직관의 함정

**함정 1 — "쌍극자는 모든 방향으로 똑같이 쏜다."** 아니다. 진동 방향($\theta=0$, 축)으로는 복사가 **정확히 0**이다. 가속도 벡터에 수직인 적도면($\theta=90°$)에서 최대. 복사장은 $\hat n\times(\hat n\times\dot{\mathbf p})$ 라서 가속도의 *횡성분*만 복사한다 — 축 방향엔 횡성분이 없다.

**함정 2 — "원거리장도 $1/r^2$ 로 떨어진다(쿨롱처럼)."** 정적장·근접장은 $1/r^2,1/r^3$ 이지만 **복사장은 $1/r$**. 그래서 전력 밀도(포인팅)는 $1/r^2$, 구면 적분하면 거리에 무관한 일정 총전력 — 에너지가 무한히 멀리 *실려 나간다*. 이것이 복사의 정의(→ [Ch3-04](../ch3-light-inevitable/04-energy-momentum.md)).

**함정 3 — "안테나를 많이 쓰면 그냥 더 세진다."** 세지기도 하지만 핵심은 *방향성*. $N$ 소자 배열은 총전력을 $N$ 배가 아니라, 빔 방향으로 집중해 그 방향 강도를 $N^2$ 배(coherent)로 만들고 다른 방향은 상쇄한다 — 간섭이지 단순 합이 아니다.

**함정 4 — "패턴은 안테나 모양만으로 정해진다."** 송신 패턴 = 수신 패턴(상반정리, reciprocity). 그리고 배열에선 *위상*이 모양만큼 중요하다 — 같은 하드웨어로 위상만 바꿔 빔을 조향한다(위상배열).

---

## ⚙️ 제1원리 유도

**□ 1단계 — 진동 쌍극자의 원거리 복사장.**

지연 퍼텐셜(→ [Ch3-05](../ch3-light-inevitable/05-radiation.md))에서 진동 쌍극자 $\mathbf p(t)=p_0\cos\omega t\,\hat z$ 의 원거리장($r\gg\lambda$)은

$$\mathbf E_{\text{rad}} = \frac{\mu_0\,\ddot p}{4\pi r}\sin\theta\,\hat\theta = -\frac{\mu_0\,p_0\omega^2\cos[\omega(t-r/c)]}{4\pi r}\sin\theta\,\hat\theta,$$

$\mathbf B_{\text{rad}}=\hat r\times\mathbf E/c$. 핵심 인자 **$\sin\theta$**(각분포)와 **$1/r$**(거리), 그리고 가속도 $\ddot p\propto\omega^2$(주파수 제곱 → 하늘이 파란 이유, 레일리 산란).

**□ 2단계 — 복사 강도(미분 전력).**

포인팅 벡터 시간평균 $\langle\mathbf S\rangle = \dfrac{|\mathbf E_{\text{rad}}|^2}{2\mu_0 c}\hat r$. 입체각당 전력:

$$\frac{dP}{d\Omega} = r^2\langle S\rangle = \frac{\mu_0\,p_0^2\,\omega^4}{32\pi^2 c}\sin^2\theta \;\propto\; \boxed{\sin^2\theta}.$$

$r$ 가 사라진다 — 전력은 거리에 무관. 각분포는 $\sin^2\theta$: 적도 최대, 축 0. $\square$

**□ 3단계 — 라모 총전력: 입체각 적분.**

$$P = \oint\frac{dP}{d\Omega}d\Omega = \frac{\mu_0 p_0^2\omega^4}{32\pi^2 c}\int_0^{2\pi}\!\!d\varphi\int_0^\pi \sin^2\theta\,\sin\theta\,d\theta.$$

핵심 적분 $\displaystyle\int_0^\pi\sin^3\theta\,d\theta = \frac43$, $\varphi$ 적분 $2\pi$:

$$P = \frac{\mu_0 p_0^2\omega^4}{32\pi^2 c}\cdot 2\pi\cdot\frac43 = \frac{\mu_0\,p_0^2\,\omega^4}{12\pi c}.$$

가속도 진폭 $a$ 와 전하 $q$ 로 다시 쓰면($p_0\omega^2 = q\,a$ 의 진폭, 시간평균 인자 정리) 점전하 라모 $P=\dfrac{q^2a^2}{6\pi\varepsilon_0 c^3}$ 와 일치. **$\sin^2\theta$ 의 입체각 평균 $=2/3$**(즉 $\langle\sin^2\theta\rangle=\frac{1}{4\pi}\int\sin^2\theta\,d\Omega=\frac23$)가 그 $2/3$ 인자다. $\square$

**□ 4단계 — 배열 인자(array factor): 간섭의 분리.**

같은 쌍극자 $N$ 개를 $x$ 축에 간격 $d$ 로 놓고, $n$ 번째에 위상 $n\beta$ 를 준다. 관측 방향 $\theta$(배열 축에서)로의 원거리장은 각 소자 기여의 합. 경로차 → 위상차 $kd\cos\theta$:

$$\mathbf E_{\text{tot}} = \mathbf E_{\text{single}}\cdot\underbrace{\sum_{n=0}^{N-1}e^{jn(kd\cos\theta+\beta)}}_{\text{array factor }AF}.$$

**전체 패턴 = 소자 패턴 × 배열 인자.** 등비급수 합:

$$AF = \frac{1-e^{jN\psi}}{1-e^{j\psi}},\quad \psi=kd\cos\theta+\beta,\qquad |AF| = \left|\frac{\sin(N\psi/2)}{\sin(\psi/2)}\right|.$$

$\psi=0$ 일 때 $|AF|=N$(완전 보강), 최대 강도는 $N^2$. $\square$

**□ 5단계 — 빔 조향과 집속.**

주빔은 $\psi=0$, 즉 $kd\cos\theta_0 + \beta = 0$ 에서 일어난다:

$$\cos\theta_0 = -\frac{\beta}{kd}.$$

**위상차 $\beta$ 만 바꾸면** 주빔 방향 $\theta_0$ 가 이동한다 — 기계적 회전 없이 전자적 조향(위상배열). $\beta=0$ 이면 **브로드사이드**(배열에 수직, $\theta_0=90°$), $\beta=-kd$ 면 **엔드파이어**(배열 축 방향). 소자가 많을수록 주빔이 좁아진다(분해능 $\propto\lambda/(Nd)$). $\square$

**□ 6단계 — 지향성(directivity).**

$$D = \frac{\text{최대 복사강도}}{\text{평균 복사강도}} = \frac{4\pi (dP/d\Omega)_{\max}}{P}.$$

단일 쌍극자: $D=\dfrac{4\pi\cdot1}{(8\pi/3)}=1.5$(=1.76 dBi). $N$ 소자 균일배열: 대략 $D\approx N$(좁아진 빔만큼 이득). $\square$

---

## 🧪 실험·관측 증거

### 실험 9: 쌍극자 복사 패턴 (극좌표 도넛)

$\sin^2\theta$ 강도(전력)와 $\sin\theta$ 진폭을 극좌표로.

```python
import numpy as np
import matplotlib.pyplot as plt

theta = np.linspace(0, 2*np.pi, 720)
amp   = np.abs(np.sin(theta))        # |E| ∝ sinθ
power = np.sin(theta)**2             # dP/dΩ ∝ sin²θ

fig, ax = plt.subplots(1, 2, figsize=(10, 4.5), subplot_kw={'projection':'polar'})
ax[0].plot(theta, amp, lw=2); ax[0].set_title('진폭 |E| ∝ sinθ', va='bottom')
ax[1].plot(theta, power, lw=2, color='crimson')
ax[1].set_title('복사강도 dP/dΩ ∝ sin²θ', va='bottom')
for a in ax:
    a.set_theta_zero_location('N')   # θ=0 위쪽(쌍극자 축)
    a.grid(alpha=0.4)
plt.tight_layout(); plt.show()
# → 축(위/아래) 방향 0, 적도(좌/우) 최대 = 단면이 도넛
```

축($\theta=0,\pi$)에서 정확히 0, 적도에서 최대 — 도넛 단면이다.

### 실험 10: 3D 도넛 가시화

```python
import numpy as np
import matplotlib.pyplot as plt

theta = np.linspace(0, np.pi, 80)
phi   = np.linspace(0, 2*np.pi, 80)
T, P = np.meshgrid(theta, phi)
R = np.sin(T)**2                       # dP/dΩ ∝ sin²θ (축대칭)
X = R*np.sin(T)*np.cos(P)
Y = R*np.sin(T)*np.sin(P)
Z = R*np.cos(T)

fig = plt.figure(figsize=(6,5)); ax = fig.add_subplot(111, projection='3d')
ax.plot_surface(X, Y, Z, cmap='plasma', linewidth=0, antialiased=True)
ax.set_title('쌍극자 복사 패턴 (z축 진동) — 도넛'); ax.set_box_aspect([1,1,0.9])
plt.tight_layout(); plt.show()
# → z축(쌍극자 축) 따라 패인 도넛, 적도에서 가장 두껍다
```

### 실험 11: 라모 총전력 — $\sin^2\theta$ 적분으로 $2/3$ 복원

수치 적분으로 $\langle\sin^2\theta\rangle=2/3$ 와 지향성 1.5 를 확인.

```python
import numpy as np
from scipy import integrate

# ∮ sin²θ dΩ = ∫₀^{2π}dφ ∫₀^π sin²θ·sinθ dθ
theta = np.linspace(0, np.pi, 100001)
integral_theta = integrate.simpson(np.sin(theta)**2 * np.sin(theta), theta)
total = 2*np.pi * integral_theta
print(f"∮ sin²θ dΩ = {total:.6f}   (이론 8π/3 = {8*np.pi/3:.6f})")

avg = total / (4*np.pi)
print(f"⟨sin²θ⟩ = {avg:.6f}   (이론 2/3 = {2/3:.6f})")

D = 4*np.pi * 1.0 / total           # 최대값 1, 지향성
print(f"지향성 D = {D:.4f}   (이론 1.5)")
# → 8.3776, 0.6667, 1.5000 으로 이론 일치
```

### 실험 12: 배열 인자 — 소자 수와 빔 폭

$N$ 을 키우며 주빔이 좁아지는 것을 본다(브로드사이드, $\beta=0$).

```python
import numpy as np
import matplotlib.pyplot as plt

def array_factor(N, d_over_lambda, beta, theta):
    k_d = 2*np.pi*d_over_lambda
    psi = k_d*np.cos(theta) + beta
    # |sin(Nψ/2)/sin(ψ/2)| 안정 계산
    num = np.sin(N*psi/2); den = np.sin(psi/2)
    af = np.where(np.abs(den) < 1e-12, N, num/den)
    return np.abs(af) / N            # 정규화 (최대 1)

theta = np.linspace(0, 2*np.pi, 1440)
plt.figure(figsize=(6,6)); ax = plt.subplot(111, projection='polar')
for N in [2, 4, 8, 16]:
    af = array_factor(N, d_over_lambda=0.5, beta=0.0, theta=theta)
    ax.plot(theta, af, lw=1.5, label=f'N={N}')
ax.set_theta_zero_location('N'); ax.set_title('배열 인자: N 클수록 빔 좁아짐 (브로드사이드)')
ax.legend(loc='lower right', bbox_to_anchor=(1.15,0)); plt.tight_layout(); plt.show()
# → N 증가 → 주빔 폭 감소, 사이드로브 증가
```

### 실험 13: 빔 조향 — 위상차로 방향 돌리기

$\beta$ 만 바꿔 주빔 방향이 이동함을 확인($N=8$, $d=\lambda/2$).

```python
import numpy as np
import matplotlib.pyplot as plt

theta = np.linspace(0, 2*np.pi, 1440)
plt.figure(figsize=(6,6)); ax = plt.subplot(111, projection='polar')
for beta_deg, lbl in [(0,'β=0 (90°)'), (-90,'β=-90° '), (-180,'β=-180° (endfire)')]:
    beta = np.deg2rad(beta_deg)
    af = array_factor(8, 0.5, beta, theta)
    ax.plot(theta, af, lw=1.5, label=lbl)
    # 예측 주빔: cosθ0 = -β/(kd), kd=π
    if abs(beta) <= np.pi:
        th0 = np.arccos(-beta/np.pi)
        print(f"β={beta_deg}° → 예측 주빔 θ0 = {np.rad2deg(th0):.1f}°")
ax.set_theta_zero_location('N'); ax.set_title('빔 조향: 위상차 β 만으로 방향 이동')
ax.legend(loc='lower right', bbox_to_anchor=(1.2,0)); plt.tight_layout(); plt.show()
# → β=0: 90°(±), β=-90°: 60°, β=-180°: 0°(endfire)
```

### 실험 14: 전체 패턴 = 소자 × 배열

```python
import numpy as np
import matplotlib.pyplot as plt

theta = np.linspace(0, 2*np.pi, 1440)
element = np.abs(np.sin(theta))                       # 쌍극자 소자 패턴
af = array_factor(6, 0.5, 0.0, theta)                 # 배열 인자
total = element * af
total /= total.max()

ax = plt.subplot(111, projection='polar')
ax.plot(theta, element/element.max(), '--', label='소자(쌍극자)')
ax.plot(theta, af, ':', label='배열 인자')
ax.plot(theta, total, lw=2, label='전체 = 곱')
ax.set_theta_zero_location('N'); ax.set_title('패턴 곱셈 정리: 전체 = 소자 × 배열')
ax.legend(loc='lower right', bbox_to_anchor=(1.25,0)); plt.tight_layout(); plt.show()
```

**실측 증거**: 안테나 패턴은 무반향실(anechoic chamber)에서 직접 측정되며, 측정 패턴이 $\sin\theta$ 쌍극자·계산된 array factor 와 정밀히 일치한다. 위상배열 레이더(AEGIS, 기상 레이더)는 위상만으로 밀리초 단위 빔 조향을 실현 — array factor 의 직접 응용. 전파천문 VLBI 는 같은 간섭 원리로 사건지평선망원경(EHT)의 블랙홀 영상을 합성했다.

---

## 🔬 경계

- **점쌍극자 근사**: 위 식은 안테나 크기 $\ll\lambda$ 가정. 실제 안테나는 전류분포(반파장 다이폴은 $\cos[(\pi/2)\cos\theta]/\sin\theta$)를 적분해야 한다.
- **근접장 무시**: 원거리장($r\gg\lambda$)만 다뤘다. 근접장($1/r^2,1/r^3$)은 에너지를 저장만 하고 복사 안 함 — 안테나 매칭·결합에 중요.
- **사이드로브·격자로브**: $d>\lambda/2$ 면 원치 않는 방향에 주빔만큼 센 격자로브(grating lobe)가 생긴다 — 위상배열 설계의 근본 제약.
- **상호결합**: 소자가 가까우면 서로의 장에 영향(mutual coupling), 단순 곱셈 정리가 깨진다.
- **물리의 경계 — 복사반작용**: 복사하는 전하는 에너지를 잃으며 그 반작용(아브라함–로런츠 힘 $\propto\dddot{\mathbf r}$)이 도주해(runaway)·전인과(pre-acceleration) 같은 병리를 낳는다 — 고전 전자기가 깨지고 QED 가 필요한 곳(→ README 🟡, → [04-qed-bridge](./04-qed-bridge.md)).

---

## 🧬 횡단 원리

- **간섭 = 중첩원리**: array factor 는 선형 맥스웰의 중첩(→ [Ch1-02](../ch1-field-ontology/02-charge-and-coulomb.md))의 직접 결과. 같은 수학이 이중슬릿·회절격자·결정 회절(브래그)을 지배.
- **상반정리(reciprocity)**: 송신 패턴 = 수신 패턴은 맥스웰의 시간반전 대칭(과 로런츠 상반성)의 표현 — 대칭이 측정 가능량을 묶는다(→ L0 symmetry).
- **푸리에 쌍대성**: array factor 는 소자 위치분포의 *푸리에 변환*이다. 안테나 개구(aperture)와 원거리 패턴이 푸리에 쌍 — 개구가 넓을수록 빔이 좁다(불확정성 관계의 친척, → L0 measurement).
- **$\omega^4$ 의존 = 차원 논증**: 라모의 주파수 제곱(전력은 $\omega^4$)은 차원분석으로 거의 강제된다(→ [Ch6-05](../ch6-media/05-waveguide-plasma.md) 의 차원 논증, 레일리 산란·하늘색).

---

## 🪜 창발

- **상대론적 빔 패턴**: 빛에 가까운 전하의 복사는 진행 방향으로 강하게 집중($1/\gamma$ 원뿔) — 싱크로트론·자유전자레이저(→ [Ch5-06](../ch5-relativistic-em/06-relativistic-radiation.md), → L4).
- **광자로서의 복사**: 고전 복사장은 양자화하면 광자의 흐름; 안테나 패턴은 광자 검출 확률분포가 된다(→ [04-qed-bridge](./04-qed-bridge.md), → L3 QFT). 단일 광자도 간섭한다.
- **간섭계 천문학·중력파**: 같은 위상 간섭 수학이 LIGO 의 마이컬슨 간섭계, EHT 의 전파 합성에서 — 파동이면 무대가 바뀌어도 같은 원리(→ L4).
- **메타표면·재구성 가능 안테나**: array factor 를 픽셀 단위로 프로그래밍하는 메타물질이 차세대 통신(→ 응집물질·포토닉스).

---

## 📐 예측·반증

- **반증 가능 예측 1**: 쌍극자 축($\theta=0$) 방향 복사강도는 정확히 0. 측정·시뮬레이션에서 축 방향에 유의미한 복사가 나오면 점쌍극자 모델이 틀렸거나(유한 크기) 다른 다극자 성분 존재.
- **반증 가능 예측 2**: 단일 쌍극자 지향성 $D=1.5$(1.76 dBi). 실험 11 이 다른 값을 주면 적분/코드 오류.
- **반증 가능 예측 3**: 브로드사이드 $N$ 소자 배열의 빔폭(첫 영점)은 $\approx 2\arcsin(\lambda/Nd)$ — $N$ 에 반비례. 빔폭이 $N$ 에 안 줄면 배열 인자 오류.
- **반증 가능 예측 4**: $d>\lambda/2$, 브로드사이드에서 격자로브가 $\theta$ 의 다른 각에 출현. $d=\lambda$ 면 엔드파이어 방향에 주빔과 같은 크기의 로브. 안 나타나면 array factor 주기성 오류.
- **반증 가능 예측 5**: 라모 전력 $\propto\omega^4$ → 진동수 2배면 전력 16배. 산란 단면이 $\omega^4$ 가 아니면(레일리) 모델 밖.

---

## 🤔 다음 질문

복사 패턴을 고전적으로 *완전히* 계산했다. 그런데 전파를 충분히 약하게 줄이면 — 검출기는 연속적 세기가 아니라 *띄엄띄엄한 클릭*(광자)을 본다. 안테나 패턴은 그때 광자 *확률분포*가 된다. 그리고 복사하는 전하의 반작용은 고전적으로 병리적이다. 이 둘은 같은 곳을 가리킨다: **장은 양자화되어야 한다.** 다음 문서(→ [04-qed-bridge](./04-qed-bridge.md))에서 $A_\mu$ 의 양자화·광자·진공의 비어있지 않음(영점요동)을 예고하고, 게이지 원리가 어떻게 QED 로 이어지는지 — L3 로의 다리를 놓는다.

---

🧩 **Principle** — 진동 쌍극자의 원거리장 $\propto\sin\theta/r$ 에서 복사강도 $dP/d\Omega\propto\sin^2\theta$ 가 나오고, 입체각 적분의 $\langle\sin^2\theta\rangle=2/3$ 가 라모 총전력을 복원한다; 여러 원천의 위상 간섭(array factor)이 빔을 조향·집속한다.

🔬 **Boundary** — 점쌍극자·원거리 근사는 유한 안테나·근접장·상호결합 앞에서 보정이 필요하고, $d>\lambda/2$ 는 격자로브를 부른다; 복사하는 전하의 반작용(아브라함–로런츠)은 고전적으로 병리적이라 QED 를 요구한다.

🪜 **Emergence** — 같은 간섭 수학이 상대론적 빔 집중(→ L4), 광자로서의 복사(→ L3 QED), 간섭계 천문학·중력파(→ L4), 메타표면 빔포밍으로 올라간다; array factor 는 개구분포의 푸리에 변환이다.

---

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 쌍극자 방향성</b></summary>

<br/>

**문제**: $z$ 축으로 진동하는 쌍극자에 대해 (a) 복사강도가 최대인 방향과 0 인 방향은? (b) $\theta=30°$ 와 $\theta=90°$ 에서 복사강도(전력)의 비는? (c) 진동수를 2배로 하면 총복사전력은 몇 배?

**풀이**:
(a) $dP/d\Omega\propto\sin^2\theta$. 최대: $\theta=90°$(적도면, $xy$ 평면). 0: $\theta=0,180°$(쌍극자 축 방향).

(b) $\dfrac{\sin^2 30°}{\sin^2 90°}=\dfrac{(1/2)^2}{1^2}=\dfrac14$. 30° 방향은 적도의 1/4 세기.

(c) 라모 $P\propto\omega^4$(또는 $p_0^2\omega^4$, 진폭 고정 시). $\omega\to2\omega$ → $P\to 2^4=16$ 배.

</details>

<details>
<summary><b>🟡 심화 — 2소자 배열의 빔 방향</b></summary>

<br/>

**문제**: 간격 $d=\lambda/2$ 인 2소자 배열. (a) 동위상($\beta=0$)일 때 주빔과 영점 방향은(배열 축에서 $\theta$)? (b) $\beta=-\pi$(반대위상)일 때는? (c) 이 둘이 각각 브로드사이드·엔드파이어인 이유를 array factor $\psi=kd\cos\theta+\beta$ 로 설명하라.

**풀이**:
$kd=2\pi\cdot\tfrac{\lambda/2}{\lambda}=\pi$. $|AF|=|\sin(\psi)/\sin(\psi/2)|=2|\cos(\psi/2)|$ ($N=2$).

(a) $\beta=0$: $\psi=\pi\cos\theta$. 주빔 $\psi=0\Rightarrow\cos\theta=0\Rightarrow\theta=90°$(브로드사이드). 영점 $\cos(\psi/2)=0\Rightarrow\psi=\pm\pi\Rightarrow\cos\theta=\pm1\Rightarrow\theta=0°,180°$(축 방향).

(b) $\beta=-\pi$: $\psi=\pi\cos\theta-\pi=\pi(\cos\theta-1)$. 주빔 $\psi=0\Rightarrow\cos\theta=1\Rightarrow\theta=0°$(엔드파이어). 영점 $\psi=-\pi\Rightarrow\cos\theta=0\Rightarrow\theta=90°$.

(c) 동위상이면 배열에 수직 방향($\theta=90°$)으로 두 소자의 경로차가 0 → 보강(브로드사이드). 반대위상이면 축 방향($\theta=0$)에서 경로차 $\lambda/2$ 가 위상차 $\pi$ 를 상쇄해 보강(엔드파이어). 위상차가 기하 경로차를 *상쇄*하는 방향이 주빔.

</details>

<details>
<summary><b>🔴 논문 비평 — 슈퍼게인 안테나의 한계</b></summary>

<br/>

**문제**: 이론상 작은 배열로도 *임의로 좁은* 빔(슈퍼게인, supergain)을 만들 수 있다는 주장이 있다. (a) array factor 수학상 왜 그것이 가능해 보이는가? (b) 실무에서 슈퍼게인이 거의 쓰이지 않는 근본 이유(Q 인자·대역폭·손실·공차)를 논하라. (c) 안테나 이득에 근본 한계가 있는가(채우(Chu) 한계)?

**풀이 요지**:
(a) array factor 는 소자 위치·진폭·위상의 자유로운 조합이므로, 수학적으로는 소자 간격을 좁히고 진폭에 큰 교번 가중(superdirective taper)을 주면 빔폭을 회절한계 아래로 줄일 수 있다. 이론적 지향성엔 상한이 없어 보인다.

(b) 실무 장벽: (i) **극단적 전류**: 슈퍼게인은 인접 소자에 거대한 반대위상 전류를 요구 → 작은 알짜 복사에 비해 *저장 에너지*가 폭증 → **Q 인자(저장/복사)** 가 천문학적. (ii) **좁은 대역폭**: 높은 Q ↔ 좁은 대역(Q∼1/대역폭). 광대역 통신엔 무용. (iii) **저항 손실**: 큰 순환 전류가 도체 저항에서 열로 소산 → 실제 *이득*(효율 포함)은 오히려 떨어짐. (iv) **공차 민감도**: 위상/진폭 오차에 극도로 민감 — 제조 불가능 수준의 정밀도 요구.

(c) **채우–해링턴 한계**: 반지름 $a$ 구에 들어가는 안테나의 최소 $Q$ 는 $Q\gtrsim 1/(ka)^3 + 1/(ka)$ 로 하한이 있다($k=2\pi/\lambda$). 즉 *크기 대비* 대역폭–이득 곱에 근본 한계가 존재 — 작은 안테나는 본질적으로 협대역. 슈퍼게인의 무한 지향성 주장은 손실·대역폭·실현가능성을 무시한 *수학적 이상화*이며, 물리적으로 의미 있는 지표는 지향성이 아니라 **효율-대역폭-이득의 동시 최적화**다. 비판: 논문이 지향성만 보고하면 Q·대역폭·효율을 함께 보고하지 않는 한 실용성을 판단할 수 없다.

</details>

---
<div align="center">

[◀ 이전](./02-boundary-value.md) · [📚 README](../README.md) · [다음 ▶](./04-qed-bridge.md)

</div>
