# 전위와 보존성

*"정전기장의 회전이 0 이라는 한 줄이 스칼라 퍼텐셜을 허락하고, 경로 독립을 보장하며, 에너지가 장에 담김을 드러낸다."*

## 🎯 핵심 질문

가우스 법칙은 전기장의 *발산* 을 원천에 묶었다. 정전기에서 장의 *회전* 은

$$\nabla\times\mathbf E=0$$

이다. 이 한 줄에서 다음이 줄줄이 따라 나온다:

> **$\nabla\times\mathbf E=0$ 은 왜 스칼라 퍼텐셜 $\mathbf E=-\nabla\phi$ 를 허락하는가? 왜 전기력은 보존력이고 일이 경로에 무관한가? 그리고 장에 담긴 에너지는 왜 $U=\frac{\varepsilon_0}{2}\int E^2\,dV$ 인가 — 에너지는 전하에 있는가, 장에 있는가?**

이 문서는 (1) $\nabla\times\mathbf E=0\Rightarrow\mathbf E=-\nabla\phi$, (2) 경로 독립·보존장, (3) 정전 에너지의 두 표현(전하 기반 vs 장 기반)과 그 등가를 유도한다.

## 🌍 어디서 나타나나

- **전압(전위차)**: 우리가 매일 쓰는 "볼트" 가 바로 $\phi$ 의 차. 배터리·회로의 언어.
- **등전위면**: 도체 표면은 등전위, 전기장은 항상 등전위면에 수직.
- **에너지 저장**: 커패시터에 저장된 에너지 $\frac12 CV^2=\frac{\varepsilon_0}{2}\int E^2dV$ — 에너지는 *장에* 있다.
- **전자총·가속기**: 전위차로 전자에 일을 한다($W=q\,\Delta\phi$).

## 🔍 직관의 함정

**함정 1 — "퍼텐셜은 그냥 계산 편의의 가짜 양이다."**
정전기에서 $\phi$ 는 임의 상수만큼의 자유도(기준점)를 빼면 *물리적* 이다 — 전위차는 측정 가능한 일/전하다. 다만 시간 의존 상황에서는 $\phi$ 가 게이지 자유도를 얻어 "측정 불가" 가 되고, 이때 비로소 "퍼텐셜은 임의" 가 의미를 갖는다(→ Ch4-02). 정전기와 동역학을 혼동하지 말 것.

**함정 2 — "에너지는 전하 쌍 '사이' 에 있다."**
$U=\frac{1}{8\pi\varepsilon_0}\sum_{i\neq j}\frac{q_iq_j}{r_{ij}}$ 는 전하 기반 표현이고, $U=\frac{\varepsilon_0}{2}\int E^2dV$ 는 장 기반 표현이다. 둘은 (자기 에너지를 제외하면) 같은 값을 주지만, *국소적으로는* 후자가 "에너지는 공간의 각 점에 있다" 고 말한다. 장 실재론(→ Ch1-01)의 핵심 증거.

**함정 3 — "$\nabla\times\mathbf E=0$ 은 늘 성립한다."**
아니다. *정전기에서만* 성립한다. 변하는 자기장이 있으면 패러데이 법칙 $\nabla\times\mathbf E=-\partial_t\mathbf B\neq0$ 이고, 그러면 스칼라 퍼텐셜만으로는 부족해 벡터 퍼텐셜 $\mathbf A$ 가 필요하다(→ Ch2-03, Ch4-01).

## ⚙️ 제1원리 유도

### 1단계 — 정전기에서 $\nabla\times\mathbf E=0$

점전하 장 $\mathbf E=\frac{q}{4\pi\varepsilon_0 r^2}\hat{\mathbf r}$ 는 순수 동경(radial) 함수다. 동경장 $\mathbf E=f(r)\hat{\mathbf r}$ 의 회전은 항상 0:
$$\nabla\times[f(r)\hat{\mathbf r}]=0.$$
(구면 좌표 회전 공식에서 $\hat{\mathbf r}$ 성분만 있고 $r$ 만의 함수이면 모든 항이 소거된다.) 중첩으로 임의의 정지 전하 분포의 장도 $\nabla\times\mathbf E=0$. $\square$

### 2단계 — $\nabla\times\mathbf E=0\Rightarrow\mathbf E=-\nabla\phi$

벡터 항등식: 모든 스칼라장 $\phi$ 에 대해 $\nabla\times(\nabla\phi)=0$. 역으로, **단순연결(simply connected) 영역에서 $\nabla\times\mathbf E=0$ 이면 $\mathbf E$ 는 어떤 스칼라의 기울기로 쓸 수 있다**(푸앵카레 보조정리). 관례상 부호를 붙여

$$\boxed{\ \mathbf E=-\nabla\phi\ }.$$

부호 $-$ 는 "$\mathbf E$ 가 $\phi$ 감소 방향" 이도록(양전하는 높은 $\phi$ 에서 낮은 $\phi$ 로 밀린다) 정한 관례다. 점전하의 경우
$$\phi(r)=\frac{q}{4\pi\varepsilon_0 r}\quad\Rightarrow\quad -\nabla\phi=\frac{q}{4\pi\varepsilon_0 r^2}\hat{\mathbf r}=\mathbf E.\ \checkmark\qquad\square$$

### 3단계 — 경로 독립과 보존성

스토크스 정리:
$$\oint_C\mathbf E\cdot d\boldsymbol\ell=\int_S(\nabla\times\mathbf E)\cdot d\mathbf A=0.$$
임의의 닫힌 경로에서 선적분이 0 이므로, 두 점 $a\to b$ 사이 선적분은 경로에 무관:
$$\int_a^b\mathbf E\cdot d\boldsymbol\ell=-[\phi(b)-\phi(a)]=\phi(a)-\phi(b).$$
따라서 전기력 $\mathbf F=q\mathbf E$ 는 **보존력** 이고, 일은 경로가 아니라 끝점의 퍼텐셜차로만 결정된다:
$$W_{a\to b}=q[\phi(a)-\phi(b)].\qquad\square$$

### 4단계 — 정전 에너지: 전하 기반 표현

전하 분포를 무한히 먼 곳에서 하나씩 가져와 조립하는 일을 센다. $i$ 번째 전하를 가져올 때 이미 놓인 전하들이 만든 퍼텐셜에 대항해 일을 한다:

$$U=\frac{1}{2}\sum_{i}q_i\,\phi(\mathbf r_i)=\frac{1}{8\pi\varepsilon_0}\sum_{i\neq j}\frac{q_iq_j}{r_{ij}}.$$

연속 분포로는

$$\boxed{\ U=\frac{1}{2}\int\rho\,\phi\,d^3r\ }.\qquad\square$$

인자 $\frac12$ 는 각 쌍을 두 번 세는 것을 보정.

### 5단계 — 장 기반 표현으로 변환

$\rho=\varepsilon_0\nabla\cdot\mathbf E$(가우스 법칙) 대입:
$$U=\frac{\varepsilon_0}{2}\int(\nabla\cdot\mathbf E)\,\phi\,d^3r.$$
부분적분(곱미분) $\nabla\cdot(\phi\mathbf E)=(\nabla\cdot\mathbf E)\phi+\mathbf E\cdot\nabla\phi$ 를 쓰면:
$$U=\frac{\varepsilon_0}{2}\left[\int\nabla\cdot(\phi\mathbf E)\,d^3r-\int\mathbf E\cdot\nabla\phi\,d^3r\right].$$
첫 항은 발산정리로 표면적분 $\oint\phi\mathbf E\cdot d\mathbf A$ 가 되는데, 적분 영역을 전 공간으로 넓히면 $\phi\sim1/r$, $E\sim1/r^2$, 표면적 $\sim r^2$ 라 $\sim1/r\to0$. 둘째 항은 $\nabla\phi=-\mathbf E$ 이므로:

$$\boxed{\ U=\frac{\varepsilon_0}{2}\int E^2\,d^3r\ }=\int u\,d^3r,\qquad u=\frac{\varepsilon_0}{2}E^2.\qquad\square$$

**에너지는 장에 담긴다.** 에너지 밀도 $u=\frac{\varepsilon_0}{2}E^2$ 는 공간의 각 점에 분포한다 — 이것이 장 실재론의 직접 증거다(→ Ch1-01). 단, 전하 기반 표현은 점전하 자기 에너지를 빼지만 장 기반 표현은 포함하므로, 점전하에서 후자가 발산한다(경계 참조).

## 🧪 실험·관측 증거

- **전압계**: 전위차를 직접 측정. $\phi$ 는 물리적.
- **커패시터 에너지**: $\frac12 CV^2$ 가 $\frac{\varepsilon_0}{2}\int E^2dV$ 와 일치, 방전 시 회수.
- **광전·전자총**: $W=q\Delta\phi=e V$ 로 전자에 에너지 부여(전자볼트 eV 의 정의).

### 실험 1: 경로 독립 수치 검증 + 정전 에너지 두 표현 대조

점전하 장에서 서로 다른 경로의 선적분이 같음을 보이고, 균일 대전 구의 정전 에너지를 전하 기반·장 기반 두 방법으로 계산해 일치를 확인한다.

```python
import numpy as np
from scipy import integrate

eps0 = 8.8541878128e-12
k = 1.0/(4*np.pi*eps0)
q = 1e-9

def E(r):                      # 점전하 전기장 벡터 (원점)
    rn = np.linalg.norm(r)
    return k*q*r/rn**3

# --- (A) 경로 독립: a=(1,0,0) -> b=(0,1,0), 두 경로 ---
a = np.array([1.0,0,0]); b = np.array([0,1.0,0])
# 경로1: 직선
def line_integral(path, n=2000):
    ts = np.linspace(0,1,n)
    pts = np.array([path(t) for t in ts])
    dl  = np.diff(pts, axis=0)
    mid = 0.5*(pts[:-1]+pts[1:])
    return np.sum([E(m)@d for m,d in zip(mid,dl)])

path1 = lambda t: (1-t)*a + t*b                       # 직선
path2 = lambda t: np.array([np.cos(t*np.pi/2),         # 원호(1/4)
                            np.sin(t*np.pi/2), 0.0])
W1 = line_integral(path1); W2 = line_integral(path2)
print("경로1 (직선) ∫E·dl =", f"{W1:.6e}")
print("경로2 (원호) ∫E·dl =", f"{W2:.6e}")
print("이론값 φ(a)-φ(b) = 0 (둘 다 r=1 등전위) →", f"{k*q*(1/1 - 1/1):.6e}")

# --- (B) 균일 대전 구의 자기 에너지: 두 표현 ---
Q, R = 1e-9, 0.05
# 전하 기반(잘 알려진 결과): U = (3/5) Q²/(4πε0 R)
U_charge = (3/5) * k * Q**2 / R
# 장 기반: U = (ε0/2)∫E² dV,  내부 E=kQr/R³, 외부 E=kQ/r²
def u_in(r):  return 0.5*eps0*(k*Q*r/R**3)**2 * 4*np.pi*r**2
def u_out(r): return 0.5*eps0*(k*Q/r**2)**2   * 4*np.pi*r**2
U_in,_  = integrate.quad(u_in, 0, R)
U_out,_ = integrate.quad(u_out, R, np.inf)
print("\n전하 기반 U =", f"{U_charge:.6e} J")
print("장 기반   U =", f"{U_in+U_out:.6e} J")
```

예상 결과: 두 경로의 선적분이 동일(여기선 둘 다 등전위라 0), 그리고 균일 대전 구의 정전 에너지가 두 표현에서 $\frac35\frac{Q^2}{4\pi\varepsilon_0 R}$ 로 일치한다.

## 🔬 경계

- **점전하 자기 에너지 발산**: $\frac{\varepsilon_0}{2}\int E^2dV$ 는 점전하에서 $r\to0$ 발산. 고전 전자 반경은 임시방편, 진짜는 QED 재규격화(→ Ch1-01, L3).
- **다중연결 영역**: $\nabla\times\mathbf E=0$ 이라도 도넛형(비단순연결) 영역에서는 단일값 $\phi$ 가 없을 수 있다 — 아로노프–봄의 전조($\oint\mathbf A\cdot d\boldsymbol\ell\neq0$, → Ch4-05).
- **동역학에서 붕괴**: 변하는 $\mathbf B$ 가 있으면 $\nabla\times\mathbf E\neq0$ — 스칼라 퍼텐셜만으로 부족, 게이지·벡터 퍼텐셜 필요(→ Ch4).

## 🧬 횡단 원리

- **보존력 ⇔ 무회전장**: 역학의 보존력($\mathbf F=-\nabla U$)과 같은 구조. 회전 0 ⇔ 퍼텐셜 존재(→ classical-mechanics-distilled, L1).
- **에너지 국소화**: 에너지 밀도가 장에 분포 — 일반상대성에서 $T^{\mu\nu}$ 의 중력원으로 직결(→ Ch5-05, L4).
- **위상(topology)**: 단순연결 ⇔ 퍼텐셜 단일값. 위상이 물리에 들어오는 첫 신호(→ Ch4-05).

## 🪜 창발

- **L4 4-퍼텐셜**: 스칼라 $\phi$ 와 벡터 $\mathbf A$ 가 $A^\mu=(\phi/c,\mathbf A)$ 로 통합. 정전 $\phi$ 는 정지계 성분(→ Ch5-02).
- **L3 게이지**: $\phi$ 의 게이지 자유도가 국소 $U(1)$ 위상으로, 양자역학의 파동함수 위상과 결합(→ Ch4-04).
- **L4 GR**: 정전 에너지 밀도 $\frac{\varepsilon_0}{2}E^2$ 가 중력을 만든다(전기장의 무게).

## 📐 예측·반증

- **반증 가능한 예측**: 정전기에서 닫힌 경로 일이 0 이 아니면(영구기관) 에너지 보존 위반 — 관측된 적 없음.
- **예측**: 도체 표면은 등전위, 장은 표면 수직. 첨점에 전하 집중(피뢰침).
- **예측**: 커패시터 에너지 $\frac12 CV^2$, 두 표현이 동일 값 — 측정으로 확인.

## 🤔 다음 질문

전기장은 발산($\nabla\cdot\mathbf E=\rho/\varepsilon_0$)과 회전($\nabla\times\mathbf E=0$, 정전기)으로 완전히 규정됐다(헬름홀츠 정리). 자기장은 어떤가? 자기장의 발산 $\nabla\cdot\mathbf B$ 는 무엇과 같은가 — 자기 "전하"(홀극)는 존재하는가? 다음 문서 [05. 자기장의 수수께끼](./05-magnetic-field-mystery.md) 에서 $\nabla\cdot\mathbf B=0$ 의 의미, 자기력선이 닫힌 고리임, 그리고 전기와의 깊은 비대칭을 파헤친다.

---
🧩 **Principle** — 정전기 무회전성(∇×E=0)이 스칼라 퍼텐셜·경로 독립·장에 담긴 에너지를 강제한다.
🔬 **Boundary** — 점전하 자기 에너지 발산, 다중연결 위상, 시간 의존 ∇×E≠0 에서 스칼라 퍼텐셜이 무너진다.
🪜 **Emergence** — φ는 4-퍼텐셜(L4), U(1) 게이지 위상(L3), 정전 에너지의 중력원(L4 GR)으로 자란다.

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 두 점전하 모으는 일</b></summary>

**문제**: $+q$ 와 $-q$ 를 무한히 먼 곳에서 거리 $d$ 까지 모으는 데 필요한 일을 구하라.

**풀이**:
첫 전하를 가져올 때는 아무 장도 없어 일이 0. 둘째 전하 $-q$ 를 첫 전하($+q$)가 만든 퍼텐셜 $\phi=\frac{q}{4\pi\varepsilon_0 d}$ 까지 가져오는 일:
$$W=(-q)\,\phi=(-q)\frac{q}{4\pi\varepsilon_0 d}=-\frac{q^2}{4\pi\varepsilon_0 d}.$$
음수 — 인력이므로 자발적으로 모인다(외부가 에너지를 빼낸다). 이는 정전 에너지 $U=\frac{1}{8\pi\varepsilon_0}\sum_{i\neq j}\frac{q_iq_j}{r_{ij}}$ 에서 두 항($i\neq j$ 의 $(1,2),(2,1)$)이 인자 $\frac12$ 와 합쳐져 같은 값을 줌과 일치. $\square$

</details>

<details>
<summary><b>🟡 심화 — 균일 대전 구의 자기 에너지 손유도</b></summary>

**문제**: 총전하 $Q$, 반경 $R$ 의 균일 대전 구(부피전하)의 정전 자기 에너지를 장 기반 $U=\frac{\varepsilon_0}{2}\int E^2dV$ 로 구하라.

**풀이**:
Ch1-03 에서 $E_{\text{in}}=\frac{Qr}{4\pi\varepsilon_0 R^3}\ (r<R)$, $E_{\text{out}}=\frac{Q}{4\pi\varepsilon_0 r^2}\ (r>R)$.

*외부*:
$$U_{\text{out}}=\frac{\varepsilon_0}{2}\int_R^\infty\left(\frac{Q}{4\pi\varepsilon_0 r^2}\right)^2 4\pi r^2\,dr=\frac{Q^2}{8\pi\varepsilon_0}\int_R^\infty\frac{dr}{r^2}=\frac{Q^2}{8\pi\varepsilon_0 R}.$$

*내부*:
$$U_{\text{in}}=\frac{\varepsilon_0}{2}\int_0^R\left(\frac{Qr}{4\pi\varepsilon_0 R^3}\right)^2 4\pi r^2\,dr=\frac{Q^2}{8\pi\varepsilon_0 R^6}\int_0^R r^4\,dr=\frac{Q^2}{8\pi\varepsilon_0 R^6}\cdot\frac{R^5}{5}=\frac{Q^2}{40\pi\varepsilon_0 R}.$$

합:
$$U=U_{\text{out}}+U_{\text{in}}=\frac{Q^2}{8\pi\varepsilon_0 R}+\frac{Q^2}{40\pi\varepsilon_0 R}=\frac{5+1}{40}\frac{Q^2}{\pi\varepsilon_0 R}=\frac{3}{20}\frac{Q^2}{\pi\varepsilon_0 R}=\frac{3}{5}\frac{Q^2}{4\pi\varepsilon_0 R}.$$
$$\boxed{\ U=\frac{3}{5}\frac{Q^2}{4\pi\varepsilon_0 R}\ }.$$
점전하 극한 $R\to0$ 에서 발산 — 자기 에너지 발산의 표지. $\square$

</details>

<details>
<summary><b>🔴 논문 비평 — "에너지는 전하에 있나 장에 있나" 의 존재론</b></summary>

**문제**: 전하 기반 $U=\frac12\int\rho\phi\,d^3r$ 와 장 기반 $U=\frac{\varepsilon_0}{2}\int E^2d^3r$ 는 같은 값을 주는데(자기 에너지 제외), 그렇다면 에너지의 *위치* 는 결정 불가능한가? 비평하라.

**풀이**:
순수 정전기 안에서는 두 표현이 같은 *총량* 을 주므로, "에너지가 전하에 국소화" 와 "장에 국소화" 를 정전 측정만으로 구별할 수 없다 — 이것은 Ch1-01 의 에너지 국소화 비유일성과 같은 미묘함이다.

그러나 세 가지가 장 기반 국소화를 선호한다:
1. **동역학**: 빛(원천 없는 진공파)은 전하가 전혀 없는데도 에너지를 나른다($u=\frac{\varepsilon_0}{2}E^2+\frac1{2\mu_0}B^2$). 전하 기반 표현은 이 에너지를 *어디에도* 둘 수 없다 — 전하가 없으니까. 따라서 동역학으로 넘어가는 순간 장 기반 표현만이 일관적이다(→ Ch3-04).
2. **포인팅 흐름**: 에너지가 전송선·도파관을 따라 *흐르는* 경로가 $\mathbf S=\frac1{\mu_0}\mathbf E\times\mathbf B$ 로 국소적으로 추적되며 실측된다.
3. **중력원**: GR 에서 에너지 밀도가 국소적으로 시공간을 휜다. 장 기반 $\frac{\varepsilon_0}{2}E^2$ 가 $T^{\mu\nu}$ 에 직접 들어가 중력을 만든다 — 빛조차 무게를 가진다(→ Ch5-05).

비평의 결론: 정전기 *단독* 으로는 에너지 국소화가 미결정이지만, 동역학·복사·중력을 포함하면 **장 기반 국소화가 유일하게 일관적** 이다. 즉 "에너지는 장에 있다" 는 L1 안에서 약정이고 L3·L4 에서 강제된다 — 다시 레이어 사상이다. $\square$

</details>

---
<div align="center">

[◀ 이전](./03-electric-field-gauss.md) · [📚 README](../README.md) · [다음 ▶](./05-magnetic-field-mystery.md)

</div>
