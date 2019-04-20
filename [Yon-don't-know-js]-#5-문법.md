### 5.4 에러
자바스크립트에서 에러를 크게 둘로 나누면
* 런타임 에러: try... catch로 잡을 수 있는 에러
* 조기(early) 에러: 컴파일러가 던진, 잡을 수 없는 에러

여기서는 주로 조기 에러를 다룬다.
```javascript
var a = /+foo/; // 에러! 올바르지 않은 정규표현식
```
```javascript
var a;
42 = a; // 에러! 왼쪽에 rvalue
```
```javascript
function foo(a, b, a) {}
function bar(a, b, a) { "use strict"; } // 에러! 엄격 모드에서 함수 인자명은 중복될 수 없다.
```
```javascript
(function() {
  "use strict";
  
  var a = {
    b: 42,
    b: 43
  }; // 에러! 엄격 모드에서 동일한 이름의 프로퍼티를 중복할 수 없다.
})();
```

### 5.4.1 너무 이른 변수 사용
TDZ(Temporal Dead Zpme. 임시 데드 존): 아직 초기화를 하지 않아 변수를 참조할 수 없는 코드 영역

```javascript
{
  a = 2;  // ReferenceError! 이 위치는 변수 a에 대해 TDZ.
  let a;
}
```
```javascript
{
  typeof a; // undefined. 변수 a는 let이나 const로 선언되지 않았으므로, 아무 곳에서나 접근 가능하다. (TDZ가 없다.)
  typeof b; // ReferenceError! 이 위치는 변수 b에 대해 TDZ.
  let b;
}
```

### 5.5 함수 인자
TDZ 관련 에러는 ES6 디폴트 인자 값에서도 발생할 수 있다.
함수 인자의 디폴트 값은 마치 하나씩 좌측 -> 우측 순서로 let 선언을 한 것과 동일하게 처리된다.
```javascript
var b = 3;
function foo( 
    a = 42,        // no problem.
    b = a + b + 5  // a는 이미 선언이 되었으므로 문제 없음. b는 아직 변수 선언이 되기 전에 우변에서 사용이 되고 있으므로 TDZ 에러!
    ) {
  // ...
}
```

ES6 디폴트 인자값은, 인자를 넘기지 않거나 undefined를 전달했을 때 적용된다.
```javascript
function foo ( a = 42, b = a + 1 ) {
  console.log( a, b );
}

foo();            // 42 43
foo( undefined ); // 42 43
foo( 5 );         // 5 6
foo( void 0, 7);  // 0 7
foo( null );      // null 1
```

arguments 배열은 조심하지 않으면 구멍 난 추상화에서 비롯된 갖가지 함정에 빠질 수 있다.
가급적 arguments 사용을 자제하되, 꼭 사용해야 할 경우 arguments의 원소와 이에 대응하는 명명된 인자를 동시에 사용하지 말자.
(5.5절의 나머지 부분은 이에 대한 자세한 설명임. 스킵해도 된다고 생각함.)

인자값이 없는 경우 vs 인자로 undefined 값을 받는 경우
    : 함수 인자 입장에서 보면 동일하지만, arguments 배열 값은 다르다.
```javascript
function foo ( a = 42, b = a + 1 ) {
  console.log(
    arguments.length, a, b, arguments[0], arguments[1]  
  );
}

foo();                // 0 42 43 undefined undefined
foo( 10 );            // 1 10 11 10 undefined
foo( 10, undefined ); // 2 10 11 10 undefined
foo( 10, null );      // 2 10 null 10 null
```

arguments 배열 슬롯과 이에 대응하는 인자 값 간의 불일치는 ES5에서도 발생한다.
엔진 내부의 상세한 구현체를 노출시킨 구멍난 추상화다.
arguments 배열은 이제 비 권장 요소이지만, 그렇다고 완전히 나쁜 것은 아니다.
"인자와 이 인자에 해당하는 arguments 슬롯을 동시에 참조하지 마라"

```javascript
function foo(a) {
  console.log( a + arguments[1] ); // 안전하다!
}
foo( 10, 32 ); // 42
```

### 5.6 try... finally
실행 순서: try절 -> finally절 -> 호출부 코드
```javascript
function foo() {
  try {
    return 42;
  }
  finally {
    console.log( "Hello" );
  }
  console.log( "Cannot reach here" );
}

console.log( foo() );
// Hello
// 42
```
```javascript
function foo() {
  try {
    throw 42;
  }
  finally {
    console.log( "Hello" );
  }
  console.log( "Cannot reach here" );
}

console.log( foo() );
// Hello
// Uncaught Exception: 42
```

finally 절에서 예외가 던져지면, 이전의 실행 결과는 모두 무시한다.
```javascript
function foo() {
  try {
    return 42;
  }
  finally {
    throw "Oops!";
  }
  console.log( "Cannot reach here" );
}

console.log( foo() );
// Uncaught Exception: Oops
```
continue나 break 역시 비슷하게 동작한다.
```javascript
for (var i=0; i<10; i++) {
  try {
    continue;
  }
  finally {
    console.log(i);
  }
}
```
finally 절의 return은 try나 catch 절의 return을 덮어쓴다.
```javascript
function foo() {
  try {
    return 42;
  }
  finally {
    // no return
  }
}

function bar() {
  try {
    return 42;
  }
  finally {
    return;
  }
}

function baz() {
  try {
    return 42;
  }
  finally {
    return "Hello"
  }
}

foo(); // 42
bar(); // undefined
baz(); // Hello
```

finally절에서 break를 이용해서 빠져나가는 꼼수 쓰지 말기.

### 5.7 switch
switch 표현식과 case 표현식 간의 매치 과정은 === 알고리즘이 사용된다.
만약 '==' 비교를 사용하고 싶다면 꼼수를 쓸 수 있다.
```javascript
var a = "42";
switch (true) {
  case a == 10:
    console.log( "10 또는 '10'" );
    break;
  case a == 42:
    console.log( "42 또는 '42'" );
    break;
  default:
    // cannot reach here
}
// 42 또는 '42'
```
이런 식으로 사용할 경우, case 표현식이 정말 true가 되어야 한다. (not just truthy)
switch 표현식인 true와 엄격한 동등비교를 하기 때문에.
```javascript
var a = "Hello world";
var b = 10;

switch (true) { 
  case (a || b == 10):  // should be !!(a || b == 10)
    break;
  default:
    console.log( "Oops!" );
}
// Oops!
```

default 절은
* 선택사항이다.
* case 중간에 써도 되지만, break 안 써주면 이후 부분이 계속 실행된다.

