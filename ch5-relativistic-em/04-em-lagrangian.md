# 전자기 라그랑지안

*맥스웰 방정식을 외우지 않는다. 단 하나의 작용 $S=-\frac14\int F_{\mu\nu}F^{\mu\nu}\,d^4x-\int J^\mu A_\mu\,d^4x$ 를 최소화하면 — 오일러–라그랑주 방정식이 맥스웰을 토해낸다.*

---

## 🎯 핵심 질문

맥스웰 방정식은 어디서 오는가? 02번에서 우리는 $F_{\mu\nu}$ 를 정의하고 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 가 "맥스웰"이라고 *받아들였다*. 그런데 *왜* 하필 이 방정식인가? 더 깊은 원리가 있는가?

이 문서의 질문: **전자기장의 작용을 단 하나의 게이지 불변·로런츠 불변 스칼라로 적으면 — 그것은 거의 유일하게 $-\frac14 F_{\mu\nu}F^{\mu\nu}$ 일 수밖에 없고 — 그 작용을 $A_\mu$ 에 대해 변분하면 정확히 맥스웰의 원천 방정식 둘이 나오는가?** 그리고 나머지 두 방정식(비앙키)은 변분 *이전* 에 이미 $F=dA$ 에 내장돼 있는가? 우리는 작용을 짓고, 오일러–라그랑주를 돌려, 맥스웰을 *유도* 한다. 변분 원리를 외우는 것과, 작용에서 동역학을 끌어내는 것은 다르다(→ L0 variational).

## 🌍 어디서 나타나나

- **모든 양자장론의 출발점**: QED의 라그랑지안은 $\mathcal L=-\frac14 F_{\mu\nu}F^{\mu\nu}+\bar\psi(i\gamma^\mu D_\mu-m)\psi$. 전자기 부분이 정확히 이 문서의 $-\frac14F^2$(→ L3).
- **게이지 이론 일반화**: 표준모형의 모든 힘이 "$-\frac14(\text{장세기})^2$ + 물질 결합"의 형태. 약력·강력 라그랑지안이 같은 골격에서 비가환으로 확장.
- **유효장론·매질 전자기**: 매질 속 전자기, 비선형 광학(오일러-하이젠베르크)도 $F_{\mu\nu}$ 의 고차 불변량을 작용에 추가하는 방식으로 기술.
- **경로적분·산란 진폭**: 작용 $S$ 가 직접 경로적분 $e^{iS/\hbar}$ 에 들어가 광자 전파자, 산란 진폭을 낳음.

## 🔍 직관의 함정

**함정 1: "작용은 임의로 고를 수 있다."** 아니다. 제약이 작용을 거의 *유일하게 결정* 한다. (1) 로런츠 스칼라여야 함 → $F_{\mu\nu}F^{\mu\nu}$, $F_{\mu\nu}\tilde F^{\mu\nu}$, $J^\mu A_\mu$ 만 후보. (2) 게이지 불변 → $A_\mu$ 자체가 아닌 $F_{\mu\nu}$ 로만 구성(원천항 제외). (3) $A_\mu$ 에 2차(선형 방정식) → $F^2$ 항. (4) 패리티 보존 → $F\tilde F$ 항 배제(전미분이라 운동방정식에 무기여). 남는 것이 $-\frac14F^2-J^\mu A_\mu$ 뿐이다. 계수 $-\frac14$ 도 단위계와 부호 규약으로 고정.

**함정 2: "원천항 $J^\mu A_\mu$ 는 게이지 불변이 아니다."** $A_\mu$ 가 명시적으로 들어가니 게이지 변환에서 변하는 듯 보인다. 하지만 $\delta(J^\mu A_\mu)=J^\mu\partial_\mu\chi$ 를 부분적분하면 $-(\partial_\mu J^\mu)\chi$ + 경계항. **전하 보존 $\partial_\mu J^\mu=0$ 이면 작용이 게이지 불변**. 즉 게이지 불변성이 전하 보존을 *요구* 한다 — 두 사실이 한 끈으로 묶여 있다(→ L0 symmetry).

**함정 3: "변분이 네 방정식을 모두 준다."** 아니다. 변분은 *원천 방정식 둘* (가우스, 앙페르-맥스웰)만 준다. 나머지 둘(비앙키: $\nabla\cdot\mathbf B=0$, 패러데이)은 $F=dA$ 라는 정의에서 *이미* 자동 성립(→ 02번 7단계). 작용은 $A_\mu$ 로 쓰여 있어 비앙키를 "공짜로" 안고 출발한다.

## ⚙️ 제1원리 유도

**규약**: $\eta=\text{diag}(+,-,-,-)$, $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$. SI에서 작용 $S=\int\mathcal L\,d^4x$, $d^4x=c\,dt\,d^3x$.

**□ 1단계: 라그랑지안 밀도.** 장 + 원천:
$$\mathcal L=-\frac1{4\mu_0}F_{\mu\nu}F^{\mu\nu}-J^\mu A_\mu$$
(자연단위·유리화 단위에서 흔히 $-\frac14F^2-J^\mu A_\mu$.) 첫 항이 자유 전자기장, 둘째가 원천 결합.

**□ 2단계: $F_{\mu\nu}F^{\mu\nu}$ 를 $\mathbf E$, $\mathbf B$ 로.** 02번의 행렬에서:
$$F_{\mu\nu}F^{\mu\nu}=2\left(B^2-\frac{E^2}{c^2}\right)\ \Rightarrow\ \mathcal L_{\text{field}}=\frac1{2\mu_0}\left(\frac{E^2}{c^2}-B^2\right)=\frac{\varepsilon_0}2E^2-\frac1{2\mu_0}B^2$$
운동에너지($E^2$, "$\dot A$"의 제곱) − 퍼텐셜에너지($B^2$, "$\nabla\times A$"의 제곱)의 구조 — 표준적 $T-V$ 형태. 라그랑지안의 정당성이 보인다.

**□ 3단계: 장에 대한 오일러–라그랑주.** 장론의 EL 방정식:
$$\partial_\mu\frac{\partial\mathcal L}{\partial(\partial_\mu A_\nu)}-\frac{\partial\mathcal L}{\partial A_\nu}=0$$
두 도함수를 따로 계산하자.

**□ 4단계: 원천항의 기여.** $\partial\mathcal L/\partial A_\nu$: 원천항 $-J^\mu A_\mu$ 만 $A_\nu$ 에 명시적 의존:
$$\frac{\partial\mathcal L}{\partial A_\nu}=-J^\nu$$

**□ 5단계: 장항의 도함수.** $\mathcal L_{\text{field}}=-\frac1{4\mu_0}F_{\alpha\beta}F^{\alpha\beta}$ 를 $\partial_\mu A_\nu$ 로 미분. $F_{\alpha\beta}=\partial_\alpha A_\beta-\partial_\beta A_\alpha$ 이므로 $\partial F_{\alpha\beta}/\partial(\partial_\mu A_\nu)=\delta^\mu_\alpha\delta^\nu_\beta-\delta^\mu_\beta\delta^\nu_\alpha$. 연쇄법칙으로:
$$\frac{\partial\mathcal L_{\text{field}}}{\partial(\partial_\mu A_\nu)}=-\frac1{4\mu_0}\cdot 2F^{\alpha\beta}(\delta^\mu_\alpha\delta^\nu_\beta-\delta^\mu_\beta\delta^\nu_\alpha)=-\frac1{2\mu_0}(F^{\mu\nu}-F^{\nu\mu})=-\frac1{\mu_0}F^{\mu\nu}$$
($F$ 반대칭 사용.)

**□ 6단계: 조립 → 맥스웰.** EL 방정식에 대입:
$$\partial_\mu\left(-\frac1{\mu_0}F^{\mu\nu}\right)-(-J^\nu)=0\ \Rightarrow\ \boxed{\partial_\mu F^{\mu\nu}=\mu_0 J^\nu}$$
이것이 **맥스웰의 원천 방정식 둘** — 가우스($\nu=0$)와 앙페르-맥스웰($\nu=i$)(→ 02번 6단계에서 성분 전개). 변분 한 번에 두 방정식이 나왔다. $\square$

**□ 7단계: 비앙키는 공짜.** 작용이 $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 로 쓰여 있으므로, $A_\mu$ 가 존재한다는 사실만으로 $\partial_{[\alpha}F_{\beta\gamma]}=0$ (비앙키)이 자동. 즉 $\nabla\cdot\mathbf B=0$, 패러데이 법칙은 변분이 아니라 *형식* 에서 나온다. 네 방정식 = 변분(원천 둘) + 형식(구조 둘). $\square$

**□ 8단계: 게이지 불변성 확인.** $A_\mu\to A_\mu+\partial_\mu\chi$ 에서 $F_{\mu\nu}$ 불변 → $\mathcal L_{\text{field}}$ 불변. 원천항은 $\delta S_{\text{src}}=-\int J^\mu\partial_\mu\chi\,d^4x=\int(\partial_\mu J^\mu)\chi\,d^4x$ (부분적분, 경계항 소거). 전하 보존 $\partial_\mu J^\mu=0$ 이면 $\delta S=0$. **게이지 불변 작용 ⟺ 전하 보존** — 두 원리가 하나(→ L0 symmetry). $\square$

**□ 9단계: 왜 이 작용이 유일에 가까운가.** 함정 1의 제약(로런츠 스칼라 + 게이지 불변 + $A$에 2차 + 패리티)을 모두 만족하는 항은 $F_{\mu\nu}F^{\mu\nu}$ 하나. $F\tilde F$ 는 전미분이라 운동방정식에 무기여(위상수학적 항). 더 높은 차수($F^4$ 등)는 비선형성을 도입하나 저에너지에서 무시 가능. 따라서 *선형 전자기* 는 $-\frac14F^2$ 로 거의 강제된다. $\square$

## 🧪 실험·관측 증거

- **맥스웰 방정식의 모든 실험적 성공이 곧 작용의 검증**: 변분이 맥스웰을 정확히 재현하므로, 가우스 법칙부터 복사까지 모든 확인이 $-\frac14F^2$ 의 정당성.
- **전하 보존의 엄밀성**: 게이지 불변성이 요구하는 $\partial_\mu J^\mu=0$ 이 모든 입자 반응에서 위반 없이 성립 — 작용 구조의 깊은 확인.
- **QED의 정밀 예측**: 전자 이상 자기 모멘트 $g-2$ 가 12자리까지 실험과 일치. 그 계산이 $-\frac14F^2+\bar\psi(i\gamma D-m)\psi$ 작용의 경로적분에서 나옴 — 인류가 가진 가장 정밀한 이론 검증.
- **위상수학적 항의 부재(강한 CP 문제)**: $F\tilde F$ 형 항(QCD의 $\theta$항)이 전자기에서 관측 안 됨 — 작용에 패리티 위반 항이 (거의) 없음의 실험적 증거.

## 🔬 경계

- **비선형 보정(오일러-하이젠베르크)**: 강한 장에서 진공 편극이 $\mathcal L$ 에 $(F^2)^2$, $(F\tilde F)^2$ 항을 더한다 — 선형 $-\frac14F^2$ 가 깨지고 광자-광자 산란·진공 복굴절(→ L3 QED).
- **점전하 자기에너지 발산**: $\int F^2 d^3x$ 가 $r\to0$ 에서 발산. 고전 작용의 자기에너지 무한대 — 재규격화 요구.
- **중력과의 결합**: 휜 시공간에서 $\int\sqrt{-g}\,(-\frac14 F_{\mu\nu}F^{\mu\nu})$ 로 확장. 중력-전자기 결합이 작용 수준에서(→ L4 GR, 05번 $T^{\mu\nu}$).

## 🧬 횡단 원리

- **최소작용(L0 variational)**: 동역학이 "작용을 정류시켜라"는 단일 원리에서. 맥스웰이 외울 대상이 아니라 변분의 *귀결*.
- **게이지 대칭 ⟺ 보존(L0 symmetry)**: 게이지 불변 작용이 전하 보존을 요구. 뇌터 정리의 국소 게이지 버전 — 대칭과 보존이 작용에서 한 몸.
- **유일성과 단순성(오컴)**: 대칭이 작용을 거의 유일하게 고정. "가장 단순한 게이지 불변 작용"이 자연이 고른 것 — 효과적 라그랑지안 사고의 원형.

## 🪜 창발

- **L3 QED**: 이 작용에 디랙장과 공변미분 $D_\mu=\partial_\mu+iqA_\mu/\hbar$ 를 더하면 QED. 양자화하면 광자·전자 산란이 경로적분 $e^{iS/\hbar}$ 에서.
- **L3 표준모형**: $-\frac14F^2$ 의 비가환 일반화 $-\frac14F^a_{\mu\nu}F^{a\,\mu\nu}$ 가 양-밀스. 같은 변분 골격이 W/Z/글루온을 낳음.
- **L4 일반상대성**: 작용을 $\sqrt{-g}$ 로 곱해 휜 시공간으로. $T^{\mu\nu}=\frac{-2}{\sqrt{-g}}\frac{\delta S}{\delta g_{\mu\nu}}$ 가 메트릭 변분에서(→ 05번).

## 📐 예측·반증

- **선형성 예측**: $-\frac14F^2$ 는 장에 2차 → 운동방정식 선형 → 중첩 원리. 빛이 빛을 통과(고전적으로 산란 안 함). 강한 장에서 광자-광자 산란이 관측되면 비선형 항 존재(반증/보정 검정 — 실제로 LHC에서 초강력 장 충돌로 관측됨, 비선형 보정의 확인).
- **유일성 예측**: 패리티 보존 전자기에 $F\tilde F$ 항이 없어야 함. 전자기적 패리티/CP 위반 관측 시 작용 수정 필요 — 강한 반증 검정.
- **수치 점검**: 아래에서 1D 장 구성에 대해 작용을 변분(이산화)해 EL 방정식이 맥스웰(파동방정식)을 재현하는지 확인.

### 실험 4: 작용 변분으로 맥스웰(파동방정식) 재현

```python
import numpy as np
import matplotlib.pyplot as plt

# 1D: A_y(t,x)만 있는 단순 경우. F는 E_y = -dA_y/dt, B_z = -dA_y/dx (규약)
# 자유장 작용 S = ∫ (1/2)[ (1/c^2)(∂t A)^2 - (∂x A)^2 ] dt dx  (μ0 흡수)
# EL 방정식 => (1/c^2)∂tt A - ∂xx A = 0  (파동방정식, 진공 맥스웰)

c = 1.0
Nx, Nt = 120, 400
dx = 1.0; dt = 0.5*dx/c   # Courant
A = np.zeros((Nt, Nx))

# 초기 펄스
x = np.arange(Nx)
A[0] = np.exp(-((x-30)/4)**2)
A[1] = np.exp(-((x-30-c*dt)/4)**2)  # 오른쪽으로 c로 출발

# 작용을 최소화하는 해 = EL(파동방정식)의 시간발전 (이산 변분)
r2 = (c*dt/dx)**2
for n in range(1, Nt-1):
    A[n+1,1:-1] = 2*A[n,1:-1] - A[n-1,1:-1] + r2*(A[n,2:]-2*A[n,1:-1]+A[n,:-2])

# 펄스 위치 추적 -> 속도가 c인지 확인
peaks = [np.argmax(A[n]) for n in range(0,Nt,40)]
times = [n*dt for n in range(0,Nt,40)]
# 선형회귀로 속도
sp = np.polyfit(times[:6], np.array(peaks[:6])*dx, 1)[0]
print(f"펄스 전파 속도 = {sp:.4f}  (c = {c})")

# 변분 무모순: 작용의 이산 정류 조건이 곧 파동방정식임을 잔차로 확인
res = np.max(np.abs(
    (A[2:,1:-1]-2*A[1:-1,1:-1]+A[:-2,1:-1])/(c*dt)**2
    - (A[1:-1,2:]-2*A[1:-1,1:-1]+A[1:-1,:-2])/dx**2))
print("EL(파동방정식) 최대 잔차:", res)

plt.figure(figsize=(8,4))
for n in range(0, Nt, 80):
    plt.plot(A[n], label=f't={n*dt:.0f}')
plt.title('−¼F² 작용의 EL = 진공 맥스웰(파동방정식), 펄스가 c로 전파')
plt.xlabel('x'); plt.ylabel('A_y'); plt.legend(); plt.grid(alpha=0.3)
plt.show()
```

작용 $-\frac14\int F^2$ 의 오일러–라그랑주가 파동방정식임을, 그리고 그 해(펄스)가 정확히 $c$ 로 전파함을 확인한다 — 맥스웰이 변분의 귀결임을 수치로 본다.

## 🤔 다음 질문

작용이 동역학을 준다면 — 작용의 *대칭* 은 무엇을 주는가? 시공간 평행이동 대칭(뇌터 정리)은 보존량을 낳는다. 그 보존량이 에너지와 운동량이고, 그것을 담는 객체가 에너지-운동량 텐서 $T^{\mu\nu}$ 다. 포인팅 벡터·맥스웰 응력텐서가 어떻게 한 텐서로 통합되고, 왜 그것이 일반상대성에서 중력원이 되는가? 다음 문서에서 $T^{\mu\nu}$ 를 본다.

---

🧩 **Principle** — $S=-\frac14\int F_{\mu\nu}F^{\mu\nu}d^4x-\int J^\mu A_\mu d^4x$ 의 오일러–라그랑주가 원천 방정식 둘($\partial_\mu F^{\mu\nu}=\mu_0J^\nu$), 비앙키는 $F=dA$ 형식에서 공짜. 게이지 불변성 ⟺ 전하 보존.

🔬 **Boundary** — 강한 장 비선형 보정(오일러-하이젠베르크 $F^4$항), 점전하 자기에너지 발산, 중력 결합($\sqrt{-g}$ 확장).

🪜 **Emergence** — 디랙장+$D_\mu$ 추가로 L3 QED, 비가환 일반화로 L3 양-밀스/표준모형, 메트릭 변분으로 L4 GR 에너지-운동량 텐서.

## 📝 연습문제

<details>
<summary><b>[기초] 라그랑지안의 $T-V$ 구조</b></summary>

$\mathcal L_{\text{field}}=\frac{\varepsilon_0}2E^2-\frac1{2\mu_0}B^2$ 에서 어느 항이 "운동에너지"이고 어느 항이 "퍼텐셜에너지"인지, 그리고 에너지 밀도 $u=\frac{\varepsilon_0}2E^2+\frac1{2\mu_0}B^2$ 와 부호가 반대인 이유를 설명하라.

**해설**: $\mathbf E=-\partial_t\mathbf A-\nabla\phi$ 에서 $E^2$ 는 $\dot A$ 의 제곱 → 운동에너지($T$). $\mathbf B=\nabla\times\mathbf A$ 에서 $B^2$ 는 공간 도함수의 제곱 → 퍼텐셜에너지($V$). 라그랑지안은 $T-V$ 라서 부호가 반대($+E^2-B^2$), 해밀토니안(에너지)은 $T+V$ 라서 같은 부호($+E^2+B^2$). 이것은 입자역학 $L=\frac12m\dot x^2-V(x)$, $H=\frac12m\dot x^2+V(x)$ 의 장론판이다. 라그랑지안과 에너지의 부호 차이는 르장드르 변환의 일반적 특징.

</details>

<details>
<summary><b>[심화] 게이지 불변성이 전하 보존을 강제함</b></summary>

원천항 $-\int J^\mu A_\mu d^4x$ 가 게이지 변환 $A_\mu\to A_\mu+\partial_\mu\chi$ 에서 불변이려면 $\partial_\mu J^\mu=0$ 이 필요함을 부분적분으로 보이고, 이것이 뇌터 정리와 어떻게 연결되는지 논하라.

**해설**: $\delta S_{\text{src}}=-\int J^\mu\partial_\mu\chi\,d^4x$. 부분적분: $=-\int[\partial_\mu(J^\mu\chi)-(\partial_\mu J^\mu)\chi]d^4x=-\oint J^\mu\chi\,dS_\mu+\int(\partial_\mu J^\mu)\chi\,d^4x$. 경계에서 $\chi\to0$ 이면 첫 항 소거. 따라서 $\delta S=\int(\partial_\mu J^\mu)\chi\,d^4x$ 이고, *임의의* $\chi$ 에 대해 0이려면 $\partial_\mu J^\mu=0$. 뇌터 연결: 국소 게이지 대칭(국소 $U(1)$)은 전역 $U(1)$ 을 포함하고, 전역 $U(1)$ 의 뇌터 전류가 바로 전기 4-전류 $J^\mu$, 그 보존 $\partial_\mu J^\mu=0$ 이 전하 보존. 즉 게이지 불변성 → 전하 보존은 뇌터 정리의 표현이며, 작용의 대칭이 보존 법칙을 낳는 일반 원리의 전자기 사례다.

</details>

<details>
<summary><b>[논문 비평] $-\frac14F^2$ 의 유일성과 효과적 장론 관점</b></summary>

"전자기 작용은 $-\frac14F^2$ 일 수밖에 없다"는 주장은 얼마나 엄밀한가? 효과적 장론(EFT) 관점에서 이 유일성의 의미와 한계를 비평하라.

**해설**: *유일성의 근거* — 게이지 불변 + 로런츠 불변 + $A$에 2차 + 패리티 보존 + 차원 4(재규격화 가능)를 요구하면 $F_{\mu\nu}F^{\mu\nu}$ 가 유일(차원 4 연산자). $F\tilde F$ 는 전미분(위상수학적). 이 의미에서 유일성은 *엄밀*. *EFT 관점* — 그러나 이것은 "저에너지 유효 이론"으로서의 유일성이다. 더 높은 차원 연산자($(F^2)^2$, 차원 8)는 대칭이 허용하며, 단지 에너지 척도 $\Lambda$ 의 거듭제곱으로 억제될 뿐($\sim F^4/\Lambda^4$). 실제로 양자 보정이 오일러-하이젠베르크 항을 *생성* 한다. *비평* — "$-\frac14F^2$ 가 유일"은 (1) 재규격화 가능 항만 셀 때, (2) 저에너지에서 지배적 항만 볼 때 참이다. EFT의 교훈은 "유일성"이 아니라 "대칭이 항들의 *위계* 를 정한다"는 것 — $-\frac14F^2$ 가 선두에 오고, 비선형 항은 고에너지에서 깨어난다. 따라서 작용의 유일성은 "자연의 최종 진실"이 아니라 "현재 접근 가능한 에너지에서의 지배적 근사"이며, 이 관점이 함정 1의 절대적 주장을 EFT의 위계 사고로 정련한다.

</details>

---
<div align="center">

[◀ 이전](./03-lorentz-transformed-fields.md) · [📚 README](../README.md) · [다음 ▶](./05-stress-energy-tensor.md)

</div>
