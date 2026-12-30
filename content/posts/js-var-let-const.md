---
title: "[JS] 변수 var, let, const / 선언, 할당, 초기화 / Literal 리터럴"
slug: "js-var-let-const"
excerpt: "변수의 선언·초기화·할당 단계와 호이스팅, undefined와 null의 차이, var·let·const의 재선언·재할당·스코프 비교, 리터럴의 개념을 정리한다."
category: "FrontEnd"
subcategory: "JavaScript"
tags: ["JavaScript", "변수", "호이스팅"]
date: "2024-03-22T14:49"
image: "/posts/js-split/javascript.png"
published: true
---

일 년 전! 연합 동아리 면접을 볼 때, 바닐라 JS를 찌끄려 봤던 경험으로

✌️고수✌️;; 라고 적었다가 들어온 질문이다.

그만큼 기본 중의 기본인데 깊게 공부하니 꽤 복잡했다..

단순히 재선언, 재할당만 다룬다고 생각했는데,

호이스팅과 스코프에 대한 내용도 있어서 처음부터 정리해 보겠다!

## 📝 변수 선언

데이터를 나중에 사용하기 위해 변수라는 상자 안에 데이터를 할당한다.

데이터는 변수에 할당되는 이 과정에서 컴퓨터의 저장장치인 메모리, 정확히는 주기억장치인 RAM에 저장된다.

이 부분은 간단하게 컴퓨터의 메모리 공간에 데이터가 저장된다! 고 이해해도 될 것 같다.

이후에 변수가 해당 데이터에 대한 메모리 위치를 참조하여 사용한다.

원래는 메모리 주소값을 통해서 데이터에 접근할 수 있었다면, 변수 선언 이후에는 변수로 데이터에 접근할 수 있는 것!

`메모리에 저장된 데이터` ← 메모리 주소값 ← 변수

(화살표는 참조한다를 뜻한다)

## 📝 선언, 할당, 초기화

변수는 선언 단계 → 초기화 단계 → 할당 단계에 걸쳐 생성된다.

### 선언

키워드 `var`, `let`, `const`를 이용해 변수 이름을 알려 놓는 경우를 말한다.

### 할당

선언된 변수 안에 데이터 값을 넣어 놓는다. 할당 연산자 `=`

`var`, `let`, `const` 모두 코드가 실행되는 런타임 과정에서 값이 들어간다.

`var`는 초기화에서 저장된 `undefined`를 데이터 값으로 교체하여 할당한다.

`let`, `const`는 선언문에 값을 함께 적으면 `undefined`를 거치지 않고 그 값으로 바로 초기화된다.

이때 할당하기 위해서는 먼저 초기화라는 개념을 사용한다.

### 초기화

선언된 변수가 사용할 메모리 공간을 확보하고 첫 값을 저장하는 과정이다.

`var`만 유일하게 선언과 동시에 초기화가 되고 (`var` 호이스팅으로 가독성에 문제가 발생하게 된다)

`let`, `const`는 동시에 초기화가 되지 않는다.

### var로 선언할 시?

1. 실행 컨텍스트에 변수를 등록한다.
2. 메모리에 저장공간을 확보한다.
3. 변수를 그 공간의 주소값과 연결한다.
4. 저장공간에 `undefined`를 할당해 초기화한다.

메모리를 갖고 있는 변수로 간주되므로 선언문 앞에서도 해당 변수는 참조가 가능하게 된다.

이 과정에서 `var` 호이스팅이 일어난다.

```js
console.log(a); // undefined
var a = 1;
console.log(a); // 1
```

### let, const로 선언할 시?

실행 컨텍스트에 변수를 등록하는 선언 단계 후

아무런 작업이 일어나지 않는다. `undefined`, `null` 둘 다 아닌 상태!

그럼 초기화는 언제 일어나는가? 런타임 과정에서 선언문에 도달했을 때 발생한다.

`let`은 값을 적지 않으면 `undefined`로 초기화되고, `const`는 값을 반드시 함께 적어야 한다.

\*런타임(Run time) : 컴파일 과정을 마친 응용 프로그램이 사용자에 의해서 '실행, 동작되는 때(time)'를 의미한다.

TDZ(Temporal Dead Zone) : 스코프가 시작된 뒤 선언문에 도달해 초기화되기 전까지 변수에 접근할 수 없는 구간

따라서 선언 이전에 사용하려고 하면, `ReferenceError`가 발생한다.

```js
console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 1;
```

## ❓ undefined VS null

`undefined` : 변수가 초기화됐지만 데이터 값을 따로 할당하지 않았을 때 들어 있는 기본값

JavaScript에서 기본적으로 빈 값은 `undefined` 상태이다.

`null` : 값이 비어 있음을 개발자가 의도적으로 나타낸 상태

빈 문자열 `''`은 비어 있는 것처럼 보이지만 `null`이 아니라 길이가 0인 문자열이다.

```js
let str1;
const str2 = null;
const str3 = '';

console.log(str1); // undefined
console.log(str2 === null); // true
console.log(str3 === null); // false
```

`===` 3개로 `null`인지 아닌지까지 확인할 수 있다.

→ `==`으로 비교 시, 0과 false 같은 경우도 `''`와 같다고 판단한다. `null`과 `undefined`도 서로 같다고 판단하므로 둘을 구분하려면 `===`를 써야 한다.

```js
console.log(0 == ''); // true
console.log(false == ''); // true
console.log(null == undefined); // true
console.log(null === undefined); // false
```

## 📝 var, let, const

| 구분 | var | let | const |
| --- | --- | --- | --- |
| 재선언 | O | X | X |
| 재할당 | O | O | X |
| 스코프 | 함수 스코프 | 블록 스코프 | 블록 스코프 |
| 선언 전 접근 | `undefined` | `ReferenceError` | `ReferenceError` |

재선언 : 변수를 같은 스코프에서 두 번 이상 선언하는 것. 이름이 같은 변수에 데이터를 다시 선언할 수 있다.

JavaScript는 변수의 데이터 타입이 고정되지 않으므로 처음 선언한 데이터와 타입이 달라도 된다.

```js
var x = 10;
var x = "스물"; // 재선언: 허용됨
```

재할당 : 변수에 새로운 값을 할당하는 것. 이미 선언된 변수를 사용하여 할당한다.

```js
let y = 30;
y = 40; // 재할당: 가능
```

스코프 : 변수에 접근할 수 있는 코드 영역. 함수 스코프는 함수 단위로, 블록 스코프는 중괄호 `{}` 단위로 나뉜다.

```js
if (true) {
  var a = 1;
  let b = 2;
}

console.log(a); // 1
console.log(b); // ReferenceError: b is not defined
```

### var (variable)

재선언이 가능하고 재할당이 가능하다.

JavaScript 초기부터 있던 예전 방식이며,

ES6에서 `let`과 `const`가 추가된 뒤로는 다양한 문제점을 이유로 사용을 지양하고 있다.

`var` 호이스팅 발생 : 호이스팅은 변수가 아니라 함수를 위해 존재하는 기능이라고 한다. JavaScript 초기 설계에 문제가 있어 함수뿐만 아니라 `var` 변수 선언도 호이스팅이 일어나게 되었다. 이를 해결하기 위해 `let`과 `const`를 추가했다는 얘기도 있다.

#### ❓ 문제점

- 메모리 차지 : 전역에 선언하면 변수를 사용하지 않는데도 계속 들고 다니며 자리를 차지한다.
- 변수명 충돌(네임스페이스) : 변수명이 겹치는 것을 방지하기 위해 이름이 점점 길어진다.
- 유지보수성 : 중복 선언으로 결과값 예측이 어려워진다.
- 함수 스코프 : `if`, `for` 블록 안에서 선언해도 전역변수를 중복으로 선언할 위험이 있다.

### let

재선언이 불가능하고 재할당이 가능하다.

즉, 같은 스코프에서 중복 선언으로 덮어씌우는 것은 불가능하다. 단순히 데이터만 변경해 주는 재할당은 가능하다.

### const

재선언과 재할당 모두 불가능하기 때문에

선언과 동시에 할당하는 코드를 작성한다. `var`, `let`은 선언만 먼저 하고 추후에 할당할 수 있다.

`const a = 0`

다만 변수의 재할당만 막는 것이므로 객체나 배열 안의 값은 변경할 수 있다.

```js
const user = { age: 23 };

user.age = 24; // 가능
user = { age: 25 }; // TypeError: Assignment to constant variable.
```

## 📝 Literal 리터럴

JavaScript에서 값을 나타낸다. 코드에 직접 적은 고정된 데이터 값을 말한다.

`const a = 0`에서 `a`는 변수이고 `0`이 리터럴이다. `const`뿐만 아니라 `var`, `let`으로 선언한 변수에도 리터럴을 할당할 수 있다.

?? 고정된 데이터 값인데 재할당은 어떻게 가능할까

→ 변수는 리터럴 자체가 아니라 값이 저장된 위치를 참조한다. 재할당하면 리터럴이 변경되는 것이 아니라 변수가 참조하는 값이 바뀌는 것!!

종류는 대표적으로 배열, 불리언, 숫자, 문자열, 객체 등이 있으며 자세한 사항은 공식 문서를 확인하자

[Literal (리터럴) - MDN Web Docs 용어 사전](https://developer.mozilla.org/ko/docs/Glossary/Literal)

## ☑️ 배운 점

최대한 풀어서 작성한다고 했는데 설명하는 글이 꽤 어렵구나...

확실히 정리하는 글을 쓰니까 깊게 공부하게 되었다!

이전에 알고 있던 것은 수박 겉핥기일 뿐... 꾸준히 글을 쓰자!

---

참고

10분 테코톡

[변수 선언, 초기화, 할당](https://velog.io/@tess/%EB%B3%80%EC%88%98-%EC%84%A0%EC%96%B8-%EC%B4%88%EA%B8%B0%ED%99%94-%ED%95%A0%EB%8B%B9)

[var, let, const 차이점 / 호이스팅이란? / null, undefined](https://quantumcode.tistory.com/46)

[let - JavaScript | MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Statements/let)
