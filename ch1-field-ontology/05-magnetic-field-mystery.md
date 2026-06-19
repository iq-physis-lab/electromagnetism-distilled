# 자기장의 수수께끼

*"전기는 원천(전하)을 가지는데, 자기는 왜 원천이 없는가 — $\nabla\cdot\mathbf B=0$ 이 던지는 깊은 비대칭."*

## 🎯 핵심 질문

전기장은 발산이 전하에 묶였다: $\nabla\cdot\mathbf E=\rho/\varepsilon_0$. 그런데 자기장은

$$\nabla\cdot\mathbf B=0$$

이다. 우변이 *0* 이다 — 자기에는 "전하" 에 해당하는 원천이 없다. 핵심 질문:

> **$\nabla\cdot\mathbf B=0$ 은 무엇을 뜻하는가(자기홀극 부재)? 자기력선은 왜 닫힌 고리인가? 만약 홀극이 하나라도 존재한다면 무슨 일이 일어나는가(디랙의 전하 양자화)? 그리고 전기–자기의 이 비대칭은 근본적인가, 아니면 표면적인가?**

이 문서는 (1) $\nabla\cdot\mathbf B=0$ 의 적분형·미분형 의미, (2) 자기력선이 시작·끝이 없는 닫힌 고리임, (3) 자기쌍극자(전류 고리)가 자기의 *진짜* 기본 단위임, (4) 디랙 양자화 예고(→ L3)를 다룬다.

## 🌍 어디서 나타나나

- **막대자석**: 아무리 잘라도 항상 N극과 S극이 쌍으로 — 홀극(N만, S만)은 결코 분리되지 않는다.
- **지구 자기장**: 자기력선이 남극에서 나와 북극으로 들어가는 닫힌 고리.
- **자기홀극 탐색**: MoEDAL(LHC)·우주선 검출기·모노폴 탐색 실험 — 아직 *하나도* 발견 안 됨.
- **양자 자속(flux quantum)**: 초전도체의 자속이 $\Phi_0=h/2e$ 단위로 양자화 — 디랙 양자화의 친척(→ Ch4-05, L3).

## 🔍 직관의 함정

**함정 1 — "N극이 자기 양전하, S극이 자기 음전하다."**
틀렸다. 막대자석을 반으로 자르면 N극만 가진 조각이 생기지 않는다 — 각 조각이 다시 N·S 쌍을 갖는다. 자기의 기본 단위는 "자기 전하" 가 아니라 **자기쌍극자(전류 고리)** 다. "자극(pole)" 은 편의상의 비유일 뿐.

**함정 2 — "$\nabla\cdot\mathbf B=0$ 은 자기장이 0 이라는 뜻이다."**
아니다. $\mathbf B$ 는 얼마든지 클 수 있다. 발산이 0 이라는 것은 *원천(샘·싱크)이 없다* 는 뜻 — 장선이 어디서도 시작하거나 끝나지 않고 닫힌 고리를 이룬다는 위상적 진술이다.

**함정 3 — "홀극이 없다는 건 그냥 실험 사실이고 깊은 의미는 없다."**
정반대다. 디랙은 홀극이 *하나라도* 존재하면 모든 전하가 $q=n\frac{2\pi\hbar}{g\mu_0}$ 꼴로 *양자화* 됨을 보였다. 즉 우리가 보는 전하 양자화($q=ne$, → Ch1-02)는 홀극의 존재를 *암시* 할 수도 있다. 비대칭은 표면적이 아니라 깊은 질문이다.

## ⚙️ 제1원리 유도

### 1단계 — $\nabla\cdot\mathbf B=0$ 의 적분형

발산정리로 미분형 $\nabla\cdot\mathbf B=0$ 을 임의 폐곡면에 적분:

$$\oint_S\mathbf B\cdot d\mathbf A=\int_V\nabla\cdot\mathbf B\,dV=0.$$

**임의의 폐곡면을 통과하는 순 자기 선속은 항상 0.** 가우스 법칙 $\oint\mathbf E\cdot d\mathbf A=Q/\varepsilon_0$ 와 비교하면, 자기에는 우변의 "$Q_{\text{magnetic}}$" 가 없다 — 자기 전하(홀극)가 없다. $\square$

### 2단계 — 자기력선은 닫힌 고리

전기력선은 양전하(샘)에서 나와 음전하(싱크)로 들어간다(발산≠0). 자기에는 샘·싱크가 없으므로, 자기력선은 **시작점도 끝점도 없다** — 자기 자신으로 돌아오는 닫힌 고리이거나 무한히 뻗는다. 임의의 영역으로 들어간 선속이 정확히 같은 만큼 나간다($\oint\mathbf B\cdot d\mathbf A=0$). 이것이 닫힌 고리의 위상적 표현. $\square$

### 3단계 — 자기의 기본 단위: 쌍극자(전류 고리)

비오–사바르 법칙으로 작은 전류 고리(면적 $a$, 전류 $I$)가 멀리서 만드는 장은 **자기쌍극자장** 이다. 자기쌍극자 모멘트 $\mathbf m=I\mathbf a$ 로

$$\mathbf B(\mathbf r)=\frac{\mu_0}{4\pi}\frac{3(\mathbf m\cdot\hat{\mathbf r})\hat{\mathbf r}-\mathbf m}{r^3}.$$

이 장은 정확히 $\nabla\cdot\mathbf B=0$ 을 만족한다(쌍극자장의 발산은 0). 자기의 최소 단위는 *단극* 이 아니라 *쌍극자* 다. 막대자석을 자르면 새 쌍극자가 생기는 이유다. $\square$

### 4단계 — $\mathbf B=\nabla\times\mathbf A$ 의 허락

$\nabla\cdot\mathbf B=0$ 은 벡터 항등식 "$\nabla\cdot(\nabla\times\mathbf A)=0$" 과 짝을 이룬다. 푸앵카레 보조정리(역방향): 발산이 0 인 장은 어떤 벡터장의 회전으로 쓸 수 있다:

$$\boxed{\ \nabla\cdot\mathbf B=0\ \Longrightarrow\ \mathbf B=\nabla\times\mathbf A\ }.$$

이것이 벡터 퍼텐셜 $\mathbf A$ 의 존재 근거다(→ Ch4-01). 전기에서 $\nabla\times\mathbf E=0\Rightarrow\mathbf E=-\nabla\phi$(→ Ch1-04) 와 정확히 쌍대 구조 — 한쪽은 회전이 0 이라 스칼라를, 다른 쪽은 발산이 0 이라 벡터의 회전을 허락한다. $\square$

### 5단계 — 디랙 양자화 예고(만약 홀극이 있다면)

가정: 자기홀극 $g$ 가 존재한다면 $\nabla\cdot\mathbf B=\mu_0\rho_m\neq0$. 그러면 단계 4 가 *전역적으로는* 깨진다($\mathbf B=\nabla\times\mathbf A$ 가 홀극 주위 전체에서 성립 불가 — 디랙 끈). 양자역학에서 전하 $q$ 인 입자의 파동함수가 홀극 주위를 돌 때 위상이 단일값이려면(아로노프–봄 위상, → Ch4-05):

$$\frac{qg}{2\pi\hbar}\cdot\mu_0\ \in\ \frac12\mathbb Z\quad\Rightarrow\quad qg=\frac{2\pi n\hbar}{\mu_0},\ n\in\mathbb Z.$$

**디랙 양자화 조건**: 우주에 홀극이 단 하나라도 있으면, 모든 전하는 정수배 $q=ne_{\min}$ 로 양자화되어야 한다. 거꾸로, 관측된 전하 양자화($q=ne$, → Ch1-02)는 홀극 존재와 정합적이다. 고전 전자기는 이 양자화를 설명 못 하지만, 홀극 + 양자역학은 설명한다(→ L3). $\square$

## 🧪 실험·관측 증거

- **자석 절단**: 어떤 규모로 잘라도 N·S 쌍 유지 — 홀극 부재의 일상적 증거.
- **자기홀극 탐색 실패**: 카브레라(1982)의 단일 후보 신호 외에 재현된 검출 전무. MoEDAL·IceCube 등이 상한을 계속 갱신.
- **초전도 자속 양자화**: $\Phi_0=h/2e$ — 양자화된 자속(쿠퍼쌍 $2e$). 디랙 논리의 응집물질판(→ Ch4-05, L3).

### 실험 1: 자기쌍극자장의 ∇·B=0 수치 검증 + 닫힌 장선

자기쌍극자장을 격자에 깔고 발산을 수치 미분으로 계산해 0 임을 확인하고, 장선이 닫힌 고리임을 시각화한다.

```python
import numpy as np
import matplotlib.pyplot as plt

mu0 = 4*np.pi*1e-7
m = np.array([0.0, 0.0, 1.0])      # z 방향 자기쌍극자 모멘트

def Bfield(x, y, z):
    r = np.stack([x, y, z], axis=-1)
    rn = np.linalg.norm(r, axis=-1, keepdims=True) + 1e-12
    rhat = r/rn
    mdotr = np.sum(m*rhat, axis=-1, keepdims=True)
    B = mu0/(4*np.pi) * (3*mdotr*rhat - m) / rn**3
    return B[...,0], B[...,1], B[...,2]

# --- (A) ∇·B 수치 검증 (한 점에서 중심차분) ---
p = np.array([0.3, 0.2, 0.5]); h = 1e-4
def Bx(x,y,z): return Bfield(np.array(x),np.array(y),np.array(z))[0]
def By(x,y,z): return Bfield(np.array(x),np.array(y),np.array(z))[1]
def Bz(x,y,z): return Bfield(np.array(x),np.array(y),np.array(z))[2]
dBx = (Bx(p[0]+h,p[1],p[2]) - Bx(p[0]-h,p[1],p[2]))/(2*h)
dBy = (By(p[0],p[1]+h,p[2]) - By(p[0],p[1]-h,p[2]))/(2*h)
dBz = (Bz(p[0],p[1],p[2]+h) - Bz(p[0],p[1],p[2]-h))/(2*h)
divB = dBx + dBy + dBz
print(f"∇·B (수치) = {divB:.3e}   (이론 0, 수치 0 에 수렴)")

# --- (B) xz 평면에서 닫힌 장선 ---
x = np.linspace(-2, 2, 400); z = np.linspace(-2, 2, 400)
X, Z = np.meshgrid(x, z)
Y = np.zeros_like(X)
Bxg, Byg, Bzg = Bfield(X, Y, Z)
plt.figure(figsize=(6,6))
plt.streamplot(X, Z, Bxg, Bzg, density=1.5, color='tab:purple', linewidth=0.7)
plt.scatter([0],[0], c='k', s=80)
plt.title('자기쌍극자장: 닫힌 고리 (시작·끝 없음), ∇·B=0')
plt.xlabel('x'); plt.ylabel('z'); plt.gca().set_aspect('equal')
plt.tight_layout(); plt.show()
```

예상 결과: 수치 발산이 $\sim10^{-?}$ 으로 0 에 수렴(격자·차분 오차 한도), 장선은 쌍극자에서 나와 다시 들어가는 닫힌 고리.

## 🔬 경계

- **홀극의 존재 가능성**: $\nabla\cdot\mathbf B=0$ 은 *경험적* 진술이다. 대통일이론(GUT)은 무거운 홀극을 예측($\sim10^{16}$ GeV). 발견되면 맥스웰 우변에 자기 전하·자기 전류가 추가되어 방정식이 *완전 대칭* 이 된다. 고전 전자기의 경계.
- **자속 양자화**: 초전도·양자홀 효과에서 자속이 이산화 — 고전 연속 자기장의 경계(→ L3).
- **이중성(duality)**: $\mathbf E\to c\mathbf B,\ \mathbf B\to-\mathbf E/c$ 변환에서 진공 맥스웰은 대칭이나, 원천이 있으면 비대칭. 이 비대칭의 근원이 경계 질문.

## 🧬 횡단 원리

- **보존 vs 원천 부재**: $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 와 $\nabla\cdot\mathbf B=0$ 의 대조가 "원천이 있다/없다" 의 가장 깨끗한 사례(→ L0 conservation).
- **위상(topology)**: 홀극 = 자속의 위상적 비자명성(천 수, Chern number). 디랙 끈은 게이지 인공물 — 측정 불가(→ Ch4, L6 symmetry-everywhere).
- **쌍대성(duality)**: 전기–자기 교환 대칭은 강–약 쌍대성(몬토넨–올리브)으로 일반화(→ L3).

## 🪜 창발

- **L3 표준모형·GUT**: 홀극은 게이지군의 위상적 솔리톤('t Hooft–Polyakov)으로 *자연스럽게* 등장. 디랙 양자화가 전하 양자화를 설명(→ L3).
- **L4 공변 형식**: $\nabla\cdot\mathbf B=0$ 와 패러데이가 비앙키 항등식 $\partial_{[\alpha}F_{\beta\gamma]}=0$ 으로 통합 — 우변이 0 인 것은 *기하학적 항등식* 이기 때문(→ Ch5-02).
- **L3 응집물질**: 스핀 아이스의 창발 자기홀극(준입자) — 진짜 홀극은 아니나 같은 수학(→ emergent-quantum-matter).

## 📐 예측·반증

- **반증 가능한 예측**: 자기홀극이 발견되면 $\nabla\cdot\mathbf B=\mu_0\rho_m\neq0$ 이 되어 이 문서의 핵심 진술이 깨진다. 발견은 노벨상감의 사건.
- **예측(디랙)**: 홀극이 존재한다면 최소 자기 전하 $g_{\min}=\frac{2\pi\hbar}{\mu_0 e}$, 그리고 모든 전하는 $e$ 의 정수배.
- **예측**: 초전도 고리의 자속은 $\Phi_0=h/2e=2.07\times10^{-15}$ Wb 단위로 양자화 — 측정으로 확인(조셉슨 효과·SQUID).

## 🤔 다음 질문

Chapter 1 은 정적인 장의 존재론을 마쳤다 — 전기는 원천을 갖고($\nabla\cdot\mathbf E=\rho/\varepsilon_0$, $\nabla\times\mathbf E=0$), 자기는 원천이 없다($\nabla\cdot\mathbf B=0$). 그런데 *시간에 따라 변하면* 무슨 일이 일어나는가? 정상전류의 앙페르 법칙 $\nabla\times\mathbf B=\mu_0\mathbf J$ 는 충전 중인 커패시터에서 *모순* 을 일으킨다 — 전하 보존과 충돌한다. 이 모순을 해결하는 변위전류가 어떻게 빛을 가능케 하는가? 다음 챕터 [Ch2-01. 앙페르 법칙과 그 결함](../ch2-maxwell-assembly/01-ampere-law-flaw.md) 에서 맥스웰 방정식의 조립이 시작된다.

---
🧩 **Principle** — ∇·B=0 은 자기 원천(홀극)의 부재와 닫힌 장선을 뜻하며, B=∇×A 를 허락한다.
🔬 **Boundary** — 홀극이 하나라도 존재하면(GUT·디랙) 우변이 0 이 아니게 되고 전하 양자화가 강제된다.
🪜 **Emergence** — ∇·B=0 은 비앙키 항등식(L4)·위상적 솔리톤 홀극(L3 GUT)·창발 홀극(L3 응집물질)으로 자란다.

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 임의 폐곡면의 자기 선속</b></summary>

**문제**: 막대자석 주위 임의의 폐곡면(예: 자석 전체를 감싸는 구, 또는 N극만 감싸는 작은 구)을 통과하는 순 자기 선속은 얼마인가? 이유를 설명하라.

**풀이**:
$\nabla\cdot\mathbf B=0$ 이므로 발산정리로
$$\oint_S\mathbf B\cdot d\mathbf A=\int_V\nabla\cdot\mathbf B\,dV=0$$
어떤 폐곡면이든 항상 0. N극만 감싸도 0 인 이유는: N극에서 *나가는* 선속과, 자석 내부를 통해 그 곡면으로 *들어오는* 선속이 정확히 상쇄되기 때문이다. 자기력선이 닫힌 고리라서 곡면을 들어온 만큼 나간다. 전기에서 양전하만 감싸면 $\oint\mathbf E\cdot d\mathbf A=q/\varepsilon_0\neq0$ 인 것과 대조 — 자기에는 "감싸인 자기 전하" 가 없다. $\square$

</details>

<details>
<summary><b>🟡 심화 — 디랙 양자화 조건의 위상 논증</b></summary>

**문제**: 자기홀극 $g$ 주위를 전하 $q$ 입자가 한 바퀴 돌 때 얻는 아로노프–봄 위상으로부터 디랙 양자화 $qg\propto n$ 을 스케치하라.

**풀이**:
홀극 $g$ 는 전 공간에서 자속 $\Phi=\mu_0 g$ 를 방출한다(가우스 자기법칙 위반). 벡터 퍼텐셜 $\mathbf A$ 를 홀극 주위에서 정의하려 하면, 한 좌표계로는 전 구면을 덮을 수 없고 두 조각(북반구·남반구 게이지)으로 나눠야 한다 — 그 경계에서 게이지 변환 $\chi$ 가 필요하다.

전하 $q$ 입자의 파동함수는 게이지 변환에서 위상 $e^{iq\chi/\hbar}$ 을 얻는다(→ Ch4-04). 적도를 한 바퀴 돌 때 두 게이지 사이의 위상차는 홀극이 둘러싼 자속에 비례:
$$\Delta\varphi=\frac{q}{\hbar}\oint\mathbf A\cdot d\boldsymbol\ell=\frac{q}{\hbar}\Phi_{\text{enc}}=\frac{q\,\mu_0 g}{\hbar}.$$
파동함수가 단일값이려면 이 위상차가 $2\pi$ 의 정수배여야 한다(실제로는 반구 분할 때문에 $2\pi n$ 의 절반 조건):
$$\frac{q\,\mu_0 g}{\hbar}=2\pi n\ \Rightarrow\ qg=\frac{2\pi n\hbar}{\mu_0},\quad n\in\mathbb Z.$$
결론: 홀극이 하나라도 존재하면 모든 전하가 $q=n\cdot\frac{2\pi\hbar}{\mu_0 g}$ 로 양자화된다. 즉 전하 양자화의 *설명* 이 홀극 존재로부터 나온다. 고전 전자기는 이 위상 논증을 가질 수 없다(양자역학의 위상 + 게이지 위상이 필수). $\square$

</details>

<details>
<summary><b>🔴 논문 비평 — 전기·자기 비대칭은 근본적인가, 우연인가</b></summary>

**문제**: 진공 맥스웰은 이중성 $\mathbf E\to c\mathbf B,\ c\mathbf B\to-\mathbf E$ 하에 대칭인데, 자연은 전기 전하만 있고 자기 전하는 없다(비대칭). 이 비대칭이 근본적인지, 단지 "우리 우주의 초기조건" 인지 비평하라.

**풀이**:
(1) **수학적 대칭, 물리적 비대칭**: 원천 없는 진공에서 맥스웰은 $E$–$B$ 이중성에 정확히 대칭이다. 비대칭은 *원천 항*($\rho,\mathbf J$ 는 있고 $\rho_m,\mathbf J_m$ 는 없음)에만 있다. 따라서 비대칭은 동역학이 아니라 "어떤 전하가 존재하는가" 의 문제다.

(2) **이중성으로 흡수 가능**: 만약 모든 입자의 전기/자기 전하 비($q/g$)가 같다면, 이중성 회전으로 모든 자기 전하를 0 으로 만들 수 있다 — 즉 "홀극 없음" 은 이중성 게이지 선택일 수 있다. 그러나 입자마다 비가 다르면(전자는 전기만, 가상의 홀극은 자기만) 이 회전이 불가능해 비대칭이 *물리적* 이 된다.

(3) **GUT 의 예측**: 't Hooft–Polyakov 홀극은 비가환 게이지군이 $U(1)$ 로 깨질 때 위상적 솔리톤으로 *필연적* 으로 생긴다. 즉 대통일이 옳다면 홀극은 존재해야 하고, 다만 극도로 무거워($\sim10^{16}$ GeV) 인플레이션이 그 밀도를 희석했다는 것이 표준 설명. 이 관점에서 비대칭은 "근본적 부재" 가 아니라 "우주론적 희석" 이다.

(4) **디랙의 통찰**: 홀극이 *하나라도* 있으면 전하 양자화를 *설명* 한다. 우리는 전하 양자화를 관측하므로($q=ne$, → Ch1-02), 이는 홀극 존재의 정황 증거로 읽을 수 있다 — 또는 다른 메커니즘(게이지군의 컴팩트성)일 수도.

비평의 결론: 전기–자기 비대칭은 *고전 전자기 안에서는* 설명 불가능한 경험적 입력이며(경계 표지), 그 해소는 L3(GUT·위상적 솔리톤·디랙 양자화)와 L6(이중성·대칭)에서 이뤄진다. "근본인가 우연인가" 는 L1 에서 답할 수 없는, 위 레이어로 올려보내야 하는 질문이다. $\square$

</details>

---
<div align="center">

[◀ 이전](./04-potential-conservative.md) · [📚 README](../README.md) · [다음 ▶](../ch2-maxwell-assembly/01-ampere-law-flaw.md)

</div>
