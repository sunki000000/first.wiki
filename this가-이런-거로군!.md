### 2.1 호출부
this 바인딩의 개념을 이해하려면 호출부, 즉 함수호출(선언이 아님) 코드부터 확인하고 'this가 가리키는 것'이 무엇인지 찾아봐야 한다.<br>
호출부는 현재 실행 중인 함수 '직전'의 호출 코드 '내부'에 있다.

```javascript
function baz(){
  // 호출 스택: 'baz'
  // 따라서 호출부는 전역 스코프 내부다.
  
  console.log("baz");
  bar(); // <- "bar"의 호출부
}

function bar(){
  // 호출 스택: 'baz' -> 'bar'
  // 따라서 호출부는 'baz' 내부다.
  
  console.log("bar");
  foo(); // <- 'foo'의 호출부
}

function foo(){
  // 호출 스택: 'baz' -> 'bar' -> 'foo'
  // 따라서 호출부는 'bar' 내부다.
  
  console.log("foo");
}

baz(); // <- 'baz'의 호출부

```


***

### 2.2 단지 규칙일 뿐
함수가 실행하는 동안 this가 무엇을 참조할지를 호출부가 어떻게 결정하는지 알아보자.<br>
다음에 열거한 4가지 규칠별로 살표보고 규칙을 중복으로 적용할 경우 우선순위를 제시하겠다.

#### 2.2.1 기본 바인딩
가장 평범한 '단독 함수 실행'에 관한 규칙으로 나머지 규칙에 해당하지 않을 경우 적용되는 this의 기본 규칙이다.
```javascript
function foo(){
  console.log(this.a);
}

var a = 2;
foo(); //2. foo() 함수 호출 시 this.a는 전역 객체 a다. 기본 바인딩이 적용되어 this는 전액 객체를 참조한다. 
```

#### 2.2.2 암시적 바인딩
호출부에 콘텍스트 객체가 있는지, 즉 객체의 소유/포함 여부를 확인하는 것이다.
```javascript
function foo(){
  console.log(this.a);
}

var obj = {
  a: 2,
  foo: foo
}

obj.foo(); //2. 호출부는 obj 콘텍스트로 foo()를 참조하므로 obj 객체는 함수 호출 시점에 함수의 레퍼런스를 '소유'하거나 '포함'한다고 볼 수 있다. 
```
다음 예제처럼 객체 프로퍼티 참조가 체이닝된 형태라면 최상위/최하위 수준의 정보만 호출부와 연관된다.
```javascript
function foo(){
  console.log(this.a);
}

var obj2 = {
  a: 42,
  foo: foo
}

var obj1 = {
  a: 2,
  obj2: obj2
}

obj1.obj2.foo(); //42
```
#### 암시적 소실
암시적으로 바인딩 된 함수에서 바인딩이 소실되는 경우가 있는 this 바인딩이 뜻밖에 헷갈리기 쉬운 경우다.
```javascript
function foo(){
  console.log(this.a);
}

var obj = {
  a: 2,
  foo: foo
};

var bar = obj.foo; // bar는 obj의 foo를 참조하는 변수처럼 보이지만 실은 foo를 직접 가리키는 또 다른 레퍼런스다.

var a = "엥, 전역이네!"; // 'a' 전역 객체의 프로퍼티

bar(); // "엥, 전역이네!" 호출부에서 평범한게 bar()를 호출하므로 기본 바인딩이 적용된다.
```

콜백 함수를 전달하는 경우엔 좀 더 애매하게 실행되어 예상외의 결과가 나온다.
```javascript
function foo(){
  console.log(this.a);
}

function doFoo(fn){
  // 'fn'은 'foo'의 또 다른 레퍼런스일 뿐이다.
  
  fn(); // 호출부!
}

var obj = {
  a: 2,
  foo: foo
};

var a = "엥, 전역이네!"; // 'a' 전역 객체의 프로퍼티

doFoo(obj.foo); // "엥, 전역이네!" 함수를 인자로 넘기면 암시적으로 레퍼런스가 할당되어 이전 예제와 결과가 같다.
```

콜백을 받아 처리하는 함수가 내장 함수면? 그래도 결과는 마찬가지다.
```javascript
function foo(){
  console.log(this.a);
}

var obj = {
  a: 2,
  foo: foo
};

var a = "엥, 전역이네!"; // 'a' 전역 객체의 프로퍼티

setTimeout(obj.foo, 100); // "엥, 전역이네!"
```
이처럼 콜백 과정에서 this 바인딩의 행방이 묘연해지는 경우가 많다.

#### 2.2.3 명시적 바인딩