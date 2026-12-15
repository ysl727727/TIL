# 13장. 파이토치 — 텐서, autograd, 학습 루프 (보강 5주 1회차)

> 2026-12-15 학습 기록. Python 보강 5주 1회차. 4주에 손으로 유도한 기울기를 파이토치 autograd가 대신 구하고, 같은 네 단계(예측 → 손실 → 기울기 → 갱신)로 직선 · 곡선을 맞춘다.

> 오늘의 한 문장
> - **학습 = ① 예측 ② 손실 ③ `loss.backward()` ④ 갱신 + 기울기 비우기**
> - `.grad`는 덮어쓰지 않고 **쌓인다** → 매 걸음 `zero_()`
> - `nn.Linear(입력 수, 출력 수)` = `X @ W.T + b`, ReLU가 있어야 층을 쌓은 의미가 있다

## 진행 상황

> 문제 파일(`bogang/day11`)을 직접 풀고 실행한 결과 기준.

| 단계 | 문제 | 상태 |
|---|---|---|
| 기초 1 | `tensor_sum` 텐서의 합 | ✅ 통과 |
| 기초 2 | `slope_at` 한 점의 기울기 | ✅ 통과 |
| 기초 3 | `mse` 평균 제곱 오차 | ✅ 통과 |
| 응용 1 | `linear_forward` 층을 손으로 계산 | ✅ 통과 |
| 응용 2 | `sgd_step` SGD 한 걸음 | ✅ 통과 |
| 심화 1 | `train_steps` 학습 루프 함수 (선택) | 📘 풀이 정리 · 파일 미작성 |
| 심화 2 | `MySGD` 나만의 옵티마이저 (선택) | ⬜ 아직 |
| 실무 1 | `train_regressor` 곡선 맞추기 (선택) | ⬜ 아직 |
| 추가 연습 | 같은 유형 숫자만 바꾸기 (`tensor_mean` · `slope_at2` 등) | ✅ 풀이 |

## 1. 왜 파이토치인가

4주에는 직선 `w × x + b`를 맞추려고 손실의 기울기 식(`2 × error × x`, `2 × error`)을 **손으로** 유도했다. 다이얼이 w, b 두 개라서 가능했다. 신경망은 다이얼(파라미터)이 수천~수억 개라서 손으로 못 한다.

파이토치가 주는 두 가지:
- **텐서**: NumPy 배열과 거의 같은 것
- **autograd**: 기울기 자동 계산

그래서 학습은 4주 경사하강법과 같은 네 단계가 된다.

```
① 예측    pred = model(X)
② 손실    loss = 손실 함수(pred, y)
③ 기울기  loss.backward()                         ← 파이토치가 알아서
④ 갱신    파라미터 = 파라미터 - 학습률 × 기울기     그리고 기울기 비우기
```

---

## 2. 텐서

```python
t = torch.tensor([[1.0, 2.0], [3.0, 4.0], [5.0, 6.0]])
print(t.shape)                        # torch.Size([3, 2])
print(t.dtype)                        # torch.float32
print(t.sum(dim=0))                   # tensor([ 9., 12.])
print(t @ torch.tensor([1.0, 1.0]))   # tensor([ 3.,  7., 11.])
print(t.reshape(2, 3).shape)          # torch.Size([2, 3])
print(t.sum().item())                 # 21.0
```

| NumPy | 파이토치 | 뜻 |
|---|---|---|
| `np.array(data)` | `torch.tensor(data)` | 만들기 |
| `a.sum(axis=0)` | `t.sum(dim=0)` | 열마다 더하기 |
| `np.zeros((2, 3))` | `torch.zeros(2, 3)` | 0으로 채우기 |
| `rng.normal(size=(2, 3))` | `torch.randn(2, 3)` | 무작위 값 |
| `a.argmax(axis=1)` | `t.argmax(dim=1)` | 행마다 가장 큰 칸의 번호 |

- `.item()`: 값이 하나뿐인 텐서를 파이썬 숫자로 꺼낸다.
- 기본 실수는 **float32**. `[1, 2]`처럼 정수로 만들면 정수 텐서가 된다 → 소수점을 붙이거나 `dtype=torch.float32`.
- NumPy와 오갈 때: `torch.tensor(배열)`, `텐서.numpy()`

### `@` (행렬 곱): 각 행과 벡터를 같은 자리끼리 곱해서 더하기

```
t = [[1, 2],      v = [1, 1]
     [3, 4],
     [5, 6]]
```

| 행 | 계산 | 결과 |
|---|---|---|
| `[1, 2]` | 1×1 + 2×1 | 3 |
| `[3, 4]` | 3×1 + 4×1 | 7 |
| `[5, 6]` | 5×1 + 6×1 | 11 |

→ `tensor([3., 7., 11.])`. 곱하는 값이 전부 1이라 결과가 "행마다 더하기"와 같다.

`v = [2, 10]`이면 → 1×2 + 2×10 = 22, 3×2 + 4×10 = 46, 5×2 + 6×10 = 70 → `[22, 46, 70]`

**모양 규칙**: 안쪽 숫자가 같아야 곱할 수 있고, 바깥 숫자가 남는다.

```
(3, 2) @ (2,)    →  (3,)
(4, 2) @ (2, 3)  →  (4, 3)
(4, 2) @ (3, 2)  →  에러 (안쪽 2와 3이 다름)
```

오류가 나면 먼저 `shape`를 찍어 본다.

### `dim=0` vs `dim=1`

```
dim=0 (세로 ↓)          dim=1 (가로 →)
1   2                   1 + 2  →  3
3   4                   3 + 4  →  7
5   6                   5 + 6  → 11
↓   ↓
9  12
```

| 코드 | 원래 모양 | 결과 모양 | 결과 |
|---|---|---|---|
| `t.sum(dim=0)` | (**3**, 2) | (2,) | `[9, 12]` |
| `t.sum(dim=1)` | (3, **2**) | (3,) | `[3, 7, 11]` |

- **dim으로 고른 자리가 모양에서 사라진다.**
- 행 = 학생 3명, 열 = 과목 2개라면 → dim=0은 과목별 합계, dim=1은 학생별 합계
- `.mean()`, `.max()`, `.argmax()`도 같은 규칙. `t.mean(dim=0)` = `[3, 4]`

---

## 3. autograd: 기울기를 알아서 구한다

`requires_grad=True` = "이 값으로 미분할 것" 표시. 표시한 값으로 계산하면 파이토치가 과정을 기록하고, `backward()`를 부르면 기록을 거꾸로 따라가며 기울기를 구해 **`.grad`에 넣는다**.

```python
x = torch.tensor(3.0, requires_grad=True)
y = (x - 1) ** 2
y.backward()
print(x.grad)                         # tensor(4.)
```

손으로 확인: (x − 1)²의 기울기 = 연쇄법칙으로 2(x − 1). x = 3이면 2 × 2 = **4**.

4주에 손으로 구한 MSE 기울기도 똑같이 나온다.

```python
xd = torch.tensor([1.0, 2.0, 3.0])
yd = torch.tensor([3.0, 5.0, 7.0])
w = torch.tensor(0.0, requires_grad=True)
b = torch.tensor(0.0, requires_grad=True)
loss = ((w * xd + b - yd) ** 2).mean()
loss.backward()
print(w.grad, b.grad)                 # tensor(-22.6667) tensor(-10.)
```

- 4주 식 `(2 × error × x).mean()` = −68/3 = −22.67, `(2 × error).mean()` = −10 → 같다
- 이번에는 기울기 식을 하나도 유도하지 않았다. **손실 계산 코드만** 썼다.
- `detach()`: 기록에서 떼어 낸 값. 그림을 그리거나 NumPy로 바꿀 때 필요.

### 주의: `.grad`는 덮어쓰지 않고 쌓인다

```python
x = torch.tensor(3.0, requires_grad=True)
(x ** 2).backward()
print(x.grad)                         # tensor(6.)
(x ** 2).backward()
print(x.grad)                         # tensor(12.)   ← 6 + 6
x.grad.zero_()
print(x.grad)                         # tensor(0.)
```

그래서 학습 루프에는 "기울기 비우기"가 꼭 들어간다. 이름 끝의 `_`는 "그 자리에서 바꾼다"는 뜻.

### autograd 안에서 일어나는 일: grad_fn과 leaf

torch는 계산할 때마다 **"이 값을 어떻게 만들었는지" 메모**를 붙인다. 그 메모가 `grad_fn`이다.

```python
x = torch.tensor(3.0, requires_grad=True)
u = x - 1
y = u ** 2
print(x.is_leaf, u.is_leaf)           # True False
print(x.grad_fn)                      # None
print(type(u.grad_fn).__name__)       # SubBackward0
print(type(y.grad_fn).__name__)       # PowBackward0
```

| 값 | 어떻게 만들었나 | 메모 (grad_fn) | leaf? |
|---|---|---|---|
| x = 3 | 내가 **직접 만듦** | 없음 (`None`) | **True** |
| u = 2 | x에서 1을 **뺌** | `SubBackward0` (Sub = 빼기) | False |
| y = 4 | u를 **제곱함** | `PowBackward0` (Pow = 거듭제곱) | False |

- **leaf(잎)** = 계산으로 만든 게 아니라 내가 직접 만든 시작값. 학습할 때 갱신하는 w, b가 전부 leaf다.
- `.grad`는 **leaf에만** 채워진다.
- 이름 끝 `Backward` = "거꾸로 갈 때 쓰는 칸"
- `next_functions` = "내 앞 칸". y에서 따라가면 `PowBackward0 → SubBackward0 → AccumulateGrad`
  - `AccumulateGrad`: x의 `.grad`에 기울기를 쌓는 칸
  - 빼기 칸의 앞 칸은 원래 둘(x와 숫자 1)인데, 1은 미분할 값이 아니라 `None`
  - 제곱 칸은 입력 u = 2를 저장해 둔다 (`_saved_self`). 거꾸로 갈 때 배율 2u를 계산하려면 필요해서.

### backward(): 메모를 거꾸로 따라가며 배율을 곱한다

```
y ──(제곱이었음)──> u ──(빼기였음)──> x
```

| 칸 | 앞으로 계산 | 칸의 배율 | 들어온 기울기 | 넘기는 기울기 |
|---|---|---|---|---|
| 출발 (y) | y = 4 | | | 1 |
| 제곱 칸 PowBackward0 | u² = 2² = 4 | 2u = 4 | 1 | 1 × 4 = 4 |
| 빼기 칸 SubBackward0 | x − 1 = 2 | 1 | 4 | 4 × 1 = 4 |
| AccumulateGrad | | | 4 | x.grad에 4를 더함 |

4주 1회차 연쇄법칙의 "배율끼리 곱하기" 그대로다. 제곱 칸 4배 × 빼기 칸 1배 = **4**.

- 기록은 한 번 쓰면 지운다 (메모리 절약). 같은 y로 `backward()`를 또 부르면 `RuntimeError: Trying to backward through the graph a second time`
- 그래서 학습 루프는 반복할 때마다 앞으로 계산을 다시 해서 기록을 새로 만든다.

### 왜 `.grad`는 덮어쓰지 않고 더할까

```python
x = torch.tensor(3.0, requires_grad=True)
y = x * x            # 곱하기 칸의 앞 칸이 둘 다 x
y.backward()
print(x.grad)        # tensor(6.)
```

곱하기의 배율은 상대편 값이라 한 길로 3, 다른 길로 3이 온다. 더하면 6 = x²의 기울기 2x. **같은 값이 두 번 쓰이면 기울기가 두 길로 돌아오니까 더해야 맞다.** 그래서 반복마다 비워야 한다.

| 단계 | 언제 | 하는 일 |
|---|---|---|
| 기록 | 앞으로 계산할 때 | 결과마다 grad_fn을 달고, 배율 계산에 필요한 값 저장 |
| 거꾸로 전달 | `backward()` 부를 때 | 출발 기울기 1부터 칸마다 배율을 곱해 앞 칸으로 넘김 |
| 쌓기 | 잎에 도착했을 때 | `.grad`에 더함. 다 끝나면 기록을 지움 |

다음 회차에서 이 세 가지를 Value 클래스로 직접 만든다.

---

## 4. 층 하나: nn.Linear

### 지난주 식을 늘리면 층이 된다

입력 1개, 출력 1개 (4주):

```
예측 = w × x + b          예: w=2, b=1, x=3 → 7
```

입력 2개 → 입력마다 w가 하나씩:

```
예측 = w1 × x1 + w2 × x2 + b      예: w=[2, 1], b=1, x=[3, 4] → 6 + 4 + 1 = 11
```

출력도 3개 → 이 식이 3개, 출력마다 자기 w 묶음과 b:

```
출력1 = 2×x1 + 1×x2 + 1
출력2 = 0×x1 + 3×x2 + 0
출력3 = 1×x1 − 1×x2 + 2
```

이 3줄을 한 번에 계산하는 것이 **층(layer)** = `nn.Linear`.

### Q. b는 왜 하나? `w1×x1 + b + w2×x2 + b` 아닌가?

아니다. **b는 출력 하나에 한 번만** 붙는다.

- b를 두 번 더해도 `w1×x1 + w2×x2 + 2b` → 2b도 그냥 숫자 하나다. 처음부터 b = 2로 둔 것과 같다. 학습이 알아서 맞는 값을 찾으니 둘로 나눌 이유가 없다.
- 집값 예시: `집값 = 300 × 평수 + 500 × 방 개수 + 1000`
  - w1 = 300: 평수 1 늘 때 오르는 값
  - w2 = 500: 방 1개 늘 때 오르는 값
  - b = 1000: 평수도 0, 방도 0일 때의 **기본값** → 집 하나에 한 번만

| 층 | w 개수 | b 개수 |
|---|---|---|
| `nn.Linear(2, 1)` | 2 (입력마다) | **1** (출력 하나) |
| `nn.Linear(2, 3)` | 6 (출력 3 × 입력 2) | **3** (출력마다) |

→ **w는 입력마다, b는 출력마다.**

### `nn.Linear`의 모양

```python
torch.manual_seed(0)
layer = nn.Linear(2, 3)               # 입력 2개 → 출력 3개
print(layer.weight.shape)             # torch.Size([3, 2])
print(layer.bias.shape)               # torch.Size([3])
X = torch.ones(4, 2)
print(layer(X).shape)                 # torch.Size([4, 3])
print(torch.allclose(layer(X), X @ layer.weight.T + layer.bias))   # True
```

위 식 3줄의 w만 뽑아 쌓으면 weight:

```
weight = [[2,  1],    ← 출력1의 w 묶음
          [0,  3],    ← 출력2의 w 묶음
          [1, -1]]    ← 출력3의 w 묶음
bias   = [1, 0, 2]
```

- 출력 3개 → 행 3개, 입력 2개 → 열 2개 → 모양 **(출력 수, 입력 수) = (3, 2)**
- 파라미터 수 = weight 3 × 2 = 6 + bias 3 = **9**
- 처음 값은 무작위, `requires_grad`도 자동으로 켜 준다

데이터 여러 개를 한 번에:

```
X @ weight.T + bias
(4, 2) @ (2, 3)  →  (4, 3)   +  bias (3,)  →  (4, 3)
```

weight가 (3, 2)라서 그대로 곱하면 안쪽 2와 3이 안 맞는다 → `.T`로 (2, 3)으로 뒤집는다. bias는 모든 행에 똑같이 더해진다.

### ReLU: 선을 꺾기

**ReLU = 음수는 0으로, 양수는 그대로**

```
[-2, 0, 3]  →  ReLU  →  [0, 0, 3]
```

층만 쌓으면 결국 직선이다:

- 첫 층 `y = 2x + 1`, 둘째 층 `z = 3y − 1`
- 합치면 `z = 3(2x + 1) − 1` = **`6x + 2`** → 층이 두 개인데 직선 하나

중간에 ReLU를 넣으면 `z = 3 × ReLU(2x + 1) − 1`:

| x | 2x + 1 | ReLU | z |
|---|---|---|---|
| −2 | −3 | **0** | −1 |
| −1 | −1 | **0** | −1 |
| 0 | 1 | 1 | 2 |
| 1 | 3 | 3 | 8 |

x < −0.5에서는 z = −1로 평평, 그 위로는 올라간다 → x = −0.5에서 **꺾인 선**. 꺾이는 곳이 많을수록 곡선 같은 복잡한 모양을 흉내 낸다.

### nn.Sequential: 순서대로 통과

```python
model = nn.Sequential(nn.Linear(2, 8), nn.ReLU(), nn.Linear(8, 1))
print(model(torch.zeros(4, 2)).shape) # torch.Size([4, 1])

total = 0
for p in model.parameters():          # 학습으로 바꿀 값을 모두 꺼냄
    total += p.numel()                # numel은 원소 개수
print(total)                          # 33
```

```
입력 2개 → [Linear(2, 8)] → 8개 → [ReLU] → 8개 (음수는 0) → [Linear(8, 1)] → 출력 1개
```

| 층 | weight | bias | 합 |
|---|---|---|---|
| `Linear(2, 8)` | 8 × 2 = 16 | 8 | 24 |
| `ReLU` | 없음 | 없음 | 0 |
| `Linear(8, 1)` | 1 × 8 = 8 | 1 | 9 |
| **합계** | | | **33** |

층을 쌓은 이런 신경망 = **MLP**.

---

## 5. 학습 루프 직접 짜기: 직선 맞추기

```python
torch.manual_seed(0)
x = torch.linspace(0, 5, 30)
y = 2 * x + 1 + torch.randn(30)          # 정답 직선 y = 2x + 1에 잡음

w = torch.tensor(0.0, requires_grad=True)
b = torch.tensor(0.0, requires_grad=True)
lr = 0.02
losses = []
for step in range(2000):
    pred = w * x + b                     # ① 예측
    loss = ((pred - y) ** 2).mean()      # ② 손실
    loss.backward()                      # ③ 기울기
    with torch.no_grad():                # ④ 갱신
        w -= lr * w.grad
        b -= lr * b.grad
    w.grad.zero_()                       #    기울기 비우기
    b.grad.zero_()
    losses.append(loss.item())

print(round(w.item(), 2), round(b.item(), 2))   # 2.17 0.48
```

- `with torch.no_grad():` 안에서는 계산을 기록하지 않는다. 갱신은 미분할 계산이 아니라서.
- 잡음 때문에 손실은 0까지 안 가고, w, b도 2와 1에서 조금 벗어난다.
- 4주 코드에서 **기울기 식만 사라졌다**. 기울기 반대로 한 걸음씩 가는 갱신 = **SGD**.

| 자주 하는 실수 | 결과 |
|---|---|
| `zero_()`를 빠뜨림 | 기울기가 쌓여서 걸음이 점점 커지고 엉뚱한 곳으로 감 |
| `no_grad` 없이 `w -= ...` | 오류. 기록 중인 값은 그 자리에서 바꿀 수 없음 |
| `w = w - lr * w.grad` | 새 텐서가 생겨서 w.grad가 사라짐. 그 자리에서 바꾸는 `-=`를 써야 함 |

---

## 6. 층을 쌓아 곡선 맞추기

직선으로는 안 되는 `y = sin(x)`를 맞춘다. 학습 루프는 똑같고 **모델만 바꾼다**. 파라미터가 많아졌으니 `model.parameters()`로 전부 꺼내 하나씩 갱신.

```python
xs = torch.linspace(-3, 3, 100).reshape(-1, 1)     # 모양 (100, 1): 데이터 100개, 입력 1개
ys = torch.sin(xs)

def fit(model, lr=0.1, steps=2000):
    for step in range(steps):
        loss = ((model(xs) - ys) ** 2).mean()      # ① 예측 ② 손실
        loss.backward()                            # ③ 기울기
        with torch.no_grad():                      # ④ 갱신과 비우기
            for p in model.parameters():
                p -= lr * p.grad
                p.grad.zero_()
    return loss.item()

torch.manual_seed(0)
line = nn.Linear(1, 1)                                               # 직선 하나
mlp = nn.Sequential(nn.Linear(1, 16), nn.ReLU(), nn.Linear(16, 1))   # 층 두 개와 ReLU
print(f"{fit(line):.4f}")                          # 0.1712
print(f"{fit(mlp):.4f}")                           # 0.0002
```

- 직선은 물결을 못 따라가서 손실이 0.17에서 멈춘다.
- ReLU를 넣은 2층은 짧은 직선 여러 개를 이어 붙여 곡선을 따라간다 → 0.0002
- **모델이 직선이든, 층 두 개든, 나중의 GPT든 ①~④는 그대로다.**

---

## 7. 실무 코드: torch.optim

④ 갱신을 옵티마이저에게 맡긴다.
- `optimizer.zero_grad()`: 기울기 비우기
- `optimizer.step()`: 갱신
- 순서 관례: **비우기 → 예측 → 손실 → 기울기 → 갱신**
- `nn.MSELoss()` = 직접 쓴 `((pred - y) ** 2).mean()`과 같은 값
- **Adam**: 파라미터마다 보폭을 알아서 조절하는 옵티마이저

```python
model = nn.Sequential(nn.Linear(1, 16), nn.ReLU(), nn.Linear(16, 1))
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)   # 또는 torch.optim.SGD(..., lr=0.1)
loss_fn = nn.MSELoss()
for step in range(500):
    optimizer.zero_grad()            # 비우기
    loss = loss_fn(model(xs), ys)    # 예측과 손실
    loss.backward()                  # 기울기
    optimizer.step()                 # 갱신
```

- SGD(lr 0.1)와 Adam(lr 0.01) 모두 약 0.48에서 시작해 내려가고, 500걸음 뒤에는 Adam이 더 낮다.
- 뭘 쓸지 모르겠으면 Adam으로 시작.
- **이 다섯 줄이 MNIST든 GPT든 모든 학습의 뼈대.**

---

## 8. 실습 풀이 (day11)

> 심화 1은 풀이 흐름을 정리했고, `q6.py` 파일에는 아직 옮기지 않았다.

### 기초 1. 텐서의 합

```python
def tensor_sum(data):
    return torch.tensor(data, dtype=torch.float32).sum().item()
```

| 단계 | 결과 (`[1, 2, 3]`) |
|---|---|
| `torch.tensor(..., dtype=torch.float32)` | `tensor([1., 2., 3.])` |
| `.sum()` | `tensor(6.)` |
| `.item()` | `6.0` |

- `dtype`을 빼면 정수 텐서 → `.item()`이 `6`(int) → `isinstance(..., float)` 실패
- `.item()`을 빼면 텐서가 그대로 반환 → 역시 실패

### 기초 2. 한 점의 기울기

```python
def slope_at(x):
    x = torch.tensor(float(x), requires_grad=True)
    y = x ** 2 + 3 * x
    y.backward()
    return x.grad.item()
```

- f'(x) = 2x + 3 → x=1: 5, x=0: 3, x=−1.5: 0, x=2: 7
- `float(x)`: `slope_at(2)`처럼 정수가 들어오면 정수 텐서에는 `requires_grad=True`를 못 붙여서 에러
- `backward()`는 값을 반환하지 않고 **`x.grad`에 넣는다**

### 기초 3. 평균 제곱 오차

```python
def mse(pred, target):
    return ((pred - target) ** 2).mean().item()
```

- `[2.5, 0, 2, 8]` vs `[3, -0.5, 2, 7]` → 차이 `[-0.5, 0.5, 0, 1]` → 제곱 `[0.25, 0.25, 0, 1]` → 1.5 ÷ 4 = **0.375**
- `.mean()`은 모양과 상관없이 **전체 원소의 평균** → (3, 1) 모양도 같은 코드로 된다
- `nn.MSELoss()(a, b)` = `((a - b) ** 2).mean()`

### 응용 1. 층을 손으로 계산하기

```python
def linear_forward(X, weight, bias):
    return X @ weight.T + bias
```

- X = `[[1, 1]]`, W = `[[1, 0], [0, 2], [1, 1]]` → W의 각 행과 [1, 1]: 1×1+0×1 = 1, 0×1+2×1 = 2, 1×1+1×1 = 2 → `[[1, 2, 2]]`
- `nn.Linear(3, 2)`: X (5, 3) @ W.T (3, 2) → (5, 2)

### 응용 2. SGD 한 걸음

```python
def sgd_step(params, lr):
    with torch.no_grad():
        for p in params:
            p -= lr * p.grad
            p.grad.zero_()
```

첫 걸음 (w=1, b=0, lr=0.1), `loss = (2*w + b - 6) ** 2`:
- 오차 = 2×1 + 0 − 6 = −4
- w.grad = 2 × (−4) × **2** = −16 (w 앞에 2 → 안쪽 변화율 2)
- b.grad = 2 × (−4) × **1** = −8
- w = 1 − 0.1 × (−16) = **2.6**, b = 0 − 0.1 × (−8) = **0.8**

둘째 걸음, `loss = (w + b - 3) ** 2`:
- 오차 = 2.6 + 0.8 − 3 = 0.4 → w.grad = b.grad = 0.8
- w = 2.6 − 0.08 = **2.52**, b = 0.8 − 0.08 = **0.72**
- `zero_()`를 빼먹으면 w.grad = −16 + 0.8 = −15.2 → w = 4.12로 틀림

### 심화 1. 학습 루프 함수

```python
def train_steps(model, loss_fn, X, y, lr, steps):
    losses = []
    for i in range(steps):
        loss = loss_fn(model(X), y)        # ① 예측하고 손실 계산
        losses.append(loss.item())         # ② 갱신 전 손실 기록
        loss.backward()                    # ③ 기울기 계산
        with torch.no_grad():              # ④ 갱신 + 기울기 비우기
            for p in model.parameters():
                p -= lr * p.grad
                p.grad.zero_()
    return losses
```

`nn.Linear(1, 1, bias=False)`, w=0, X=1, y=1, lr=0.1:

| 걸음 | w | 예측 | 오차 | 손실 | 기울기 (2×오차×x) | 새 w |
|---|---|---|---|---|---|---|
| 1 | 0 | 0 | −1 | **1** | −2 | 0.2 |
| 2 | 0.2 | 0.2 | −0.8 | **0.64** | −1.6 | 0.36 |
| 3 | 0.36 | 0.36 | −0.64 | **0.4096** | −1.28 | **0.488** |

- 기록은 갱신 **전**에 (안 그러면 첫 값이 0.64)
- `loss.item()`으로 기록 (텐서를 넣으면 float 검사 실패)
- `model.parameters()`로 돌리면 모델 모양이 바뀌어도 같은 코드

---

## 9. 추가 연습 (같은 유형, 숫자만 다르게)

### 기초 1-2. 텐서의 평균 — 내 풀이

```python
def tensor_mean(data):
    return torch.tensor(data, dtype=torch.float32).mean().item()
```

- **실수**: 처음에 `retrun`으로 써서 `SyntaxError`. 오타만 고치면 정답.
- `dtype`을 빼면? `.sum()`은 정수 텐서에서도 되지만, **`.mean()`은 정수 텐서면 에러** (`mean(): could not infer output dtype ... Got: Long`). 10 ÷ 4 = 2.5처럼 소수가 나오는데 정수 텐서에 못 담아서.

### 기초 2-2. f(x) = x³ − 2x의 기울기 — 내 풀이 (정답)

```python
def slope_at2(x):
    x = torch.tensor(float(x), requires_grad=True)
    y = (x**3) - (2*x)
    y.backward()
    return x.grad.item()
```

f'(x) = 3x² − 2 → x=1: 1, x=0: −2, x=2: 10, x=−1: 1

### 기초 3-2 / 응용 1-2 / 응용 2-2 (원래 문제와 같은 함수, 숫자만 변경)

- `mse([3, 1, 4, 0], [1, 1, 5, 2])` → 차이 `[2, 0, -1, -2]` → 제곱 `[4, 0, 1, 4]` → 9 ÷ 4 = **2.25**
- `linear_forward([[2, 1]], W=[[1, 1], [2, 0], [0, 3]], b=[1, 0, -1])` → 2+1+1 = 4, 4+0+0 = 4, 0+3−1 = 2 → **`[[4, 4, 2]]`**
- `sgd_step`: w=2, b=1, `loss = (3*w + b - 4) ** 2`, lr=0.1
  - 오차 = 6 + 1 − 4 = 3 → w.grad = 2×3×3 = 18, b.grad = 2×3×1 = 6
  - w = 2 − 1.8 = **0.2**, b = 1 − 0.6 = **0.4**
  - 다음 `loss = (w + b - 1) ** 2` → 오차 −0.4 → 기울기 둘 다 −0.8 → w = **0.28**, b = **0.48**

---

## 외울 것

**텐서**
- `torch.tensor(리스트, dtype=torch.float32)` — 실수 텐서로
- `.item()` — 숫자 하나짜리 텐서 → 파이썬 숫자 (`loss.item()`)
- `.mean()`은 실수 텐서에서만 된다
- `@` = 각 행과 벡터를 같은 자리끼리 곱해서 더하기. 안쪽 숫자가 같아야 하고 바깥 숫자가 남는다
- `dim=0` = 세로(↓), `dim=1` = 가로(→). 고른 자리가 모양에서 사라진다

**autograd**
- 3단계: `requires_grad=True` → 식 계산 → `backward()` → 결과는 `x.grad`에
- `requires_grad`는 실수 텐서에만 (`float(x)`)
- `.grad`는 **쌓인다** → 매 걸음 `zero_()`
- `grad_fn` = "무슨 계산으로 만들었는지" 메모 (`SubBackward0`, `PowBackward0`, `AddBackward0`, `MulBackward0`)
- leaf = 직접 만든 시작값 (grad_fn이 None), `.grad`는 leaf에만
- `backward()`는 메모를 거꾸로 따라가며 배율을 곱한다 (연쇄법칙)
- 기록은 한 번 쓰면 지워진다 → 매 반복 앞으로 계산을 다시

**층**
- `nn.Linear(입력 수, 출력 수)` = `X @ W.T + b`
- weight 모양 **(출력 수, 입력 수)**, bias 모양 **(출력 수,)**
- **w는 입력마다, b는 출력마다**
- 파라미터 수 = 입력 × 출력 + 출력
- ReLU = 음수는 0, 양수는 그대로. 없으면 층을 쌓아도 직선 (`3(2x+1)−1 = 6x+2`)
- `nn.Sequential(...)` = 순서대로 통과. `model.parameters()`, `p.numel()`

**학습 루프**
```python
# 직접 갱신
for step in range(steps):
    loss = loss_fn(model(X), y)     # 예측 → 손실
    loss.backward()                 # 기울기
    with torch.no_grad():           # 갱신은 기록 안 함
        for p in model.parameters():
            p -= lr * p.grad        # = 아니고 -=
            p.grad.zero_()          # 비우기

# 실무 (torch.optim)
optimizer = torch.optim.Adam(model.parameters(), lr=0.01)
for step in range(steps):
    optimizer.zero_grad()           # 비우기
    loss = loss_fn(model(X), y)     # 예측과 손실
    loss.backward()                 # 기울기
    optimizer.step()                # 갱신
```
