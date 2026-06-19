# 4-퍼텐셜과 장텐서

*전기장 3성분 + 자기장 3성분 = 6개의 수가, 단 하나의 반대칭 텐서 $F_{\mu\nu}$ 안에 산다. 그리고 맥스웰 네 방정식은 두 줄로 줄어든다.*

---

## 🎯 핵심 질문

전기와 자기가 하나(→ 01번)라면, 그 "하나"를 *수학적으로 한 객체* 로 어떻게 적는가? $\mathbf E$ 와 $\mathbf B$ 는 각각 3성분 벡터다. 둘을 합치면 6개의 수. 이 6개가 어떻게 한 시공간 객체에 담기며, 관성계를 바꿀 때 *함께* 변환되는가?

이 문서의 질문: **스칼라 퍼텐셜 $\phi$ 와 벡터 퍼텐셜 $\mathbf A$ 를 4-벡터 $A^\mu$ 로 묶고, 그 도함수에서 장텐서 $F_{\mu\nu}$ 를 만들면 — 맥스웰 네 방정식이 정말로 두 개의 공변 방정식으로 압축되는가?** 그리고 그중 하나(비앙키 항등식)는 *방정식이 아니라 정의의 귀결* 인가? 우리는 $A^\mu$ 의 정의에서 출발해 $F_{\mu\nu}$, 맥스웰 방정식, 비앙키 항등식을 한 줄씩 끌어낸다.

## 🌍 어디서 나타나나

- **모든 상대론적 전자기 계산**: 입자물리, 가속기 물리, 천체 플라스마에서 장을 다룰 때 $F_{\mu\nu}$ 가 표준 언어다. 관성계 변환이 텐서 변환으로 자동 처리된다.
- **게이지 이론의 출발점**: $F_{\mu\nu}$ 는 $U(1)$ 게이지장의 장세기(field strength). 이 형식이 그대로 비가환으로 일반화되어 양-밀스 이론, 표준모형의 글루온·약력장이 된다(→ L3).
- **일반상대성의 원천**: 아인슈타인 방정식 우변의 에너지-운동량 텐서 $T^{\mu\nu}$ 는 $F_{\mu\nu}$ 로 만들어진다(→ 05번). 중력이 전자기장을 어떻게 느끼는가가 이 텐서에 들어 있다.
- **수치 상대론·전산 전자기**: 공변 형식은 좌표 독립적이라, 휘어진 시공간이나 임의 좌표계에서 맥스웰 방정식을 풀 때 필수.

## 🔍 직관의 함정

**함정 1: "$F_{\mu\nu}$ 는 단지 표기 편의다."** 아니다. 6성분이 *함께 변환* 된다는 것은 물리적 내용이다. $\mathbf E$ 와 $\mathbf B$ 를 따로 적으면 관성계 변환이 복잡하게 섞이지만, $F_{\mu\nu}$ 로 적으면 단순한 텐서 변환 $F'_{\mu\nu}=\Lambda^\alpha_{\ \mu}\Lambda^\beta_{\ \nu}F_{\alpha\beta}$ 가 된다. 편의가 아니라 — 전자기장이 *시공간의 2-형식* 이라는 기하학적 진실의 표현이다.

**함정 2: "비앙키 항등식도 물리 법칙이다."** 비앙키 항등식($\partial_{[\alpha}F_{\beta\gamma]}=0$, 즉 $\nabla\cdot\mathbf B=0$ 과 패러데이 법칙)은 — $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 라는 *정의에서 자동으로 따라온다*. 도함수의 교환성($\partial_\mu\partial_\nu=\partial_\nu\partial_\mu$)만 있으면 성립. 즉 동역학적 내용이 없는 *항등식* 이다. 진짜 동역학(원천과 장의 관계)은 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 한 줄에만 들어 있다.

**함정 3: "$\phi$ 와 $\mathbf A$ 를 묶으려면 단위를 맞춰야 하는데 임의적이다."** $A^\mu=(\phi/c,\mathbf A)$ 의 $1/c$ 는 임의적 끼워맞춤이 아니다. 4-벡터가 로런츠 변환에서 일관되게 변환되려면 시간 성분과 공간 성분의 차원이 같아야 하고, $\phi$ 와 $c\mathbf A$ 가 같은 차원을 갖는다는 사실이 이를 강제한다. 자연단위($c=1$)에서는 $A^\mu=(\phi,\mathbf A)$ 로 깔끔해진다.

## ⚙️ 제1원리 유도

**규약**: 계량 $\eta_{\mu\nu}=\text{diag}(+1,-1,-1,-1)$, $x^\mu=(ct,\mathbf x)$, $\partial_\mu=\partial/\partial x^\mu=(\frac1c\partial_t,\nabla)$.

**□ 1단계: 4-퍼텐셜의 정의.** 스칼라·벡터 퍼텐셜을 다음으로 묶는다:
$$A^\mu=\left(\frac{\phi}{c},\ \mathbf A\right),\qquad A_\mu=\eta_{\mu\nu}A^\nu=\left(\frac{\phi}{c},\ -\mathbf A\right)$$
이것이 4-벡터로 변환된다는 것은 — 게이지 고정(로런츠 게이지)에서 확인된다(아래).

**□ 2단계: 4-전류 밀도.** 전하밀도와 전류밀도를 묶는다:
$$J^\mu=(c\rho,\ \mathbf J)$$
연속 방정식 $\partial_t\rho+\nabla\cdot\mathbf J=0$ 은 공변 형식으로 $\partial_\mu J^\mu=0$ — 전하 보존이 한 줄로(→ L0 symmetry, Ch2-05).

**□ 3단계: 장텐서의 구성.** 4-퍼텐셜의 반대칭 도함수:
$$F_{\mu\nu}\equiv\partial_\mu A_\nu-\partial_\nu A_\mu$$
정의상 $F_{\mu\nu}=-F_{\nu\mu}$ (반대칭). 4×4 반대칭 텐서는 독립 성분이 6개 — 정확히 $\mathbf E$ 3개 + $\mathbf B$ 3개.

**□ 4단계: 성분 계산 — $\mathbf E$ 가 나온다.** 시간-공간 성분 $F_{0i}$:
$$F_{0i}=\partial_0 A_i-\partial_i A_0=\frac1c\partial_t(-A_i)-\partial_i\left(\frac\phi c\right)=-\frac1c\left(\partial_t A_i+\partial_i\phi\right)=\frac{E_i}{c}$$
여기서 $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ (Ch4-01의 퍼텐셜 정의)를 썼다. 전기장이 $F_{\mu\nu}$ 의 시간-공간 블록에서 *나왔다*.

**□ 5단계: 성분 계산 — $\mathbf B$ 가 나온다.** 공간-공간 성분, 예를 들어:
$$F_{12}=\partial_1 A_2-\partial_2 A_1=\partial_x(-A_y)-\partial_y(-A_x)=-(\partial_x A_y-\partial_y A_x)=-(\nabla\times\mathbf A)_z=-B_z$$
일반적으로 $F_{ij}=-\epsilon_{ijk}B_k$. 자기장이 공간-공간 블록에서 나왔다. 행렬로:
$$F_{\mu\nu}=\begin{pmatrix} 0 & E_x/c & E_y/c & E_z/c \\ -E_x/c & 0 & -B_z & B_y \\ -E_y/c & B_z & 0 & -B_x \\ -E_z/c & -B_y & B_x & 0 \end{pmatrix}$$

**□ 6단계: 맥스웰 동역학 방정식 — $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$.** 위 첨자 텐서 $F^{\mu\nu}=\eta^{\mu\alpha}\eta^{\nu\beta}F_{\alpha\beta}$ (시간-공간 부호 뒤집힘)에 발산을 취하자. $\nu=0$ 성분:
$$\partial_\mu F^{\mu 0}=\partial_i F^{i0}=\frac1c\nabla\cdot\mathbf E=\mu_0 J^0=\mu_0 c\rho$$
$\Rightarrow \nabla\cdot\mathbf E=\mu_0 c^2\rho=\rho/\varepsilon_0$ — **가우스 법칙** $\square$. $\nu=i$ 성분을 풀면:
$$\nabla\times\mathbf B-\frac1{c^2}\partial_t\mathbf E=\mu_0\mathbf J$$
— **앙페르-맥스웰 법칙** $\square$. 두 원천 방정식이 한 줄 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 에서 모두 나온다.

**□ 7단계: 비앙키 항등식 — 나머지 두 방정식.** $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 의 순환 도함수:
$$\partial_\alpha F_{\beta\gamma}+\partial_\beta F_{\gamma\alpha}+\partial_\gamma F_{\alpha\beta}=0$$
좌변을 전개하면 모든 항이 $\partial\partial A$ 형태로 짝지어 상쇄($\partial_\mu\partial_\nu=\partial_\nu\partial_\mu$). **항등식이다 — $A_\mu$ 가 존재하기만 하면 자동 성립.** 성분으로 풀면 $\nabla\cdot\mathbf B=0$ 과 $\nabla\times\mathbf E+\partial_t\mathbf B=0$(패러데이) $\square$. 쌍대텐서로는 $\partial_\mu \tilde F^{\mu\nu}=0$, $\tilde F^{\mu\nu}=\frac12\epsilon^{\mu\nu\alpha\beta}F_{\alpha\beta}$.

**□ 8단계: $A^\mu$ 가 4-벡터임의 확인(로런츠 게이지).** 퍼텐셜로 동역학 방정식을 다시 쓰면 $\partial_\mu F^{\mu\nu}=\partial_\mu(\partial^\mu A^\nu-\partial^\nu A^\mu)=\Box A^\nu-\partial^\nu(\partial_\mu A^\mu)$. 로런츠 게이지 $\partial_\mu A^\mu=0$ 을 택하면:
$$\Box A^\nu=\mu_0 J^\nu,\qquad \Box=\frac1{c^2}\partial_t^2-\nabla^2$$
$\Box$ 와 $J^\nu$ 가 명백히 로런츠 공변이므로 $A^\nu$ 도 4-벡터. 게이지 고정이 4-벡터 구조를 *확인* 해준다(→ Ch4-03). $\square$

**결론**: 맥스웰 네 방정식 = $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ (동역학, 원천 둘) + $\partial_{[\alpha}F_{\beta\gamma]}=0$ (항등식, 구조 둘). 6성분 한 텐서, 두 줄.

## 🧪 실험·관측 증거

- **장의 관성계 변환 측정**: 운동하는 하전입자의 $\mathbf E$, $\mathbf B$ 가 $F_{\mu\nu}$ 변환 규칙대로 섞인다는 것이 가속기 빔 동역학에서 매일 확인됨(→ 03번).
- **공변 형식의 예측력**: 톰슨 산란, 콤프턴 산란 단면적이 $F_{\mu\nu}$ 로 쓴 작용에서 계산되어 실험과 일치 — 형식의 정당성.
- **전하 보존 $\partial_\mu J^\mu=0$**: 모든 입자 반응에서 전하량 보존이 엄밀히 성립. 4-전류의 연속 방정식이 깨진 사례는 없음.
- **게이지 불변성의 관측적 귀결**: 물리량은 $F_{\mu\nu}$(게이지 불변)에만 의존하고 $A^\mu$ 자체에는 의존하지 않음 — 단, 아로노프-봄에서 $\oint A\cdot dl$ 같은 게이지 불변 *적분* 은 관측됨(→ Ch4-05).

## 🔬 경계

- **점전하의 자기에너지 발산**: $F_{\mu\nu}F^{\mu\nu}$ 가 $r\to0$ 에서 발산. 고전 장론의 자기에너지 문제 — 재규격화(→ L3)를 부른다.
- **고전 $U(1)$ 의 비가환 일반화 한계**: $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 의 선형 정의는 가환 게이지군($U(1)$)에서만 성립. 약력·강력에서는 $F_{\mu\nu}^a=\partial_\mu A_\nu^a-\partial_\nu A_\mu^a+g f^{abc}A_\mu^b A_\nu^c$ 의 비선형 항이 추가(→ L3 양-밀스).
- **장의 양자화 부재**: 고전 $F_{\mu\nu}$ 는 광자를 모른다. 양자화하면 $A^\mu$ 가 광자 생성/소멸 연산자가 됨 — 진공 요동, 람 이동 등 고전이 못 보는 효과(→ L3).

## 🧬 횡단 원리

- **게이지 원리(L0 symmetry)**: $F_{\mu\nu}$ 는 게이지 변환 $A_\mu\to A_\mu+\partial_\mu\chi$ 에서 불변($\partial_\mu\partial_\nu\chi-\partial_\nu\partial_\mu\chi=0$). 물리는 게이지 불변량에 산다 — "측정 불가는 물리 아님"(→ Ch4-02).
- **최소작용(L0 variational)**: $F_{\mu\nu}$ 는 작용 $-\frac14\int F_{\mu\nu}F^{\mu\nu}$ 의 핵심 재료. 다음 문서에서 변분이 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 를 낳음을 본다(→ 04번).
- **미분기하의 2-형식**: $F=dA$ (외미분), $dF=0$ (비앙키, $d^2=0$ 의 귀결), $d{\star}F=\star J$ (동역학). 전자기가 코호몰로지의 언어로 — L4·L6에서 반복.

## 🪜 창발

- **L3 양-밀스/표준모형**: $U(1)$ 의 $F_{\mu\nu}$ 가 비가환 $SU(2)\times U(1)\times SU(3)$ 로 일반화. 게이지 보존(W, Z, 글루온)이 같은 텐서 구조에서 나온다.
- **L4 일반상대성**: $F_{\mu\nu}$ 로 만든 $T^{\mu\nu}$ 가 아인슈타인 방정식의 원천(→ 05번). 휜 시공간에서는 $\partial_\mu\to\nabla_\mu$ (공변 미분)로 자동 일반화.
- **L3 QED**: $A^\mu$ 의 양자화 → 광자. $F_{\mu\nu}F^{\mu\nu}$ 가 광자 운동항.

## 📐 예측·반증

- **장 변환 예측**: 한 관성계의 $F_{\mu\nu}$ 를 알면 다른 관성계의 $\mathbf E', \mathbf B'$ 가 텐서 변환으로 *유일하게* 결정. 불일치 시 형식 붕괴(→ 03번에서 수치 검증).
- **불변량 예측**: $F_{\mu\nu}F^{\mu\nu}=2(B^2-E^2/c^2)$ 와 $F_{\mu\nu}\tilde F^{\mu\nu}\propto\mathbf E\cdot\mathbf B$ 가 모든 관성계에서 같은 값(→ 03번). 반증: 어느 관성계에서 다른 값이 나오면 텐서 구조 오류.
- **수치 점검**: 아래에서 $F_{\mu\nu}$ 의 발산이 맥스웰 방정식을 재현하는지, 비앙키가 항등적으로 0인지 확인.

### 실험 2: 장텐서에서 맥스웰 방정식·비앙키 항등식 수치 복원

```python
import numpy as np

c = 1.0  # 자연단위

# 임의의 매끄러운 4-퍼텐셜 A^mu(t,x,y,z) 정의 (테스트 함수)
# A^0 = sin(x)cos(t),  A = (y*z, t*x, cos(y))  형태로 잡고 수치 미분
def A_components(t, x, y, z):
    A0 = np.sin(x)*np.cos(t)
    Ax = y*z
    Ay = t*x
    Az = np.cos(y)
    return np.array([A0, Ax, Ay, Az])   # A^mu (윗첨자)

h = 1e-5
metric = np.diag([1.0,-1.0,-1.0,-1.0])

def partial(mu, f, X):
    dX = np.zeros(4); dX[mu] = h
    return (f(*(X+dX)) - f(*(X-dX)))/(2*h)

X0 = np.array([0.3, 0.7, 0.5, 0.2])  # (t,x,y,z)

# A_nu (아래첨자) = eta_{nu mu} A^mu
def A_lower(*X):
    return metric @ A_components(*X)

# F_{mu nu} = d_mu A_nu - d_nu A_mu
F = np.zeros((4,4))
for mu in range(4):
    for nu in range(4):
        dmu_Anu = partial(mu, A_lower, X0)[nu]
        dnu_Amu = partial(nu, A_lower, X0)[mu]
        F[mu,nu] = dmu_Anu - dnu_Amu

print("F 반대칭성 (||F + F^T||):", np.linalg.norm(F + F.T))  # ~0 이어야

# 비앙키 항등식: d_a F_bc + d_b F_ca + d_c F_ab = 0
def F_field(*X):
    Al = A_lower(*X)
    FF = np.zeros((4,4))
    # 재귀 미분 대신 유한차분으로 F 전체를 X에서 평가하는 함수
    for mu in range(4):
        for nu in range(4):
            FF[mu,nu] = partial(mu, A_lower, np.array(X))[nu] - partial(nu, A_lower, np.array(X))[mu]
    return FF

bianchi_max = 0
for a in range(4):
    for b in range(4):
        for cc in range(4):
            def Fbc(*X): return F_field(*X)[b,cc]
            def Fca(*X): return F_field(*X)[cc,a]
            def Fab(*X): return F_field(*X)[a,b]
            val = partial(a, Fbc, X0) + partial(b, Fca, X0) + partial(cc, Fab, X0)
            bianchi_max = max(bianchi_max, abs(val))
print("비앙키 항등식 최대 위반:", bianchi_max)  # 수치오차 수준(~1e-4)
```

$F_{\mu\nu}$ 가 정확히 반대칭이고, 비앙키 항등식이 (수치 미분 오차 한계 내에서) 항등적으로 0임을 확인한다 — $\nabla\cdot\mathbf B=0$ 과 패러데이 법칙이 퍼텐셜의 *존재만으로* 보장됨을 수치로 본다.

## 🤔 다음 질문

$F_{\mu\nu}$ 가 텐서라면 — 관성계를 바꿀 때 정확히 어떻게 변환되는가? 한 계의 순수 전기장이 다른 계에서 어떻게 자기장과 섞이는가? 운동하는 전하의 전기장은 왜 "팬케이크"처럼 납작해지는가? 그리고 어떤 조합($\mathbf E\cdot\mathbf B$, $E^2-c^2B^2$)이 모든 관성계에서 *불변* 인가? 다음 문서에서 로런츠 변환된 장을 본다.

---

🧩 **Principle** — $A^\mu=(\phi/c,\mathbf A)$, $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 에서 맥스웰 네 방정식이 두 줄로: 동역학 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ + 항등식 $\partial_{[\alpha}F_{\beta\gamma]}=0$. 6성분이 한 텐서.

🔬 **Boundary** — 점전하 자기에너지 발산, $U(1)$ 선형 정의의 비가환 일반화 필요(→ 양-밀스), 고전 $F_{\mu\nu}$ 가 광자를 모름(→ 양자화).

🪜 **Emergence** — $U(1)$ $F_{\mu\nu}$ 가 L3 표준모형의 비가환 게이지장으로, $T^{\mu\nu}$ 로 L4 일반상대성 중력원으로, $A^\mu$ 양자화로 L3 QED 광자로.

## 📝 연습문제

<details>
<summary><b>[기초] $F_{\mu\nu}$ 행렬에서 성분 읽기</b></summary>

본문의 $F_{\mu\nu}$ 행렬에서 $F_{02}$, $F_{13}$, $F_{31}$ 성분을 $\mathbf E$, $\mathbf B$ 로 적고, 각각 어느 장에 대응하는지 밝혀라.

**해설**: $F_{02}=E_y/c$ (전기장 $y$ 성분, 시간-공간 블록). $F_{13}=B_y$ ($F_{ij}=-\epsilon_{ijk}B_k$ 에서 $i=1,j=3$ → $-\epsilon_{13k}B_k=-\epsilon_{132}B_2=-(-1)B_y=B_y$, 자기장 $y$ 성분). $F_{31}=-B_y$ (반대칭 $F_{31}=-F_{13}$). 핵심: 시간-공간 성분($F_{0i}$)은 항상 전기장, 공간-공간 성분($F_{ij}$)은 자기장. 반대칭성 덕분에 독립 성분은 6개뿐이다.

</details>

<details>
<summary><b>[심화] 비앙키가 항등식인 이유를 손으로</b></summary>

$F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ 를 $\partial_\alpha F_{\beta\gamma}+\partial_\beta F_{\gamma\alpha}+\partial_\gamma F_{\alpha\beta}$ 에 직접 대입해 0이 됨을 보이고, 이것이 왜 "동역학적 내용이 없다"는 뜻인지 논하라.

**해설**: 대입하면 6개 항: $\partial_\alpha\partial_\beta A_\gamma-\partial_\alpha\partial_\gamma A_\beta+\partial_\beta\partial_\gamma A_\alpha-\partial_\beta\partial_\alpha A_\gamma+\partial_\gamma\partial_\alpha A_\beta-\partial_\gamma\partial_\beta A_\alpha$. 도함수 교환성 $\partial_\mu\partial_\nu=\partial_\nu\partial_\mu$ 로 짝지으면: $(\partial_\alpha\partial_\beta-\partial_\beta\partial_\alpha)A_\gamma + \dots = 0$. 모든 쌍이 상쇄. 의미: 이 방정식은 $A_\mu$ 가 *존재하기만 하면* 무조건 성립하므로, 장 분포에 어떤 제약도 가하지 않는다. 따라서 $\nabla\cdot\mathbf B=0$ 과 패러데이 법칙은 "동역학 법칙"이 아니라 "$\mathbf E, \mathbf B$ 가 퍼텐셜에서 나온다는 사실의 자동 귀결". 진짜 동역학(원천이 장을 결정)은 $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ 에만 있다.

</details>

<details>
<summary><b>[논문 비평] 미분형식 vs 텐서 성분 표기의 교육적 가치</b></summary>

현대 문헌은 전자기를 $F=dA$, $dF=0$, $d{\star}F=\star J$ 의 미분형식으로 적는다. 성분 표기 $F_{\mu\nu}$ 와 비교해 각각의 장단점을 비평하라.

**해설**: *미분형식의 강점* — (1) $dF=0$ 이 $d^2=0$ 의 즉각적 귀결로 비앙키의 "항등식성"이 한눈에 보인다. (2) 좌표·계량 독립적이라 일반상대성으로 확장이 매끄럽다. (3) 위상수학적 양(자기홀극의 천 수, 아로노프-봄 위상)이 코호몰로지로 자연스럽게 표현된다. *성분 표기의 강점* — (1) 실제 수치 계산과 직접 연결된다($F_{\mu\nu}$ 행렬을 컴퓨터에 넣을 수 있다). (2) $\mathbf E, \mathbf B$ 와의 대응이 명시적이라 물리적 직관과 연결. (3) 입문자가 인덱스 조작으로 실력을 쌓기 쉽다. *비평* — 미분형식은 구조적 통찰(왜 비앙키가 자동인가, 왜 게이지 불변인가)에 우월하나, 추상도가 높아 초학습자에게 진입 장벽이 된다. 최적 교육 경로는 "성분으로 손을 더럽힌 뒤 형식으로 구조를 본다". 둘은 경쟁이 아니라 보완이며, 한쪽만으로는 전자기의 기하학적 본질(형식)과 계산적 실재(성분) 중 하나를 놓친다.

</details>

---
<div align="center">

[◀ 이전](./01-electric-magnetic-one.md) · [📚 README](../README.md) · [다음 ▶](./03-lorentz-transformed-fields.md)

</div>
