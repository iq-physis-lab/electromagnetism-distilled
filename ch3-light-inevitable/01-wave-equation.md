# 파동방정식의 출현 — 빛은 네 방정식의 필연

*"빛이 전자기파라고 *말하는 것* 과, 진공 맥스웰에서 파동방정식을 *끌어내는 것* 은 다르다."*

## 🎯 핵심 질문

원천이 사라진 진공($\rho=0,\ \mathbf J=0$)에서 맥스웰의 네 방정식은 무엇을 예언하는가? 전하도 전류도 없는 텅 빈 공간에서, 단지 **변하는 전기장과 변하는 자기장이 서로를 낳는다** 는 두 줄(패러데이·앙페르–맥스웰)만으로 — 우리는 파동방정식

$$\nabla^2\mathbf E=\frac1{c^2}\frac{\partial^2\mathbf E}{\partial t^2}$$

을 *유도* 할 수 있는가? 그리고 이 유도에서 **변위전류 $\varepsilon_0\partial_t\mathbf E$ 가 없으면 파동도 없다** 는 사실이 어떻게 드러나는가? 이 문서의 주장은 한 문장이다: **빛은 맥스웰 방정식의 필연적 귀결이며, 가정이 아니라 정리($\square$)다.**

## 🌍 어디서 나타나나

- **라디오·마이크로파·빛·X선·감마선** — 진동수가 $10^4$ Hz부터 $10^{20}$ Hz까지 20자리 넘게 차이 나지만, 모두 *같은* 파동방정식의 해다. 라디오 안테나에서 나오는 파동과 별빛은 본질이 같다.
- **진공 속 전파** — 음파는 공기 분자가 있어야 하지만, 전자기파는 매질이 필요 없다. 태양에서 1억 5천만 km의 진공을 건너 빛이 도달하는 것 자체가 "장이 스스로 전파한다"는 증거다.
- **광섬유·도파관** — 경계 조건이 붙으면 모드가 양자화되지만, 자유공간에서의 출발점은 언제나 이 파동방정식이다.
- **우주배경복사(CMB)** — 138억 년 전 우주가 투명해진 순간 풀려난 빛이 지금도 진공을 가르며 우리에게 온다. 원천(재결합 시기의 플라스마)은 사라졌지만 장은 남아 전파한다.

## 🔍 직관의 함정

**함정 1 — "전자기파는 무언가의 진동이다."** 음파는 공기의, 수면파는 물의 진동이다. 그래서 19세기 물리학자들은 빛도 매질("에테르")의 진동이라고 믿었다. 마이컬슨–몰리 실험이 에테르를 부정하고, 맥스웰 방정식이 *진공에서도* 파동을 예언하면서 이 직관은 무너졌다. **전자기파는 장 그 자체의 진동이며, 진동할 매질이 따로 없다.**

**함정 2 — "변위전류는 작은 보정항이다."** Chapter 2에서 맥스웰이 앙페르 법칙에 더한 $\varepsilon_0\partial_t\mathbf E$ 는 전하 보존을 살리기 위한 수정처럼 보였다. 그러나 이 항이 *없으면* 아래 유도에서 자기장이 전기장을 되먹이는 고리가 끊긴다. **변위전류는 보정이 아니라 빛을 가능케 하는 핵심 고리다.**

**함정 3 — "$\nabla^2$ 는 그냥 라플라시안 아닌가."** 벡터장에 작용하는 $\nabla\times(\nabla\times)$ 는 스칼라의 라플라시안과 다르다. $\nabla\times(\nabla\times\mathbf E)=\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E$ 라는 벡터 항등식에서 *발산 항* 이 진공에서 0이 되어야 비로소 깔끔한 파동방정식이 나온다. 가우스 법칙($\nabla\cdot\mathbf E=0$)이 여기서 결정적이다.

## ⚙️ 제1원리 유도

**출발 원리 — 진공 맥스웰 방정식.** $\rho=0,\ \mathbf J=0$ 을 대입한 네 방정식:

$$\nabla\cdot\mathbf E=0\quad(\text{i}),\qquad \nabla\cdot\mathbf B=0\quad(\text{ii})$$
$$\nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}\quad(\text{iii}),\qquad \nabla\times\mathbf B=\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}\quad(\text{iv})$$

**단계 1 — 패러데이 법칙에 회전(curl)을 취한다.** 식 (iii)의 양변에 $\nabla\times$ 를 작용시킨다.

$$\nabla\times(\nabla\times\mathbf E)=-\nabla\times\frac{\partial\mathbf B}{\partial t}=-\frac{\partial}{\partial t}(\nabla\times\mathbf B)$$

공간 미분($\nabla\times$)과 시간 미분($\partial_t$)의 순서를 바꿀 수 있음을 썼다(장이 충분히 매끄럽다고 가정). □

**단계 2 — 우변에 앙페르–맥스웰을 대입한다.** 식 (iv)를 $-\partial_t$ 안의 $\nabla\times\mathbf B$ 자리에 넣는다.

$$\nabla\times(\nabla\times\mathbf E)=-\frac{\partial}{\partial t}\left(\mu_0\varepsilon_0\frac{\partial\mathbf E}{\partial t}\right)=-\mu_0\varepsilon_0\frac{\partial^2\mathbf E}{\partial t^2}$$

**여기가 핵심 고리다.** 우변의 $\partial_t^2\mathbf E$ 가 등장한 것은 오직 식 (iv)의 우변에 $\mu_0\varepsilon_0\partial_t\mathbf E$, 즉 **변위전류** 가 있기 때문이다. 만약 앙페르 법칙이 옛날처럼 $\nabla\times\mathbf B=\mu_0\mathbf J=0$ 이었다면, 우변은 $0$ 이 되고 파동방정식은 사라진다. □

**단계 3 — 좌변에 벡터 항등식을 적용한다.** 임의의 벡터장 $\mathbf F$ 에 대해

$$\nabla\times(\nabla\times\mathbf F)=\nabla(\nabla\cdot\mathbf F)-\nabla^2\mathbf F$$

이 성립한다(레비–치비타 기호 $\varepsilon_{ijk}\varepsilon_{klm}=\delta_{il}\delta_{jm}-\delta_{im}\delta_{jl}$ 로 한 줄 증명 가능). $\mathbf F=\mathbf E$ 로 두면

$$\nabla(\nabla\cdot\mathbf E)-\nabla^2\mathbf E=-\mu_0\varepsilon_0\frac{\partial^2\mathbf E}{\partial t^2}$$

**단계 4 — 가우스 법칙으로 발산 항을 죽인다.** 진공에서 식 (i)이 $\nabla\cdot\mathbf E=0$ 이므로 좌변 첫 항이 사라진다.

$$-\nabla^2\mathbf E=-\mu_0\varepsilon_0\frac{\partial^2\mathbf E}{\partial t^2}\quad\Longrightarrow\quad \boxed{\ \nabla^2\mathbf E=\mu_0\varepsilon_0\frac{\partial^2\mathbf E}{\partial t^2}\ }$$

이것이 파동방정식이다. $1/c^2\equiv\mu_0\varepsilon_0$ 로 정의하면

$$\nabla^2\mathbf E=\frac1{c^2}\frac{\partial^2\mathbf E}{\partial t^2}\qquad\square$$

**단계 5 — 자기장도 같은 방정식을 만족한다.** 식 (iv)에 $\nabla\times$ 를 취하고 식 (iii)을 대입하면, $\nabla\cdot\mathbf B=0$ 을 써서 완전히 대칭적으로

$$\nabla^2\mathbf B=\frac1{c^2}\frac{\partial^2\mathbf B}{\partial t^2}\qquad\square$$

가 나온다. **전기장과 자기장이 *같은 속도* 의 같은 파동방정식을 만족** 한다는 것 — 이것이 둘이 한 현상(빛)의 두 얼굴임을 예고한다.

**단계 6 — 해가 진행파임을 확인한다.** 1차원 형태 $\partial_x^2 E=c^{-2}\partial_t^2 E$ 는 달랑베르 해 $E(x,t)=f(x-ct)+g(x+ct)$ 를 갖는다. $f$ 는 속도 $+c$ 로, $g$ 는 $-c$ 로 *형태를 유지하며* 진행한다. 직접 대입하면 $f''=c^{-2}\cdot c^2 f''$ 로 항등적으로 만족됨을 확인할 수 있다. □

## 🧪 실험·관측 증거

- **헤르츠의 실험(1887)** — 하인리히 헤르츠는 스파크 간극으로 전자기파를 *발생* 시키고 멀리 떨어진 고리에서 *수신* 했다. 정상파를 만들어 파장을 재고 진동수를 곱해 속도를 구했더니 빛의 속도와 일치했다. 맥스웰이 예언한 "전자기파"가 실험실에서 처음 확인된 순간이다.
- **빛 = 전자기파** — 가시광선이 반사·굴절·간섭·편광 등 파동의 모든 성질을 보이고, 그 속도가 $c=1/\sqrt{\varepsilon_0\mu_0}$ 와 일치한다(다음 문서 02에서 정량 복원).
- **모든 진동수의 통일** — 라디오·적외선·가시광·X선이 모두 같은 진공 속도 $c$ 로 전파한다는 사실(전파 지연·펄사 신호 측정)은 단 하나의 파동방정식을 모두가 따른다는 증거다.

### 실험 1: 달랑베르 해 — 진행파 시뮬레이션

```python
import numpy as np
import matplotlib.pyplot as plt

# 1D 파동방정식 ∂²E/∂t² = c² ∂²E/∂x² 를 유한차분으로 직접 적분
c = 1.0
L, N = 10.0, 800
dx = L / N
dt = 0.5 * dx / c          # Courant 조건 c·dt/dx = 0.5 < 1
x = np.linspace(0, L, N)

# 초기 펄스 (정지 상태에서 출발 → 좌우로 c/2씩 갈라짐: 달랑베르)
E0 = np.exp(-((x - L/2) / 0.4)**2)
E_prev = E0.copy()
E_curr = E0.copy()         # ∂E/∂t = 0 초기조건

snapshots = {0: E0.copy()}
steps = 1400
r2 = (c * dt / dx)**2
for n in range(1, steps + 1):
    E_next = np.zeros_like(E_curr)
    E_next[1:-1] = (2*E_curr[1:-1] - E_prev[1:-1]
                    + r2 * (E_curr[2:] - 2*E_curr[1:-1] + E_curr[:-2]))
    E_prev, E_curr = E_curr, E_next
    if n in (350, 700, 1050):
        snapshots[n] = E_curr.copy()

for n, E in snapshots.items():
    plt.plot(x, E, label=f't = {n*dt:.2f}')
plt.xlabel('x'); plt.ylabel('E(x,t)')
plt.title('파동방정식의 달랑베르 해: 펄스가 ±c 로 갈라져 형태 유지')
plt.legend(); plt.grid(alpha=0.3); plt.show()
# 관찰: 중앙 펄스가 진폭 1/2의 두 봉우리로 갈라져 좌우로 속도 c 로 전파.
```

### 실험 2: 변위전류가 없으면 파동이 사라진다

```python
import numpy as np

# 1D 진공 맥스웰을 Yee 격자로 갱신.
# displacement=True 면 ∇×B = μ₀ε₀ ∂E/∂t 의 변위전류를 켜고,
# False 면 끈다(∂E/∂t 갱신을 제거) → 파동이 전파하지 못함을 확인.
def run(displacement=True, N=400, steps=500):
    Ez = np.zeros(N); Hy = np.zeros(N)
    for t in range(steps):
        Hy[:-1] += 0.5 * (Ez[1:] - Ez[:-1])          # 패러데이 (∇×E = -∂B/∂t)
        if displacement:
            Ez[1:] += 0.5 * (Hy[1:] - Hy[:-1])        # 앙페르-맥스웰 (변위전류 ON)
        Ez[N//2] += np.exp(-((t - 30)/10)**2)         # 가우시안 소스
    return Ez

E_on  = run(displacement=True)
E_off = run(displacement=False)
print("변위전류 ON  — 최대 |E| 위치 spread:",
      np.std(np.where(np.abs(E_on)  > 0.05*np.max(np.abs(E_on)))[0]))
print("변위전류 OFF — 소스 격자에 갇힘, 전파 없음. max|E_off| =",
      f"{np.max(np.abs(E_off)):.2f} (전부 중앙에만)")
# 결론: 변위전류를 끄면 E 갱신 고리가 끊겨 에너지가 소스 격자에 머문다.
#       빛은 변위전류의 산물이다.
```

## 🔬 경계

- **선형성의 한계** — 위 유도는 진공에서 맥스웰 방정식이 *선형* 임에 전적으로 의존한다. 두 파동의 합도 해다(중첩원리). 그러나 충분히 강한 장에서는 양자전기역학(QED)의 진공편극으로 **광자–광자 산란** 이 일어나 진공조차 비선형 매질처럼 행동한다($\sim10^{18}$ V/m 규모). 거기서는 단순한 파동방정식이 깨진다(→ L3 QED).
- **고전장의 무한 자유도** — 파동방정식은 장을 연속적 자유도로 다룬다. 그러나 흑체복사의 자외선 파탄은 고전장 모드에 에너지 등분배를 적용하면 발산함을 보였다. 해결은 장의 *양자화* — 광자라는 알갱이(→ L3).
- **매질 속에서는 $c$ 가 아니다** — 진공에서만 $c=1/\sqrt{\varepsilon_0\mu_0}$. 매질에서는 $\varepsilon,\mu$ 가 진동수에 의존하며($\varepsilon(\omega)$) 분산이 생긴다(→ Ch6).

## 🧬 횡단 원리

- **최소작용** — 이 파동방정식은 전자기 작용 $S=-\tfrac14\int F_{\mu\nu}F^{\mu\nu}\,d^4x$ 의 오일러–라그랑주 방정식이 진공에서 환원된 형태다. 같은 파동방정식이 변분 원리에서도 나온다(→ Ch5-04, → L0 variational).
- **대칭과 보존** — 파동방정식의 선형성·시간 병진 불변성은 에너지 보존(포인팅 정리, → Ch3-04)으로 이어진다.
- **차원 분석** — $\mu_0\varepsilon_0$ 의 차원이 $(\text{속도})^{-2}$ 임은 단위만으로 확인된다($[\varepsilon_0]=\text{C}^2/(\text{N·m}^2)$, $[\mu_0]=\text{N/A}^2$). 차원이 이미 "여기에 속도가 숨어 있다"고 말한다(→ 02).

## 🪜 창발

- **상대성의 강제(→ L4)** — 파동방정식이 모든 관성계에서 *같은* $c$ 를 주려면, 갈릴레이 변환으로는 불가능하다. 맥스웰 방정식의 공변성을 요구하면 로런츠 변환과 특수상대성이 *강제* 된다. 즉 빛의 파동방정식이 상대성을 낳는다(→ Ch5-01).
- **광자(→ L3)** — 파동방정식을 양자화하면 에너지 $\hbar\omega$, 운동량 $\hbar\mathbf k$ 를 나르는 광자가 나온다. 고전 전자기파는 광자 수가 매우 많을 때의 결맞은 극한이다.
- **게이지장(→ L3)** — 이 파동방정식의 더 깊은 형태는 게이지 퍼텐셜 $A^\mu$ 의 파동방정식이며, $U(1)$ 게이지 대칭이 광자를 질량 없는(따라서 정확히 $c$ 로 가는) 입자로 만든다(→ Ch4-04).

## 📐 예측·반증

- **분산관계 $\omega=ck$** — 진공 평면파 $E\propto e^{i(kx-\omega t)}$ 를 대입하면 $-k^2=-\omega^2/c^2$, 즉 $\omega=ck$. 진공에서는 모든 진동수가 같은 위상속도 $c$ 로 간다. **반증 가능**: 만약 서로 다른 진동수의 빛이 진공에서 다른 속도로 온다면 파동방정식이 틀린 것. 감마선 폭발의 다파장 동시 도달 관측이 이를 매우 엄격히 검증한다($|v_\gamma-c|/c<10^{-15}$).
- **광자 질량 한계** — 만약 광자가 질량 $m_\gamma$ 를 가지면 파동방정식은 클라인–고든형 $\nabla^2 E-c^{-2}\partial_t^2 E=(m_\gamma c/\hbar)^2 E$ 가 되어 분산이 생긴다. 관측은 $m_\gamma<10^{-18}\,\text{eV}/c^2$ 로 묶는다 — 사실상 0.
- **양방향 전파의 대칭** — 달랑베르 해의 $f(x-ct)$ 와 $g(x+ct)$ 가 동등함은 시간 반전 대칭의 표현. 실험 1에서 펄스가 정확히 대칭으로 갈라짐을 확인할 수 있다.

## 🤔 다음 질문

우리는 $c^2=1/(\mu_0\varepsilon_0)$ 라는 *조합* 을 얻었다. 그런데 $\varepsilon_0$ 는 정전기(쿨롱 법칙)에서, $\mu_0$ 는 정자기(앙페르 법칙)에서 측정된 상수다. **빛의 속도가 어떻게 이 두 *정적인* 상수의 조합으로 나오는가?** 그리고 그 수치는 정말 측정된 광속과 맞는가? 다음 문서에서 CODATA 값을 직접 대입해 $2.998\times10^8$ m/s를 복원한다.

---

🧩 **Principle** — 진공 맥스웰에 $\nabla\times$ 를 취하고 앙페르–맥스웰을 대입한 뒤 $\nabla\times(\nabla\times)=\nabla(\nabla\cdot)-\nabla^2$ 항등식과 $\nabla\cdot\mathbf E=0$ 을 쓰면 $\nabla^2\mathbf E=c^{-2}\partial_t^2\mathbf E$ 가 나온다. 변위전류가 핵심 고리이며, 빛은 가정이 아니라 정리다.

🔬 **Boundary** — 고전 파동방정식은 선형성·연속 자유도에 의존한다. 초강력장(QED 진공편극·광자–광자 산란)과 흑체복사(자외선 파탄)에서 깨지고, 해결은 장의 양자화 — 광자(→ L3).

🪜 **Emergence** — 모든 관성계에서 같은 $c$ 를 요구하면 특수상대성이 강제되고(→ L4), 파동방정식을 양자화하면 광자가 나오며(→ L3), $U(1)$ 게이지 대칭이 광자를 질량 없는 입자로 지정한다(→ Ch4-04).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 자기장의 파동방정식 직접 유도</b></summary>

<br/>

**문제.** 진공 맥스웰에서 $\nabla^2\mathbf B=c^{-2}\partial_t^2\mathbf B$ 를 단계별로 유도하라.

**풀이.** 앙페르–맥스웰 (iv)에 $\nabla\times$ 를 취한다:
$$\nabla\times(\nabla\times\mathbf B)=\mu_0\varepsilon_0\frac{\partial}{\partial t}(\nabla\times\mathbf E)$$
우변에 패러데이 (iii) $\nabla\times\mathbf E=-\partial_t\mathbf B$ 를 대입:
$$\nabla\times(\nabla\times\mathbf B)=\mu_0\varepsilon_0\frac{\partial}{\partial t}\left(-\frac{\partial\mathbf B}{\partial t}\right)=-\mu_0\varepsilon_0\frac{\partial^2\mathbf B}{\partial t^2}$$
좌변에 항등식 적용 후 $\nabla\cdot\mathbf B=0$ (ii) 사용:
$$-\nabla^2\mathbf B=-\mu_0\varepsilon_0\frac{\partial^2\mathbf B}{\partial t^2}\ \Rightarrow\ \nabla^2\mathbf B=\frac1{c^2}\frac{\partial^2\mathbf B}{\partial t^2}\ \square$$
$\mathbf E$ 의 유도와 완전히 대칭임에 주목하라.

</details>

<details>
<summary><b>🟡 심화 — 벡터 항등식 한 줄 증명</b></summary>

<br/>

**문제.** $\nabla\times(\nabla\times\mathbf F)=\nabla(\nabla\cdot\mathbf F)-\nabla^2\mathbf F$ 를 레비–치비타 기호로 증명하라.

**풀이.** $i$ 성분을 쓴다($\partial_j\equiv\partial/\partial x_j$, 합 규약):
$$[\nabla\times(\nabla\times\mathbf F)]_i=\varepsilon_{ijk}\partial_j(\nabla\times\mathbf F)_k=\varepsilon_{ijk}\partial_j(\varepsilon_{klm}\partial_l F_m)$$
$\varepsilon_{ijk}\varepsilon_{klm}=\varepsilon_{kij}\varepsilon_{klm}=\delta_{il}\delta_{jm}-\delta_{im}\delta_{jl}$ 를 적용:
$$=(\delta_{il}\delta_{jm}-\delta_{im}\delta_{jl})\partial_j\partial_l F_m=\partial_i\partial_m F_m-\partial_j\partial_j F_i=\partial_i(\nabla\cdot\mathbf F)-\nabla^2 F_i$$
이는 곧 $\nabla(\nabla\cdot\mathbf F)-\nabla^2\mathbf F$ 의 $i$ 성분이다. $\square$ 진공에서 첫 항이 죽는 이유는 가우스 법칙 때문임을 명심하라.

</details>

<details>
<summary><b>🔴 논문 비평 — "변위전류는 불필요한 가정"이라는 주장 반박</b></summary>

<br/>

**문제.** 어떤 글이 "변위전류는 헬름홀츠 분해로 우회할 수 있으니 빛에 본질적이지 않다"고 주장한다. 위 유도를 근거로 비평하라.

**비평.** 단계 2에서 보았듯, 우변의 $\partial_t^2\mathbf E$ 항은 *오직* 앙페르 법칙의 우변에 $\mu_0\varepsilon_0\partial_t\mathbf E$ 가 있을 때만 등장한다. 변위전류를 제거하면 ($\nabla\times\mathbf B=0$ 진공) $\nabla\times(\nabla\times\mathbf E)=0$, 즉 $\nabla^2\mathbf E=0$ — 라플라스 방정식이 되어 *시간 진행이 사라진다*. 정적 해만 남고 전파하는 파동은 없다. 실험 2가 이를 수치로 보인다. 헬름홀츠 분해는 장을 종/횡 성분으로 *나누는* 도구일 뿐 변위전류를 *대체* 하지 못한다. 횡파 성분의 시간 진화 자체가 변위전류에 묶여 있기 때문이다. 따라서 주장은 거짓이다. 더 깊게는, 변위전류 없는 앙페르 법칙은 전하 보존($\partial_t\rho+\nabla\cdot\mathbf J=0$)과 모순되며(→ Ch2-05), 이 모순을 푸는 항이 동시에 빛을 낳는다는 것이 맥스웰 통일의 정수다.

</details>

---
<div align="center">

[◀ 이전](../ch2-maxwell-assembly/06-boundary-conditions.md) · [📚 README](../README.md) · [다음 ▶](./02-speed-of-light.md)

</div>
