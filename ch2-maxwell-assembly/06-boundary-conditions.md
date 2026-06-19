# 🧱 경계조건

*"계면에서 어떤 성분은 연속이고 어떤 성분은 점프한다" 고 외우는 것과 — 그 연속·점프가 *어느 맥스웰 방정식의 적분형* 에서 직접 나오는지 유도하는 것은 다르다.*

## 🎯 핵심 질문

지금까지는 매끄러운 영역의 장을 다뤘다. 그러나 실제 세계는 *계면* 으로 가득하다 — 공기와 유리, 진공과 도체, 두 유전체. 이런 경계에서 장은 갑자기 불연속이 될 수 있다. 핵심 결과는 네 개다:

$$
\begin{aligned}
E_\parallel&\ \text{연속} &&(\text{패러데이})\\
B_\perp&\ \text{연속} &&(\nabla\cdot\mathbf B=0)\\
D_\perp&\ \text{점프}=\sigma_f &&(\text{가우스})\\
H_\parallel&\ \text{점프}=\mathbf K_f\times\hat{\mathbf n} &&(\text{앙페르–맥스웰})
\end{aligned}
$$

이 문서의 질문은 둘이다. (1) 이 네 조건은 *어디서* 오는가 — 각각 어느 맥스웰 방정식의 적분형을 계면에 적용한 결과인가? (2) 왜 평행 성분($E_\parallel,H_\parallel$)은 회전 식에서, 수직 성분($D_\perp,B_\perp$)은 발산 식에서 나오는가? 그리고 이 조건들이 어떻게 굴절·반사의 토대가 되는가?

## 🌍 어디서 나타나나

- **굴절·반사**: 스넬 법칙·프레넬 계수가 모두 계면 경계조건에서 나온다 — 빛이 유리에 들어가며 꺾이는 이유(→ Ch6-03).
- **도체 표면**: 정전기에서 도체 내부 $\mathbf E=0$ 이고 표면 $E_\parallel=0$, $E_\perp=\sigma/\varepsilon_0$. 정전 차폐의 근거.
- **도파관**: 금속 벽의 경계조건이 허용 모드와 차단 진동수를 결정한다(→ Ch6-05).
- **반사 코팅·렌즈**: 다층 박막의 반사·투과 설계가 경계조건의 연쇄 적용.

## 🔍 직관의 함정

**함정 1 — "계면에서 모든 장이 연속이다."** 아니다. $D_\perp,H_\parallel$ 은 면전하·면전류가 있으면 점프한다. $E_\parallel,B_\perp$ 만 항상 연속이다.

**함정 2 — "어느 성분이 연속인지는 암기 사항이다."** 아니다. *회전* 식(패러데이·앙페르)은 *평행* 성분을, *발산* 식(가우스·$\nabla\cdot\mathbf B$)은 *수직* 성분을 구속한다. 적분형의 기하(납작한 가우스 상자 vs 얇은 앙페르 고리)가 자동으로 정해준다.

**함정 3 — "면전하는 인위적 이상화다."** 도체 표면의 전하는 실제로 원자 몇 층 두께에 분포하지만, 거시적으로는 면밀도 $\sigma$ 로 이상화하는 것이 정확하다. $D_\perp$ 점프는 측정 가능한 실재.

**함정 4 — "$\mathbf E$ 와 $\mathbf D$ 의 경계조건은 같다."** 아니다. $E_\parallel$ 연속·$D_\perp$ 점프다. 진공에서는 $\mathbf D=\varepsilon_0\mathbf E$ 라 헷갈리지만, 유전체 계면에서 $\mathbf E_\perp$ 는 점프하고 $\mathbf D_\perp$ 가 (자유전하 없으면) 연속이다.

## ⚙️ 제1원리 유도

계면에 법선 단위벡터 $\hat{\mathbf n}$(매질 1 → 매질 2 방향)을 정의한다. 두 가지 가우스 상자/앙페르 고리를 쓴다.

### 1단계 — $D_\perp$ 점프 (가우스 법칙)

계면을 가로지르는 납작한 원통("필박스", 단면적 $\Delta A$, 두께 $\to0$)에 가우스 법칙 적분형 $\oint\mathbf D\cdot d\mathbf A=Q_{f,\text{enc}}$ 을 적용한다. 두께가 0 으로 가면 옆면 기여는 사라지고 두 밑면만 남는다.

$$\mathbf D_2\cdot\hat{\mathbf n}\,\Delta A-\mathbf D_1\cdot\hat{\mathbf n}\,\Delta A=\sigma_f\,\Delta A$$

(여기 $\mathbf D=\varepsilon_0\mathbf E+\mathbf P$, $\sigma_f$ 는 자유 면전하). $\Delta A$ 로 나누면

$$\boxed{(\mathbf D_2-\mathbf D_1)\cdot\hat{\mathbf n}=\sigma_f}\quad\text{즉}\quad D_{2\perp}-D_{1\perp}=\sigma_f$$

수직 성분 $D_\perp$ 가 자유 면전하만큼 점프. 발산 식 → 수직 성분. □

### 2단계 — $B_\perp$ 연속 ($\nabla\cdot\mathbf B=0$)

같은 필박스에 $\oint\mathbf B\cdot d\mathbf A=0$ 을 적용한다. 자기 면전하가 없으므로 우변은 0:

$$(\mathbf B_2-\mathbf B_1)\cdot\hat{\mathbf n}=0\quad\Rightarrow\quad\boxed{B_{2\perp}=B_{1\perp}}$$

자기력선은 계면을 끊김 없이 통과한다(자기홀극 부재의 직접 결과). □

### 3단계 — $E_\parallel$ 연속 (패러데이)

계면에 걸친 얇은 직사각형 고리(계면에 평행한 변 길이 $\Delta\ell$, 수직 변 $\to0$)에 패러데이 적분형 $\oint\mathbf E\cdot d\boldsymbol\ell=-\frac{d\Phi_B}{dt}$ 를 적용한다. 고리 면적이 0 으로 가면 우변 자속도 0(유한한 $\partial_t\mathbf B$ 가정). 수직 변 기여도 사라지고 두 평행 변만:

$$\mathbf E_1\cdot\hat{\mathbf t}\,\Delta\ell-\mathbf E_2\cdot\hat{\mathbf t}\,\Delta\ell=0$$

($\hat{\mathbf t}$ 는 계면 접선). 임의 접선 방향에 대해

$$\boxed{(\mathbf E_2-\mathbf E_1)\times\hat{\mathbf n}=0}\quad\Rightarrow\quad E_{2\parallel}=E_{1\parallel}$$

평행 성분 $E_\parallel$ 는 항상 연속. 회전 식 → 평행 성분. □

### 4단계 — $H_\parallel$ 점프 (앙페르–맥스웰)

같은 얇은 고리에 앙페르–맥스웰 적분형 $\oint\mathbf H\cdot d\boldsymbol\ell=I_{f,\text{enc}}+\frac{d}{dt}\int\mathbf D\cdot d\mathbf A$ 를 적용한다. 고리 면적 → 0 이면 변위전류 항(유한 $\partial_t\mathbf D$)은 사라지지만, *면전류* $\mathbf K_f$ 가 있으면 그것은 고리가 0 두께여도 둘러싸인다:

$$\mathbf H_1\cdot\hat{\mathbf t}\,\Delta\ell-\mathbf H_2\cdot\hat{\mathbf t}\,\Delta\ell=K_f\,\Delta\ell$$

벡터로 정리하면

$$\boxed{\hat{\mathbf n}\times(\mathbf H_2-\mathbf H_1)=\mathbf K_f}\quad\Rightarrow\quad H_\parallel\ \text{점프}=K_f$$

평행 성분 $H_\parallel$ 가 자유 면전류만큼 점프. □

### 5단계 — 회전/발산과 평행/수직의 짝짓기 (구조의 이유)

왜 회전 식은 평행 성분을, 발산 식은 수직 성분을 구속하는가? 

- **발산 식**(가우스, $\nabla\cdot\mathbf B$)에는 *필박스*(부피)가 자연스럽다. 두께 → 0 에서 살아남는 것은 밑면을 지나는 *수직* 선속. → 수직 성분.
- **회전 식**(패러데이, 앙페르)에는 *고리*(곡면)가 자연스럽다. 면적 → 0 에서 살아남는 것은 계면에 *평행* 한 변의 순환. → 평행 성분.

즉 적분 정리의 기하(발산 정리는 부피, 스토크스 정리는 면적)가 어느 성분이 구속되는지를 *강제* 한다. 암기가 아니라 기하다. □

## 🧪 실험·관측 증거

- **스넬 법칙·전반사**: $E_\parallel$ 연속 + 위상 정합이 굴절각 관계 $n_1\sin\theta_1=n_2\sin\theta_2$ 를 낳는다. 광학 실험이 매 순간 검증.
- **프레넬 반사 계수**: 유리 표면 반사율($\sim4\%$ at 수직 입사)이 경계조건에서 정확히 예측된다.
- **정전 차폐(패러데이 새장)**: 도체 내부 $\mathbf E=0$, 표면 $E_\parallel=0$ 이 휴대폰 신호 차단·낙뢰 보호에 쓰인다.
- **도파관 차단 진동수**: 금속 벽 $E_\parallel=0$ 조건이 허용 모드를 양자화 — 측정된 차단 주파수가 정확히 일치(→ Ch6-05).

### 실험 1: 유전체 계면에서 $E_\perp$ 점프와 $D_\perp$ 연속

```python
import numpy as np

# 자유 면전하 없는 두 유전체 계면 (ε1 → ε2).
# D_⊥ 연속, E_⊥ = D_⊥/ε 이므로 점프. E_∥ 연속.
eps0 = 8.8541878128e-12
eps_r1, eps_r2 = 1.0, 4.0     # 진공 / 유리
eps1, eps2 = eps_r1*eps0, eps_r2*eps0

# 매질 1의 입사 전기장 (계면 법선 = z축)
E1 = np.array([3.0, 0.0, 5.0])   # (E_∥x, E_∥y, E_⊥z)  [V/m]
D1 = eps1 * E1

# 경계조건: σ_f = 0 ⇒ D_⊥ 연속,  E_∥ 연속
D2_perp = D1[2]                  # D_⊥ 연속
E2_par  = E1[:2]                 # E_∥ 연속
E2_perp = D2_perp / eps2         # E_⊥ = D_⊥ / ε2
E2 = np.array([E2_par[0], E2_par[1], E2_perp])
D2 = eps2 * E2

print(f"E1 = {E1},  E1_⊥ = {E1[2]:.3f}")
print(f"E2 = {E2},  E2_⊥ = {E2[2]:.3f}  ← E_⊥ 점프 (비율 ε1/ε2={eps_r1/eps_r2:.2f})")
print(f"D1_⊥ = {D1[2]:.3e},  D2_⊥ = {D2[2]:.3e}  ← D_⊥ 연속? {np.isclose(D1[2],D2[2])}")
print(f"E_∥ 연속? {np.allclose(E1[:2], E2[:2])}")

# 굴절: 전기력선의 꺾임 각도
theta1 = np.degrees(np.arctan2(np.hypot(*E1[:2]), E1[2]))
theta2 = np.degrees(np.arctan2(np.hypot(*E2[:2]), E2[2]))
print(f"\n전기력선 각도: 매질1 {theta1:.1f}° → 매질2 {theta2:.1f}° (정전 굴절)")
print(f"tanθ1/tanθ2 = {np.tan(np.radians(theta1))/np.tan(np.radians(theta2)):.3f}  (= ε2/ε1 = {eps_r2/eps_r1:.1f})")
```

자유전하 없는 계면에서 $D_\perp$ 는 연속, $E_\perp$ 는 $\varepsilon_1/\varepsilon_2$ 비율로 점프하며 전기력선이 꺾인다(정전 굴절: $\tan\theta_1/\tan\theta_2=\varepsilon_2/\varepsilon_1$).

### 실험 2: 도체 표면 — $E_\parallel=0$, $E_\perp=\sigma/\varepsilon_0$

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import ndimage

# 라플라스 완화법으로 도체 주위 전위를 풀고,
# 도체 표면에서 E_∥=0 (등전위), E_⊥=σ/ε0 임을 확인한다.
N = 120
phi = np.zeros((N, N))
fixed = np.zeros((N, N), dtype=bool)

# 가운데 정사각형 도체: 전위 +1 로 고정
c0, c1 = 50, 70
phi[c0:c1, c0:c1] = 1.0
fixed[c0:c1, c0:c1] = True
# 바깥 경계: 전위 0
phi[0,:]=phi[-1,:]=phi[:,0]=phi[:,-1]=0.0
fixed[0,:]=fixed[-1,:]=fixed[:,0]=fixed[:,-1]=True

# 가우스-자이델 완화
for it in range(3000):
    new = 0.25*(np.roll(phi,1,0)+np.roll(phi,-1,0)
               +np.roll(phi,1,1)+np.roll(phi,-1,1))
    phi[~fixed] = new[~fixed]

Ey, Ex = np.gradient(-phi)          # E = -∇φ
Emag = np.hypot(Ex, Ey)

# 도체 표면 바로 바깥의 E 가 표면에 수직(E_∥≈0)인지 확인
# (도체 윗면 한 줄 위에서 E_x(접선)과 E_y(법선)을 비교)
edge = c0 - 1
Etan_surface = np.abs(Ex[edge, c0:c1]).mean()    # 접선
Enor_surface = np.abs(Ey[edge, c0:c1]).mean()    # 법선
print(f"도체 윗면 바깥: |E_∥(접선)| = {Etan_surface:.4f}")
print(f"도체 윗면 바깥: |E_⊥(법선)| = {Enor_surface:.4f}")
print(f"E_∥/E_⊥ = {Etan_surface/Enor_surface:.3f}  (→ 0 에 가까움 = 표면이 등전위)")

plt.contour(phi, levels=20, cmap='RdBu')
plt.gca().add_patch(plt.Rectangle((c0,c0), c1-c0, c1-c0, fill=False, lw=2))
plt.title('도체 주위 등전위선: 표면에 수직으로 E 만남 (E_∥=0)')
plt.gca().set_aspect('equal'); plt.colorbar(label='φ')
plt.show()
```

완화법으로 푼 전위의 등전위선이 도체 표면에 *수직* 으로 만난다 — $E_\parallel=0$(표면이 등전위), $E_\perp=\sigma/\varepsilon_0$ 의 직접 시연.

## 🔬 경계

- **이상적 면전하·면전류.** $\sigma_f,\mathbf K_f$ 는 거시적 이상화다. 실제 전하·전류는 유한 두께(스킨 깊이·전이층)에 퍼져 있으며, 그 두께가 관심 길이 스케일과 비슷해지면 단순 점프 조건이 깨진다.
- **완전 도체의 한계.** $\mathbf E=0$(내부) 이상화는 유한 전도도에서 깨진다 — 고주파에서 스킨 효과·표면 저항·줄 발열이 나타난다(→ Ch6).
- **비선형·이방성 매질.** $\mathbf D=\varepsilon\mathbf E$ 가 텐서이거나 장에 의존하면(강유전체·비선형 광학) 경계조건이 더 복잡해진다(→ Ch6).

## 🧬 횡단 원리

- **적분 정리의 기하가 조건을 정한다.** 발산 정리(부피) → 수직 성분, 스토크스 정리(면적) → 평행 성분. 수학 구조가 물리 조건을 *강제* 한다 — 암기 아닌 기하.
- **국소 보존의 계면판.** $D_\perp$ 점프 = 면전하, $H_\parallel$ 점프 = 면전류. 전하·전류 보존이 계면에서도 정확히 회계된다(→ Ch2-05).
- **장의 실재성.** 도체 표면에 유도된 면전하는 *측정 가능* 하고, 그것이 만드는 $E_\perp$ 점프도 측정 가능 — 측정 가능한 것이 물리(→ L0 measurement).

## 🪜 창발

- **굴절·반사·프레넬(→ Ch6-03).** 경계조건 + 평면파가 스넬 법칙과 프레넬 계수를 낳는다 — 광학 전체의 토대.
- **도파관·공동(→ Ch6-05).** 금속 벽 경계조건이 모드를 양자화하고 차단 진동수를 정한다.
- **상대론적 형식(→ Ch5-02).** 네 경계조건이 공변 형식 $[F^{\mu\nu}]$ 의 계면 점프 조건으로 통합되며, 면전류·면전하는 4-전류의 계면 델타 함수로 묶인다.

## 📐 예측·반증

- **정량 예측**: 진공/유리 계면($\varepsilon_r=4$)에서 수직 입사 반사율 $R=\left(\frac{n_2-n_1}{n_2+n_1}\right)^2=\left(\frac{2-1}{2+1}\right)^2\approx0.11$. 측정 가능·반증 가능.
- **정전 굴절**: 전기력선이 $\tan\theta_1/\tan\theta_2=\varepsilon_2/\varepsilon_1$ 로 꺾인다 — 위반 시 $D_\perp$ 연속 또는 $E_\parallel$ 연속 중 하나가 깨진 것.
- **도체 표면장**: $E_\perp=\sigma/\varepsilon_0$, $E_\parallel=0$. 표면에서 평행 전기장이 측정되면 정전 평형이 아니거나 전류가 흐르는 것.

## 🤔 다음 질문

이로써 Chapter 2 가 완성됐다. 앙페르 법칙의 결함을 진단하고(01), 변위전류로 수선하고(02), 패러데이 법칙을 통합하고(03), 네 방정식을 조립하고(04), 전하 보존의 내장을 증명하고(05), 계면에서의 거동을 유도했다(06). 

이제 가장 큰 질문이 남았다. 변위전류가 만든 $\mathbf E\leftrightarrow\mathbf B$ 되먹임 — 진공($\rho=0,\mathbf J=0$)에서 네 방정식에 $\nabla\times$ 를 취하고 대입하면 *무엇* 이 나오는가? 파동방정식이 출현하고, 그 속도가 $1/\sqrt{\varepsilon_0\mu_0}=c$ 라면 — 빛은 전자기파일 *수밖에* 없는가? 다음 챕터가 네 방정식에서 빛을 끌어낸다.

---

🧩 **Principle** — 계면 경계조건은 맥스웰 적분형을 필박스·고리에 적용해 나온다: $E_\parallel$·$B_\perp$ 연속(회전식·발산식, 원천 없음), $D_\perp$·$H_\parallel$ 점프(가우스·앙페르–맥스웰, 면전하 $\sigma_f$·면전류 $\mathbf K_f$). 발산 정리는 수직 성분을, 스토크스 정리는 평행 성분을 구속한다.

🔬 **Boundary** — 면전하·면전류는 거시적 이상화이며 전이층 두께가 관심 스케일과 비슷해지면 깨지고, 완전 도체 $\mathbf E=0$ 은 유한 전도도(스킨 효과)에서, 단순 $\mathbf D=\varepsilon\mathbf E$ 는 비선형·이방성 매질에서 무너진다(→ Ch6).

🪜 **Emergence** — 경계조건이 스넬 법칙·프레넬 계수·전반사(→ Ch6-03)와 도파관 차단 진동수(→ Ch6-05)를 낳고, 공변 형식에서 $F^{\mu\nu}$ 의 계면 점프 조건으로 통합된다(→ Ch5-02).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 도체 표면의 장</b></summary>

<br/>

**문제**: 정전 평형 상태의 도체 표면에서 (a) $E_\parallel$ 와 (b) $E_\perp$ 를 경계조건으로 구하라. 도체 내부 $\mathbf E=0$, 표면 자유 전하 밀도 $\sigma$ 를 사용하라.

**풀이**: 
(a) $E_\parallel$ 연속이고 도체 내부 $\mathbf E=0$ 이므로 표면 바깥에서도 $E_\parallel=0$. (만약 $E_\parallel\ne0$ 이면 표면 전하가 가속되어 평형이 아님.) 따라서 표면은 등전위, $\mathbf E$ 는 표면에 수직.

(b) $D_\perp$ 점프: $D_{\text{밖}\perp}-D_{\text{안}\perp}=\sigma$. 진공 밖 $D=\varepsilon_0 E$, 도체 안 $D=0$ 이므로 $\varepsilon_0 E_\perp=\sigma$, 즉 $E_\perp=\sigma/\varepsilon_0$. 도체 표면 바로 바깥 전기장은 표면에 수직이고 크기 $\sigma/\varepsilon_0$.

</details>

<details>
<summary><b>🟡 심화 — 유전체 계면의 정전 굴절</b></summary>

<br/>

**문제**: 자유 면전하 없는 두 유전체($\varepsilon_1,\varepsilon_2$) 계면에서, 전기력선이 법선과 이루는 각 $\theta_1,\theta_2$ 사이에 $\frac{\tan\theta_1}{\tan\theta_2}=\frac{\varepsilon_1}{\varepsilon_2}$ 가 성립함을 경계조건으로 유도하라.

**풀이**: 
경계조건: $E_\parallel$ 연속 → $E_1\sin\theta_1=E_2\sin\theta_2$. $D_\perp$ 연속($\sigma_f=0$) → $\varepsilon_1 E_1\cos\theta_1=\varepsilon_2 E_2\cos\theta_2$.

두 식을 나누면:

$$\frac{E_1\sin\theta_1}{\varepsilon_1 E_1\cos\theta_1}=\frac{E_2\sin\theta_2}{\varepsilon_2 E_2\cos\theta_2}\ \Rightarrow\ \frac{\tan\theta_1}{\varepsilon_1}=\frac{\tan\theta_2}{\varepsilon_2}\ \Rightarrow\ \frac{\tan\theta_1}{\tan\theta_2}=\frac{\varepsilon_1}{\varepsilon_2}.$$

전기력선은 유전율이 큰 매질에서 법선으로부터 더 멀어진다(더 큰 각). 이것이 정전 굴절이며, 광학적 스넬 법칙의 정전 유사물이다.

</details>

<details>
<summary><b>🔴 논문 비평 — 경계조건의 독립성과 잉여성</b></summary>

<br/>

**문제**: "네 경계조건($E_\parallel,B_\perp,D_\perp,H_\parallel$)은 모두 독립적이며 각각 별도로 부과해야 한다" 는 주장을 비판하라. 시간 의존 상황에서 어떤 조건들이 다른 조건의 *귀결* 인지, 그리고 어느 것이 진정 독립적인지 논하라.

**풀이 요지**: 
정적 상황에서는 네 조건이 사실상 독립적으로 쓰인다. 그러나 *시간 의존* 상황에서는 잉여성이 있다:

- **발산 조건이 회전 조건에서 따라온다.** Ch2-04 에서 보았듯, $\nabla\cdot\mathbf B=0$ 은 패러데이의 발산에서, 가우스 법칙은 앙페르–맥스웰 + 전하 보존에서 부분적으로 따라온다. 따라서 *동역학적* 상황에서 회전 방정식의 경계조건($E_\parallel,H_\parallel$)을 부과하고 초기 시각에 발산 조건을 만족시키면, 발산 조건($B_\perp,D_\perp$)의 경계 점프는 *시간 발전을 통해 보존* 된다.

- **수치적 함의.** FDTD 같은 시뮬레이션에서는 회전 방정식만 시간 갱신하고(→ Ch7-01), 발산 조건은 초기 조건으로만 부과한다 — 매 스텝 다시 부과하지 않아도 자동 유지된다. 이것이 경계조건의 부분적 잉여성의 실용적 표현.

- **진정 독립적인 것.** 두 회전 방정식의 경계조건($E_\parallel$ 연속, $H_\parallel$ 점프)이 동역학적으로 일차적이고, 두 발산 조건($B_\perp,D_\perp$)은 제약(constraint)으로서 초기에만 부과되면 보존된다.

좋은 비평은 "네 개 모두 독립" 이라는 교육적 단순화를 넘어, 시간 의존 상황에서의 제약 구조(발산 = 보존되는 제약, 회전 = 동역학)를 인식하고, 이것이 게이지 이론의 제약 구조(가우스 법칙 = 일차 제약)와 같은 패턴임을 본다(→ L0 variational, → Ch5-04).

</details>

---
<div align="center">

[◀ 이전](./05-charge-conservation.md) · [📚 README](../README.md) · [다음 ▶](../ch3-light-inevitable/01-wave-equation.md)

</div>
