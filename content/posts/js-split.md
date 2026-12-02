---
title: "[JS] split() 메서드"
slug: "js-split"
excerpt: "String.prototype.split()의 separator·limit 인자와 반환값, 공백·쉼표 구분, 정규표현식으로 공백 제거, 구분 횟수 제한, 문자열 뒤집기 예시를 정리한다."
category: "FrontEnd"
subcategory: "JavaScript"
tags: ["JavaScript", "split", "문자열"]
date: "2023-12-25T21:24"
published: true
---

<!-- [##_Image|kage@rs2YO/btsF01LpBrI/AAAAAAAAAAAAAAAAAAAAAA3nKxpcFNGjFkxu39wnqZcuwCBxgBr1ffMaBtZrjyjj/img.png?credential=yqXZFxpELC7KVnFOS48ylbz2pIh7yKj8&amp;expires=1796050799&amp;allow_ip=&amp;allow_referer=&amp;signature=jxe%2FWg%2BWfmoKnWK9bc%2BxdHZrclw%3D|CDM|1.3|{"originWidth":580,"originHeight":400,"style":"alignCenter","filename":"image.png"}_##] -->

![JavaScript](/posts/js-split/javascript.png)

## String.prototype.split()

String 객체를 지정한 구분자를 이용하여 여러 개의 문자열로 나누어 배열에 저장한다.

```js
const str = 'Merry Christmas'
const chars = str.split('');
console.log(chars[8]);
//r

const words = str.split(' ');
console.log(words[1]);
//Christmas

const parts = str.split('M');
console.log(parts);
console.log(parts.length);
//["", "erry Christmas"]
//2
```

## separator, limit

```js
split();
split(separator);
split(separator, limit);
```

separator : 끊어야 할 부분을 나타내는 문자열, 정규표현식

limit : 끊어진 문자열의 최대 개수를 나타내는 정수

반환값 return : 주어진 문자열을 separator마다 끊은 부분 문자열을 담은 **Array**

## ☑️ 활용 예시

### 띄어쓰기, "," 로 문자 구분하기

```js
const str = "hi today is Christmas";
const sstr = "apple, banana, orange";

console.log(str.split(" "));
//["hi", "today", "is", "Christmas"]

console.log(sstr.split(", "));
//["apple", "banana", "orange"]
```

### 구분자 주변 공백 제거하기

```js
const str = "hi ;today is ;Christmas ";

var space = /\s*(?:;|$)\s*/;	//;앞의 공백 정규표현식
console.log(str.split(space));
//["hi", "today is", "Christmas", ""]
```

### 구분 횟수 제한

```js
var myString = "Hello World. How are you doing?";
var splits = myString.split(" ", 3);

console.log(splits);
//["Hello", "World.", "How"]
```

### 문자열 뒤집기

split()에서 반환한 배열에는 reverse()와 join()을 사용할 수 있다.

split("")은 UTF-16 코드 단위로 나누므로 이모지 같은 문자는 뒤집으면 깨질 수 있다. 이때는 esrever 라이브러리를 사용하는 방법도 있다.

```js
var str = "asdf";
var strReverse = str.split("").reverse().join("");
// 'fdsa'
```

---

출처 : [String.prototype.split() - JavaScript | MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/String/split#regexp%EB%A5%BC_%EC%82%AC%EC%9A%A9%ED%95%B4_%EA%B5%AC%EB%B6%84%EC%9E%90%EB%8F%84_%EA%B2%B0%EA%B3%BC%EC%97%90_%ED%8F%AC%ED%95%A8%ED%95%98%EA%B8%B0)
