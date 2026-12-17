# 14장. 역전파 — 계산 그래프와 손 계산 (보강 5주 2회차)

> 2026-12-17 학습 기록. Python 보강 5주 2회차. 5주 1회차에 `loss.backward()`가 알아서 해 준 일을 **손으로** 따라간다. 계산을 칸으로 나누고, 칸마다 배율을 곱해 거꾸로 전달한다.

> 오늘의 한 문장
> - **입력 기울기 = 출력 기울기 × 배율**, 출발(L 자신)은 1
> - 배율: 더하기 1 · 곱하기 **상대편 값** · 빼기 1 / −1 · 제곱 2 × e · ReLU 1 또는 0
> - 같은 값을 두 번 쓰면 기울기를 **더한다**(`+=`)

## 진행 상황

> 문제 파일(`bogang/day12`)을 직접 풀고 실행한 결과 기준.

| 단계 | 문제 | 상태 |
|---|---|---|
| 기초 1 | `mul_grads` 곱하기의 배율 | ✅ 통과 |
| 기초 2 | `start_grad` 손실에서 출발하는 첫 기울기 | ✅ 통과 |
| 기초 3 | `neuron_grads` 뉴런 하나의 기울기 | ✅ 통과 |
| 응용 1 | `expr_grads` Value로 식 계산하기 | ✅ 통과 |
| 응용 2 | `mean_grads` 점 세 개의 평균 | ✅ 통과 |
| 심화 1 | `grad_check` gradient check 함수 (선택) | ⬜ 아직 |
| 심화 2 | Value에 빼기 · 제곱 · ReLU 더하기 (선택) | ⬜ 아직 |
| 실무 1 | `torch_neuron_grads` torch로 손 계산 맞추기 (선택) | ⬜ 아직 |

## 1. 계산 그래프: 계산을 한 칸씩 나눠 적기

```
a = 2, b = 3, d = 4
c = a + b      → 5
L = c * d      → 20
```

`L = (a + b) * d`를 한 번에 쓰지 않고 칸마다 이름을 붙인다. 나눠 두면 칸마다 "얼마나 영향을 주나(배율)"를 따로 구할 수 있다.

```mermaid
flowchart LR
  A["a = 2<br/>grad 4"] --> C["c = a + b = 5<br/>grad 4"]
  B["b = 3<br/>grad 4"] --> C
  C --> L["L = c × d = 20<br/>grad 1 (출발)"]
  D["d = 4<br/>grad 5"] --> L
  classDef v fill:#dbe9ff,stroke:#36c,color:#111
  classDef out fill:#fff3c4,stroke:#c90,color:#111
  class A,B,C,D v
  class L out
```

- **앞으로(forward)**: 값을 계산한다. a, b → c → L
- **뒤로(backward)**: 기울기를 계산한다. L → c → a, b (역전파)

## 2. 배율: 0.01 늘려 보면 몇 배 변하나

### 곱하기의 배율 = 상대편 값

```
c = 5, d = 4, L = c * d = 20

c를 0.01 늘림: 5.01 × 4 = 20.04  → 0.04 늘어남 → 4배 (= d)
d를 0.01 늘림: 5 × 4.01 = 20.05  → 0.05 늘어남 → 5배 (= c)
```

곱하기는 같은 수를 여러 번 더한 것이다.

```
5 × 4 = 5 + 5 + 5 + 5              ← 5가 4번 들어 있음
5.01 + 5.01 + 5.01 + 5.01 = 20.04  ← 0.01이 4번 쌓임 → 4배
```

"내가 몇 번 들어 있나"를 정하는 게 상대편이라서 상대편 값이 배율이 된다.

### 더하기의 배율 = 1

```
5 + 4 = 9
5를 0.01 늘림 → 9.01 → 0.01 늘어남 → 1배
```

더하기에서는 딱 1번만 들어 있어서 배율이 1이다.

### 배율 표

| 계산 | 배율 |
|---|---|
| 더하기 `a + b` | 둘 다 1 |
| 곱하기 `a * b` | a 쪽은 b, b 쪽은 a (상대편 값) |
| 빼기 `a - b` | a 쪽은 1, b 쪽은 −1 |
| 제곱 `e²` | 2 × e |
| ReLU | 0보다 크면 1, 아니면 0 |

## 3. 거꾸로 전달하는 규칙

```
입력 기울기 = 출력 기울기 × 배율
```

- 출발점(L 자신)의 기울기는 **1**. L을 0.01 늘리면 L은 0.01 늘어나니까.
- `L = c * d`에서 c의 기울기 `1 × 4 = 4`, d의 기울기 `1 × 5 = 5`.
- `c = a + b`에서 a의 기울기 `4 × 1 = 4`, b의 기울기 `4 × 1 = 4`.

### 같은 값을 두 번 쓰면 기울기를 더한다 (`+=`)

`L = x * y + x` (x = 2, y = 3) → L = 8. x가 두 군데 쓰였다.

| x가 쓰인 곳 | 받는 기울기 |
|---|---|
| `x * y`의 x | 배율 = 상대편 y = 3 |
| `+ x`의 x | 배율 = 1 |
| **합계** | **3 + 1 = 4** |

- y는 `x * y`에만 있어서 기울기 = 상대편 x = **2**.
- 그래서 코드에서 `=`가 아니라 `+=`로 기울기를 쌓는다(5주 1회차 "`.grad`는 쌓인다"와 같은 이유).

## 4. Value 클래스: 역전파를 직접 만들기

```python
class Value:
    def __init__(self, data, inputs=()):
        self.data = data                # 값
        self.grad = 0.0                 # 기울기. 아직 모르니 0
        self.inputs = inputs            # 이 값을 만든 입력들 (기록)
        self.pass_back = lambda: None   # 입력이 없으면 전달할 곳도 없음

    def __add__(self, other):
        out = Value(self.data + other.data, (self, other))
        def pass_back():                # 더하기: 배율 1
            self.grad += out.grad * 1
            other.grad += out.grad * 1
        out.pass_back = pass_back
        return out

    def __mul__(self, other):
        out = Value(self.data * other.data, (self, other))
        def pass_back():                # 곱하기: 상대편 값
            self.grad += out.grad * other.data
            other.grad += out.grad * self.data
        out.pass_back = pass_back
        return out

    def backward(self):
        order = []
        def visit(node):
            if node not in order:
                for item in node.inputs:
                    visit(item)
                order.append(node)      # 입력을 먼저 넣고 자기를 넣음
        visit(self)
        self.grad = 1.0                 # 출발은 1
        for node in reversed(order):    # 뒤집으면 출력부터 시작
            node.pass_back()
```

| 이름 | 뜻 |
|---|---|
| `data` | 값 (앞으로 계산한 결과) |
| `grad` | 기울기 (L이 이 값에 얼마나 민감한가) |
| `inputs` | 나를 만든 재료들. 뒤로 갈 길을 기록해 둔 것 |
| `pass_back` | 내 기울기를 재료들에게 나눠 주는 함수 |
| `backward()` | L에서 1로 출발해 순서대로 `pass_back`을 부름 |

- `a * b`를 쓰면 파이썬이 `a.__mul__(b)`를 부른다 → **self = a, other = b**.
- `self`에는 `other.data`를, `other`에는 `self.data`를 곱한다. 상대편 값이 배율이라서 엇갈린다.

```python
a = Value(2.0); b = Value(3.0); d = Value(4.0)
L = (a + b) * d
L.backward()
print(L.data, a.grad, d.grad)   # 20.0 4.0 5.0
```

## 5. 역전파는 손실에서 출발한다

학습에서 구하고 싶은 건 "**손실 L**을 줄이려면 w, b를 어느 쪽으로 움직여야 하나"다. 그래서 출발점은 항상 L이고, L의 기울기를 1로 놓고 시작한다.

### 손실의 첫 기울기 = 2 × 틀린 양

- **틀린 양 e = 예측 − 정답** (y_hat − y)
- 손실 L = e² (틀린 양의 제곱), 제곱의 배율은 2 × e

```
e = 1일 때 L = 1
e를 0.01 늘림 → 1.01² = 1.0201 → 0.0201 늘어남 → 약 2배 (= 2 × 1)
```

출발 1에 제곱 배율을 곱하면 `1 × 2e = 2e`가 첫 기울기다.

## 6. 뉴런 하나의 기울기

```
x = 2, y(정답) = 1, w = 0.5, b = 1
w × x   = 0.5 × 2 = 1
y_hat   = 1 + 1   = 2
e       = 2 − 1   = 1     (틀린 양)
L       = 1²      = 1
```

계산 순서는 `w × x → + b → − y → 제곱 → L`. 역전파는 거꾸로 가니까 L 쪽부터 배율을 곱한다.

```mermaid
flowchart LR
  W["w = 0.5"] --> M["w × x = 1<br/>배율 ×x = 2"]
  M --> P["+ b = 2<br/>배율 ×1"]
  Bb["b = 1"] --> P
  P --> S["− y = e = 1<br/>배율 ×1"]
  S --> Q["제곱 = L = 1<br/>배율 ×2e = 2"]
  Q -.->|"거꾸로: 1 × 2 × 1 × 1 × 2 = 4 = dL/dw"| W
  classDef v fill:#dbe9ff,stroke:#36c,color:#111
  classDef out fill:#fff3c4,stroke:#c90,color:#111
  class W,Bb,M,P,S v
  class Q out
```

### w를 0.01 늘려 보기 (0.5 → 0.51)

| 단계 | 원래 | w=0.51일 때 | 배율 |
|---|---|---|---|
| w × x | 1 | 1.02 | ×2 (상대편 x) |
| + b | 2 | 2.02 | ×1 |
| − y | 1 | 1.02 | ×1 |
| 제곱 | 1 | 1.0404 | ×2 (2 × e) |

L이 0.0404 늘었다. 0.01의 약 4배이고 `2 × 1 × 1 × 2 = 4`와 같다.

### b를 0.01 늘려 보기 (1 → 1.01)

L = 1.01² = 1.0201 → 약 2배. 배율은 `1 × 1 × 2 = 2`.

### 공식

```
dL/dw = 2 × e × x   → 2 × 1 × 2 = 4
dL/db = 2 × e       → 2 × 1     = 2
```

w는 `w × x`로 곱해져 있어서 x가 붙고, b는 `+ b`로 더해져 있어서 붙는 게 없다.

## 7. 점이 여러 개면 평균

점마다 기울기를 구하고 평균을 낸다. (w = 2, b = 0)

| x | y | y_hat | e | 2 × e × x | 2 × e |
|---|---|---|---|---|---|
| 1 | 3 | 2 | −1 | −2 | −2 |
| 2 | 5 | 4 | −1 | −4 | −2 |
| 3 | 7 | 6 | −1 | −6 | −2 |
| **평균** | | | | **−4** | **−2** |

텐서로 쓰면 같은 자리끼리 곱해져서 점 3개를 한 번에 계산한다.

```
2 * e      = [-2, -2, -2]
xs         = [ 1,  2,  3]
2 * e * xs = [-2, -4, -6]  → .mean() = -4
```

## 8. Gradient check: 역전파가 맞는지 검산

공식으로 구한 기울기가 맞는지 아주 조금(h) 늘린 값과 줄인 값으로 직접 재 본다.

```
수치 기울기 = (L(w + h) − L(w − h)) / (2h)
```

- 두 값의 차이가 아주 작으면 역전파가 맞은 것.
- 수치 미분은 파라미터마다 L을 두 번씩 다시 계산해야 해서 느리다 → 학습에는 역전파, 수치 미분은 **검산용**.

## 9. torch.autograd와 비교

5주 1회차에서 쓴 `backward()`가 오늘 손으로 한 역전파다.

```python
a = torch.tensor(3.0, requires_grad=True)
b = torch.tensor(2.0, requires_grad=True)
d = torch.tensor(0.5, requires_grad=True)
L = (a * b + b) * d
L.backward()
print(a.grad, b.grad, d.grad)   # 1.0 2.0 8.0
```

- a: 배율 = 상대편 b × d = 2 × 0.5 = 1
- b: 두 번 쓰였다. `a*b` 쪽(a=3) + `+b` 쪽(1) = 4, 그다음 × d(0.5) = 2
- d: 상대편 (a*b+b) = 6 + 2 = 8

다음 시간: softmax, cross entropy, `nn.Module`, MNIST

## 10. 질문과 새로 알게 된 점

### Q. 출발이 1인데 왜 갑자기 L = e²이 나오고 배율은 왜 2 × e인가
- 1은 "L 자신의 기울기". L을 0.01 늘리면 L이 0.01 늘어나니까 1.
- 손실이 "틀린 양의 제곱"이라서 L = e². 그 바로 아래 칸이 e.
- e를 0.01 늘리면 e²은 약 2 × e배 늘어난다(e=1이면 1 → 1.0201, 약 2배).
- 그래서 1 × 2e = 2e가 첫 기울기.

### Q. 왜 w × x → + b → − y → 제곱 → L 순서인가
앞으로 계산하는 순서 그대로다. 예측(w × x + b)을 먼저 만들고, 정답을 빼서 틀린 양을 만들고, 제곱해서 손실을 만든다. 역전파는 이걸 거꾸로(L부터) 따라간다.

### Q. e가 뭐고, w, x, b, y 값은 어디서 오나
- **e = 틀린 양 = 예측 − 정답**
- 숫자는 문제에서 주어진다. 예시는 x=2, y=1, w=0.5, b=1 → 예측 2, 정답 1 → e = 1.

### Q. Value에서 v는 왜 붙이나 (xv, yv)
숫자 x(2.0)와 Value로 감싼 x를 구분하려고 붙인 이름. 숫자에는 `.grad`가 없어서 Value로 감싸야 역전파를 할 수 있다.

### Q. L.data, x.grad, y.grad 뜻
- `L.data`: L의 값 (x=2, y=3이면 8)
- `xv.grad`: x를 조금 늘리면 L이 몇 배 변하나 (4)
- `yv.grad`: y를 조금 늘리면 L이 몇 배 변하나 (2)

### Q. 응용 2에서 왜 x가 아니라 xs인가
함수 이름표가 `mean_grads(xs, ys, w, b)`라서 함수 안에는 `x`라는 이름이 없다. xs는 x 여러 개([1, 2, 3])라는 뜻. w 기울기는 2 × e × x라서 각 점이 자기 x를 곱한다.

### Q. 왜 self와 other에 다른 값을 곱하나 (왜 상대편 값인가)
- `a * b`에서 self = a, other = b.
- 곱하기는 a를 b번 더한 것. a를 0.01 늘리면 0.01이 b번 쌓여서 b배가 된다.
- 그래서 self 기울기에는 `other.data`, other 기울기에는 `self.data`를 곱한다.

## 11. 실습 풀이 (day12)

### 기초 1. 곱하기의 배율 — `mul_grads`
```python
def mul_grads(a, b):
    return b, a          # 상대편 값
```
`mul_grads(2, 3)` → `(3, 2)`

### 기초 2. 손실에서 출발하는 첫 기울기 — `start_grad`
```python
def start_grad(y_hat, y):
    return 2 * (y_hat - y)   # 2 × 틀린 양
```
`start_grad(2, 1)` → `2`

### 기초 3. 뉴런 하나의 기울기 — `neuron_grads`
```python
def neuron_grads(x, y, w, b):
    e = w * x + b - y        # 틀린 양
    return 2 * e * x, 2 * e
```
`neuron_grads(2, 1, 0.5, 1)` → `(4.0, 2.0)`

### 응용 1. Value로 식 계산하기 — `expr_grads`
```python
def expr_grads(x, y):
    xv = Value(x)
    yv = Value(y)
    L = xv * yv + xv
    L.backward()
    return L.data, xv.grad, yv.grad
```
`expr_grads(2.0, 3.0)` → `(8.0, 4.0, 2.0)`. x는 두 번 쓰여서 3 + 1 = 4.

### 응용 2. 점 세 개의 평균 — `mean_grads`
```python
def mean_grads(xs, ys, w, b):
    e = w * xs + b - ys
    return (2 * e * xs).mean().item(), (2 * e).mean().item()
```
xs=[1, 2, 3], ys=[3, 5, 7], w=2, b=0 → `(-4.0, -2.0)`

---

## 외울 것

- 역전파 = L에서 **1로 출발**해서 거꾸로 기울기를 전달하는 것
- **입력 기울기 = 출력 기울기 × 배율**
- 배율: 더하기 **1**, 곱하기 **상대편 값**, 빼기 **1 / −1**, 제곱 **2 × e**, ReLU **1 또는 0**
- 곱하기가 상대편 값인 이유: a × b는 a를 **b번** 더한 것
- 같은 값을 두 번 쓰면 기울기를 **더한다** (`+=`)
- 틀린 양 **e = 예측 − 정답**, 손실 L = e²
- 뉴런: **dL/dw = 2 × e × x**, **dL/db = 2 × e**
- 점 여러 개면 점마다 구해서 **평균** (`.mean()`)
- Value: `data`(값), `grad`(기울기), `inputs`(재료), `pass_back`(나눠 주기), `backward()`(출발)
- `a * b` → self = a, other = b
- 수치 미분 `(L(w+h) − L(w−h)) / 2h`는 **검산용**, 학습은 역전파
- `torch`의 `loss.backward()`가 오늘 손으로 한 것과 같은 일을 한다
