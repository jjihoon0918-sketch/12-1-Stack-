# 12-1-Stack-

<img src="./Images/7fa2cc0e-5ac8-4056-85df-3818b5279e30.png" width="500">

# 언박싱(Unboxing)

## 1. 언박싱이란?
언박싱(Unboxing)은 박싱된 참조 타입(object)을 다시 원래의 값 타입(Value Type)으로 변환하는 과정이다.

## 2. 박싱과 언박싱의 차이

| 구분 | 설명 |
| --- | --- |
| 박싱(Boxing) | 값 타입을 object 타입으로 변환 |
| 언박싱(Unboxing) | 박싱된 object를 원래의 값 타입으로 변환 |

## 3. 예제 코드

```csharp
int num = 10;

object obj = num;     // 박싱
int result = (int)obj; // 언박싱

Console.WriteLine(result); // 10
```

## 4. 언박싱의 특징

- 명시적인 형 변환이 필요하다.
- 박싱되기 전의 값 타입과 일치해야 한다.
- 잘못된 타입으로 변환하면 예외가 발생할 수 있다.
- 박싱과 언박싱을 반복하면 성능이 저하될 수 있다.



---

# Stack(스택)

## 1. Stack이란?

Stack은 데이터를 쌓아 올리는 형태의 선형 자료구조이다.

가장 마지막에 삽입한 데이터가 가장 먼저 나오는
LIFO(Last In First Out, 후입선출) 구조를 가진다.

## 2. Stack의 구조

```text
       ↑ 데이터 제거
       ↓ 데이터 삽입

    ┌────────┐
    │   30   │ ← Top
    ├────────┤
    │   20   │
    ├────────┤
    │   10   │
    └────────┘
```

## 3. Stack의 주요 기능

| 기능 | 설명 |
| --- | --- |
| Push() | 데이터를 삽입한다. |
| Pop() | 가장 위에 있는 데이터를 반환하고 제거한다. |
| Peek() | 가장 위에 있는 데이터를 제거하지 않고 확인한다. |
| Count | 스택에 저장된 데이터의 개수를 반환한다. |
| Clear() | 모든 데이터를 제거한다. |

## 4. 예제 코드

```csharp
using System;
using System.Collections.Generic;

Stack<int> stack = new Stack<int>();

stack.Push(10);
stack.Push(20);
stack.Push(30);

Console.WriteLine(stack.Peek()); // 30
Console.WriteLine(stack.Pop());  // 30
Console.WriteLine(stack.Pop());  // 20
Console.WriteLine(stack.Count);  // 1
```

## 5. Stack의 특징

- 후입선출(LIFO) 구조이다.
- 데이터의 삽입과 삭제가 한쪽에서 이루어진다.
- Push()와 Pop()의 시간 복잡도는 일반적으로 O(1)이다.
- 비어 있는 스택에서 Pop()을 호출하면 예외가 발생한다.

## 6. Stack의 활용 사례

- 실행 취소(Undo) 기능
- 웹 브라우저의 뒤로 가기 기능
- 함수 호출 관리
- 괄호 검사
- 깊이 우선 탐색(DFS)

---

## 핵심 정리

- 언박싱: 박싱된 object를 원래의 값 타입으로 변환하는 과정.
- Stack: 마지막에 삽입한 데이터가 가장 먼저 나오는 후입선출 자료구조.