# 로런츠 변환된 장

*관성계를 바꾸면 전기장과 자기장이 서로 섞인다. 운동하는 전하의 전기장은 진행 방향으로 납작한 팬케이크가 된다. 그러나 $E^2-c^2B^2$ 와 $\mathbf E\cdot\mathbf B$ 는 누구에게나 같다.*

---

## 🎯 핵심 질문

$F_{\mu\nu}$ 가 텐서라면(→ 02번), 관성계를 바꿀 때 정확히 어떻게 변환되는가? 한 관성계의 순수 전기장이 다른 계에서 *얼마나* 자기장으로 바뀌는가? 운동하는 전하의 장은 *어떻게* 변형되는가?

이 문서의 질문: **$F_{\mu\nu}$ 의 텐서 변환 규칙에서 $\mathbf E$, $\mathbf B$ 의 섞임 공식을 끌어내고 — 운동 전하의 장이 진행 방향으로 수축(팬케이크)됨을 유도하며 — 모든 관성계에서 불변인 조합($\mathbf E\cdot\mathbf B$, $E^2-c^2B^2$)이 무엇을 의미하는지 밝힌다.** 변환 공식을 외우는 것과, 텐서 변환에서 한 줄씩 끌어내고 그 불변량이 *왜* 불변인지 아는 것은 다르다.

## 🌍 어디서 나타나나

- **상대론적 입자빔**: 가속기의 전자 다발이 만드는 전기장이 빔 방향으로 납작해진다. 빔-빔 상호작용, 방사광 발생을 설계할 때 이 수축이 결정적.
- **자유전자 레이저·싱크로트론**: 상대론적 전자가 만드는 장의 변환이 복사 패턴을 전방으로 집중시킨다(→ 06번).
- **천체물리 제트**: 활동은하핵의 상대론적 제트에서 자기장과 전기장이 관측자 관성계에 따라 다르게 보인다. 도플러 빔잉과 결합.
- **자석 vs 전류의 통합 판정**: 어떤 장 배치가 "근본적으로 전기적"인지 "자기적"인지는 불변량 $E^2-c^2B^2$ 의 부호로 *관성계 독립적* 으로 판정 — 한쪽 관성계에서 순수 전기/자기로 만들 수 있는지 결정.

## 🔍 직관의 함정

**함정 1: "장의 모든 성분이 똑같이 변환된다."** 아니다. 운동 방향($\parallel$)에 *평행* 한 성분은 불변이고, *수직* 한 성분만 섞이고 증폭된다. $E_\parallel'=E_\parallel$, $B_\parallel'=B_\parallel$ 이지만 $E_\perp$, $B_\perp$ 는 $\gamma$ 와 함께 변환되며 서로를 만들어낸다. 방향별로 다른 규칙이 적용된다.

**함정 2: "전기장이 자기장으로 바뀌면 에너지가 새로 생긴다."** 에너지 밀도 $u=\frac{\varepsilon_0}2 E^2+\frac1{2\mu_0}B^2$ 는 관성계에 따라 다르다 — 하지만 이것은 모순이 아니다. 에너지는 4-운동량의 시간 성분이라 관성계 의존적인 것이 *당연하다*(질량중심 운동에너지처럼). 보존되는 것은 전체 4-운동량 $\partial_\mu T^{\mu\nu}=0$ 이다(→ 05번).

**함정 3: "불변량이 둘뿐인 건 우연이다."** 아니다. $F_{\mu\nu}$ 로 만들 수 있는 로런츠 스칼라는 정확히 두 개의 독립 조합 — $F_{\mu\nu}F^{\mu\nu}\propto B^2-E^2/c^2$ 와 $F_{\mu\nu}\tilde F^{\mu\nu}\propto\mathbf E\cdot\mathbf B$ — 뿐이다. 6성분 텐서가 로런츠 군(6 파라미터: 3 회전 + 3 부스트) 아래 갖는 불변량의 수가 군론적으로 2개로 정해진다.

## ⚙️ 제1원리 유도

**설정**: $S'$ 가 $S$ 에 대해 $+x$ 방향 속도 $v$ 로 움직인다. $\gamma=1/\sqrt{1-v^2/c^2}$, $\beta=v/c$.

**□ 1단계: 텐서 변환 규칙.** $F_{\mu\nu}$ 는 (0,2) 텐서:
$$F'_{\mu\nu}=\Lambda^\alpha_{\ \mu}\Lambda^\beta_{\ \nu}\,F_{\alpha\beta}$$
$x$ 부스트의 로런츠 행렬 $\Lambda$ 는 $(t,x)$ 블록에서 $\begin{pmatrix}\gamma & -\gamma\beta\\ -\gamma\beta & \gamma\end{pmatrix}$, $(y,z)$ 는 항등.

**□ 2단계: 평행 성분은 불변.** $E_x$ 는 $F_{01}$ 에 들어 있다. 변환하면:
$$F'_{01}=\Lambda^\alpha_{\ 0}\Lambda^\beta_{\ 1}F_{\alpha\beta}=\gamma^2 F_{01}-\gamma^2\beta^2 F_{10}+\dots$$
부스트 행렬을 대입해 정리하면 $\gamma^2(1-\beta^2)F_{01}=F_{01}$. 따라서
$$E_x'=E_x,\qquad B_x'=B_x$$
운동 방향 성분은 부스트에 영향받지 않는다.

**□ 3단계: 수직 전기장의 변환.** $E_y$ 는 $F_{02}=E_y/c$. 변환:
$$F'_{02}=\Lambda^\alpha_{\ 0}\Lambda^\beta_{\ 2}F_{\alpha\beta}=\Lambda^0_{\ 0}\Lambda^2_{\ 2}F_{02}+\Lambda^1_{\ 0}\Lambda^2_{\ 2}F_{12}=\gamma F_{02}-\gamma\beta F_{12}$$
$F_{02}=E_y/c$, $F_{12}=-B_z$ 를 대입:
$$\frac{E_y'}{c}=\gamma\frac{E_y}{c}+\gamma\beta B_z\ \Rightarrow\ E_y'=\gamma(E_y+vB_z)$$
이것이 핵심 섞임 — *전기장 $E_y'$ 안에 자기장 $B_z$ 가 들어왔다*.

**□ 4단계: 변환 공식 전체.** 같은 절차를 모든 성분에:
$$\boxed{\begin{aligned}
E_x'&=E_x, & B_x'&=B_x,\\
E_y'&=\gamma(E_y-vB_z), & B_y'&=\gamma\left(B_y+\tfrac{v}{c^2}E_z\right),\\
E_z'&=\gamma(E_z+vB_y), & B_z'&=\gamma\left(B_z-\tfrac{v}{c^2}E_y\right).
\end{aligned}}$$
(부호는 부스트 방향 규약에 따름.) 벡터형: $\mathbf E_\perp'=\gamma(\mathbf E_\perp+\mathbf v\times\mathbf B)$, $\mathbf B_\perp'=\gamma(\mathbf B_\perp-\frac1{c^2}\mathbf v\times\mathbf E)$. $\square$

**□ 5단계: 순수 전기 → 전기+자기.** $S$ 에서 $\mathbf B=0$, $\mathbf E=(0,E_y,0)$ 라 하자. $S'$ 에서:
$$E_y'=\gamma E_y,\qquad B_z'=-\gamma\frac{v}{c^2}E_y\ne 0$$
순수 전기장이었던 것이 $S'$ 에서 자기장을 *낳았다* — 01번의 정성적 주장이 정량 공식으로. 이것이 "운동 전하는 $\mathbf B$ 도 만든다"의 정확한 형태.

**□ 6단계: 운동 전하의 팬케이크 장.** 정지 전하의 장은 구대칭 쿨롱장. 속도 $v$ 로 부스트하면 — 좌표 변환($x'=\gamma(x-vt)$)으로 등전위면이 운동 방향으로 수축한다. 결과적으로 운동 전하의 전기장:
$$\mathbf E=\frac{q}{4\pi\varepsilon_0}\frac{(1-\beta^2)\,\hat{\mathbf r}}{r^2(1-\beta^2\sin^2\theta)^{3/2}}$$
$\theta$ 는 운동 방향과 관측 방향 사이 각. $\theta=90°$(수직)에서 장이 $\gamma$ 배 *강해지고*, $\theta=0°$(전후방)에서 $\gamma^2$ 배 *약해진다*. 장이 운동 방향에 수직한 원판으로 압축 — **팬케이크**. $\square$

**□ 7단계: 불변량.** 두 로런츠 스칼라:
$$F_{\mu\nu}F^{\mu\nu}=2\left(B^2-\frac{E^2}{c^2}\right)\quad\Rightarrow\quad E^2-c^2B^2=\text{불변}$$
$$F_{\mu\nu}\tilde F^{\mu\nu}=-\frac4c\,\mathbf E\cdot\mathbf B\quad\Rightarrow\quad \mathbf E\cdot\mathbf B=\text{불변}$$
4단계 변환 공식에 대입해 직접 확인 가능. 의미: (1) $E^2-c^2B^2>0$ 이면 어떤 관성계에서 순수 전기장으로 만들 수 있다($\mathbf B=0$인 계 존재). $<0$ 이면 순수 자기장으로. (2) $\mathbf E\cdot\mathbf B=0$ 이면 어떤 관성계에서 $\mathbf E\perp\mathbf B$ 유지(평면파가 그 예). 둘 다 불변이라 — 평면파의 $E^2-c^2B^2=0$, $\mathbf E\cdot\mathbf B=0$ 은 *모든 관성계에서 빛이 빛임* 을 뜻한다. $\square$

## 🧪 실험·관측 증거

- **상대론적 전자빔의 횡장 증강**: 가속기에서 $\gamma\sim 10^4$ 전자 다발의 횡방향 전기장이 $\gamma$ 배 강화됨을 빔 진단 장치가 측정. 팬케이크 장의 직접 확인.
- **싱크로트론 복사의 전방 집중**: 팬케이크 장 + 변환된 복사가 $1/\gamma$ 각폭으로 좁혀짐(→ 06번). 방사광 시설의 밝기가 이 효과에 의존.
- **운동 전하 충돌의 충격 매개변수 의존성**: 빠른 하전입자의 이온화 손실(베테 공식)이 횡장 증강을 반영 — 측정된 에너지 손실이 팬케이크 장 예측과 일치.
- **불변량의 관성계 독립성**: 평면 전자기파가 어느 관성계에서도 $|\mathbf E|=c|\mathbf B|$, $\mathbf E\perp\mathbf B$ 를 유지 — $E^2-c^2B^2=0$, $\mathbf E\cdot\mathbf B=0$ 불변의 관측적 확인.

## 🔬 경계

- **점전하 팬케이크 장의 발산**: $r\to0$ 에서 장 에너지 발산. 고전 전자 반지름 이하에서 양자 효과 필요(→ L3).
- **극강 장의 불변량 위반 없음, 그러나 진공 비선형성**: $\mathbf E\cdot\mathbf B\ne0$ 이고 장이 슈윙거 한계 근처면 진공이 복굴절(오일러-하이젠베르크). 고전 불변량은 유지되나 진공 자체가 광자-광자 산란으로 매질처럼 행동(→ L3 QED).
- **균일 가속 전하의 역설**: 등가속 전하가 복사하는가 — 관성계 의존적 기술과 복사 반작용(→ Ch3-05)이 얽혀 고전 이론의 미묘한 경계.

## 🧬 횡단 원리

- **상대성 원리(L4)**: 같은 $F_{\mu\nu}$ 의 다른 관성계 분해. $\mathbf E$, $\mathbf B$ 분류는 관성계 의존적이지만 물리적 사건은 불변.
- **불변량 = 군론적 사실(L0 symmetry)**: 로런츠 군 아래 텐서의 불변량 개수가 군 구조로 결정. "무엇이 변하고 무엇이 안 변하나"는 대칭이 답한다.
- **차원 분석(L0 dimensional)**: $E^2-c^2B^2$ 에서 $c^2$ 가 두 장을 같은 차원으로 묶는 역할 — $c$ 가 전기와 자기의 환율.

## 🪜 창발

- **L4 특수상대성**: 장 변환 공식은 4-벡터·텐서 변환의 직접 응용. 전자기가 상대성의 정합성 시험대.
- **L4 일반상대성**: 팬케이크 장의 에너지-운동량이 중력장을 만든다(빠른 입자의 중력 효과 → 05번, 아이히라르트 메트릭).
- **L3 QED 진공 비선형성**: 불변량 $\mathbf E\cdot\mathbf B$, $E^2-c^2B^2$ 가 오일러-하이젠베르크 유효 라그랑지안의 변수 — 진공의 광자-광자 산란이 이 불변량의 고차항.

## 📐 예측·반증

- **장 변환 예측**: 정지 전하($\mathbf B=0$)를 부스트하면 $B_z'=-\gamma v E_y/c^2$ 가 *정확히* 예측됨. 측정값 불일치 시 변환 규칙 붕괴.
- **불변량 예측(반증)**: 어떤 관성계에서든 $E^2-c^2B^2$ 와 $\mathbf E\cdot\mathbf B$ 가 같은 값. 한 관성계에서 다른 값이 측정되면 로런츠 공변성 위반 — 강한 반증 검정.
- **수치 점검**: 아래에서 임의 장을 여러 관성계로 변환해 두 불변량이 보존되는지, 순수 전기장이 자기장을 낳는지 확인.

### 실험 3: 장의 로런츠 변환에서 불변량 보존 확인

```python
import numpy as np
import matplotlib.pyplot as plt

c = 1.0

def boost_fields(E, B, beta):
    """x방향 부스트로 (E,B) -> (E',B')"""
    g = 1/np.sqrt(1-beta**2)
    Ex,Ey,Ez = E; Bx,By,Bz = B
    Exp = Ex
    Eyp = g*(Ey - beta*c*Bz)
    Ezp = g*(Ez + beta*c*By)
    Bxp = Bx
    Byp = g*(By + beta/c*Ez)
    Bzp = g*(Bz - beta/c*Ey)
    return np.array([Exp,Eyp,Ezp]), np.array([Bxp,Byp,Bzp])

# 임의의 초기 장
E = np.array([0.3, 1.0, -0.4])
B = np.array([0.2, -0.5, 0.7])

I1 = lambda E,B: np.dot(E,E) - c**2*np.dot(B,B)   # E^2 - c^2 B^2
I2 = lambda E,B: np.dot(E,B)                        # E . B

betas = np.linspace(-0.95, 0.95, 200)
inv1, inv2 = [], []
for be in betas:
    Ep, Bp = boost_fields(E, B, be)
    inv1.append(I1(Ep,Bp)); inv2.append(I2(Ep,Bp))

print("I1 변동폭:", np.ptp(inv1), " (이론값:", I1(E,B), ")")
print("I2 변동폭:", np.ptp(inv2), " (이론값:", I2(E,B), ")")

# 순수 전기장이 자기장을 낳는 시연
E0 = np.array([0,1.0,0]); B0 = np.array([0,0,0])
Ep, Bp = boost_fields(E0, B0, 0.6)
print("\n순수 E를 0.6c 부스트 -> B' =", Bp, "(0이 아님!)")

fig, ax = plt.subplots(1,2,figsize=(11,4))
ax[0].plot(betas, inv1, lw=2, label='E²−c²B²')
ax[0].plot(betas, inv2, lw=2, label='E·B')
ax[0].axhline(I1(E,B), ls='--', c='gray'); ax[0].axhline(I2(E,B), ls=':', c='gray')
ax[0].set_xlabel('β = v/c'); ax[0].set_ylabel('불변량')
ax[0].set_title('두 불변량은 모든 관성계에서 일정'); ax[0].legend(); ax[0].grid(alpha=0.3)

# 팬케이크 장: 운동 전하의 각도 의존
theta = np.linspace(0, 2*np.pi, 400)
for be in [0.0, 0.6, 0.9]:
    g2 = 1/(1-be**2)
    Efield = (1-be**2)/(1-be**2*np.sin(theta)**2)**1.5
    ax[1].plot(theta, Efield, label=f'β={be}')
ax[1].set_title('운동 전하 E장의 각도 분포 (팬케이크)')
ax[1].set_xlabel('θ (운동방향 기준)'); ax[1].set_ylabel('|E| (상대)')
ax[1].legend(); ax[1].grid(alpha=0.3)
plt.tight_layout(); plt.show()
```

두 불변량이 모든 $\beta$ 에서 일정함(변동폭 $\sim10^{-15}$)을 확인하고, 순수 전기장 부스트가 0이 아닌 자기장을 낳음을, 그리고 운동 전하 장이 $\theta=90°$ 에서 솟구치는 팬케이크 모양임을 본다.

## 🤔 다음 질문

장 변환과 불변량을 손에 쥐었다. 그런데 $F_{\mu\nu}$ 와 그 불변량은 *어디서 오는가*? 맥스웰 방정식을 더 깊은 원리에서 — *작용을 최소화하라* 는 변분 원리에서 — 끌어낼 수 있는가? 불변량 $F_{\mu\nu}F^{\mu\nu}$ 가 바로 작용의 라그랑지안 밀도라는 사실이 우연인가? 다음 문서에서 전자기 라그랑지안 $-\frac14 F^2$ 와 그 변분을 본다.

---

🧩 **Principle** — $F_{\mu\nu}$ 텐서 변환에서 $\mathbf E_\perp'=\gamma(\mathbf E_\perp+\mathbf v\times\mathbf B)$ 등 섞임 공식이 나오고, 운동 전하 장이 팬케이크로 수축하며, $E^2-c^2B^2$ 와 $\mathbf E\cdot\mathbf B$ 가 로런츠 불변.

🔬 **Boundary** — 점전하 팬케이크 장 발산, 슈윙거 한계 근처 진공 복굴절(오일러-하이젠베르크), 균일 가속 전하 복사 역설.

🪜 **Emergence** — 장 변환은 L4 특수상대성의 응용, 팬케이크 장 에너지는 L4 GR 중력원, 불변량은 L3 QED 진공 비선형 라그랑지안의 변수.

## 📝 연습문제

<details>
<summary><b>[기초] 순수 자기장의 부스트</b></summary>

$S$ 에서 $\mathbf E=0$, $\mathbf B=(0,0,B_0)$ 인 균일 자기장을 $+x$ 로 $v$ 부스트했을 때 $S'$ 의 $\mathbf E'$, $\mathbf B'$ 를 구하라. 어떤 장이 새로 생기는가?

**해설**: 변환 공식에서 $E_y'=\gamma(E_y-vB_z)=-\gamma v B_0$, $E_z'=\gamma(E_z+vB_y)=0$, $B_z'=\gamma(B_z-\frac{v}{c^2}E_y)=\gamma B_0$. 따라서 $\mathbf E'=(0,-\gamma vB_0,0)$, $\mathbf B'=(0,0,\gamma B_0)$. 순수 자기장이 $S'$ 에서 *전기장* 을 낳았다 — 01번과 대칭. 불변량 점검: $E'^2-c^2B'^2=\gamma^2v^2B_0^2-c^2\gamma^2B_0^2=\gamma^2B_0^2(v^2-c^2)=-c^2B_0^2$, 이는 $S$ 의 $0-c^2B_0^2$ 와 같다. 불변량 유지 확인.

</details>

<details>
<summary><b>[심화] 어느 관성계에서 순수 전기/자기로 만들 수 있나</b></summary>

장 배치가 (a) $E^2-c^2B^2>0$, $\mathbf E\cdot\mathbf B=0$ 이거나 (b) $E^2-c^2B^2<0$, $\mathbf E\cdot\mathbf B=0$ 일 때, 각각 어떤 관성계로 가면 순수 전기장 또는 순수 자기장이 되는지 논하라. (c) $\mathbf E\cdot\mathbf B\ne0$ 이면?

**해설**: $\mathbf E\cdot\mathbf B$ 가 불변이므로 $\mathbf E\cdot\mathbf B=0$ 일 때만 한쪽을 0으로 만들 수 있다(다른 하나가 0이면 곱도 0). (a) $E^2-c^2B^2>0$ 이고 $\mathbf E\cdot\mathbf B=0$: $\mathbf E\times\mathbf B$ 방향으로 속도 $v=c^2B/E$ ($v<c$ 보장)로 부스트하면 $\mathbf B'=0$, 순수 전기장. (b) $E^2-c^2B^2<0$: 같은 방향으로 $v=E/B$ ($v<c$)로 부스트하면 $\mathbf E'=0$, 순수 자기장. (c) $\mathbf E\cdot\mathbf B\ne0$: 두 불변량 모두 0이 아니라 어떤 관성계에서도 $\mathbf E$, $\mathbf B$ 가 *평행하게* 정렬되는 관성계까지만 갈 수 있고, 한쪽을 완전히 0으로 만들 수 없다. 이것이 불변량이 장의 "본질적 성격"을 관성계 독립적으로 분류하는 방식이다.

</details>

<details>
<summary><b>[논문 비평] 팬케이크 장과 충격파 근사(Weizsäcker-Williams)</b></summary>

상대론적 하전입자의 팬케이크 장을 "등가 광자 다발"로 취급하는 Weizsäcker-Williams 근사가 입자물리에서 널리 쓰인다. 이 근사의 물리적 정당성과 적용 한계를 비평하라.

**해설**: *정당성* — $\gamma\gg1$ 에서 운동 전하의 횡장이 진행 방향에 수직한 얇은 원판(두께 $\sim 1/\gamma$)으로 압축되고, $E_\perp\approx cB_\perp$ 로 거의 평면파 같은 관계를 만족($E^2-c^2B^2\to0$). 따라서 빠른 전하의 장을 *실광자 스펙트럼* 으로 근사할 수 있고, 광자-표적 단면적으로 충돌 과정을 계산하는 강력한 도구가 된다(초상대론적 충돌, 광생성). *한계* — (1) $\gamma$ 가 충분히 크지 않으면 $E^2-c^2B^2$ 가 0에서 멀어져 "실광자" 근사가 깨진다. (2) 충격 매개변수가 작을 때(근접 충돌) 종방향 장 성분을 무시할 수 없다. (3) 가상광자는 질량껍질 밖($q^2\ne0$)이라 실광자와 엄밀히 같지 않다 — 스펙트럼의 적분 한계 설정에 모호성. *비평* — WW 근사는 팬케이크 장의 기하학적 직관을 정량 도구로 승화시킨 모범 사례지만, "장 = 광자"라는 환원이 운동학적 극한($\gamma\to\infty$, 작은 $q^2$)에서만 정당하다. 근사의 성공이 03번 불변량의 물리적 의미($E^2-c^2B^2\to0$이 빛-같음)를 역으로 입증한다.

</details>

---
<div align="center">

[◀ 이전](./02-four-potential-field-tensor.md) · [📚 README](../README.md) · [다음 ▶](./04-em-lagrangian.md)

</div>
