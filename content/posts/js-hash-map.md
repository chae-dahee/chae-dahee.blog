---
title: "[JS] Hash, Map"
slug: "js-hash-map"
excerpt: "해시, 해시 함수와 해싱, 해시 테이블의 개념과 해시 함수 구현 예시, 자바스크립트 Map 객체의 메서드와 순회 방법을 정리한다."
category: "FrontEnd"
subcategory: "JavaScript"
tags: ["JavaScript", "해시", "Map"]
date: "2024-01-23T16:48"
image: "/posts/js-hash-map/hash-table.png"
published: true
---

## ☑️ Hash 종류

해시(hash), 해시 함수(hash function), 해싱(hashing), 해시 테이블(hash table)

![해시 함수로 key를 버킷에 저장하는 해시 테이블](/posts/js-hash-map/hash-table.png)

*하나의 키 값이 존재할 때, 해시 함수를 통해서 키 값을 해시 값으로 바꾸고 그 위치의 버킷에 저장한다.*

## 해시 Hash

**전화번호부, 탐색에 용이**

Key-value 쌍의 형태로 데이터를 저장하는 자료구조, 알고리즘

Key 값을 해시 함수로 변환한 값이 배열의 인덱스가 되기 때문에 검색과 저장이 빠르게 일어나게 된다.

## 해시 함수 Hash Function & 해싱 Hashing

Key 값을 고정된 길이의 Hash로 변환하는 역할 → **해시 함수**

해시 함수에서 Key 값을 Hash(Hash Value, Hash Code)로 변환하는 과정 → **해싱**

변환된 Hash 값이 데이터 저장 위치(주소값)가 된다.

해시 충돌 : 서로 다른 Key가 같은 Hash 값을 가지게 되는 것. 최대한 줄이는 코드를 작성해야 한다.

## 해시 테이블 Hash Table

연관 배열 구조를 이용하여 데이터를 Key와 Value로 저장하는 자료구조

배열에서? 인덱스(Key)에 숫자만 가능

그러나? Hash Table에서는 **문자열** 또한 **Key** (Map에서는 **객체, 함수** 등 모든 값이 가능)

Hash Function을 통해 빠른 탐색이 가능 → 평균 O(1)

```js
class HashTable {
  constructor(size) {
    this.size = size;
  }

  hash(key) {
    let id = 0;

    for (let i = 0; i < key.length; i++) {
      id = (id * 31 + key.charCodeAt(i)) % this.size;
    }
    return id;
  }
}

const size = 7; // 소수
const table = new HashTable(size);

table.hash("나이"); // 1
table.hash("직업"); // 0
```

ex) 해시 함수로 해시 테이블 구현

key를 받아서, 새로운 id 값의 주소를 return 해준다. 문자열을 key 값으로 하여 저장!

버킷 위치는 나머지 연산(`%`)으로 정하므로 테이블 크기를 31이 아닌 소수로 정해야 키가 여러 버킷에 고르게 흩어진다.

## ☑️ 자바스크립트 Map 객체

자바스크립트에서는 일반 배열의 Key 값에 문자열 String을 사용할 수 있다.

```js
const hashArr = [];
hashArr["나이"] = 23;
hashArr["직업"] = "개발자";

console.log(hashArr["나이"]);
///23

console.log(hashArr);
///[ '나이': 23, '직업': '개발자' ]
```

다만 숫자가 아닌 문자열 Key는 배열 요소가 아니라 객체 속성으로 저장되므로 `hashArr.length`는 0이고 배열 메서드로 다룰 수 없다.

### Hash 테이블을 더 쉽게 사용할 수 있도록 하는 자료구조

key가 있는 데이터를 저장하는데 쓰이는 자료구조

키-값 쌍과 키의 원래 삽입 순서를 기억하고, 활용한다.

[Map - JavaScript | MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Map)

메서드 `new Map()`, `.set`, `.get`, `.has`, `.delete`, `.size`

```js
// Map 객체 생성
const map = new Map();

// key를 이용해 value 값을 저장
map.set('a', 1);
map.set('b', 2);
map.set('c', 3);

// key에 해당하는 value를 반환, 1
console.log(map.get('a'));

// key 값 탐색 true
console.log(map.has('a'));
// false
console.log(map.has('aa'));

// 삭제 true
map.delete("a");
// 크기 2 -> b, c
console.log(map.size);
```

map 탐색 + 출력

```js
//key, value 쌍으로 출력
for (let [key, value] of map) {
  console.log(key + ' = ' + value)
}

//key만 출력
for (let key of map.keys()) {
  console.log(key)
}

//value만 출력
for (let value of map.values()) {
  console.log(value)
}
```

## ☑️ 배운 점

해시를 자바스크립트로 풀면서 생긴 궁금증을 풀 수 있었다.

직접 문제에 적용하고 싶다.

---

참고

[유튜브 - 해시 Hash 알고리즘 설명 5분만에 이해하기](https://www.youtube.com/watch?v=zFL29ydL9D8)

[JS Map 과 해시맵](https://velog.io/@jun094/Hash%EC%99%80-Map)

[\[JavaScript\] 해시 적용 방법](https://velog.io/@sean2337/JavaScript-%ED%95%B4%EC%8B%9C-%EC%A0%81%EC%9A%A9-%EB%B0%A9%EB%B2%95)
