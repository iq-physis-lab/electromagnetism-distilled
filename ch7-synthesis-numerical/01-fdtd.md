# 맥스웰 수치해 — Yee 격자 FDTD

*"빛은 $c$ 로 전파한다" 고 **말하는 것** 과, 빈 격자 위에서 가우시안 펄스를 풀어 그것이 $c$ 로 — 정확히 Courant 수가 허락하는 한 — 퍼져나감을 **보는 것** 은 다르다.*

---

## 🎯 핵심 질문

진공 맥스웰 방정식은 파동방정식을 낳고(→ [Ch3-01](../ch3-light-inevitable/01-wave-equation.md)), 그 파동은 $c=1/\sqrt{\varepsilon_0\mu_0}$ 로 전파한다(→ [Ch3-02](../ch3-light-inevitable/02-speed-of-light.md)). 우리는 이것을 *유도* 했다. 하지만 손으로 푼 평면파는 무한히 펼쳐진 이상적 해다. **유한한 격자, 유한한 시간 간격 위에서 맥스웰의 회전(curl) 방정식을 그대로 이산화하면, 펄스가 *정말* $c$ 로 전파하는가?**

이 질문은 단순한 검증이 아니다. 이산화는 연속 물리에 없던 새 현상을 들여온다 — **수치 분산**(격자가 만든 가짜 굴절률)과 **수치 불안정**(시간 간격이 너무 크면 해가 발산). 이 문서는 다음을 *유도하고 측정* 한다.

- **Yee 격자**: $E_z$ 와 $H_y$ 를 같은 점이 아니라 **반격자 어긋난 점**에 두면, 회전 방정식의 중심차분이 *공짜로* 2차 정확도를 얻는다.
- **Courant 안정성 조건**: $S = c\,\Delta t/\Delta x \le 1$ (1D). 왜 1을 넘으면 발산하는가 — 폰 노이만 안정성 분석으로 끌어낸다.
- **수치 분산관계**: 격자 위 파동의 위상속도 $v_p(\lambda)$ 가 $c$ 가 아니라 파장에 의존한다. $S=1$ 에서만 "매직 타임스텝"으로 완전 무분산.

> 🧭 이 문서는 README "대표 실험 ②" 의 `fdtd1d` 골격을 출발점 삼아, 거기서 **물리 단위·안정성·분산** 을 한 겹씩 벗긴다.

---

## 🌍 어디서 나타나나

FDTD(Finite-Difference Time-Domain)는 1966년 Yee 가 제안한 이래 **계산 전자기학의 주력 엔진**이다.

- **안테나·고주파 회로**: 휴대폰 안테나, 5G 도파관, PCB 누화(crosstalk) 시뮬레이션. 시간영역이라 한 번의 계산으로 광대역 응답(임펄스 → FFT)을 얻는다.
- **광자결정·메타물질·나노포토닉스**: 파장 규모 구조에서 빛이 어떻게 휘고 갇히는지. Lumerical·Meep 같은 상용/오픈소스 솔버의 핵심.
- **레이더 단면적(RCS)·스텔스**: 복잡한 형상의 산란을 시간영역에서 직접.
- **생체전자기**: 인체 조직 모델에 들어간 휴대폰 전자파 흡수율(SAR) 계산.
- **지구물리·GPR**: 지표투과레이더, 라이트닝 전자기 펄스.

공통점: **맥스웰 방정식을 닫힌 형태로 풀 수 없는 복잡한 기하** 다. FDTD 는 미분을 차분으로 바꿔 컴퓨터에게 맡긴다. 이 문서의 1D 펄스는 그 모든 것의 *최소 핵*이다.

---

## 🔍 직관의 함정

**함정 1 — "격자만 촘촘하면 정확해진다."** 부분적으로만 맞다. 공간 격자 $\Delta x$ 를 줄이면 수치 분산은 줄지만, 안정성 조건 $\Delta t \le \Delta x/c$ 때문에 **시간 간격도 같이 줄여야** 한다. 격자를 2배 촘촘히 하면 스텝 수가 (1D 에서) 2배, (3D 에서) $2^4=16$ 배로 폭증한다.

**함정 2 — "$E$ 와 $H$ 는 같은 점에서 정의된다."** 연속 물리에선 그렇다. 하지만 그렇게 이산화하면 회전 연산에 **전진/후진 차분**(1차, 부정확)을 쓰거나 격자가 둘로 갈라지는 체커보드 모드를 낳는다. Yee 의 통찰은 $E$ 와 $H$ 를 *어긋나게* 놓아 모든 차분이 자동으로 **중심차분(2차)** 이 되게 한 것이다.

**함정 3 — "수치 분산은 작은 오차일 뿐."** 누적된다. 펄스가 격자를 수백 칸 지나면 위상 오차가 쌓여 파형이 일그러지고, 고주파 성분이 뒤처져 펄스가 *번진다*. 장거리 전파에선 치명적이다.

**함정 4 — "Courant 수는 1로 두면 항상 좋다."** 1D 에선 $S=1$ 이 마법(무분산)이지만, 2D·3D 에선 안정 한계가 $S \le 1/\sqrt{D}$ 로 내려가고 $S=1$ 은 *발산* 한다. 차원마다 다르다.

---

## ⚙️ 제1원리 유도

진공·1D·$x$ 방향 전파, $\mathbf E = E_z\hat z$, $\mathbf B = B_y\hat y$ 인 횡파를 가정한다(→ [Ch3-03](../ch3-light-inevitable/03-em-wave-structure.md) 의 횡파 구조).

**□ 1단계 — 맥스웰 회전 방정식을 1D 로 줄인다.**

진공 패러데이 $\nabla\times\mathbf E = -\partial_t\mathbf B$ 와 앙페르–맥스웰 $\nabla\times\mathbf B = \mu_0\varepsilon_0\,\partial_t\mathbf E$ 에서 위 성분만 살아남으면

$$\frac{\partial E_z}{\partial x} = -\frac{\partial B_y}{\partial t},\qquad \frac{\partial B_y}{\partial x} = -\mu_0\varepsilon_0\frac{\partial E_z}{\partial t}.$$

$H_y = B_y/\mu_0$ 로 두면 두 장이 대칭이 된다.

$$\frac{\partial E_z}{\partial x} = -\mu_0\frac{\partial H_y}{\partial t},\qquad \frac{\partial H_y}{\partial x} = -\varepsilon_0\frac{\partial E_z}{\partial t}.$$

이것이 **두 개의 1차 결합 방정식**이다. 시간 미분 하나씩 더 취하면 둘 다 파동방정식 $\partial_x^2 = c^{-2}\partial_t^2$ 가 되지만, FDTD 는 *1차 형태 그대로* 푼다 — 그래야 $E$ 와 $H$ 둘 다 추적한다.

**□ 2단계 — Yee 의 어긋난 격자.**

공간을 $x_i = i\,\Delta x$, 시간을 $t^n = n\,\Delta t$ 로 나눈다. 핵심 배치:

- $E_z$ 는 **정수 격자점** $x_i$, **정수 시간** $t^n$ 에서 정의.
- $H_y$ 는 **반정수 격자점** $x_{i+1/2}$, **반정수 시간** $t^{n+1/2}$ 에서 정의.

이렇게 하면 어떤 미분도 양옆/앞뒤 반칸 값의 차로 쓸 수 있다 — **중심차분**이다.

**□ 3단계 — 중심차분으로 갱신식을 끌어낸다.**

패러데이 식($H$ 갱신)을 $x_{i+1/2}$, $t^n$ 에서 중심차분:

$$\frac{H_y^{n+1/2}|_{i+1/2} - H_y^{n-1/2}|_{i+1/2}}{\Delta t} = -\frac1{\mu_0}\frac{E_z^n|_{i+1} - E_z^n|_i}{\Delta x}.$$

정리하면 **$H$ 갱신**:

$$\boxed{\,H_y^{n+1/2}|_{i+1/2} = H_y^{n-1/2}|_{i+1/2} - \frac{\Delta t}{\mu_0\,\Delta x}\big(E_z^n|_{i+1} - E_z^n|_i\big)\,}$$

앙페르 식($E$ 갱신)을 $x_i$, $t^{n+1/2}$ 에서 중심차분:

$$\boxed{\,E_z^{n+1}|_i = E_z^n|_i - \frac{\Delta t}{\varepsilon_0\,\Delta x}\big(H_y^{n+1/2}|_{i+1/2} - H_y^{n+1/2}|_{i-1/2}\big)\,}$$

두 식은 **시간상 반칸 어긋나 번갈아(leapfrog)** 갱신된다 — $H$ 로 $E$ 를, $E$ 로 $H$ 를. 명시적(explicit) 스킴이라 행렬 역산이 필요 없다.

**□ 4단계 — 무차원화: Courant 수.**

규격화 $\tilde H = \sqrt{\mu_0/\varepsilon_0}\,H_y$(=임피던스 $Z_0 H$, 단위가 $E$ 와 같아짐)를 도입하면 두 계수가 같아진다:

$$\frac{\Delta t}{\sqrt{\mu_0\varepsilon_0}\,\Delta x} = \frac{c\,\Delta t}{\Delta x} \equiv S \quad(\text{Courant 수}).$$

갱신식이 깔끔해진다:

$$\tilde H^{n+1/2}_{i+1/2} = \tilde H^{n-1/2}_{i+1/2} - S\,(E^n_{i+1}-E^n_i),\qquad E^{n+1}_i = E^n_i - S\,(\tilde H^{n+1/2}_{i+1/2}-\tilde H^{n+1/2}_{i-1/2}).$$

README 의 `0.5*(Ez[1:]-Ez[:-1])` 계수는 정확히 $S=0.5$ 인 경우다.

**□ 5단계 — 폰 노이만 안정성 분석 → Courant 조건.**

평면파 시도해 $E^n_i = \xi^n e^{\,jk i\Delta x}$, $\tilde H^{n+1/2}_{i+1/2}=\eta\,\xi^n e^{\,jk(i+1/2)\Delta x}$ 를 갱신식에 넣는다. 두 식을 결합하면 증폭계수 $\xi$ 가 만족하는 이차식이 나온다:

$$\xi + \xi^{-1} = 2 - 4S^2\sin^2\!\Big(\frac{k\,\Delta x}{2}\Big).$$

우변을 $2\cos\theta$ 로 쓸 수 있으면(즉 우변이 $[-2,2]$ 안) $|\xi|=1$ — **순수 진동, 안정**. 우변이 $-2$ 보다 작아지면 $\xi$ 는 실수 두 근으로 갈라지고 하나는 $|\xi|>1$ — **지수 발산**. 최악은 $\sin^2=1$ 일 때이므로 안정 조건은

$$2 - 4S^2 \ge -2 \;\Longrightarrow\; \boxed{S = \frac{c\,\Delta t}{\Delta x}\le 1}\quad(\text{1D Courant 조건}).$$

물리적 의미: **한 시간 스텝에 빛이 한 격자칸을 넘어가면 안 된다.** 정보가 격자가 따라잡을 수 있는 것보다 빨리 전파하려 하면 수치는 폭발한다. $D$ 차원에선 $S\le 1/\sqrt{D}$. $\square$

**□ 6단계 — 수치 분산관계.**

안정 영역에서 $\xi = e^{-j\tilde\omega\Delta t}$ 로 두면(실제 격자 위 진동수 $\tilde\omega$):

$$\sin^2\!\Big(\frac{\tilde\omega\Delta t}{2}\Big) = S^2\sin^2\!\Big(\frac{k\Delta x}{2}\Big).$$

연속 극한($\Delta x,\Delta t\to0$)에선 $\tilde\omega = ck$ — 무분산. 그러나 유한 격자에선 위상속도 $v_p=\tilde\omega/k$ 가 $k$(파장)에 의존한다. 짧은 파장(격자당 몇 점)일수록 느려진다 — **가짜 굴절률**. 단, $S=1$(매직 스텝)이면 $\sin(\tilde\omega\Delta t/2)=\sin(k\Delta x/2)$ 가 되어 $\tilde\omega\Delta t = k\Delta x$, 즉 $v_p=\Delta x/\Delta t=c$ — **완전 무분산**. 이것이 1D 의 마법이다. $\square$

---

## 🧪 실험·관측 증거

### 실험 1: 진공 펄스의 $c$ 전파

가우시안 펄스를 격자 한가운데서 발생시키고, 양방향으로 $c$ 로 퍼지는지 본다. README 의 골격을 물리 단위로 명시한다.

```python
import numpy as np
import matplotlib.pyplot as plt

def fdtd1d(N=400, steps=600, S=0.5, src_pos=None, src_t0=30, src_w=10):
    """1D 진공 FDTD. 규격화 단위(c=Δx=1), Courant 수 S = c·Δt/Δx."""
    if src_pos is None:
        src_pos = N // 2
    Ez = np.zeros(N)
    Hy = np.zeros(N)          # 규격화 H = Z0·H_y, E 와 같은 단위
    snapshots, times = [], []
    for t in range(steps):
        # H 갱신 (반격자)
        Hy[:-1] += S * (Ez[1:] - Ez[:-1])
        # E 갱신
        Ez[1:]  += S * (Hy[1:] - Hy[:-1])
        # 소프트 가우시안 소스
        Ez[src_pos] += np.exp(-((t - src_t0) / src_w) ** 2)
        if t % 120 == 0:
            snapshots.append(Ez.copy()); times.append(t)
    return snapshots, times

snaps, times = fdtd1d()
plt.figure(figsize=(8, 4))
for s, t in zip(snaps, times):
    plt.plot(s, label=f't={t}')
plt.xlabel('x (grid)'); plt.ylabel('E_z')
plt.title('1D Maxwell FDTD: 펄스가 c 로 양방향 전파 (S=0.5)')
plt.legend(); plt.grid(alpha=0.3); plt.tight_layout(); plt.show()
```

펄스 봉우리가 매 120 스텝마다 $0.5\times120=60$ 격자칸 움직이면(좌우 대칭으로) 위상속도가 $c$(규격화 1)임이 확인된다.

### 실험 2: 펄스 속도 직접 측정

봉우리 위치를 시간에 대해 추적해 기울기(=속도)를 잰다.

```python
import numpy as np

def track_peak(N=600, steps=400, S=0.5):
    Ez = np.zeros(N); Hy = np.zeros(N)
    src = 50; t0, w = 40, 12
    peaks_t, peaks_x = [], []
    for t in range(steps):
        Hy[:-1] += S * (Ez[1:] - Ez[:-1])
        Ez[1:]  += S * (Hy[1:] - Hy[:-1])
        if t < 90:                          # 하드 소스: 펄스를 한 번만 주입
            Ez[src] += np.exp(-((t - t0) / w) ** 2)
        # 오른쪽으로 달아난 펄스만 추적 (소스 잔여·반사 회피)
        if t > 120 and t % 20 == 0:
            window = Ez[src + 40 : N - 5]    # 소스에서 충분히 떨어진 오른쪽 영역
            xi = src + 40 + np.argmax(window)
            peaks_t.append(t); peaks_x.append(xi)
    return np.array(peaks_t), np.array(peaks_x)

t, x = track_peak()
# 위상속도 = Δx/Δt (격자/스텝). 이론값 = S
v = np.polyfit(t, x, 1)[0]
print(f"측정 위상속도 = {v:.4f} grid/step,  S = 0.5  →  v/S = {v/0.5:.4f}")
# → v/S ≈ 1.00 이면 펄스가 정확히 c 로 전파
```

### 실험 3: Courant 불안정 — $S>1$ 의 폭발

안정 조건을 일부러 위반해 해가 발산함을 본다.

```python
import numpy as np
import matplotlib.pyplot as plt

def max_amplitude(S, N=200, steps=300):
    Ez = np.zeros(N); Hy = np.zeros(N)
    history = []
    for t in range(steps):
        Hy[:-1] += S * (Ez[1:] - Ez[:-1])
        Ez[1:]  += S * (Hy[1:] - Hy[:-1])
        Ez[N//2] += np.exp(-((t - 30) / 8) ** 2)
        history.append(np.max(np.abs(Ez)))
        if history[-1] > 1e12:    # 발산 감지
            history += [np.nan] * (steps - len(history)); break
    return np.array(history)

plt.figure(figsize=(8, 4))
for S in [0.5, 0.9, 1.0, 1.001, 1.05]:
    h = max_amplitude(S)
    plt.semilogy(h, label=f'S={S}')
plt.xlabel('time step'); plt.ylabel('max |E_z|')
plt.title('Courant 안정성: S≤1 안정, S>1 지수 발산')
plt.legend(); plt.grid(alpha=0.3); plt.tight_layout(); plt.show()
# → S=1.001 부터 진폭이 지수적으로 폭발 (semilog 에서 직선)
```

$S\le1$ 곡선은 유계로 머물고, $S=1.001$ 부터 진폭이 지수적으로 치솟는다 — 5단계의 폰 노이만 예측 그대로다.

### 실험 4: 수치 분산관계 검증

이론 $\sin(\tilde\omega\Delta t/2)=S\sin(k\Delta x/2)$ 를 그려, $S=1$ 일 때만 직선(무분산)임을 본다.

```python
import numpy as np
import matplotlib.pyplot as plt

kdx = np.linspace(1e-3, np.pi, 400)      # k·Δx ∈ (0, π], 셀당 2점이 한계
plt.figure(figsize=(8, 4))
for S in [0.25, 0.5, 0.75, 1.0]:
    arg = S * np.sin(kdx / 2)
    arg = np.clip(arg, -1, 1)             # 안정 영역
    wdt = 2 * np.arcsin(arg)              # ω̃·Δt
    vp = (wdt / S) / kdx                  # 위상속도 / c
    plt.plot(kdx / np.pi, vp, label=f'S={S}')
plt.axhline(1.0, ls='--', c='k', lw=0.8, label='무분산 v_p=c')
plt.xlabel('k·Δx / π  (1 = 셀당 2점)'); plt.ylabel('v_p / c')
plt.title('수치 분산: 짧은 파장일수록 느려짐, S=1 만 완전 무분산')
plt.legend(); plt.grid(alpha=0.3); plt.tight_layout(); plt.show()
# → S=1 곡선은 v_p/c=1 직선, S<1 은 고-k 에서 1 아래로 처짐
```

**실측 역사적 증거**: FDTD 자체가 1966년 Yee 의 *수치 실험*으로 검증된 후, Taflove 등이 도파관·산란체 측정값과 대조해 표준 도구가 되었다. 광자결정 밴드갭, 안테나 임피던스 등 수많은 측정이 FDTD 예측과 일치한다.

---

## 🔬 경계

FDTD 와 고전 전자기 수치해가 부딪히는 곳:

- **수치 분산의 누적**: 장거리 전파(수천 파장)에서 위상 오차가 쌓여 펄스를 일그러뜨린다. 고차 스킴(공간 4차)이나 의사스펙트럼(pseudospectral) 법이 필요해진다.
- **무한 영역 차단 — 흡수경계(ABC/PML)**: 유한 격자의 가장자리는 가짜 반사를 일으킨다. Berenger 의 **완전정합층(PML)** 은 무손실 영역을 인공 손실 매질로 감싸 반사를 $-80$ dB 이하로 죽인다 — 이 문서의 단순 코드엔 없어 펄스가 끝에서 반사한다.
- **계단형 경계(staircasing)**: 곡면을 직교 격자로 근사하면 가짜 산란. 적합/비정렬 격자(FEM)가 대안.
- **물리 자체의 경계**: FDTD 는 *고전* 맥스웰을 푼다. 강한 장에서의 진공 비선형(오일러–하이젠베르크), 광자의 양자성(→ [04-qed-bridge](./04-qed-bridge.md))은 고전 방정식 밖이다. FDTD 가 아무리 정확해도 고전 전자기가 깨지는 곳(→ README 🟡)에선 더 깊은 이론이 필요하다.

---

## 🧬 횡단 원리

- **이산화는 새 대칭을 부순다**: 연속 병진불변성이 격자에서 **이산 병진불변성**으로 줄면서 운동량 보존이 브릴루앙 영역으로 접힌다 — 수치 분산은 본질적으로 이 대칭 축소의 결과다. 고체물리의 격자 분산과 같은 수학(→ L1 oscillations-waves).
- **leapfrog = 심플렉틱 적분**: $E$·$H$ 교대 갱신은 위상공간 부피를 보존하는 심플렉틱 스킴이라 에너지가 장기적으로 표류하지 않는다 — 최소작용·해밀턴 흐름의 수치적 그림자(→ L0 variational).
- **CFL 조건 = 인과율의 이산판**: "한 스텝에 한 칸 이상 못 간다" 는 물리적 인과율(신호는 $c$ 이하)의 수치적 메아리다(→ [Ch6-04](../ch6-media/04-absorption-causality.md) 의 인과율).
- **측정 가능한 것만**: 격자 단위·규격화는 임의지만 위상속도·분산 같은 *관측량*은 불변 — 게이지 자유도와 같은 구조(→ [Ch4-02](../ch4-gauge-potential/02-gauge-freedom.md)).

---

## 🪜 창발

- **상위 차원·매질 FDTD**: 1D 의 $E_z$–$H_y$ 쌍이 3D 에선 6 성분 Yee 셀로, 유전체·분산매질(→ [Ch6-03](../ch6-media/03-dispersion-refraction.md))에선 보조 미분방정식(ADE)으로 확장. 같은 leapfrog 골격.
- **상대론적 PIC**: FDTD 에 입자 궤도(로런츠 힘)를 결합한 Particle-in-Cell 이 플라스마·레이저 가속을 시뮬레이션 — 전자기 + 하전입자 동역학(→ L1 classical-mechanics).
- **격자 게이지 이론**: 시공간 격자 위 $U(1)$ 장의 이산화는 FDTD 와 같은 정신이며, 비가환으로 일반화하면 **격자 QCD**(→ L3 standard-model). 게이지장의 이산화가 정수론적 양자장론 계산의 핵심.
- **수치상대론**: 아인슈타인 방정식의 시간영역 진화(BSSN)도 같은 CFL·안정성 문제를 공유(→ L4 general-relativity).

---

## 📐 예측·반증

- **반증 가능 예측 1**: $S=1$(1D)에서 위상속도는 모든 파장에서 정확히 $c$ 여야 한다. 실험 4 의 $S=1$ 곡선이 $v_p/c\ne1$ 로 나오면 코드/이론에 오류. (수치적으로 $|v_p/c-1|<10^{-12}$.)
- **반증 가능 예측 2**: $S>1$ 에서 최대 진폭은 스텝에 대해 지수 증가(반로그 그래프에서 직선). 발산율은 가장 불안정한 모드($k\Delta x=\pi$)의 $|\xi|$ 가 지배. 직선이 아니면 안정성 분석이 틀린 것.
- **반증 가능 예측 3**: 격자를 절반으로($\Delta x\to\Delta x/2$, $\Delta t\to\Delta t/2$) 줄이면 고정 거리에서의 위상 오차가 약 $1/4$ 로(2차 정확도) 줄어야 한다. 수렴 차수가 2 가 아니면 Yee 격자 구현 오류.
- **반증 가능 예측 4**: 셀당 2점($k\Delta x=\pi$)에서 군속도가 0 으로 떨어진다(나이퀴스트 한계) — 그보다 짧은 파장은 격자가 전혀 전파 못 시킴.

---

## 🤔 다음 질문

FDTD 는 *시간영역* 동역학을 풀었다. 그런데 정전기·정자기처럼 **시간 변화가 없는** 문제는? 거기선 $\nabla^2\phi=0$(라플라스)·$\nabla^2\phi=-\rho/\varepsilon_0$(푸아송)을 풀어야 하고, leapfrog 대신 **완화법(반복 이완)** 이 등장한다 — 경계 전위를 고정하고 내부를 평균으로 매끄럽게 깎는. 다음 문서(→ [02-boundary-value](./02-boundary-value.md))에서 자코비·가우스–자이델로 풀고 분리변수 해석해와 대조한다. 그리고 그 너머, 시간변화 *원천*이 만드는 복사 패턴(→ [03-radiation-pattern](./03-radiation-pattern.md))으로.

---

🧩 **Principle** — 진공 맥스웰의 두 회전 방정식을 Yee 의 어긋난 격자에서 중심차분하면, $E$·$H$ 가 시간상 반칸 어긋나 번갈아 갱신되는 명시적 leapfrog 스킴이 *나온다*; 펄스는 $c$ 로 전파한다.

🔬 **Boundary** — 이산화는 연속 물리에 없던 **수치 분산**(파장 의존 위상속도)과 **수치 불안정**($S>1$ 발산)을 들여온다; 유한 격자는 PML 없이는 가짜 반사를 일으키고, FDTD 가 푸는 고전 맥스웰은 강한 장·양자성 앞에서 멈춘다.

🪜 **Emergence** — 같은 격자 이산화 정신이 3D·매질 FDTD, 상대론적 PIC(플라스마), 격자 게이지 이론(→ L3 QCD), 수치상대론(→ L4)으로 올라간다; CFL 조건은 인과율의 이산판이다.

---

## 📝 연습문제

<details>
<summary><b>🟢 기초 — Courant 수와 펄스 속도</b></summary>

<br/>

**문제**: 1D FDTD 에서 $\Delta x = 1$ mm, $S=0.5$ 로 설정했다. (a) 시간 간격 $\Delta t$ 는? (b) 100 스텝 후 펄스 봉우리는 몇 mm 이동하나? (c) $S=1.2$ 로 두면 무슨 일이 일어나는가?

**풀이**:
(a) $S=c\Delta t/\Delta x=0.5$ 이므로 $\Delta t = 0.5\,\Delta x/c = 0.5\times10^{-3}/(3\times10^8) \approx 1.67\times10^{-12}$ s = 1.67 ps.

(b) 위상속도는 $c$, 한 스텝당 이동 거리 $= c\Delta t = S\Delta x = 0.5$ mm. 100 스텝이면 $50$ mm. (격자 단위로는 50칸.)

(c) $S=1.2>1$ 이므로 Courant 조건 위반 → 가장 불안정한 모드가 지수적으로 발산, 해가 폭발한다. 안정성 분석의 $2-4S^2 = 2-5.76 = -3.76 < -2$ 가 위반을 직접 보여준다.

</details>

<details>
<summary><b>🟡 심화 — 폰 노이만 안정성 직접 유도</b></summary>

<br/>

**문제**: 규격화 갱신식 $E^{n+1}_i = E^n_i - S(\tilde H^{n+1/2}_{i+1/2}-\tilde H^{n+1/2}_{i-1/2})$, $\tilde H^{n+1/2}_{i+1/2}=\tilde H^{n-1/2}_{i+1/2}-S(E^n_{i+1}-E^n_i)$ 에 평면파 $E^n_i=\xi^n e^{jki\Delta x}$ 를 넣어 증폭계수 $\xi$ 의 방정식 $\xi+\xi^{-1}=2-4S^2\sin^2(k\Delta x/2)$ 를 유도하고, $|\xi|=1$ 조건에서 $S\le1$ 을 끌어내라.

**풀이**:
$\tilde H^{n+1/2}_{i+1/2}=\eta\,\xi^{n+1/2}e^{jk(i+1/2)\Delta x}$ 로 둔다. $H$ 갱신을 넣으면

$$\eta\xi^{1/2}e^{jk\Delta x/2} - \eta\xi^{-1/2}e^{jk\Delta x/2} = -S\,e^{jk\Delta x/2}(e^{jk\Delta x/2}-e^{-jk\Delta x/2})\cdot(\text{공통인자})$$

정리하면 $\eta(\xi^{1/2}-\xi^{-1/2}) = -S\cdot 2j\sin(k\Delta x/2)$.
$E$ 갱신에서 $\xi-1 = -S\,\eta(e^{jk\Delta x/2}-e^{-jk\Delta x/2})\xi^{1/2}/(\dots)$ — 두 식을 결합해 $\eta$ 를 소거하면

$$(\xi^{1/2}-\xi^{-1/2})^2 = -4S^2\sin^2(k\Delta x/2).$$

좌변 $=\xi - 2 + \xi^{-1}$ 이므로 $\xi+\xi^{-1} = 2 - 4S^2\sin^2(k\Delta x/2)$. $\square$

$\xi+\xi^{-1}=2\cos\theta$ 가 실수 $\theta$ 를 가지면 $\xi=e^{\pm j\theta}$, $|\xi|=1$(안정). 그 조건은 우변 $\in[-2,2]$. 우변 최솟값($\sin^2=1$)이 $\ge-2$ 여야 하므로 $2-4S^2\ge-2 \Rightarrow S^2\le1 \Rightarrow S\le1$. $\square$

</details>

<details>
<summary><b>🔴 논문 비평 — PML 의 정합 조건</b></summary>

<br/>

**문제**: Berenger(1994)의 완전정합층(PML)은 "임의 입사각·임의 진동수에서 반사 없음" 을 주장한다. (a) 단순한 손실 매질($\sigma\ne0$)로 격자를 감싸면 왜 반사가 생기는가(임피던스 관점)? (b) PML 이 임피던스 정합을 유지하는 핵심 트릭은? (c) 이산 격자에서 PML 의 반사가 완전히 0 이 아닌 이유와, 실무에서 반사를 줄이는 방법을 논하라.

**풀이 요지**:
(a) 진공의 파동 임피던스는 $Z_0=\sqrt{\mu_0/\varepsilon_0}$. 도전율 $\sigma$ 만 더하면 임피던스가 $\sqrt{\mu_0/(\varepsilon_0+\sigma/j\omega)}\ne Z_0$ 로 바뀌어 계면에서 임피던스 불연속 → 프레넬 반사(→ [Ch2-06](../ch2-maxwell-assembly/06-boundary-conditions.md)).

(b) Berenger 의 트릭: 전기 손실 $\sigma$ 와 자기 손실 $\sigma^*$ 를 **정합 조건 $\sigma/\varepsilon_0 = \sigma^*/\mu_0$** 으로 동시에 넣으면 매질 임피던스가 $Z_0$ 로 유지된다. 그러면서 파동은 PML 내부에서 지수 감쇠. 분리장(split-field) 형식으로 비등방 흡수를 구현. 현대적 등가물은 좌표 신축(stretched-coordinate) UPML/CPML.

(c) 이산 격자에선 (i) 차분이 연속 정합 조건을 정확히 재현 못 해 *수치적* 임피던스 불연속이 남고, (ii) PML 진입면에서 손실의 급격한 변화가 반사를 키운다. 실무 해법: 손실을 깊이에 따라 다항식/기하급수로 *점진적*으로 키우고(polynomial grading, $m=3$~$4$), 층 두께를 10~20 셀로, 저주파 누설엔 CPML 의 복소 주파수 이동 파라미터($\kappa,\alpha$)를 조정. 비판점: PML 은 *균질 무손실* 배경에 최적화돼 있어, 분산·이방성·도파관 모드가 PML 을 가로지르면 정합이 깨질 수 있다(증발파 누설). 논문이 주장하는 "임의" 는 연속 극한·균질 배경의 이상화이며, 실측 반사는 $-60$~$-100$ dB 수준으로 유한하다.

</details>

---
<div align="center">

[◀ 이전](../ch6-media/05-waveguide-plasma.md) · [📚 README](../README.md) · [다음 ▶](./02-boundary-value.md)

</div>
