# 유전체와 분극 — 속박전하가 만드는 또 하나의 장

*"매질 속 맥스웰 방정식" 은 새로운 물리가 아니라, 진공 맥스웰 + 셀 수 없이 많은 속박전하를 **회계 정리** 한 것이다.*

---

## 🎯 핵심 질문

진공의 맥스웰 방정식은 완결돼 있다. 가우스 법칙 $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 의 $\rho$ 는 **모든** 전하 — 자유전하든 원자 속에 묶인 전하든 — 를 포함한다. 원리적으로는 이걸로 끝이다.

그런데 물 한 컵, 유리 한 장 속에는 $10^{23}$ 개 규모의 원자가 있고 각 원자는 양전하 핵과 음전하 전자구름을 가진다. 외부 장을 걸면 이 $10^{23}$ 개가 *전부* 미세하게 변위한다. 이 모든 전하를 $\rho$ 에 직접 넣어 푸는 것은 불가능하다.

> **핵심 질문:** 매질 속에서, 우리가 *제어할 수 있는* 자유전하와 *제어할 수 없는* 속박전하를 어떻게 분리하는가? 그 분리가 어떻게 새로운 장 $\mathbf D=\varepsilon_0\mathbf E+\mathbf P$ 와 감수율 $\chi_e$·유전율 $\varepsilon$ 를 *강제* 하는가? 그리고 이것은 새 법칙인가, 진공 맥스웰의 회계 재정리인가?

답을 먼저 말하면: 후자다. $\mathbf D$ 는 새 물리가 아니라 **속박전하를 미리 처리해두는 부기(簿記) 장치** 다. 이 점을 잊으면 $\mathbf D$ 를 마치 $\mathbf E$ 보다 근본적인 양처럼 오해하게 된다.

---

## 🌍 어디서 나타나나

- **축전기 유전체**: 두 극판 사이에 유리·세라믹·고분자를 끼우면 같은 전압에서 더 많은 전하를 저장한다($C\to\varepsilon_r C$). 휴대폰·노트북의 모든 세라믹 칩 커패시터가 이 원리.
- **광학 매질**: 렌즈·프리즘·광섬유 속 빛의 굴절률 $n=\sqrt{\varepsilon_r}$ 은 분극의 동적 버전이다(→ Ch6-03). 무지개·신기루·렌즈 결상 전부.
- **생체 조직**: 물의 큰 유전율($\varepsilon_r\approx 80$)이 이온의 정전 차폐를 만들어 단백질 접힘·세포막 전위를 지배한다.
- **마이크로파 가열**: 전자레인지는 물 분자의 영구 쌍극자를 2.45 GHz 로 흔들어 분극 회전의 마찰열로 데운다.
- **강유전체 메모리(FeRAM)**: 외부 장 없이도 분극이 남는 물질($\mathbf P\ne0$ at $\mathbf E=0$)로 정보를 저장.

이 모든 장면의 공통 언어가 분극 $\mathbf P$ 와 변위장 $\mathbf D$ 다.

---

## 🔍 직관의 함정

**함정 1 — "$\mathbf D$ 가 진짜 장이고 $\mathbf E$ 는 부산물이다."** 정반대다. 입자에 힘을 주는 것은 로런츠 힘 $\mathbf F=q\mathbf E$ 의 $\mathbf E$ 다. $\mathbf D$ 는 자유전하만 원천으로 갖는 *수학적 보조장* 일 뿐, 어떤 전하도 $\mathbf D$ 를 직접 "느끼지" 않는다.

**함정 2 — "속박전하는 가짜 전하다."** 아니다. 속박전하의 면밀도 $\sigma_b=\mathbf P\cdot\hat{\mathbf n}$ 는 진짜로 전기장을 만든다. 측정 가능하다. 단지 우리가 외부에서 *직접 옮길 수 없는* 전하일 뿐이다. "자유 vs 속박" 은 전하의 *종류* 가 아니라 *제어 가능성* 의 구분이다.

**함정 3 — "$\mathbf P=\varepsilon_0\chi_e\mathbf E$ 는 자연법칙이다."** 아니다. 이건 약한 장·선형·등방 매질에서의 **구성관계(constitutive relation)** 이며 *근사* 다. 강한 장에서 비선형이 되고(비선형 광학), 방향에 따라 다르면 텐서가 되며(복굴절), 주파수에 의존하면 복소수가 된다(분산·흡수, → Ch6-03·04). 맥스웰 방정식과 달리 이건 물질에 대한 *경험적 입력* 이다.

**함정 4 — "분극은 전하가 매질을 가로질러 이동하는 것이다."** 미시적으로는 각 분자 내부에서 핵과 전자구름이 원자 크기($\sim10^{-10}$ m)만큼 어긋날 뿐, 전하가 매질을 가로지르지 않는다. 그럼에도 거시적으로 표면에 알짜 전하가 쌓이는 이유를 유도가 보여준다.

---

## ⚙️ 제1원리 유도

출발점은 **진공 맥스웰 + 모든 전하** 뿐이다. 여기서 $\mathbf D$, $\chi_e$, $\varepsilon$ 를 차례로 *끌어낸다*.

**1단계 — 분극 $\mathbf P$ 의 정의 (□)**
각 분자 $i$ 가 미소 쌍극자 모멘트 $\mathbf p_i$ 를 가진다. 단위 부피의 알짜 쌍극자 밀도를 분극으로 정의:
$$\mathbf P \equiv \lim_{\Delta V\to0}\frac{1}{\Delta V}\sum_{i\in\Delta V}\mathbf p_i$$
이것은 정의일 뿐 아직 물리가 아니다. $\square$

**2단계 — 분극된 물체의 퍼텐셜 (□)**
한 점 $\mathbf r$ 에서, 분극 분포 $\mathbf P(\mathbf r')$ 가 만드는 퍼텐셜은 쌍극자 퍼텐셜의 중첩:
$$\phi(\mathbf r)=\frac{1}{4\pi\varepsilon_0}\int \frac{\mathbf P(\mathbf r')\cdot(\mathbf r-\mathbf r')}{|\mathbf r-\mathbf r'|^3}\,dV'
=\frac{1}{4\pi\varepsilon_0}\int \mathbf P(\mathbf r')\cdot\nabla'\frac{1}{|\mathbf r-\mathbf r'|}\,dV'$$
여기서 $\nabla'\frac{1}{|\mathbf r-\mathbf r'|}=\frac{\mathbf r-\mathbf r'}{|\mathbf r-\mathbf r'|^3}$ 항등식을 썼다. $\square$

**3단계 — 부분적분으로 속박전하 추출 (□)**
곱미분 $\nabla'\cdot(\mathbf P/|\mathbf r-\mathbf r'|)=\frac{\nabla'\cdot\mathbf P}{|\mathbf r-\mathbf r'|}+\mathbf P\cdot\nabla'\frac{1}{|\mathbf r-\mathbf r'|}$ 를 적용하고 발산정리로 첫 항을 표면적분으로 보내면:
$$\phi(\mathbf r)=\frac{1}{4\pi\varepsilon_0}\oint \frac{\mathbf P\cdot\hat{\mathbf n}}{|\mathbf r-\mathbf r'|}\,dA'
+\frac{1}{4\pi\varepsilon_0}\int \frac{-\nabla'\cdot\mathbf P}{|\mathbf r-\mathbf r'|}\,dV'$$
이 두 항은 *정확히* 표면전하 밀도 $\sigma_b=\mathbf P\cdot\hat{\mathbf n}$ 와 부피전하 밀도 $\rho_b=-\nabla\cdot\mathbf P$ 가 만드는 퍼텐셜이다. **분극된 매질은 속박전하 분포와 전기적으로 동등하다.** $\square$

$$\boxed{\;\rho_b=-\nabla\cdot\mathbf P,\qquad \sigma_b=\mathbf P\cdot\hat{\mathbf n}\;}$$

**4단계 — 가우스 법칙에 대입, $\mathbf D$ 의 출현 (□)**
전체 전하를 자유전하와 속박전하로 나눈다: $\rho=\rho_f+\rho_b=\rho_f-\nabla\cdot\mathbf P$. 진공 가우스 법칙에 넣으면:
$$\nabla\cdot\mathbf E=\frac{\rho_f-\nabla\cdot\mathbf P}{\varepsilon_0}
\;\;\Longrightarrow\;\;\nabla\cdot(\varepsilon_0\mathbf E+\mathbf P)=\rho_f$$
속박전하 항을 좌변으로 흡수했다. 괄호 안을 **변위장** 으로 정의:
$$\boxed{\;\mathbf D\equiv\varepsilon_0\mathbf E+\mathbf P,\qquad \nabla\cdot\mathbf D=\rho_f\;}$$
이것이 핵심이다. $\mathbf D$ 는 새 법칙이 아니라, *속박전하를 미리 옮겨놓은* 가우스 법칙이다. 이제 우변에는 우리가 *제어하는* 자유전하만 남는다. $\square$

**5단계 — 구성관계: $\chi_e$ 와 $\varepsilon$ (□)**
$\mathbf P$ 와 $\mathbf E$ 의 관계는 *물질이 정해준다*. 약한 장·선형·등방 매질에서 분극은 장에 비례:
$$\mathbf P=\varepsilon_0\chi_e\mathbf E$$
($\chi_e$ = 전기 감수율, 무차원). 그러면
$$\mathbf D=\varepsilon_0\mathbf E+\varepsilon_0\chi_e\mathbf E=\varepsilon_0(1+\chi_e)\mathbf E\equiv\varepsilon\mathbf E,
\quad \varepsilon=\varepsilon_0\varepsilon_r,\quad \varepsilon_r=1+\chi_e$$
$\varepsilon_r=1+\chi_e$ 가 비유전율(상대유전율)이다. $\square$

**6단계 — 미시 모형: 클라우지우스–모소티 (□)**
한 분자의 분극률을 $\alpha$ 라 하면 $\mathbf p=\alpha\varepsilon_0\mathbf E_{\text{local}}$. 한 분자가 느끼는 **국소장** 은 외부장에 주변 쌍극자가 만드는 장을 더한 것: $\mathbf E_{\text{local}}=\mathbf E+\mathbf P/3\varepsilon_0$ (로런츠 구면 공동 보정). 수밀도 $N$ 에 대해 $\mathbf P=N\alpha\varepsilon_0\mathbf E_{\text{local}}$ 를 풀면:
$$\frac{\varepsilon_r-1}{\varepsilon_r+2}=\frac{N\alpha}{3}$$
미시 분극률이 거시 유전율을 *예언* 한다. $\square$

이로써 진공 맥스웰 한 줄에서 $\rho_b,\sigma_b\to\mathbf D\to\chi_e\to\varepsilon\to$ 클라우지우스–모소티까지 사슬이 닫혔다.

---

## 🧪 실험·관측 증거

- **축전기 용량 증가**: 진공 평행판 $C_0$ 에 유전체를 채우면 $C=\varepsilon_r C_0$. 물 $\varepsilon_r\approx80$, 티탄산바륨 $\varepsilon_r\sim10^3$. 측정값이 클라우지우스–모소티와 일치.
- **속박 표면전하 직접 측정**: 분극된 유전체 표면에 미세 전위계를 대면 $\sigma_b=P_\perp$ 에 해당하는 전위 점프가 측정된다.
- **압전·강유전 이력**: BaTiO₃, PZT 에서 $\mathbf E$ 를 0 으로 돌려도 $\mathbf P\ne0$ — 잔류 분극의 직접 증거(강유전체).
- **케르·포켈스 효과**: 강한 장에서 $\mathbf P$ 가 $\mathbf E$ 에 비선형으로 반응 → 구성관계가 *근사* 임을 실증.
- **굴절률**: $n=\sqrt{\varepsilon_r}$ 가 광학 주파수에서 측정한 유전율과 일치(분산 보정 후, → Ch6-03).

---

## 🔬 경계

$\mathbf D=\varepsilon\mathbf E$ 라는 단순한 그림이 깨지는 지점들:

- **비선형**: 강한 장에서 $\mathbf P=\varepsilon_0(\chi^{(1)}\mathbf E+\chi^{(2)}\mathbf E^2+\cdots)$. 두번째 항이 광 배진동·광 정류를 낳는다(비선형 광학).
- **비등방**: 결정에서 $\chi_e$ 는 텐서 $\chi_{ij}$ — $\mathbf D$ 와 $\mathbf E$ 가 평행하지 않다(복굴절, 광축).
- **비국소·시간 의존**: $\mathbf P(t)$ 가 과거 $\mathbf E$ 에 의존 → $\varepsilon(\omega)$ 가 복소수가 되고, 인과율이 실·허부를 묶는다(크라머스–크로니히, → Ch6-04).
- **양자 한계**: 클라우지우스–모소티의 분극률 $\alpha$ 자체는 고전적으로 계산되지 않는다. 원자 분극률은 양자역학(슈뢰딩거 방정식의 2차 섭동)이 줘야 한다 — 매질의 *유전율은 고전 전자기의 입력이지 출력이 아니다*.
- **거시 평균의 한계**: 분자 크기 스케일에서는 $\mathbf P$ 자체가 정의되지 않는다. $\mathbf D,\mathbf P$ 는 본질적으로 거시 평균량.

---

## 🧬 횡단 원리

- **측정 가능성(→ L0 measurement)**: "자유 vs 속박" 의 구분은 임의가 아니라 *제어 가능성* 이라는 조작적 기준에 근거한다. 측정·제어할 수 있는 전하만 우변에 둔다는 철학이 $\mathbf D$ 의 정의에 박혀 있다.
- **거친 알갱이화(coarse-graining)**: $10^{23}$ 개의 미시 자유도를 단 하나의 거시장 $\mathbf P$ 로 압축하는 것은 통계역학의 평균화와 동일한 논리. 미시→거시 다리.
- **유효장 이론**: $\varepsilon_r$ 는 "관심 없는 빠른 자유도(전자구름)를 적분해 없앤" 유효 결합상수. 재규격화 군의 원형(→ L3).
- **선형 응답 이론**: $\mathbf P=\varepsilon_0\chi_e\mathbf E$ 는 모든 선형 응답(전도도·자화율·역학 임피던스)과 같은 수학 구조. 입력 작으면 출력 비례.

---

## 🪜 창발

- **양자 다체(→ L3)**: 원자 분극률 $\alpha$, 강유전 상전이, 강유전체의 자발 분극은 양자 다체 물리에서 창발한다. 강유전성은 결정 격자의 대칭 깨짐(→ Ch6-02 와 평행).
- **창발 게이지장(→ L3)**: 위상 절연체·강상관 물질에서 매질의 전자기 응답이 축성(axion) 전기역학 $\theta\,\mathbf E\cdot\mathbf B$ 항을 낳는다 — 분극의 위상학적 일반화.
- **광학·포토닉스(→ L1)**: $\varepsilon(\omega)$ 의 동역학화가 분산·굴절(→ Ch6-03), 인과율 구속(→ Ch6-04), 메타물질의 음의 굴절률로 이어진다.

---

## 📐 예측·반증

1. **클라우지우스–모소티 검증**: 기체 밀도 $N$ 을 바꾸며 $\varepsilon_r$ 를 재면 $\frac{\varepsilon_r-1}{\varepsilon_r+2}\propto N$ 이어야 한다 — 희박 기체에서 선형, 액체에서 보정. **반증**: 만약 $\frac{\varepsilon_r-1}{\varepsilon_r+2}$ 가 밀도에 비선형이거나 음수면 모형 실패.
2. **속박전하 보존**: 닫힌 유전체의 총 속박전하는 0 이어야 한다 ($\int\rho_b\,dV+\oint\sigma_b\,dA=0$). 발산정리로 자동.
3. **에너지 밀도**: 선형 매질에서 $u=\tfrac12\mathbf D\cdot\mathbf E=\tfrac12\varepsilon E^2$. 비선형이면 이 공식이 깨진다 — 검증 가능.

### 실험 1: 분극된 막대의 속박전하와 장 재구성

```python
import numpy as np
import matplotlib.pyplot as plt

# 1D 막대 (z=0..L)에 분극 P_z(z)가 주어졌을 때
# 속박전하 rho_b = -dP/dz, 표면전하 sigma_b = P·n 을 수치로 확인
L = 1.0
z = np.linspace(0, L, 400)
dz = z[1] - z[0]

# 비균일 분극: 가운데가 강한 가우시안
P = np.exp(-((z - L/2)/0.15)**2)

# 부피 속박전하 밀도
rho_b = -np.gradient(P, dz)

# 표면 속박전하 (양 끝, n=+z at z=L, n=-z at z=0)
sigma_b_top = P[-1]      # z=L 에서 +
sigma_b_bot = -P[0]      # z=0 에서 -

# 전하 중성 점검: 부피적분 + 표면 = 0 ?
total = np.trapz(rho_b, z) + sigma_b_top + sigma_b_bot
print(f"총 속박전하 (0 이어야 함): {total:.3e}")
print(f"표면전하: top={sigma_b_top:.3f}, bottom={sigma_b_bot:.3f}")

fig, ax = plt.subplots(1, 2, figsize=(11, 4))
ax[0].plot(z, P, 'b'); ax[0].set_title('분극 P(z)')
ax[0].set_xlabel('z'); ax[0].set_ylabel('P'); ax[0].grid(alpha=0.3)
ax[1].plot(z, rho_b, 'r', label=r'$\rho_b=-\nabla\cdot P$')
ax[1].axhline(0, color='k', lw=0.5)
ax[1].set_title('속박 부피전하'); ax[1].set_xlabel('z')
ax[1].legend(); ax[1].grid(alpha=0.3)
plt.tight_layout(); plt.show()
```

이 실험은 $\rho_b=-\nabla\cdot\mathbf P$ 와 전하 중성($\sum q_b=0$)을 수치로 확인한다. 균일 분극($\nabla\cdot\mathbf P=0$)이면 부피전하가 없고 표면전하만 남는다는 교과서 사실도 `P=const` 로 바꿔 검증할 수 있다.

---

## 🤔 다음 질문

전기 분극에서 우리는 *자유 vs 속박 전하* 를 분리해 $\mathbf D$ 를 얻었다. 자성에는 완벽한 평행 구조가 있다 — *자유 vs 속박(분자) 전류* 를 분리하면 자기장 $\mathbf H$ 가 나온다. 그런데 자성에는 전기에 없는 극적인 것이 추가된다: **강자성은 외부 장 없이도 자발적으로 정렬한다.** 이것은 대칭의 *자발적 깨짐* 이며, 분극에는 없던 새 현상이다(강유전체는 그 전기 짝). 다음 문서에서 $\mathbf H=\mathbf B/\mu_0-\mathbf M$ 를 유도하고, 강자성이 *왜* 자발 대칭 깨짐인지(→ L0 symmetry) 본다.

---

🧩 **Principle** — 진공 가우스 법칙에서 속박전하 $\rho_b=-\nabla\cdot\mathbf P$ 를 좌변으로 흡수하면 $\nabla\cdot\mathbf D=\rho_f$ 가 *강제* 된다. $\mathbf D$ 는 새 법칙이 아니라 속박전하를 미리 처리한 회계 장치다. $\varepsilon_r=1+\chi_e$ 는 물질이 정해주는 구성관계.

🔬 **Boundary** — $\mathbf D=\varepsilon\mathbf E$ 는 약한·선형·등방·국소 매질의 근사. 강한 장(비선형), 결정(텐서), 시간 의존(복소 $\varepsilon(\omega)$)에서 깨진다. 분극률 $\alpha$ 자체는 양자역학이 줘야 하는 입력.

🪜 **Emergence** — 미시 분극률·강유전 상전이는 양자 다체(→ L3)에서 창발하고, $\varepsilon(\omega)$ 의 동역학화는 분산·인과율(→ Ch6-03·04)로, 위상학적 일반화는 축성 전기역학으로 이어진다.

---

## 📝 연습문제

<details>
<summary><b>[기초] 균일 분극 막대의 속박전하</b></summary>

<br/>

길이 $L$, 단면적 $A$ 의 막대가 축 방향으로 균일 분극 $\mathbf P=P_0\hat{\mathbf z}$ 를 가진다. (a) 부피 속박전하 $\rho_b$, (b) 양 끝면의 표면 속박전하 $\sigma_b$, (c) 총 속박전하를 구하라.

**해설:**
(a) $\rho_b=-\nabla\cdot\mathbf P=-\frac{\partial P_0}{\partial z}=0$ (균일하므로). 부피전하 없음.

(b) 윗면($\hat{\mathbf n}=+\hat{\mathbf z}$): $\sigma_b=\mathbf P\cdot\hat{\mathbf n}=+P_0$. 아랫면($\hat{\mathbf n}=-\hat{\mathbf z}$): $\sigma_b=-P_0$.

(c) 총량 $=\sigma_b^{\text{top}}A+\sigma_b^{\text{bot}}A=P_0A-P_0A=0$. 분극된 물체는 전기적으로 중성 — 단지 양 끝에 $\pm P_0A$ 의 전하가 분리된 쌍극자처럼 보일 뿐. 이것이 분극의 본질: 전하를 만드는 게 아니라 *분리* 한다.

</details>

<details>
<summary><b>[심화] 유전체 구의 분극과 내부장</b></summary>

<br/>

균일 외부장 $\mathbf E_0$ 속에 놓인 선형 유전체 구($\varepsilon_r$, 반지름 $R$)를 생각하자. 구 내부의 장 $\mathbf E_{\text{in}}$ 과 분극 $\mathbf P$ 를 구하라. (힌트: 구 내부장은 균일하고, 반탈분극장 $\mathbf E_{\text{dep}}=-\mathbf P/3\varepsilon_0$ 이다.)

**해설:**
구 내부 균일장 가정에서, 분극이 만드는 반탈분극장은 $\mathbf E_{\text{dep}}=-\mathbf P/3\varepsilon_0$. 따라서 내부 총장:
$$\mathbf E_{\text{in}}=\mathbf E_0-\frac{\mathbf P}{3\varepsilon_0}$$
구성관계 $\mathbf P=\varepsilon_0\chi_e\mathbf E_{\text{in}}=\varepsilon_0(\varepsilon_r-1)\mathbf E_{\text{in}}$ 를 대입:
$$\mathbf E_{\text{in}}=\mathbf E_0-\frac{\varepsilon_r-1}{3}\mathbf E_{\text{in}}
\;\Rightarrow\;\mathbf E_{\text{in}}=\frac{3}{\varepsilon_r+2}\mathbf E_0$$
$$\mathbf P=\varepsilon_0(\varepsilon_r-1)\frac{3}{\varepsilon_r+2}\mathbf E_0=3\varepsilon_0\frac{\varepsilon_r-1}{\varepsilon_r+2}\mathbf E_0$$
주목: $\frac{\varepsilon_r-1}{\varepsilon_r+2}$ 인자가 클라우지우스–모소티에 나온 바로 그 인자다. 우연이 아니다 — 둘 다 로런츠 구면 공동의 같은 기하에서 온다. 내부장은 외부장보다 *작다*(차폐). $\varepsilon_r\to\infty$ (도체극한)면 $\mathbf E_{\text{in}}\to0$.

</details>

<details>
<summary><b>[논문 비평] "$\mathbf D$ 가 더 근본적인 장"이라는 주장</b></summary>

<br/>

어떤 교재가 "매질 속에서는 $\mathbf D$ 가 원천(자유전하)에 직접 연결되므로 $\mathbf E$ 보다 근본적인 장이다" 라고 주장한다. 이 주장의 타당성과 한계를 논하라.

**해설:**
**부분적으로만 타당.** 장점: $\mathbf D$ 는 자유전하만 원천으로 가지므로($\nabla\cdot\mathbf D=\rho_f$) 경계값 문제에서 편리하고, 매질을 가로지를 때 $D_\perp$ 의 연속(자유 면전하 없을 때)이 유용하다.

**그러나 근본적이지 않다.** (1) **힘은 $\mathbf E$ 가 준다.** 로런츠 힘 $\mathbf F=q(\mathbf E+\mathbf v\times\mathbf B)$ 에 $\mathbf D$ 는 없다. 어떤 입자도 $\mathbf D$ 를 느끼지 않는다. (2) **$\mathbf D$ 의 회전은 일반적으로 정의가 모호하다** — $\nabla\times\mathbf D$ 는 $\nabla\times\mathbf P$ 항을 포함해 단순하지 않다. 반면 정전기에서 $\nabla\times\mathbf E=0$ 은 깨끗하다. (3) **구성관계 의존**: $\mathbf D$ 가 $\mathbf E$ 에 어떻게 연결되는지($\varepsilon$)는 물질이 정해주는 입력이지 기본 법칙이 아니다. (4) **에너지·운동량의 미묘함**: 매질 속 전자기 운동량의 정의(아브라함 vs 민코프스키 논쟁)는 $\mathbf D$ 와 $\mathbf E$ 중 무엇을 쓰느냐로 한 세기 동안 논쟁됐다.

**결론**: $\mathbf D$ 는 *편리한 부기 도구* 이지 근본 장이 아니다. 근본은 진공 맥스웰의 $\mathbf E,\mathbf B$ 이며, $\mathbf D,\mathbf H$ 는 거시 평균과 회계 정리의 산물이다. "근본성" 은 측정 가능성(힘을 주는가)과 법칙의 보편성(물질 무관한가)으로 판단해야 한다(→ L0 measurement).

</details>

---
<div align="center">

[◀ 이전](../ch5-relativistic-em/06-relativistic-radiation.md) · [📚 README](../README.md) · [다음 ▶](./02-magnetic-materials.md)

</div>
