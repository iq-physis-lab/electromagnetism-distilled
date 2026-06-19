# 정전기·정자기 경계값 — 라플라스 완화법

*"경계 전위만 알면 내부가 정해진다" 고 **말하는 것** 과, 빈 격자를 이웃의 평균으로 반복해 깎아 — 분리변수 해석해와 소수점 몇 자리까지 — 그 유일한 조화함수로 수렴시키는 것은 다르다.*

---

## 🎯 핵심 질문

정전기에서 $\nabla\times\mathbf E=0$ 은 $\mathbf E=-\nabla\phi$ 를 허락하고(→ [Ch1-04](../ch1-field-ontology/04-potential-conservative.md)), 가우스 법칙은 $\nabla^2\phi = -\rho/\varepsilon_0$(푸아송), 전하 없는 영역에선 $\nabla^2\phi=0$(라플라스)를 준다. 경계에서 $\phi$ 가 주어지면(디리클레 문제) **내부의 $\phi$ 는 유일하게 결정된다.** 하지만 대부분의 기하에선 닫힌 해가 없다.

**경계만 고정한 채, 컴퓨터에게 내부를 어떻게 풀게 할 것인가?**

핵심 관찰은 라플라스 방정식의 **평균값 성질**이다 — 조화함수의 한 점 값은 그 주위 값들의 평균이다. 이것을 격자에서 *강제*하면, 무작위 초기값에서 시작해 반복 평균으로 깎아도 결국 유일한 조화 해로 **완화(relaxation)** 된다. 이 문서는 다음을 유도하고 측정한다.

- **5점 스텐실**: $\nabla^2\phi=0$ 의 중심차분 → 각 점 = 네 이웃의 평균.
- **자코비 vs 가우스–자이델 vs SOR**: 같은 평균을 *언제* 쓰느냐(이전 vs 갱신 직후)가 수렴 속도를 가른다.
- **분리변수 해와의 대조**: 직사각형·원통 경계에서 해석해(푸리에/르장드르)와 완화 결과를 정량 비교.

---

## 🌍 어디서 나타나나

라플라스·푸아송 경계값 문제는 정전기를 넘어 물리 전반의 *문법*이다.

- **정전기 설계**: 축전기 사이 전위, 진공관·이온렌즈·질량분석기의 전극 형상 최적화. 등전위선이 곧 입자 궤도를 결정.
- **정자기**: 전류 없는 영역의 자기 스칼라 퍼텐셜 $\nabla^2\psi_m=0$, 자기 차폐(뮤메탈) 설계.
- **열·확산·유체**: 정상상태 열전도 $\nabla^2 T=0$, 비압축 비점성 흐름의 속도 퍼텐셜, 지하수 흐름 — 같은 방정식, 같은 완화법.
- **이미지 처리·머신러닝**: 인페인팅(빈 영역 채우기)은 라플라스 완화, 그래프 라플라시안은 GNN 의 핵심.
- **수치해석의 모태**: 완화법(Gauss 1823, Southwell 1940s)은 반복 선형풀이(자코비/GS/SOR/멀티그리드/켤레기울기)의 출발점이다.

공통 구조: **경계가 내부를 지배하고, 내부는 가장 매끄러운(에너지 최소) 함수로 채워진다.**

---

## 🔍 직관의 함정

**함정 1 — "내부에 정보가 더 필요하다."** 아니다. 전하 없는 영역에선 경계 $\phi$ 만으로 내부가 *완전히* 결정된다(디리클레 유일성). 내부엔 새 정보가 없다 — 라플라스 방정식이 "가장 매끄러운 보간" 을 강제하기 때문.

**함정 2 — "완화법은 시간 진화다."** 반복 인덱스는 *물리적 시간이 아니다*. 라플라스 문제엔 시간이 없다(정상상태). 반복은 단지 선형방정식 $A\phi=b$ 를 푸는 *반복 알고리즘*일 뿐. (다만 자코비 반복은 열방정식의 시간이산화와 수학적으로 닮았다 — 우연이 아니다.)

**함정 3 — "조화함수는 내부에 극값을 가질 수 있다."** 최대값 원리가 금지한다. $\nabla^2\phi=0$ 이면 $\phi$ 의 최대·최소는 *반드시 경계*에서 일어난다. 평균값 성질의 직접 결과 — 내부 점이 이웃 평균이라 이웃보다 클 수 없다. (전위는 빈 공간에 "봉우리" 를 만들지 않는다 → 언쇼 정리, 정전 가둠 불가.)

**함정 4 — "자코비나 가우스–자이델이나 거기서 거기."** 수렴 속도가 다르다. $N\times N$ 격자에서 자코비·GS 의 반복 수는 $O(N^2)$, SOR(최적 완화계수)는 $O(N)$, 멀티그리드는 $O(1)$ 에 가깝다. 큰 격자에선 천 배 차이.

---

## ⚙️ 제1원리 유도

**□ 1단계 — 라플라스 방정식의 출발.**

정전기 $\nabla\times\mathbf E=0 \Rightarrow \mathbf E=-\nabla\phi$. 가우스 $\nabla\cdot\mathbf E=\rho/\varepsilon_0$ 에 대입:

$$\nabla^2\phi = -\rho/\varepsilon_0\quad(\text{푸아송}),\qquad \rho=0:\ \nabla^2\phi=0\quad(\text{라플라스}).$$

**□ 2단계 — 평균값 성질을 유도한다.**

조화함수 $\phi$ 의 한 점 $\mathbf r_0$ 주위 반지름 $a$ 구면(2D 에선 원)에서의 평균을 본다. 발산정리와 $\nabla^2\phi=0$ 로

$$\frac{d}{da}\langle\phi\rangle_{\text{구면}} = \frac1{4\pi a^2}\oint \nabla\phi\cdot d\mathbf A = \frac1{4\pi a^2}\int_V\nabla^2\phi\,dV = 0.$$

즉 구면 평균은 $a$ 에 무관하고, $a\to0$ 극한이 곧 중심값이므로

$$\boxed{\phi(\mathbf r_0) = \langle\phi\rangle_{\text{주위}}}\quad(\text{평균값 성질}).$$

이것이 완화법의 *물리적* 정당화다 — 각 점은 이웃의 평균이어야 한다. $\square$

**□ 3단계 — 5점 스텐실: 평균을 이산화한다.**

2D 격자 $\phi_{i,j}$ 에서 $\partial_x^2\phi \approx (\phi_{i+1,j}-2\phi_{i,j}+\phi_{i-1,j})/h^2$, 마찬가지로 $y$ 방향. $\nabla^2\phi=0$ 에 넣으면

$$\phi_{i+1,j}+\phi_{i-1,j}+\phi_{i,j+1}+\phi_{i,j-1}-4\phi_{i,j}=0,$$

$$\boxed{\phi_{i,j}=\tfrac14\big(\phi_{i+1,j}+\phi_{i-1,j}+\phi_{i,j+1}+\phi_{i,j-1}\big)}\quad(\text{이산 평균값 성질}).$$

전하가 있으면 푸아송: $\phi_{i,j}=\tfrac14(\text{이웃 합}) + \tfrac{h^2}{4\varepsilon_0}\rho_{i,j}$. $\square$

**□ 4단계 — 자코비 반복.**

위 식은 미지수 $\phi_{i,j}$ 가 양변에 얽힌 거대 선형계 $A\phi=b$ 다. 가장 단순한 풀이: 우변에 *이전* 반복값을 넣어 새 값을 얻는다.

$$\phi^{(k+1)}_{i,j}=\tfrac14\big(\phi^{(k)}_{i+1,j}+\phi^{(k)}_{i-1,j}+\phi^{(k)}_{i,j+1}+\phi^{(k)}_{i,j-1}\big),$$

경계점은 고정. 무작위/0 초기값에서 시작해도 평균값 성질이 만족될 때까지 깎여나간다. 수렴은 보장되지만 느리다. $\square$

**□ 5단계 — 가우스–자이델: 갱신을 즉시 재사용.**

격자를 좌→우, 아래→위로 훑으며 *이미 갱신된* 이웃값을 곧바로 쓴다:

$$\phi_{i,j}\leftarrow\tfrac14\big(\phi_{i+1,j}+\underbrace{\phi_{i-1,j}}_{\text{이미 갱신}}+\phi_{i,j+1}+\underbrace{\phi_{i,j-1}}_{\text{이미 갱신}}\big).$$

추가 배열이 필요 없고(in-place) 수렴이 대략 2배 빠르다.

**□ 6단계 — 수렴률과 SOR.**

자코비 반복행렬의 스펙트럼 반지름은 (변 $N$ 인 정사각 격자에서)

$$\rho_{\text{Jacobi}} = \cos(\pi/N) \approx 1 - \frac{\pi^2}{2N^2}.$$

1 에 가까울수록 느리다 — 오차가 반복당 $\rho$ 배만 준다. GS 는 $\rho_J^2$. **초과완화(SOR)** 는 갱신을 한 발 더 밀어준다:

$$\phi^{\text{new}}_{i,j}=(1-\omega)\phi^{\text{old}}_{i,j}+\omega\cdot\tfrac14(\text{이웃 합}),\quad 1<\omega<2.$$

최적 $\omega_{\text{opt}}=2/(1+\sin(\pi/N))$ 에서 스펙트럼 반지름이 $\approx 1-2\pi/N$ 로 떨어져 반복 수가 $O(N^2)\to O(N)$ 으로 가속된다. $\square$

**□ 7단계 — 유일성: 왜 어디서 시작해도 같은 답인가.**

두 해 $\phi_1,\phi_2$ 가 같은 경계조건을 만족하면 $u=\phi_1-\phi_2$ 는 $\nabla^2u=0$, 경계에서 $u=0$. 그린 항등식 $\int_V|\nabla u|^2 dV = \oint u\,\partial_n u\,dA - \int u\nabla^2u\,dV = 0$ 이므로 $\nabla u=0$, 경계값 0 과 합쳐 $u\equiv0$. **디리클레 해는 유일** — 완화의 수렴점이 *그* 해임을 보장한다. $\square$

---

## 🧪 실험·관측 증거

### 실험 5: 직사각형 상자의 가우스–자이델 완화

위·아래·옆 전위를 고정하고 내부를 완화한다. (고전 문제: 세 변 $\phi=0$, 위 변 $\phi=V_0$.)

```python
import numpy as np
import matplotlib.pyplot as plt

def relax_gauss_seidel(N=64, V_top=1.0, tol=1e-6, max_iter=20000):
    phi = np.zeros((N, N))
    phi[-1, :] = V_top            # 위 경계 = V0, 나머지 0
    for it in range(max_iter):
        err = 0.0
        for i in range(1, N-1):
            for j in range(1, N-1):
                new = 0.25 * (phi[i+1,j] + phi[i-1,j] + phi[i,j+1] + phi[i,j-1])
                err = max(err, abs(new - phi[i,j]))
                phi[i,j] = new      # in-place: 가우스-자이델
        if err < tol:
            break
    return phi, it

phi, iters = relax_gauss_seidel()
print(f"수렴까지 {iters} 반복")

fig, ax = plt.subplots(1, 2, figsize=(11, 4.5))
cs = ax[0].contour(phi, levels=15, cmap='viridis')
ax[0].clabel(cs, inline=True, fontsize=7)
ax[0].set_title('등전위선  ∇²φ=0'); ax[0].set_aspect('equal')
# 전기장 E = -∇φ
Ey, Ex = np.gradient(-phi)
ax[1].streamplot(np.arange(64), np.arange(64), Ex, Ey, density=1.2, color='crimson')
ax[1].set_title('전기장 E = −∇φ'); ax[1].set_aspect('equal')
plt.tight_layout(); plt.show()
```

등전위선은 위 경계에서 아래로 부드럽게 휘고, $\mathbf E$ 는 등전위선에 수직으로 흐른다.

### 실험 6: 분리변수 해석해와의 대조

위 직사각형 문제는 푸리에 급수 해석해가 있다. 변 길이 $L$, 위 경계 $\phi=V_0$, 나머지 0:

$$\phi(x,y)=\sum_{n\,\text{odd}}\frac{4V_0}{n\pi}\frac{\sinh(n\pi y/L)}{\sinh(n\pi)}\sin\frac{n\pi x}{L}.$$

완화 결과와 점별로 비교한다.

```python
import numpy as np

def analytic(N=64, V0=1.0, terms=200):
    x = np.linspace(0, 1, N); y = np.linspace(0, 1, N)
    X, Y = np.meshgrid(x, y)
    phi = np.zeros((N, N))
    for n in range(1, terms, 2):           # 홀수항만
        phi += (4*V0/(n*np.pi)) * np.sinh(n*np.pi*Y)/np.sinh(n*np.pi) \
                                 * np.sin(n*np.pi*X)
    return phi

phi_num, _ = relax_gauss_seidel(N=64, tol=1e-8)
phi_exact  = analytic(N=64)
# 내부에서 최대 절대오차
err = np.max(np.abs(phi_num[1:-1,1:-1] - phi_exact[1:-1,1:-1]))
print(f"완화 vs 분리변수 최대오차 = {err:.2e}  (격자 h=1/63 의 O(h²) 수준)")
# → 약 1e-3~1e-4, 격자를 촘촘히 하면 h² 로 감소
```

오차는 격자 간격의 $O(h^2)$ 로 줄어 — 5점 스텐실이 2차 정확도임을 확인한다.

### 실험 7: 자코비 vs GS vs SOR 수렴 비교

세 방법의 수렴 속도를 같은 문제에서 잰다.

```python
import numpy as np
import matplotlib.pyplot as plt

def relax(method, N=50, omega=None, tol=1e-7, max_iter=30000):
    phi = np.zeros((N, N)); phi[-1,:] = 1.0
    if omega is None:
        omega = 2 / (1 + np.sin(np.pi/N))   # SOR 최적값
    hist = []
    for it in range(max_iter):
        old = phi.copy()
        if method == 'jacobi':
            phi[1:-1,1:-1] = 0.25*(old[2:,1:-1]+old[:-2,1:-1]
                                   +old[1:-1,2:]+old[1:-1,:-2])
        else:  # gauss-seidel / SOR (in-place 스윕)
            for i in range(1, N-1):
                for j in range(1, N-1):
                    g = 0.25*(phi[i+1,j]+phi[i-1,j]+phi[i,j+1]+phi[i,j-1])
                    w = omega if method == 'sor' else 1.0
                    phi[i,j] = (1-w)*phi[i,j] + w*g
        err = np.max(np.abs(phi - old))
        hist.append(err)
        if err < tol: break
    return hist

plt.figure(figsize=(8,4))
for m, lbl in [('jacobi','Jacobi'), ('gauss-seidel','Gauss–Seidel'), ('sor','SOR(opt)')]:
    h = relax(m)
    plt.semilogy(h, label=f'{lbl} ({len(h)} iters)')
plt.xlabel('반복'); plt.ylabel('최대 갱신량')
plt.title('수렴 속도: Jacobi < GS < SOR')
plt.legend(); plt.grid(alpha=0.3); plt.tight_layout(); plt.show()
# → SOR 이 Jacobi 보다 한 자릿수 이상 적은 반복으로 수렴
```

### 실험 8: 푸아송 — 점전하가 있는 상자

$\nabla^2\phi=-\rho/\varepsilon_0$ 를 완화로 푼다(중심에 전하 덩어리).

```python
import numpy as np
import matplotlib.pyplot as plt

def poisson_relax(N=80, tol=1e-7, max_iter=30000):
    phi = np.zeros((N, N))           # 경계 φ=0 (접지 상자)
    rho = np.zeros((N, N))
    rho[N//2, N//2] = 100.0          # 중심 점전하 (h²/ε0 흡수)
    for it in range(max_iter):
        old = phi.copy()
        phi[1:-1,1:-1] = 0.25*(old[2:,1:-1]+old[:-2,1:-1]
                               +old[1:-1,2:]+old[1:-1,:-2]
                               + rho[1:-1,1:-1])
        if np.max(np.abs(phi-old)) < tol: break
    return phi, it

phi, it = poisson_relax()
print(f"{it} 반복 수렴")
plt.figure(figsize=(5.5,4.5))
cs = plt.contour(phi, levels=20, cmap='inferno')
plt.title('점전하 주위 등전위선 (접지 상자)'); plt.gca().set_aspect('equal')
plt.colorbar(cs); plt.tight_layout(); plt.show()
# → 전하 근처 동심원 등전위선, 멀어질수록 상자 경계의 0 으로
```

**실측 증거**: 등전위 측정(전해조 모델, 저항지 모델)은 19~20세기 전극 설계의 표준이었고, 측정 등전위선이 완화법·분리변수 해와 일치함이 반복 확인되었다. 오늘날 FEM/유한차분 정전기 솔버는 가속기·반도체 소자 설계 측정값과 정량 일치한다.

---

## 🔬 경계

- **이산화 오차**: 5점 스텐실은 $O(h^2)$. 뾰족한 모서리·점전하 특이점 근처에선 정확도가 떨어진다(특이점에서 $\phi$ 가 비매끄러움). 적응 격자/특이점 추출이 필요.
- **느린 수렴 = 스케일 문제**: 단순 완화는 *낮은 공간 주파수* 오차를 못 깎는다(부드러운 오차가 천천히 빠짐). **멀티그리드**가 격자 계층으로 이를 해결 — $O(N)$.
- **언쇼 정리 — 물리의 경계**: $\nabla^2\phi=0$ 의 최대값 원리는 정전기장만으로 하전입자를 안정 가둘 수 없음을 함의한다(폴 트랩은 시변 장으로 우회). 정전기 자체의 한계.
- **정전기 근사의 경계**: 라플라스/푸아송은 시간변화를 버린 근사다. 진동수가 올라가면 지연(retardation)이 중요해지고 파동방정식·복사로 넘어간다(→ [03-radiation-pattern](./03-radiation-pattern.md)). 그리고 점전하 자기에너지 발산처럼 고전 전자기 자체가 깨지는 곳(→ README 🟡)은 어떤 솔버로도 못 푼다.

---

## 🧬 횡단 원리

- **최소작용 = 에너지 최소**: 라플라스 해는 정전 에너지 $U=\tfrac{\varepsilon_0}2\int|\nabla\phi|^2dV$ 를 경계조건 하에서 *최소화*한다(디리클레 원리). 완화법은 이 에너지를 단조 감소시키는 경사하강 — 변분원리의 수치적 구현(→ L0 variational, → [Ch1-04](../ch1-field-ontology/04-potential-conservative.md)).
- **평균값 = 정보의 부재**: 내부에 새 정보가 없다는 것이 "가장 매끄러운 보간". 정보이론적으로 최대 엔트로피 보간과 통한다(→ L0 measurement).
- **타원형 vs 쌍곡형**: 라플라스(타원형, 시간 없음)와 파동방정식(쌍곡형, [01-fdtd](./01-fdtd.md))은 PDE 분류의 양 끝 — 같은 $\nabla^2$ 가 어떻게 결합되느냐로 갈린다.
- **그린 함수**: 점전하 해 $1/4\pi\varepsilon_0 r$ 가 푸아송의 그린 함수. 완화법은 이 그린 함수를 *반복적으로* 합성하는 것과 동치.

---

## 🪜 창발

- **유한요소·경계요소법**: 복잡 기하에서 완화법을 넘어 변분 약형(weak form)으로 — 가속기 자석, 반도체 TCAD 의 핵심.
- **푸아송–볼츠만**: 전해질 속 정전기는 비선형 푸아송 $\nabla^2\phi=-\rho_{\text{free}}/\varepsilon - \sum z_i e\,n_i e^{-z_ie\phi/kT}$ — 생체분자·콜로이드(→ 화학·생물물리).
- **격자 게이지 정전기**: $U(1)$ 격자 게이지 이론에서 가우스 법칙은 *구속조건*으로 나타나며, 그 해법은 정전기 완화와 같은 정신(→ L3 standard-model, → [Ch4-04](../ch4-gauge-potential/04-gauge-principle.md)).
- **중력 푸아송 → 아인슈타인**: 뉴턴 중력 $\nabla^2\Phi=4\pi G\rho$ 도 같은 타원형 방정식; 일반상대성에서 초기값(constraint) 방정식이 타원형으로 남는다(→ L4 general-relativity).

---

## 📐 예측·반증

- **반증 가능 예측 1**: 격자 간격을 절반으로 줄이면 분리변수 해와의 최대오차가 약 $1/4$(2차 정확도). 실험 6 의 수렴 차수가 2 가 아니면 스텐실 오류.
- **반증 가능 예측 2**: 라플라스 해의 최대·최소는 *경계*에서만 일어난다(최대값 원리). 내부에 극값이 나타나면 버그 또는 숨은 전하원.
- **반증 가능 예측 3**: SOR 최적 $\omega_{\text{opt}}=2/(1+\sin(\pi/N))$ 에서 반복 수가 최소; $\omega$ 를 그 양옆으로 바꾸면 반복 수가 증가하는 V 자 곡선. 최소가 다른 곳이면 이론 오류.
- **반증 가능 예측 4**: 전하 없는 빈 영역에 둘러싸인 도체는 내부 전위가 경계값과 같음(패러데이 새장). 내부에 비균일 $\phi$ 가 나오면 비물리.

---

## 🤔 다음 질문

정적인 문제를 풀었다 — 시간이 멈춘 전위. 하지만 전하가 *진동*하면? 그때는 정전기 근사가 무너지고, 가속하는 전하가 빛을 낸다(→ [Ch3-05](../ch3-light-inevitable/05-radiation.md) 의 라모). 진동 쌍극자의 원거리장은 $\sin\theta/r$ 의 도넛 패턴을 그리고, 여러 안테나를 배열하면 간섭으로 빔을 빚는다. 다음 문서(→ [03-radiation-pattern](./03-radiation-pattern.md))에서 복사 패턴을 극좌표로 그리고 라모 총전력을 수치로 확인한다.

---

🧩 **Principle** — 라플라스 방정식의 평균값 성질("각 점은 이웃의 평균")을 5점 스텐실로 강제하면, 무작위 초기값에서 시작해도 경계가 고정한 유일한 조화 해로 *완화*된다; 자코비→GS→SOR 로 수렴이 가속된다.

🔬 **Boundary** — 단순 완화는 부드러운 오차를 못 깎아 느리고(→멀티그리드), $O(h^2)$ 이산화는 특이점에서 정확도를 잃으며, 최대값 원리(언쇼 정리)는 정전기만으로 입자를 가둘 수 없게 한다; 정전기 근사 자체가 진동·지연 앞에서 깨진다.

🪜 **Emergence** — 같은 타원형 풀이가 FEM/BEM, 푸아송–볼츠만(생체물리), 격자 게이지의 가우스 구속(→ L3), 일반상대성의 초기값 방정식(→ L4)으로 올라간다; 완화는 정전 에너지 최소화(변분원리)의 수치적 얼굴이다.

---

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 평균값 성질과 한 칸 완화</b></summary>

<br/>

**문제**: $3\times3$ 격자에서 네 모서리·변 8점이 경계로 고정($\phi$: 위 변 100, 나머지 0), 중심 한 점만 미지수다. (a) 가우스–자이델 한 스텝 후 중심값은? (b) 이것이 정확한 해인가?

**풀이**:
(a) 중심점의 네 이웃은 (위) 100, (아래) 0, (좌) 0, (우) 0 — 단, 변의 중간점들이다. 이 좌표계에서 중심의 네 이웃이 위변=100, 나머지 3 변=0 이면 $\phi_{\text{center}}=\tfrac14(100+0+0+0)=25$.

(b) 미지수가 하나뿐이므로 이산 라플라스 방정식 $\phi_c=\tfrac14(\text{이웃 합})$ 이 정확히 만족 → **한 스텝에 정확한 격자 해**. (격자가 커지면 이웃이 또 미지수라 반복이 필요해진다.) 연속 해석해(대칭으로 중심은 100/4=25 가 평균값 성질로 예상되며, 무한급수의 중심값도 25 로 수렴.)

</details>

<details>
<summary><b>🟡 심화 — SOR 최적 완화계수의 효과</b></summary>

<br/>

**문제**: $N=100$ 정사각 격자에서 (a) 자코비 스펙트럼 반지름 $\rho_J=\cos(\pi/N)$ 를 계산하고, 오차를 $10^{-6}$ 으로 줄이는 데 필요한 대략적 반복 수를 추정하라. (b) SOR 최적 $\omega_{\text{opt}}$ 와 그 스펙트럼 반지름, 반복 수를 비교하라.

**풀이**:
(a) $\rho_J=\cos(\pi/100)\approx 1-\tfrac12(\pi/100)^2\approx 0.99951$. 오차가 반복당 $\rho_J$ 배 → $\rho_J^k=10^{-6}$, $k=\dfrac{-6\ln10}{\ln\rho_J}\approx\dfrac{-13.8}{-4.93\times10^{-4}}\approx 2.8\times10^4$ 반복. GS 는 $\rho_J^2$ 이라 절반 $\approx1.4\times10^4$.

(b) $\omega_{\text{opt}}=\dfrac{2}{1+\sin(\pi/100)}\approx\dfrac{2}{1+0.0314}\approx 1.939$. SOR 스펙트럼 반지름 $\rho_{\text{SOR}}=\omega_{\text{opt}}-1\approx 0.939$. 반복 수 $k=\dfrac{-13.8}{\ln 0.939}\approx\dfrac{-13.8}{-0.063}\approx 219$. → 자코비 대비 **약 130배 빠르다**($O(N^2)\to O(N)$). 이것이 실험 7 의 격차의 정량적 근거다.

</details>

<details>
<summary><b>🔴 논문 비평 — 멀티그리드는 왜 O(N) 인가</b></summary>

<br/>

**문제**: Brandt(1977)의 멀티그리드(MG)는 라플라스/푸아송을 **$O(N)$**(미지수 수에 선형)에 푼다고 주장한다. (a) 단순 완화(GS/SOR)가 느린 근본 이유를 오차의 공간 주파수 관점에서 설명하라. (b) MG 의 두 핵심 연산(restriction, prolongation)과 V-cycle 이 이를 어떻게 극복하는가? (c) MG 의 $O(N)$ 주장이 깨지는 실무 상황을 논하라.

**풀이 요지**:
(a) GS/SOR 는 *고주파*(격자 규모) 오차는 몇 스윕에 효과적으로 죽이지만(스무더), *저주파*(영역 전체 규모) 오차는 거의 못 줄인다 — 정보가 한 스윕에 한 칸씩만 전파하므로 영역 끝까지 가는 데 $O(N)$ 스윕, 전체 $O(N^2)$. 이것이 자코비 스펙트럼 반지름이 $1-O(1/N^2)$ 인 이유.

(b) **Restriction**: 미세 격자 잔차를 거친 격자로 옮기면, 미세 격자의 저주파 오차가 거친 격자에선 *고주파*로 보여 스무더가 효과적으로 깎는다. **Prolongation**: 거친 격자 보정을 미세 격자로 보간해 더한다. **V-cycle**: 미세→거친(스무딩+restriction)→가장 거친(직접 풀이)→미세(prolongation+스무딩). 모든 주파수 오차가 *자기 격자 규모*에서 빠르게 죽으므로 전체 비용이 격자 계층 합 $\sum N/4^\ell = O(N)$.

(c) $O(N)$ 이 깨지는 곳: (i) **이방성/비균질 계수**(예: 강한 유전율 대비) — 표준 보간/restriction 이 정합 안 돼 수렴률 악화, 연산자 의존(operator-dependent) MG·대수적 MG(AMG)가 필요. (ii) **점프 계수·복잡 기하** — 거친 격자가 미세 특징을 못 담음. (iii) **비대칭/비타원형 문제**(이류 지배) — 스무더가 발산할 수 있음. (iv) 병렬 환경에서 거친 격자의 통신 오버헤드가 $O(N)$ 상수를 키움. 비판점: Brandt 의 $O(N)$ 은 *타원형·균질·정칙* 문제의 이상화이며, 실무 견고성은 AMG·평활화 분석(LFA)으로 사후 보정된다. 그럼에도 적합한 문제에서 MG 가 단순 완화 대비 수백~수천 배 빠름은 견고하게 재현된다.

</details>

---
<div align="center">

[◀ 이전](./01-fdtd.md) · [📚 README](../README.md) · [다음 ▶](./03-radiation-pattern.md)

</div>
