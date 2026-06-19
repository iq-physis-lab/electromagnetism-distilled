# 전자기파의 구조 — 횡파, 직교성, 그리고 편광

*"빛이 파동이라고 *말하는 것* 과, 평면파 해를 맥스웰에 다시 넣어 $\mathbf E\perp\mathbf B\perp\mathbf k$ 를 *강제* 하는 것은 다르다."*

## 🎯 핵심 질문

파동방정식은 빛의 *속도* 를 주었지만, $\mathbf E$ 와 $\mathbf B$ 가 *어느 방향으로* 진동하는지는 말하지 않았다. 파동방정식 자체는 종파도 횡파도 허용하는 듯 보인다. 그러나 맥스웰의 *네* 방정식(특히 가우스 법칙과 패러데이)을 평면파 해에 다시 적용하면, **전자기파는 반드시 횡파이고, $\mathbf E\perp\mathbf B\perp\mathbf k$ 이며, $|\mathbf E|=c|\mathbf B|$ 이고, $\mathbf E,\mathbf B,\mathbf k$ 가 오른손 좌표계를 이룬다** 는 것이 *강제* 된다.

그리고 $\mathbf E$ 의 진동면이 시간에 따라 어떻게 회전하는가 — **편광**(선형·원형·타원) — 은 빛의 두 번째 자유도이며, 스토크스 파라미터로 완전히 기술된다. 이 문서는 평면파 해의 구조를 제1원리로 끌어낸다($\square$).

## 🌍 어디서 나타나나

- **편광 선글라스** — 수면·도로의 반사광은 수평 편광이 강하다. 수직 투과축의 편광판이 이를 걸러 눈부심을 줄인다.
- **LCD 디스플레이** — 액정이 편광면을 회전시키고 두 편광판 사이에서 명암을 만든다. 화면이 편광되어 있어 편광 선글라스로 보면 어두워진다.
- **3D 영화·원형 편광** — 좌·우 눈에 반대 방향 원형 편광을 보내 입체 영상을 만든다.
- **천문 편광 측정** — 싱크로트론 복사, CMB의 E-mode/B-mode 편광은 자기장·중력파의 흔적을 담는다.
- **광통신** — 편광 분할 다중화(PDM)로 한 광섬유에 두 채널을 싣는다.

## 🔍 직관의 함정

**함정 1 — "파동이면 종파일 수도 있지 않나."** 음파는 종파다. 그러나 전자기파는 가우스 법칙 $\nabla\cdot\mathbf E=0$ 이 진행 방향 성분을 강제로 0으로 만들어 *반드시 횡파* 다. 아래 유도가 보인다.

**함정 2 — "$\mathbf B$ 는 $\mathbf E$ 보다 약하니 덜 중요하다."** SI 단위로 $|\mathbf B|=|\mathbf E|/c$ 라서 수치가 $\sim10^8$ 배 작다. 그러나 이는 단위 탓일 뿐이다. 자기력에 등장하는 것은 $v\mathbf B$ 이고 $v\sim c$ 이면 $cB=E$ — 전기력과 자기력의 *물리적 크기는 대등* 하다. 빛에서 $\mathbf E,\mathbf B$ 는 동등한 파트너다.

**함정 3 — "원형 편광은 두 개의 빛이다."** 원형 편광은 *하나* 의 빛으로, $\mathbf E$ 벡터의 끝이 원을 그린다. 직교하는 두 선형 편광이 $90°$ 위상차로 겹친 것으로 *분해* 할 수 있을 뿐, 별개의 두 광선이 아니다. 기저를 바꾸면 원형 편광이 더 자연스럽다(각운동량 고유상태).

## ⚙️ 제1원리 유도

**출발 — 평면파 시도해.** 진동수 $\omega$, 파수벡터 $\mathbf k$ 의 단색 평면파를 가정한다(복소 표기, 실수부가 물리량):

$$\mathbf E(\mathbf r,t)=\mathbf E_0\,e^{i(\mathbf k\cdot\mathbf r-\omega t)},\qquad \mathbf B(\mathbf r,t)=\mathbf B_0\,e^{i(\mathbf k\cdot\mathbf r-\omega t)}.$$

이 형태에서 미분 연산자는 대수로 바뀐다:
$$\nabla\to i\mathbf k,\qquad \frac{\partial}{\partial t}\to -i\omega.$$

**단계 1 — 분산관계.** 파동방정식 $\nabla^2\mathbf E=c^{-2}\partial_t^2\mathbf E$ 에 대입:
$$(i\mathbf k)\cdot(i\mathbf k)\,\mathbf E=\frac1{c^2}(-i\omega)^2\mathbf E\ \Rightarrow\ -k^2=-\frac{\omega^2}{c^2}\ \Rightarrow\ \boxed{\omega=ck}\qquad\square$$

**단계 2 — 횡파성($\mathbf E\perp\mathbf k$).** 가우스 법칙 $\nabla\cdot\mathbf E=0$ 에 대입:
$$i\mathbf k\cdot\mathbf E_0=0\ \Rightarrow\ \mathbf k\cdot\mathbf E_0=0.$$
**$\mathbf E$ 는 진행 방향 $\mathbf k$ 에 수직** — 종파 성분이 없다. 같은 논리로 $\nabla\cdot\mathbf B=0$ 에서 $\mathbf k\cdot\mathbf B_0=0$. □

**단계 3 — $\mathbf B\perp\mathbf E$ 와 오른손 관계.** 패러데이 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 에 대입:
$$i\mathbf k\times\mathbf E_0=-(-i\omega)\mathbf B_0=i\omega\mathbf B_0\ \Rightarrow\ \mathbf B_0=\frac{\mathbf k\times\mathbf E_0}{\omega}=\frac{\hat{\mathbf k}\times\mathbf E_0}{c}.$$
따라서 $\mathbf B_0$ 는 $\mathbf k$ 와 $\mathbf E_0$ 양쪽에 수직이고, $(\mathbf E_0,\mathbf B_0,\hat{\mathbf k})$ 가 **오른손 좌표계** 를 이룬다. □

**단계 4 — 크기 비율.** 위 식에서 $\mathbf E_0\perp\hat{\mathbf k}$ 이므로 $|\hat{\mathbf k}\times\mathbf E_0|=|\mathbf E_0|$:
$$|\mathbf B_0|=\frac{|\mathbf E_0|}{c}\ \Rightarrow\ \boxed{|\mathbf E|=c|\mathbf B|}\qquad\square$$

**단계 5 — 일관성 점검(앙페르–맥스웰).** $\nabla\times\mathbf B=\mu_0\varepsilon_0\partial_t\mathbf E$ 에 대입:
$$i\mathbf k\times\mathbf B_0=\mu_0\varepsilon_0(-i\omega)\mathbf E_0\ \Rightarrow\ \mathbf k\times\mathbf B_0=-\frac{\omega}{c^2}\mathbf E_0.$$
단계 3의 $\mathbf B_0=(\hat{\mathbf k}\times\mathbf E_0)/c$ 를 넣어 $\mathbf k\times(\hat{\mathbf k}\times\mathbf E_0)=-k\mathbf E_0$(BAC–CAB와 $\mathbf k\cdot\mathbf E_0=0$)임을 쓰면 양변이 일치 — 네 방정식이 *모두* 무모순. □

**단계 6 — 편광: 두 횡 자유도.** $\mathbf k=k\hat{\mathbf z}$ 로 잡으면 $\mathbf E_0$ 는 $xy$ 평면 위 임의 복소벡터:
$$\mathbf E_0=E_x\hat{\mathbf x}+E_y\hat{\mathbf y},\qquad E_x=a_x e^{i\delta_x},\ E_y=a_y e^{i\delta_y}.$$
- **선형 편광**: $\delta_x=\delta_y$ (또는 차이가 $\pi$) → $\mathbf E$ 가 고정된 직선을 따라 진동.
- **원형 편광**: $a_x=a_y$, $\delta_y-\delta_x=\pm\pi/2$ → $\mathbf E$ 끝이 원을 그림($+$는 좌선, $-$는 우선, 관례 주의).
- **타원 편광**: 일반적인 경우, $\mathbf E$ 끝이 타원을 그림.

**단계 7 — 스토크스 파라미터.** 측정 가능한(세기 차원) 네 실수로 편광을 완전 기술:
$$S_0=a_x^2+a_y^2,\quad S_1=a_x^2-a_y^2,\quad S_2=2a_xa_y\cos\delta,\quad S_3=2a_xa_y\sin\delta,$$
여기서 $\delta=\delta_y-\delta_x$. 완전 편광이면 $S_0^2=S_1^2+S_2^2+S_3^2$. 부분 편광도는 $P=\sqrt{S_1^2+S_2^2+S_3^2}/S_0\le1$. $(S_1,S_2,S_3)/S_0$ 는 **푸앵카레 구** 위의 점이다. □

## 🧪 실험·관측 증거

- **말뤼스 법칙(1809)** — 편광판 통과 세기 $I=I_0\cos^2\theta$. 빛이 *방향성 있는 횡파* 임의 직접 증거. 종파라면 회전에 무관해야 한다.
- **편광에 의한 산란** — 하늘의 푸른빛은 $90°$ 산란 방향에서 강하게 편광된다(레일리 산란). 편광판으로 하늘을 보면 밝기가 변한다.
- **광압의 각운동량** — 원형 편광 빛이 흡수체에 *토크* 를 준다(베스 실험, 1936). 원형 편광이 스핀 각운동량 $\pm\hbar$/광자를 나른다는 증거.
- **CMB 편광** — 플랑크·BICEP의 E/B-mode 측정으로 초기 우주 물리를 탐사.

### 실험 1: 평면파에서 $\mathbf E\perp\mathbf B\perp\mathbf k$, $|\mathbf E|=c|\mathbf B|$ 수치 확인

```python
import numpy as np

c = 299_792_458.0
k_hat = np.array([0, 0, 1.0])          # 진행 방향 +z
E0 = np.array([3.0, -1.5, 0.0])        # 임의의 횡방향 E (z성분 없음)
# 단계 2: 횡파성 확인
assert abs(np.dot(k_hat, E0)) < 1e-12, "E는 k에 수직이어야 함"

# 단계 3: B0 = (k_hat × E0)/c
B0 = np.cross(k_hat, E0) / c
print("k·E =", np.dot(k_hat, E0), " (≈0: 횡파)")
print("E·B =", np.dot(E0, B0),   " (≈0: 직교)")
print("|E|/|B| =", np.linalg.norm(E0)/np.linalg.norm(B0), " vs c =", c)
# (E0, B0, k_hat) 오른손계 확인: E0 × B0 가 +k 방향?
handed = np.cross(E0, B0)
print("E×B 방향 (정규화) =", handed/np.linalg.norm(handed))  # → [0,0,+1]
```

### 실험 2: 편광 타원 — 위상차에 따른 $\mathbf E$ 궤적

```python
import numpy as np
import matplotlib.pyplot as plt

t = np.linspace(0, 2*np.pi, 400)
cases = {
    '선형 (δ=0)':        (1.0, 1.0, 0.0),
    '원형 (a=b, δ=π/2)': (1.0, 1.0, np.pi/2),
    '타원 (δ=π/4)':       (1.5, 0.8, np.pi/4),
}
fig, axes = plt.subplots(1, 3, figsize=(12, 4))
for ax, (label, (ax_, ay_, delta)) in zip(axes, cases.items()):
    Ex = ax_ * np.cos(t)
    Ey = ay_ * np.cos(t + delta)       # 위상차 δ
    ax.plot(Ex, Ey)
    ax.set_title(label); ax.set_aspect('equal')
    ax.set_xlabel('E_x'); ax.set_ylabel('E_y'); ax.grid(alpha=0.3)
    # 스토크스
    S0 = ax_**2 + ay_**2; S1 = ax_**2 - ay_**2
    S2 = 2*ax_*ay_*np.cos(delta); S3 = 2*ax_*ay_*np.sin(delta)
    P = np.sqrt(S1**2 + S2**2 + S3**2)/S0
    ax.text(0.05, 0.92, f'P={P:.2f}', transform=ax.transAxes)
plt.suptitle('편광 상태: E 벡터 끝의 궤적과 스토크스 편광도 P')
plt.tight_layout(); plt.show()
```

### 실험 3: 말뤼스 법칙 — 편광판 회전 세기

```python
import numpy as np
import matplotlib.pyplot as plt

theta = np.linspace(0, 2*np.pi, 360)
I = np.cos(theta)**2          # 말뤼스: I = I0 cos²θ
plt.polar(theta, I)
plt.title('말뤼스 법칙 I = I₀cos²θ — 횡파의 증거 (종파면 θ 무관)')
plt.show()
# cos²θ 의 두 극대(0, π)와 두 극소(π/2, 3π/2): 빛에 방향성이 있다.
```

## 🔬 경계

- **종파 광자?** — 진공 자유 광자는 두 횡편광 상태뿐(질량 0의 게이지 입자라 종편광 자유도가 없다, → Ch4 게이지). 그러나 매질·근접장(near field)이나 가상광자(virtual photon)에서는 종성분이 나타난다.
- **비선형·강한 장** — 위 유도는 선형 중첩(서로 다른 편광이 독립)에 의존한다. 비선형 매질에서는 편광 회전·파라메트릭 변환 등으로 편광이 섞인다. QED 진공에서도 강한 자기장이 복굴절을 유도한다(진공 복굴절, 관측 시도 중, → L3).
- **부분 편광·결맞음** — 단색 완전 편광은 이상화다. 실제 광원은 부분 편광이며, 스토크스 형식과 결맞음 행렬이 필요하다. $P<1$ 은 고전 파동의 한계가 아니라 통계적 혼합이다.

## 🧬 횡단 원리

- **대칭과 자유도** — 횡파의 두 편광 자유도는 게이지 대칭으로 *지정* 된다. 6성분 장이 게이지 자유도를 빼면 두 물리 자유도로 줄어든다(→ Ch4, → L0 symmetry).
- **각운동량 보존** — 원형 편광의 스핀 각운동량($\pm\hbar$/광자)은 빛–물질 토크 교환에서 보존된다. 편광은 회전 대칭의 표현이다.
- **푸리에 분해** — 임의 파동을 평면파 모드로 분해하는 것은 진공 맥스웰의 선형성·병진 불변성의 직접 귀결.

## 🪜 창발

- **광자 스핀(→ L3)** — 양자화하면 원형 편광 = 스핀 $\pm\hbar$ 의 광자 헬리시티 고유상태. 종편광이 없는 것은 광자가 질량 0이기 때문(게이지 불변성의 귀결, → Ch4-04).
- **편광 얽힘(→ L3)** — 파라메트릭 하향변환으로 만든 편광 얽힘 광자쌍은 벨 부등식 위반을 검증하는 표준 도구. 고전 편광 자유도가 양자 정보의 큐비트가 된다.
- **상대론적 도플러·광행차(→ L4)** — 편광 방향과 진동수는 관성계에 따라 변환된다. 스토크스 파라미터의 변환은 로런츠 변환과 얽힌다.

## 📐 예측·반증

- **말뤼스 $\cos^2\theta$** — 실험 3이 보이듯 정확히 $\cos^2$. 만약 종파 성분이 있으면 각도 무관 배경이 더해진다. 측정은 횡파성을 엄격히 지지.
- **$|E|=c|B|$ 의 정량** — 태양 상수 $\sim1361$ W/m²에서 $\langle S\rangle=\tfrac12 c\varepsilon_0 E_0^2$ 로 $E_0\approx1000$ V/m, $B_0=E_0/c\approx3.4\,\mu$T를 예측 → 직접 측정과 대조 가능(→ Ch3-04).
- **스토크스 보존** — $S_0^2=S_1^2+S_2^2+S_3^2$ 가 완전 편광에서 성립. 부분 편광($P<1$)은 결맞음 손실의 정량 척도. 광학 실험에서 푸앵카레 구 위 점으로 추적 가능.

## 🤔 다음 질문

이제 빛의 *구조* — 횡파, 직교성, 편광 — 를 안다. 그런데 이 진동하는 장은 무엇을 *나르는가*? 빛은 데우고(에너지), 밀고(운동량·복사압), 돌린다(각운동량). 장이 단순한 수학적 기호가 아니라 **에너지와 운동량을 운반하는 실재** 임을 어떻게 정량화하는가? 다음 문서에서 포인팅 벡터 $\mathbf S=\tfrac1{\mu_0}\mathbf E\times\mathbf B$, 운동량 밀도 $\varepsilon_0\mathbf E\times\mathbf B$, 그리고 맥스웰 응력텐서 $T_{ij}$ 를 유도한다.

---

🧩 **Principle** — 평면파 $e^{i(\mathbf k\cdot\mathbf r-\omega t)}$ 를 네 진공 맥스웰 방정식에 넣으면 $\omega=ck$, $\mathbf k\cdot\mathbf E=0$(횡파), $\mathbf B=\hat{\mathbf k}\times\mathbf E/c$, $|\mathbf E|=c|\mathbf B|$, 오른손계가 강제된다. 두 횡 자유도가 편광(선형·원형·타원)을 낳고 스토크스 파라미터로 완전 기술된다.

🔬 **Boundary** — 진공 자유 광자는 두 횡편광뿐(게이지 불변·질량 0). 매질·근접장·가상광자는 종성분, 비선형·강한 장은 편광 혼합·진공 복굴절을 일으킨다(→ L3).

🪜 **Emergence** — 원형 편광은 광자 헬리시티 $\pm\hbar$ 로 양자화되고(→ L3), 편광은 큐비트로서 얽힘·벨 위반의 무대가 되며(→ L3), 스토크스 파라미터는 로런츠 변환과 얽힌다(→ L4).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 자기장 진폭 계산</b></summary>

<br/>

**문제.** $E_0=500$ V/m의 평면 전자기파에서 $B_0$ 와, 전기·자기 에너지 밀도의 비를 구하라.

**풀이.** $B_0=E_0/c=500/(3\times10^8)\approx1.67\times10^{-6}$ T $=1.67\,\mu$T.
에너지 밀도: $u_E=\tfrac12\varepsilon_0 E_0^2$, $u_B=\tfrac{1}{2\mu_0}B_0^2=\tfrac{1}{2\mu_0}(E_0/c)^2=\tfrac{\varepsilon_0}2 E_0^2=u_E$.
$$\frac{u_E}{u_B}=1.$$
**전기·자기 에너지는 정확히 같다** — 빛에서 둘은 동등한 파트너. □

</details>

<details>
<summary><b>🟡 심화 — 원형 편광의 분해</b></summary>

<br/>

**문제.** 좌선 원형 편광 $\mathbf E_0=E_0(\hat{\mathbf x}+i\hat{\mathbf y})/\sqrt2$ 가 두 선형 편광의 합임을 보이고, 스토크스 파라미터를 구하라.

**풀이.** 실수부를 취하면 $\mathbf E(t)=\tfrac{E_0}{\sqrt2}(\cos\omega t\,\hat{\mathbf x}+\sin\omega t\,\hat{\mathbf y})$ — $x,y$ 두 선형 진동이 $90°$ 위상차로 합쳐져 끝이 원을 그린다. 진폭 $a_x=a_y=E_0/\sqrt2$, $\delta=\pi/2$:
$$S_0=E_0^2,\ S_1=0,\ S_2=2\cdot\tfrac{E_0^2}{2}\cos\tfrac\pi2=0,\ S_3=2\cdot\tfrac{E_0^2}{2}\sin\tfrac\pi2=E_0^2.$$
$(S_1,S_2,S_3)/S_0=(0,0,1)$ — 푸앵카레 구의 북극, 순수 원형 편광. $S_0^2=S_3^2$ 로 완전 편광($P=1$) 확인. □

</details>

<details>
<summary><b>🔴 논문 비평 — "$B$ 가 $E$ 보다 $10^8$ 배 약하니 빛은 본질적으로 전기적"</b></summary>

<br/>

**문제.** 어떤 글이 SI에서 $|B|=|E|/c$ 라 자기장이 무시할 만큼 작으니 "빛은 사실상 전기파"라 주장한다. 비평하라.

**비평.** 기초 문제에서 보았듯 자기 에너지 밀도 $u_B=u_E$ — 둘은 *정확히 동등* 하다. "$10^8$ 배 작다"는 것은 SI 단위에서 $\mathbf B$ 가 $\mathbf E$ 와 다른 차원(T vs V/m)을 갖기 때문에 생긴 *단위의 착시* 다. 자연 단위($c=1$)나 가우스 단위에서는 $|E|=|B|$ 로 대칭이 명백하다. 더 근본적으로, 로런츠 변환은 $\mathbf E$ 와 $\mathbf B$ 를 섞으며(→ Ch5), 한 관성계의 순수 전기파가 다른 계에서는 전기·자기 혼합으로 보인다 — "전기파"라는 분류 자체가 관성계 의존적이라 객관적 의미가 없다. 따라서 주장은 단위 인공물을 물리로 오해했다.

</details>

---
<div align="center">

[◀ 이전](./02-speed-of-light.md) · [📚 README](../README.md) · [다음 ▶](./04-energy-momentum.md)

</div>
