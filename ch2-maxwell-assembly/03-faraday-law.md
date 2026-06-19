# 🔄 패러데이 법칙

*"자속이 변하면 기전력이 생긴다" 고 외우는 것과 — 운동기전력과 변환기전력이 *왜* 하나의 법칙으로 묶이고, 렌츠의 부호가 *왜* 에너지 보존의 요구인지 유도하는 것은 다르다.*

## 🎯 핵심 질문

패러데이 법칙의 미분형은

$$\nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}$$

이다. 변하는 자기장이 회전하는 전기장을 만든다 — 그리고 그 전기장은 정전기와 달리 *보존장이 아니다*($\oint\mathbf E\cdot d\boldsymbol\ell\ne0$). 적분형은 자속 $\Phi_B=\int\mathbf B\cdot d\mathbf A$ 에 대해 $\mathcal E=-d\Phi_B/dt$ 이다.

이 문서의 질문은 셋이다. (1) **운동기전력**(도선이 자기장 속을 움직여 로런츠 힘으로 생기는 기전력)과 **변환기전력**(고정 도선 속에서 자기장이 변해 생기는 기전력)은 같은 법칙인가, 우연히 같은 공식을 따르는 다른 현상인가? (2) 음의 부호(렌츠 법칙)는 *어디서* 오는가 — 에너지 보존이 그것을 강제하는가? (3) 패러데이 법칙은 앙페르–맥스웰의 변위전류와 어떻게 짝지어 빛의 되먹임을 완성하는가?

## 🌍 어디서 나타나나

- **발전기·변압기**: 회전 코일(운동기전력)과 변하는 자속(변환기전력)으로 전기를 만들고 변환한다. 현대 전력망의 토대.
- **인덕터·유도가열**: 변하는 전류가 만드는 변하는 $\mathbf B$ 가 역기전력을 유도한다.
- **전자기 제동(eddy current brake)**: 변하는 자속이 도체에 와전류를 유도하고, 렌츠 법칙에 의해 운동을 방해한다.
- **모든 전자기파**: 변하는 $\mathbf B$ 가 $\mathbf E$ 를 만드는 패러데이 고리가, 변위전류 고리와 짝지어 빛을 전파시킨다(→ Ch3-01).

## 🔍 직관의 함정

**함정 1 — "운동기전력과 변환기전력은 같은 현상이다."** 미묘하다. 둘은 *같은 공식* $\mathcal E=-d\Phi/dt$ 를 따르지만 *다른 물리* 에서 온다 — 운동기전력은 로런츠 힘 $q\mathbf v\times\mathbf B$, 변환기전력은 유도 전기장 $\nabla\times\mathbf E=-\partial_t\mathbf B$. 파인만이 강조했듯 이 "우연의 일치" 야말로 상대성으로 가는 단서다(→ Ch5-01).

**함정 2 — "유도 전기장은 정전기장과 같은 것이다."** 아니다. 정전기장은 $\nabla\times\mathbf E=0$(보존장, 스칼라 퍼텐셜 존재)이지만, 유도 전기장은 $\nabla\times\mathbf E=-\partial_t\mathbf B\ne0$(비보존, 닫힌 고리). 고리를 한 바퀴 돌면 0 이 아닌 일을 한다.

**함정 3 — "음의 부호는 그냥 약속이다."** 아니다. 렌츠 법칙의 음의 부호는 *에너지 보존* 의 직접 귀결이다. 만약 양의 부호라면 유도 전류가 원인을 강화해 무한 증폭 — 영구기관이 된다. 부호는 물리가 강제한다.

**함정 4 — "패러데이 법칙은 앙페르–맥스웰과 대칭이다."** 거의 대칭이지만 *완전히* 는 아니다. 패러데이 우변에는 자기 전류항이 없다($\nabla\cdot\mathbf B=0$ 때문). 자기홀극이 없는 한 이 비대칭은 근본적이다(→ Ch1-05).

## ⚙️ 제1원리 유도

### 1단계 — 적분형에서 미분형으로

패러데이의 실험 법칙은 자속 변화율과 기전력을 잇는다:

$$\mathcal E=\oint_{\partial\Sigma}\mathbf E\cdot d\boldsymbol\ell=-\frac{d}{dt}\int_\Sigma\mathbf B\cdot d\mathbf A.$$

곡면 $\Sigma$ 가 시간에 고정된 경우(변환기전력) 시간 미분이 적분 안으로 들어가:

$$\oint_{\partial\Sigma}\mathbf E\cdot d\boldsymbol\ell=-\int_\Sigma\frac{\partial\mathbf B}{\partial t}\cdot d\mathbf A.$$

좌변에 스토크스 정리 $\oint\mathbf E\cdot d\boldsymbol\ell=\int_\Sigma(\nabla\times\mathbf E)\cdot d\mathbf A$ 를 적용하면

$$\int_\Sigma(\nabla\times\mathbf E)\cdot d\mathbf A=-\int_\Sigma\frac{\partial\mathbf B}{\partial t}\cdot d\mathbf A.$$

임의의 곡면에 대해 성립하므로 피적분 함수가 같아야 한다:

$$\boxed{\nabla\times\mathbf E=-\frac{\partial\mathbf B}{\partial t}}\qquad\square$$

### 2단계 — 운동기전력은 로런츠 힘에서 나온다

이번엔 자기장이 정적이고 도선 고리가 속도 $\mathbf v$ 로 움직인다. 도선 속 전하는 로런츠 힘 $\mathbf f=q\mathbf v\times\mathbf B$ 를 받는다. 단위 전하당 힘을 고리를 따라 적분하면 기전력:

$$\mathcal E=\oint(\mathbf v\times\mathbf B)\cdot d\boldsymbol\ell.$$

기하학적으로, 시간 $dt$ 동안 고리가 쓸고 지나간 면적이 만드는 자속 변화는 정확히 $-d\Phi_B/dt=\oint(\mathbf v\times\mathbf B)\cdot d\boldsymbol\ell$ 임을 보일 수 있다(자속 규칙). 따라서

$$\boxed{\mathcal E_{\text{운동}}=-\frac{d\Phi_B}{dt}}\qquad\square$$

같은 공식이 *전혀 다른 물리*(로런츠 힘)에서 나왔다.

### 3단계 — 일반 자속 규칙과 두 기전력의 통합

곡면도 움직이고 $\mathbf B$ 도 변하는 일반적 경우, 자속의 전미분을 분해하면

$$\frac{d\Phi_B}{dt}=\underbrace{\int_\Sigma\frac{\partial\mathbf B}{\partial t}\cdot d\mathbf A}_{\text{변환(유도 }\mathbf E)}+\underbrace{\oint_{\partial\Sigma}\mathbf B\cdot(\mathbf v\times d\boldsymbol\ell)}_{\text{운동(로런츠)}}\cdot(-1)$$

정리하면 총 기전력은

$$\mathcal E=\oint\big(\mathbf E+\mathbf v\times\mathbf B\big)\cdot d\boldsymbol\ell=-\frac{d\Phi_B}{dt}.$$

즉 자속 규칙 $\mathcal E=-d\Phi_B/dt$ 는 *유도 전기장 항과 로런츠 항을 합쳐* 항상 성립한다. 두 "기전력" 은 한 식의 두 조각이다. □

### 4단계 — 렌츠의 부호는 에너지 보존이다

유도 전류 $I_{\text{ind}}$ 가 만드는 자속이 원래 변화를 *강화* 한다고 가정하자(양의 부호). 그러면 자속이 더 커지고, 더 큰 기전력이 더 큰 전류를 유도하고… 발산한다. 외부 일 입력 없이 전류와 에너지가 무한히 증가 — **에너지 보존 위반**.

따라서 부호는 음이어야 한다: 유도 전류는 자신을 만든 자속 변화에 *반대* 하는 자속을 만든다(렌츠 법칙). 외부에서 자속을 변화시키려면 이 반대 자속에 거슬러 *일을 해야* 하고, 그 일이 전기 에너지로 전환된다. 음의 부호는 약속이 아니라 에너지 회계다.

$$\boxed{\text{음의 부호}\;\Longleftrightarrow\;\text{에너지 보존}}\qquad\square$$

## 🧪 실험·관측 증거

- **패러데이의 코일 실험(1831)**: 자석을 코일에 넣고 빼면 검류계가 흔들리고, *움직이는 순간에만* 전류가 흐른다. 정적 자기장은 기전력을 만들지 않는다 — $\partial_t\mathbf B$ 가 원천임의 직접 증거.
- **렌츠 법칙의 시연**: 도체관에 떨어뜨린 자석은 와전류 제동으로 *느리게* 낙하한다. 부호가 반대였다면 가속했을 것 — 에너지 보존의 가시적 증명.
- **변압기의 권선비**: $V_2/V_1=N_2/N_1$ 이 $\mathcal E=-N\,d\Phi/dt$ 에서 정확히 나온다. 산업 전력망이 매 순간 검증.

### 실험 1: 렌츠 법칙과 와전류 제동 — 자석 낙하 감속

```python
import numpy as np
from scipy.integrate import odeint
import matplotlib.pyplot as plt

# 도체관 속 자석: 변하는 자속 → 와전류 → 렌츠의 저항력 F = -k v
# (k는 관의 전도도·기하에 비례하는 유효 감쇠계수)
g = 9.81
m = 0.05          # 자석 질량 [kg]
k = 0.8           # 와전류 감쇠계수 [kg/s] (렌츠: 속도에 비례, 운동에 반대)

def fall(state, t, k_eff):
    x, v = state
    a = -g + k_eff/m * (-v) * 0   # placeholder
    a = -g - (k_eff/m)*v          # 중력 + 렌츠 저항(-k v), 위를 +로
    return [v, a]

t = np.linspace(0, 2, 400)
free = odeint(fall, [0, 0], t, args=(0.0,))    # 자유낙하
damp = odeint(fall, [0, 0], t, args=(k,))      # 와전류 제동

plt.plot(t, -free[:,1], label='자유낙하 (와전류 없음)')
plt.plot(t, -damp[:,1], label='도체관 낙하 (렌츠 제동)')
plt.axhline(m*g/k, ls='--', color='gray', label=f'종단속도 mg/k={m*g/k:.2f} m/s')
plt.xlabel('t [s]'); plt.ylabel('낙하 속도 [m/s]')
plt.title('렌츠 법칙: 와전류가 종단속도를 만든다 (에너지 보존)')
plt.legend(); plt.grid(alpha=0.3)
plt.show()

print(f"종단속도(렌츠 저항이 중력과 평형) = mg/k = {m*g/k:.3f} m/s")
print("부호가 +였다면 저항이 운동을 강화 → 무한 가속 → 에너지 보존 위반")
```

자유낙하는 무한히 가속하지만, 렌츠 제동은 $v_{\text{term}}=mg/k$ 의 종단속도에 수렴한다. 음의 부호가 에너지를 보존한다.

## 🔬 경계

- **자속 규칙의 예외.** $\mathcal E=-d\Phi/dt$ 는 거의 항상 옳지만, "도선" 의 경계가 모호한 경우(파라독스: 패러데이 원판, 미끄러지는 접점)에는 어느 곡면·어느 회로를 쓰는지가 애매해진다. 근본 법칙은 *국소* 식 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 와 로런츠 힘이며, 자속 규칙은 그 편리한 *적분* 요약일 뿐이다.
- **운동/변환의 분해는 관성계 의존적.** 어느 부분이 "운동" 이고 어느 부분이 "변환" 인지는 관성계에 따라 달라진다. 이 관성계 의존성이 *고전 전자기의 미완성* 을 가리키며, 상대성에서 통합된다(→ Ch5-01).
- **자기홀극의 부재.** 패러데이 우변에 자기 전류항이 없는 것은 $\nabla\cdot\mathbf B=0$ 의 결과다. 홀극이 발견되면 이 식이 수정되어야 한다(→ Ch1-05, → L3 디랙 양자화).

## 🧬 횡단 원리

- **에너지 보존 → 부호.** 렌츠 법칙의 음의 부호는 에너지 보존(→ L0 symmetry-conservation 의 시간 병진 노에터 류)의 직접 표현. 대칭이 동역학의 *부호* 까지 정한다.
- **상대성의 단서.** "두 기전력이 같은 공식" 이라는 우연이 사실은 전기·자기가 하나임을 가리킨다 — 아인슈타인의 1905 논문이 바로 이 비대칭에서 출발했다(→ Ch5-01, → L4).
- **비보존장.** 유도 전기장이 $\oint\mathbf E\cdot d\boldsymbol\ell\ne0$ 인 것은, 정전기 스칼라 퍼텐셜만으로는 전기장을 다 담을 수 없음을 뜻한다 — 벡터 퍼텐셜 $\mathbf A$ 가 필요하다($\mathbf E=-\nabla\phi-\partial_t\mathbf A$)(→ Ch4-01).

## 🪜 창발

- **빛의 되먹임(→ Ch3-01).** 패러데이($\partial_t\mathbf B\to\mathbf E$)와 앙페르–맥스웰($\partial_t\mathbf E\to\mathbf B$)이 짝지어 자기지속 파동을 만든다. 음의 부호와 변위전류의 양의 부호가 함께 진동(파동)을 낳는다.
- **상대론적 통합(→ Ch5-01·02).** 운동기전력과 변환기전력은 $F_{\mu\nu}$ 의 한 텐서 안에서 동일한 성분의 다른 관성계 투영이다. 패러데이 법칙은 비앙키 항등식 $\partial_{[\mu}F_{\nu\rho]}=0$ 의 일부.
- **퍼텐셜과 게이지(→ Ch4).** 패러데이 + $\nabla\cdot\mathbf B=0$ 이 "구조 방정식 둘" 을 이루어, $\mathbf B=\nabla\times\mathbf A$, $\mathbf E=-\nabla\phi-\partial_t\mathbf A$ 를 *자동* 만족시키게 한다.

## 📐 예측·반증

- **정량 예측**: 반지름 $a$ 의 코일이 균일하게 변하는 $\mathbf B$ 속에 있으면 유도 기전력 $\mathcal E=-\pi a^2\,dB/dt$. 측정값이 이를 벗어나면 법칙이 틀린 것.
- **부호 반증**: 만약 유도 전류가 원인 자속을 *강화* 하는 방향으로 흐른다면(렌츠 위반) 에너지 보존이 깨진다 — 단 한 번도 관측된 적 없다.
- **종단속도 예측**: 도체관 낙하 자석의 종단속도 $v=mg/k$ 가 측정 가능하며, 관의 전도도에 따른 $k$ 의 변화까지 정량 예측·검증된다.

## 🤔 다음 질문

이제 네 방정식의 마지막 조각(패러데이)을 손에 넣었다. 가우스($\nabla\cdot\mathbf E$), $\nabla\cdot\mathbf B=0$, 패러데이($\nabla\times\mathbf E$), 앙페르–맥스웰($\nabla\times\mathbf B$) — 이 넷은 어떻게 한 묶음으로 조직되는가? 왜 둘은 "원천" 방정식(전하·전류가 우변)이고 둘은 "구조" 방정식(우변에 원천 없음)인가? 미분형과 적분형은 무엇을 각각 보여주는가? 다음 문서가 네 방정식을 하나의 구조로 조립한다.

---

🧩 **Principle** — 패러데이 법칙 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 와 자속 규칙 $\mathcal E=-d\Phi_B/dt$ 는 유도 전기장 항과 로런츠 운동 항을 하나로 묶는다. 음의 부호(렌츠)는 에너지 보존의 직접 귀결이다.

🔬 **Boundary** — 운동/변환 기전력의 분해는 관성계 의존적이며(고전 전자기의 미완성), 자속 규칙은 경계가 모호한 회로에서 깨진다 — 근본은 국소 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 와 로런츠 힘이다. 자기홀극 부재는 $\nabla\cdot\mathbf B=0$ 에 의존한다.

🪜 **Emergence** — 패러데이 + 변위전류가 빛의 자기지속 되먹임을 낳고(→ Ch3-01), 두 기전력의 통합은 $F_{\mu\nu}$ 의 관성계 투영으로 상대성에서 완성되며(→ Ch5-01), 패러데이는 비앙키 항등식의 일부가 된다(→ Ch5-02).

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 코일의 유도 기전력</b></summary>

<br/>

**문제**: 반지름 $a=5$ cm, 감은 수 $N=100$ 의 원형 코일이 균일 자기장 속에 있고, 자기장이 $dB/dt=0.2$ T/s 로 증가한다(코일면이 $\mathbf B$ 에 수직). 유도 기전력의 크기를 구하라.

**풀이**: 한 바퀴당 자속 $\Phi=B\pi a^2$. $N$ 바퀴이므로

$$|\mathcal E|=N\frac{d\Phi}{dt}=N\pi a^2\frac{dB}{dt}=100\cdot\pi\cdot(0.05)^2\cdot0.2\approx0.157\ \text{V}.$$

렌츠 법칙에 따라 유도 전류는 $B$ 의 증가를 방해하는 방향(자속 변화에 반대되는 자기장 생성)으로 흐른다.

</details>

<details>
<summary><b>🟡 심화 — 운동기전력과 변환기전력의 통합</b></summary>

<br/>

**문제**: 길이 $L$ 의 도선 막대가 속도 $v$ 로 균일 자기장 $B$(지면 수직) 속 레일 위를 미끄러진다. (a) 로런츠 힘으로 운동기전력을 구하라. (b) 자속 변화율 $-d\Phi/dt$ 로 구하라. (c) 두 결과가 같음을 보이고, 이것이 패러데이 법칙의 두 얼굴임을 설명하라.

**풀이**: 
(a) 막대 속 전하는 $\mathbf f=q\mathbf v\times\mathbf B$ 를 받고, 막대 방향 성분이 $qvB$. 단위 전하당 힘을 막대 길이에 적분: $\mathcal E=vBL$.

(b) 시간 $dt$ 동안 회로 면적이 $dA=Lv\,dt$ 만큼 증가하므로 $d\Phi=B\,dA=BLv\,dt$, 따라서 $|\mathcal E|=|d\Phi/dt|=BLv$.

(c) 둘 다 $BLv$ 로 같다. (a) 는 로런츠 힘(자기), (b) 는 자속 규칙 — *다른 물리, 같은 답*. 이 일치가 운동기전력과 변환기전력이 한 법칙의 두 조각임을 보이며, 관성계를 바꾸면 막대 정지·자기장 운동으로 보여 변환기전력 $\nabla\times\mathbf E=-\partial_t\mathbf B$ 가 된다. 같은 물리의 관성계 투영 차이 — 상대성의 씨앗(→ Ch5-01).

</details>

<details>
<summary><b>🔴 논문 비평 — 자속 규칙의 한계</b></summary>

<br/>

**문제**: "$\mathcal E=-d\Phi/dt$ 는 모든 전자기 유도 상황에 적용되는 보편 법칙이다" 라는 주장을 비판하라. 자속 규칙이 깨지거나 모호해지는 사례를 제시하고, 근본 법칙이 무엇인지 논하라.

**풀이 요지**: 
자속 규칙은 *대부분* 옳지만 보편적이지 않다. 반례: (1) **패러데이 원판(homopolar generator)** — 회전 금속 원판에서 "회로 고리" 를 어떻게 그리느냐가 모호하고, 자속이 변하지 않는데도 기전력이 생긴다. (2) **미끄러지는 접점·갈라지는 회로** — 어느 곡면을 자속 적분에 쓸지 정의가 흔들린다.

근본 법칙은 자속 규칙이 *아니라*: (i) 국소 미분식 $\nabla\times\mathbf E=-\partial_t\mathbf B$ (유도 전기장), (ii) 로런츠 힘 $\mathbf F=q(\mathbf E+\mathbf v\times\mathbf B)$ (운동 전하). 자속 규칙은 이 둘이 매끄러운 회로에서 합쳐질 때 성립하는 *편리한 적분 요약* 이다. 파인만(Vol.II, Ch.17)은 자속 규칙을 "두 완전히 다른 법칙의 우연한 결합" 이라 명시했다.

좋은 비평은 자속 규칙의 실용성을 인정하되, 그것을 *공리* 가 아니라 *유도된 정리* 로 위치시키고, 근본 법칙(국소 패러데이 + 로런츠)으로 환원해야 함을 안다. 이 분리가 상대성으로 가는 통로다(→ Ch5).

</details>

---
<div align="center">

[◀ 이전](./02-displacement-current.md) · [📚 README](../README.md) · [다음 ▶](./04-four-equations.md)

</div>
