# 게이지 원리 — 국소 $U(1)$ 대칭이 전자기를 *지정* 한다

*게이지 자유도를 "고정해서 없앨 잉여" 로 보는 것과, 국소 $U(1)$ 위상 대칭을 *요구* 하면 공변미분 $D_\mu=\partial_\mu+iqA_\mu$ 가 강제되어 전자기 상호작용이 *나온다* 는 것 — 표준모형의 문 — 을 아는 것은 다르다.*

---

## 🎯 핵심 질문

지금까지 게이지 자유도는 "이미 있는 전자기를 기술하는 잉여" 였다(→ 02, 03). 이제 논리를 **거꾸로** 돌린다. 전자기를 *가정하지 않고*, 자유 물질장(예: 전자의 슈뢰딩거·디랙 장 $\psi$)에서 출발해 하나의 대칭을 *요구* 한다. 핵심 질문은 이것이다.

> **자유 물질장에 국소 $U(1)$ 위상 대칭 — 시공간 점마다 다른 위상 $\psi\to e^{iq\chi(\mathbf r,t)/\hbar}\psi$ 에서 물리가 불변 — 을 *요구* 하면 무엇이 강제되는가?**

답이 놀랍다: 자유 이론은 이 국소 변환에서 불변이 *아니다*. 불변을 회복하려면 미분 $\partial_\mu$ 를 **공변미분** $D_\mu=\partial_\mu+\tfrac{iq}{\hbar}A_\mu$ 로 바꾸고, 정확히 게이지 변환 $A_\mu\to A_\mu+\partial_\mu\chi$ 로 변환하는 새 장 $A_\mu$ 를 도입해야 한다. 이 $A_\mu$ 가 바로 **전자기 퍼텐셜** 이고, 그 동역학(맥스웰)과 물질과의 결합(전류 $J^\mu$)이 자연스럽게 따라온다. **전자기 상호작용은 국소 $U(1)$ 대칭의 요구에서 *나온다*** — 가정이 아니라 결과다. 이것이 게이지 원리이며, 표준모형 $SU(2)\times U(1)\times SU(3)$ 으로 가는 문이다(→ L0 symmetry, → L3).

---

## 🌍 어디서 나타나나

- **모든 전자–광자 상호작용**: QED 의 기본 정점 $\bar\psi\gamma^\mu\psi A_\mu$ 가 공변미분 $D_\mu$ 의 직접 결과. 전자 산란·복사·진공 분극 모두 여기서.
- **표준모형의 약·강 상호작용**: $U(1)$ 을 비가환 군 $SU(2)$(약), $SU(3)$(강)으로 일반화하면 W·Z·글루온이 같은 원리로 *지정* 된다(→ L3).
- **응집물질의 창발 게이지장**: 초전도·분수 양자홀에서 창발하는 게이지장도 같은 수학(→ L3 emergent-quantum-matter).
- **위상 양자수**: 게이지 원리는 전하 보존(노터 정리)·자속 양자화·아로노프–봄(→ 05)을 통합한다.

---

## 🔍 직관의 함정

**함정 1 — "전자기는 실험으로 발견된 힘이고, 게이지 원리는 사후 정당화다."** 역사적으로는 맞지만, *논리적으로* 게이지 원리는 전자기를 *예측* 한다 — 약·강 상호작용은 실제로 이 원리로 *먼저* 추론되고 나중에 검증됐다(W·Z 보존, → L3). 사후 정당화 이상이다.

**함정 2 — "위상은 측정 불가하니 위상 대칭은 의미 없다."** *전역* 위상은 그렇다(전하 보존만 줌). 하지만 *국소* 위상 불변을 요구하면 새 장과 상호작용이 강제된다 — 이것이 결정적 차이.

**함정 3 — "공변미분은 그냥 표기 트릭이다."** 아니다. $D_\mu$ 는 "위상의 시공간 변화율을 게이지 장으로 보정한 진짜 미분" 이다. 그 교환자 $[D_\mu,D_\nu]\propto F_{\mu\nu}$ 가 장세기를 *낳는다* — 곡률의 게이지 버전.

**함정 4 — "게이지 장 $A_\mu$ 는 질량을 가질 수 있다."** $U(1)$ 게이지 불변성은 질량항 $m^2 A_\mu A^\mu$ 를 금지한다(게이지 변환에서 비불변). 광자가 무질량인 이유다. 질량 부여는 대칭 깨짐(힉스)이 필요(→ L3).

---

## ⚙️ 제1원리 유도

**1단계 — 전역 $U(1)$ 대칭과 전하 보존.**

자유 슈뢰딩거(또는 디랙) 장 $\psi$ 의 라그랑지안은 전역 위상 변환 $\psi\to e^{i\alpha}\psi$ ($\alpha$=상수)에서 불변이다($|\psi|^2$, $\psi^*\partial\psi$ 등이 위상 상쇄). 노터 정리에 의해 보존류 $J^\mu$ 가 존재 — **전하 보존**(→ L0 symmetry, Ch2-05). $\square$

**2단계 — 국소화하면 불변이 깨진다.**

이제 위상을 시공간 함수로: $\psi\to e^{i\alpha(x)}\psi$, $\alpha(x)=q\chi(x)/\hbar$. 미분에 문제가 생긴다:

$$\partial_\mu(e^{i\alpha(x)}\psi)=e^{i\alpha}\big(\partial_\mu\psi+i(\partial_\mu\alpha)\psi\big).$$

여분 항 $i(\partial_\mu\alpha)\psi$ 때문에 $\partial_\mu\psi$ 는 $\psi$ 와 *같은 방식으로* 변환하지 않는다(공변적이지 않음). 따라서 $\partial_\mu\psi$ 를 포함한 라그랑지안은 국소 변환에서 불변이 아니다. $\square$

**3단계 — 공변미분으로 보정한다.**

여분 항을 상쇄하려면, 새 벡터장 $A_\mu$ 와 함께 미분을 **공변미분** 으로 정의한다:

$$\boxed{D_\mu=\partial_\mu+\frac{iq}{\hbar}A_\mu}$$

이것이 $\psi$ 와 같게 변환하려면, 즉 $D_\mu\psi\to e^{i\alpha}D_\mu\psi$ 이려면, $A_\mu$ 가 어떻게 변환해야 하는지 풀어본다:

$$D'_\mu(e^{i\alpha}\psi)=\Big(\partial_\mu+\tfrac{iq}{\hbar}A'_\mu\Big)e^{i\alpha}\psi=e^{i\alpha}\Big(\partial_\mu\psi+i(\partial_\mu\alpha)\psi+\tfrac{iq}{\hbar}A'_\mu\psi\Big).$$

이것이 $e^{i\alpha}D_\mu\psi=e^{i\alpha}(\partial_\mu\psi+\tfrac{iq}{\hbar}A_\mu\psi)$ 와 같으려면

$$i(\partial_\mu\alpha)+\tfrac{iq}{\hbar}A'_\mu=\tfrac{iq}{\hbar}A_\mu\ \Rightarrow\ A'_\mu=A_\mu-\frac{\hbar}{q}\partial_\mu\alpha=A_\mu-\partial_\mu\chi.$$

즉 $A'_\mu=A_\mu-\partial_\mu\chi$. 위상 함수의 부호를 $\chi\to-\chi$ 로 다시 잡으면 (→ 02)의 관례 $A_\mu\to A_\mu+\partial_\mu\chi$ 와 정확히 같다 — 부호는 $\chi$ 의 정의 약속일 뿐이다. 요점: **국소 위상 불변을 요구하니 게이지 장과 그 게이지 변환 법칙이 *강제*** 됐다. $\square$

**4단계 — 게이지 장의 동역학이 강제된다.**

$A_\mu$ 가 동역학을 가지려면 게이지 불변 운동항이 필요하다. $A_\mu$ 자체는 게이지 의존이라 라그랑지안에 못 넣는다. 게이지 불변량을 만든다 — 공변미분의 교환자:

$$[D_\mu,D_\nu]\psi=\frac{iq}{\hbar}(\partial_\mu A_\nu-\partial_\nu A_\mu)\psi=\frac{iq}{\hbar}F_{\mu\nu}\psi.$$

$F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ — **장세기 텐서**, 게이지 불변(→ Ch5-02). 가장 단순한 게이지 불변·로런츠 불변 운동항은

$$\mathcal L_{\text{게이지}}=-\frac14 F_{\mu\nu}F^{\mu\nu}.$$

이것의 오일러–라그랑주가 **맥스웰 방정식** $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 다(→ Ch5-04, L0 variational). 즉 전자기장의 동역학(맥스웰)이 게이지 불변성에서 *나온다*. $\square$

**5단계 — 상호작용(전류 결합)이 강제된다.**

물질 라그랑지안에서 $\partial_\mu\to D_\mu$ 치환은 자동으로 $\bar\psi\gamma^\mu\psi A_\mu$ 꼴의 결합항(QED 정점)을 낳는다. 이 결합 계수가 전하 $q$. 즉 **물질–광자 상호작용의 형태·세기가 게이지 원리로 지정** 된다 — 자유 매개변수는 $q$ 하나뿐. 최소결합 $\mathbf p\to\mathbf p-q\mathbf A$ 의 양자장론적 기원이다. $\square$

---

## 🧪 실험·관측 증거

- **QED 의 정밀 검증**: 전자 비정상 자기모멘트 $g-2$ 가 게이지 원리 기반 QED 예측과 12 자리 일치 — 인류 최고 정밀 검증.
- **약·강 상호작용 예측**: 게이지 원리를 $SU(2)\times U(1)$ 으로 확장해 W·Z 보존의 질량을 *예측*, 1983 년 CERN 에서 발견. 강한 상호작용은 $SU(3)$(QCD)로 — 모두 검증됨(→ L3).
- **전하 보존**: 국소 게이지 대칭의 노터 결과인 전하 보존이 모든 실험에서 정확히 성립.
- **광자 무질량성**: 게이지 불변성이 금지하는 광자 질량의 실험 상한이 극도로 작음($<10^{-18}$ eV 수준).

---

## 🔬 경계

- **질량 부여와 대칭 깨짐**: $U(1)$ 게이지 불변성은 게이지 보존 질량을 금지하나, W·Z 는 무겁다. 자발 대칭 깨짐(힉스 기구)이 게이지 불변성을 *숨겨* 질량을 부여(→ L3).
- **비가환 게이지 이론**: $U(1)$ → $SU(N)$ 일반화에서 게이지 장이 자기상호작용($F_{\mu\nu}$ 에 비선형항), 점근 자유·가둠 같은 새 현상(→ L3 QCD).
- **양자 변칙(anomaly)**: 고전적 게이지 대칭이 양자화에서 깨질 수 있다(변칙). 표준모형의 무모순성은 변칙 상쇄를 요구 — 세대 구조의 제약(→ L3).
- **중력과의 통합**: 게이지 원리를 중력으로 확장(일반좌표 불변성)하면 일반상대성과 닮지만 재규격화 문제가 남는다(→ L4, L3).

---

## 🧬 횡단 원리

- **국소 대칭 → 상호작용 (→ L0 symmetry)**: "국소 대칭을 요구하면 상호작용이 강제된다" 는 모든 기본 힘의 공통 생성 원리. 전자기($U(1)$)·약력($SU(2)$)·강력($SU(3)$)이 같은 틀.
- **곡률로서의 장세기**: $F_{\mu\nu}\sim[D_\mu,D_\nu]$ 는 게이지 다발의 곡률. 일반상대성의 리만 곡률 $[\nabla_\mu,\nabla_\nu]$ 과 같은 기하 구조(→ L4·L6).
- **최소작용 (→ L0 variational)**: $-\tfrac14 F^2$ 가 게이지·로런츠 불변 중 가장 단순한 작용. 변분이 맥스웰을 낳음(→ Ch5-04). 대칭이 작용의 형태를 *지정*.

---

## 🪜 창발

- **L3 QED**: 게이지 원리가 양자화되면 광자·전자의 완전한 양자전기역학. 재규격화 가능성·러닝 결합상수(→ L3).
- **L3 표준모형**: $U(1)_Y\times SU(2)_L\times SU(3)_c$ — 게이지 원리의 직접 일반화. 모든 알려진 비중력 힘이 게이지 장(→ L3).
- **L3 힉스**: 게이지 불변 질량 금지를 우회하는 자발 대칭 깨짐(→ L3).
- **L6 symmetry-everywhere**: 게이지 원리가 모든 기본 상호작용의 통일 언어로 회수된다.

---

## 📐 예측·반증

- **예측 1**: 게이지 보존(광자)은 무질량 → 쿨롱 법칙의 정확한 $1/r^2$, 광자 질량 상한 검증.
- **예측 2**: 최소결합 형태 $\bar\psi\gamma^\mu\psi A_\mu$ → 전자–광자 산란 단면적·$g-2$ 의 정량 예측, QED 정밀 검증.
- **예측 3 (일반화)**: 비가환 게이지 장의 자기상호작용 → 글루온–글루온 산란·점근 자유, LHC·심층 비탄성 산란으로 검증.
- **반증 가능성**: 광자 질량 검출, 전하 비보존, 게이지 변칙 미상쇄 발견 시 게이지 원리 붕괴 — 모두 부정됨.

---

## 🤔 다음 질문

게이지 장 $A_\mu$ 가 위상의 "보정" 이라면, 장 $\mathbf B$ 가 0 인 영역에서도 $A_\mu$ 가 위상에 영향을 줄 수 있는가? 즉 입자가 자기장을 전혀 통과하지 않아도 자속이 간섭을 바꾸는가? 그렇다 — 아로노프–봄 효과(→ 05), 게이지 원리의 가장 직접적이고 극적인 실험 증거.

---

🧩 **Principle** — 자유 물질장에 국소 $U(1)$ 위상 대칭 $\psi\to e^{iq\chi/\hbar}\psi$ 을 요구하면, 공변미분 $D_\mu=\partial_\mu+\tfrac{iq}{\hbar}A_\mu$ 와 게이지 장 $A_\mu$($A_\mu\to A_\mu+\partial_\mu\chi$ 로 변환)가 강제되고, $-\tfrac14 F^2$ 의 맥스웰 동역학과 $\bar\psi\gamma^\mu\psi A_\mu$ 상호작용이 *나온다*. 전자기는 게이지 원리의 결과.

🔬 **Boundary** — 게이지 보존 질량 금지(힉스 필요)·비가환 자기상호작용·양자 변칙·중력 통합에서 단순 $U(1)$ 그림이 확장된다.

🪜 **Emergence** — QED(→ L3); 표준모형 $SU(2)\times U(1)\times SU(3)$(→ L3); 힉스 대칭 깨짐(→ L3); symmetry-everywhere(→ L6); 곡률 기하로서 일반상대성과 공명(→ L4).

---

## 📝 연습문제

<details>
<summary><b>[기초] 전역 vs 국소 위상 변환</b></summary>

<br/>

**문제.** $\mathcal L=|\partial_\mu\psi|^2$ 가 전역 $\psi\to e^{i\alpha}\psi$ 에서 불변이나 국소 $\psi\to e^{i\alpha(x)}\psi$ 에서 불변이 아님을 보여라.

**풀이.**
전역 ($\alpha$ 상수): $\partial_\mu(e^{i\alpha}\psi)=e^{i\alpha}\partial_\mu\psi$. 따라서 $|\partial_\mu(e^{i\alpha}\psi)|^2=|e^{i\alpha}|^2|\partial_\mu\psi|^2=|\partial_\mu\psi|^2$. 불변. $\checkmark$

국소 ($\alpha(x)$): $\partial_\mu(e^{i\alpha(x)}\psi)=e^{i\alpha}(\partial_\mu\psi+i\partial_\mu\alpha\,\psi)$. 그러면
$$|\partial_\mu(e^{i\alpha}\psi)|^2=|\partial_\mu\psi+i\partial_\mu\alpha\,\psi|^2=|\partial_\mu\psi|^2+(\partial_\mu\alpha)^2|\psi|^2+2\,\text{Re}[i\partial_\mu\alpha\,\psi(\partial^\mu\psi)^*].$$
여분 항들 때문에 $\ne|\partial_\mu\psi|^2$ — 불변 깨짐. $\square$ 이 여분 항이 게이지 장 도입을 강제한다.

</details>

<details>
<summary><b>[심화] 공변미분 교환자가 장세기를 낳는다</b></summary>

<br/>

**문제.** $D_\mu=\partial_\mu+\tfrac{iq}{\hbar}A_\mu$ 에 대해 $[D_\mu,D_\nu]\psi=\tfrac{iq}{\hbar}F_{\mu\nu}\psi$ ($F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$)임을 보여라.

**풀이.**
$\kappa\equiv\tfrac{iq}{\hbar}$ 로 쓰면
$$D_\mu D_\nu\psi=(\partial_\mu+\kappa A_\mu)(\partial_\nu\psi+\kappa A_\nu\psi)$$
$$=\partial_\mu\partial_\nu\psi+\kappa(\partial_\mu A_\nu)\psi+\kappa A_\nu\partial_\mu\psi+\kappa A_\mu\partial_\nu\psi+\kappa^2 A_\mu A_\nu\psi.$$
$\mu\leftrightarrow\nu$ 교환한 $D_\nu D_\mu\psi$ 를 빼면, $\partial_\mu\partial_\nu\psi$ (대칭), $\kappa A_\nu\partial_\mu\psi+\kappa A_\mu\partial_\nu\psi$ (대칭), $\kappa^2 A_\mu A_\nu$ (가환 $U(1)$ 이라 대칭) 모두 소거되고
$$[D_\mu,D_\nu]\psi=\kappa(\partial_\mu A_\nu-\partial_\nu A_\mu)\psi=\frac{iq}{\hbar}F_{\mu\nu}\psi.\ \square$$
장세기는 공변미분의 "비가환성" — 게이지 다발의 곡률이다. (비가환 군에서는 $[A_\mu,A_\nu]$ 항이 남아 $F$ 에 비선형항이 생긴다 → 양–밀스.)

</details>

<details>
<summary><b>[논문 비평] 게이지 원리는 "발견" 인가 "발명" 인가</b></summary>

<br/>

**문제.** "게이지 원리는 자연의 심오한 진리다" vs "게이지 원리는 우리가 부과한 미적 선택일 뿐" — 두 입장을 평가하라.

**논점.**
- **진리 측**: 게이지 원리는 약·강 상호작용을 *예측* 했다(W·Z·글루온). 단순한 미적 선택이라면 그런 예측력은 설명 안 됨. 자연이 실제로 게이지 구조를 따른다.
- **발명 측**: "국소 대칭을 요구한다" 는 출발점 자체는 논리적 필연이 아니라 선택. 왜 자연이 국소 게이지 불변이어야 하는지는 게이지 원리 *안* 에서 답할 수 없다. 또 게이지 대칭은 물리적 잉여(→ 02)라는 비판도 있다.
- **현대적 종합**: 게이지 "대칭" 은 잉여이나, 게이지 "원리"(국소 불변 요구 → 상호작용 강제)는 강력한 구성 원리다. 더 근본적으로는, 게이지 장은 *얽힘·홀로노미* 의 언어로 재해석되며(격자 게이지 이론·홀로노미), "대칭" 보다 "기하·위상" 이 본질일 수 있다(→ 05 아로노프–봄, L6).
- **비판**: 게이지 원리를 무비판적 "유도" 로 제시하는 교재는 국소화 요구의 임의성을 숨긴다. 정직한 진술은 "국소 $U(1)$ 을 *가정* 하면 전자기가 *유일하게* 따라온다" 이며, 가정의 정당화는 실험적 성공이다.

</details>

---

### 실험 4: 공변미분과 국소 위상 — 여분 항의 상쇄

자유 미분 $\partial_\mu(e^{i\alpha}\psi)$ 에는 여분 항 $i(\partial_\mu\alpha)\psi$ 가 생기고, 공변미분 $D_\mu=\partial_\mu+iqA_\mu/\hbar$ 와 게이지 변환 $A_\mu\to A_\mu+\partial_\mu\chi$ 를 함께 쓰면 그 여분 항이 정확히 상쇄되어 $D_\mu\psi$ 가 $\psi$ 와 같게 변환($e^{i\alpha}D_\mu\psi$)함을 수치로 본다.

```python
import numpy as np

n = 200; L = 2*np.pi; h = L/n
x = np.linspace(0, L, n, endpoint=False)
hbar = 1.0; q = 1.0

# 물질장 psi(x) (1D), 게이지 함수 chi(x), 위상 alpha = q*chi/hbar
psi  = (np.cos(x) + 1j*np.sin(2*x))           # 물질장 (주기적)
chi  = 0.5*np.sin(x) + 0.3*np.cos(3*x)        # 게이지 함수 (주기적)
alpha = q*chi/hbar                            # 국소 위상  ψ -> e^{iα}ψ
A    = np.sin(2*x) + 0.4*np.cos(x)            # 게이지 장 (주기적·임의)

def dx(f):  # 주기적 중앙차분
    return (np.roll(f,-1) - np.roll(f,1))/(2*h)

# 자유 미분: 국소 위상에서 공변적이지 않음
free_transformed = dx(np.exp(1j*alpha)*psi)
free_naive       = np.exp(1j*alpha)*dx(psi)
print("자유 미분 비공변 잔차 max =",
      np.max(np.abs(free_transformed - free_naive)))   # 0이 아님

# 공변미분 D psi = dx(psi) + i q A psi / hbar
def Dcov(psi, A):
    return dx(psi) + 1j*q*A*psi/hbar

# 변환: psi -> e^{i alpha} psi.  공변성 D'ψ' = e^{iα} Dψ 를 만족하려면
# α = qχ/ℏ 에 대해 A -> A - (ℏ/q)∂α = A - ∂χ 이어야 한다.
psi_p = np.exp(1j*alpha)*psi
A_p   = A - dx(chi)
D_transformed = Dcov(psi_p, A_p)
D_expected    = np.exp(1j*alpha)*Dcov(psi, A)   # 공변이면 이와 같아야
print("공변미분 공변성 잔차 max =",
      np.max(np.abs(D_transformed - D_expected)))   # 0으로 수렴
```

자유 미분은 큰 잔차(비공변), 공변미분은 격자 오차 수준의 0 — 게이지 장 $A_\mu$ 가 국소 위상의 변화를 정확히 보정한다. 전자기 결합이 *강제* 되는 메커니즘의 수치 시연.

---
<div align="center">

[◀ 이전](./03-gauge-fixing.md) · [📚 README](../README.md) · [다음 ▶](./05-aharonov-bohm.md)

</div>
