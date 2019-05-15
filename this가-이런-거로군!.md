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
다음에 열거한 4가지 규칙별로 살펴보고 규칙을 중복으로 적용할 경우 우선순위를 제시하겠다.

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
// 위처럼 체이닝 호출을 할 경우 중간 단계인 obj1.a 값 2는 무시된다.
```
#### 암시적 소실
암시적으로 바인딩 된 함수에서 바인딩이 소실되는 경우가 있는데 this 바인딩이 뜻밖에 헷갈리기 쉬운 경우다.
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
call()과 apply() 메서드는 this를 지정한 객체로 직접 바인딩 하므로 명시적 바인딩 이라 한다. 두 메서드는 this에 바인딩 할 객체를 인자로 받아 함수 호출 시 이 객체를 this로 세팅한다.
```javascript
function foo(){
  console.log(this.a);
}

var obj = {
  a: 2
};

foo.call(obj); //2.
```

#### 하드 바인딩
```javascript
function foo(){
  console.log(this.a);
}

var obj = {
  a: 2
};

var bar = function(){
  foo.call(obj);  // bar()내부에서 foo를 호출하면 obj this에 강제로 바인딩 하도록 하드 코딩.
};

bar(); //2
setTimeout(bar, 100); //2

// 하드 바인딩 된 'bar'에서 재정의된 'this'는 의미 없다
bar.call(window); //2
```
위와 같은 바인딩은 명시적이고 강력해서 하드 바인딩 이라고 한다.<br>
하드 바인딩은 매우 자주 쓰는 패턴이어서 ES5 내장 유틸리티 Function.prototype.bind 역시 다음과 같이 구현 되어있다.
```javascript
function foo(something){
  console.log(this.a, something);
  return this.a + something;
}

var obj = {
  a: 2
};

var bar = foo.bind(obj); // bind()는 주어진 this 콘텍스트로 원본 함수를 호출하도록 하드 코딩된 새 함수를 반환한다.

var b = bar(3); // 2 3
console.log(b); // 5
```

#### API 호출 콘텍스트
많은 라이브러리 함수와 자바스크립트 및 호스트 환경에 내장된 여러 함수는 대게 '콘텍스트'라 불리는 선택적 인자를 제공한다. bind()를 써서 콜백 함수의 this를 지정할 수 없는 경우를 대비한 일종의 예비책이다.<br>
다음과 같은 함수는 내부적으로 call()이나 apply()로 명시적 바인딩을 대신해준다.
```javascript
function foo(el){
  console.log(el, this.id);
}

var obj = {
  id: "멋진 남자"
};

// 'foo()' 호출 시 'obj'를 'this'로 사용한다.
[1, 2, 3].forEach(foo, obj); // 1 멋진 남자 2 멋진 남자 3 멋진 남자
```
#### 2.2.4 new 바인딩
바인딩 규칙을 설명하려면 자바스크립트의 함수와 객체에 대한 오해 하나를 바로잡아야 한다.<br>
자바스크립트에서 new는 의미상 클래스 지향적인 기능과 아무 상관이 없다. new를 사용하여 호출할 때 자동으로 붙들려 실행되는 평범한 함수다.
> 생성자 Number()함수의 ES5.1명세 - new 표현식의 일부로 호출 시 Number는 생성자이며 새로 만들어진 객체를 초기화한다.

함수 앞에 new가 붙여 생성자 호출을 하면 다음과 같은 일들이 일어난다.
1. 새 객체가 툭 만들어진다.
2. 새로 생성된 객체의 [prototype]이 연결된다.
3. 새로 생성된 객체는 해당 함수 호출 시 this로 바인딩 된다.
4. 이 함수가 자신의 또 다른 객체를 반환하지 않는 한 new와 함께 호출된 함수는 자동으로 새로 생성된 객체를 반환한다.

```javascript
function foo(a){
  this.a = a;
}

var bar = new foo(2);
console.log(bar.a); // 2
```
앞에 new를 붙여 foo()를 호출했고 새로 생성된 객체는 foo 호출시 this에 바인딩 된다. 결국 new는 함수 호출 시 this를 새 객체와 바인딩 하는 방법이면 이것이 'new 바인딩'이다.

***
### 2.3 모든 건 순서가 있는 법
함수를 호출 할때 4가지 this 바인드 규칙이 중복으로 해당할 땐 우선순위가 정해져 있다.
```javascript
// 암시적, 명시적 바인딩 우선순위 테스트
function foo(){
  console.log(this.a);
}

var obj1 = {
  a: 2,
  foo: foo
};

var obj2 = {
  a: 3,
  foo: foo
};

obj1.foo(); // 2
obj2.foo(); // 3

obj1.foo.call( obj2 ); // 3 결과를 보면 명시적 바인딩이 암시적 바인딩보다 우선순위가 높다.
obj2.foo.call( obj1 ); // 2 
```

```javascript
// 암시적, new바인딩 우선순위 테스트
function foo(something){
  this.a = something;
}

var obj1 = {
  foo: foo
}

var obj2 = {};

obj1.foo( 2 ); 
console.log( obj1.a ) // 2

obj1.foo.call( obj2, 3 ); 
console.log( obj2.a ) // 3

var bar = new obj1.foo( 4 );

console.log( obj1.a ); // 2
console.log( bar.a ); // 4. new 바인딩이 암시적 바인딩보다 우선순위가 높다.
```
```javascript
// 하드 바인딩을 이용해 명시적 바인딩과 new 바인딩 우선순위 테스트
function foo(something){
  this.a = something;
}

var obj1 = {};

var bar = foo.bind(obj1);
bar(2);
console.log(obj1.a); // 2

var baz = new bar(3);
console.log(obj1.a); // 2. 3으로 바뀌지 않음.
console.log(baz.a); // 3
```
bar는 obj에 하드 바인딩 됐는데 new bar(3) 실행 후에도 obj1.a 값은 3으로 바뀌지 않고, 대신 obj1에 하드 바인딩 된 bar() 호출은 new로 오버라이드할 수 있다. 

#### 2.3.1 this 확정 규칙
함수 호출부에서 this가 결정되는 규칙을 우선순위 따라 정리해 보자.
```javascript
// 1. new로 함수를(new 바인딩) 호출 했는가? 맞으면 생성된 객체가 this
var bar = new foo(); 

// 2. call과 apply로 함수를 호출(명시적 바인딩), bind 하드 바인딩 내부에 숨경진 형태로 호출됐는가? 맞으면 명시적으로 지정된 객체가 this
var bar = foo.call(obj2);

// 3. 함수를 콘텍스트(암시적 바인딩), 즉 객체를 소유나 포함하는 형태로 호출 했는가? 맞으면 이 콘텍스트 객체가 this
var bar = obj.foo();

// 4. 그외 this는 기본값으로 세팅된다. 
var bar = foo();
```

***
### 2.4 바인딩 예외
특정 바인딩을 의도했는데 실제로는 기본 바인딩 규칙이 적용되는 예외 사례를 알아보자.

#### 2.4.1 this 무시
call, apply, bind 메서드에 첫 번째 인자로 null 또는 undefined를 넘기면 this 바인딩이 무시되고 기본 바인딩이 규칙이 적용된다.
```javascript
function foo(){
  console.log(this.a);
}

var a = 2;

foo.call(null); // 2
```
apply와 bind는 반드시 첫번째 인자로 this 바인딩을 지정해야 한다. 하지만 this가 로직상 아무래도 좋다면 일종의 자리끼움 값으로 null 정도의 값을 전달하는 편이 합리적이다.
```javascript
function foo(a, b){
  console.log("a:" + a + ", b:" + b);
}

// 인자들을 배열 형태로 죽 펼친다.
foo.apply(null, [2, 3]); // a:2, b:3

// 'bind()'로 커링한다.
var bar = foo.bind(null, 2);
bar(3); // a:2, b:3
```
#### 더 안전한 this
null을 애용하는건 약간의 리스크(참조를 잘못하거나 예기치 못한 상황)가 있어 저자는 빈 객체를 쓴다.
```javascript
function foo(a, b){
  console.log("a:" + a + ", b:" + b);
}

// DMZ 객체 생성
var ø = Object.create(null); // Object.create(null)는 {}와 비슷하나 Object.prototype으로 위임하지 않아 {}보다 더 텅빈 객체이다

// 인자들을 배열 형태로 죽 펼친다.
foo.apply(ø, [2, 3]); // a:2, b:3

// 'bind()'로 커링한다.
var bar = foo.bind(ø, 2);
bar(3); // a:2, b:3
```

#### 2.4.2 간접 레퍼런스
유의할 점은 간접 레퍼런스가 생성되는 경우로, 함수를 호출하면 무조건 기본 바인딩 규칙이 적용된다. 할당문에서 빈번하게 발생한다.
```javascript
function foo(){
  console.log(this.a);
}

var a = 2;
var o = {a: 3, foo: foo};
var p = {a: 4};

o.foo();  // 3
(p.foo = o.foo)(); // 2
```
할당 표현식 p.foo = o.foo의 결과값은 원 함수 객체의 레퍼런스이므로 호출부는 예상과 달리 p.foo(), o.foo()가 아니고 foo()이다. 그래서 기본 바인딩 규칙이 적용된다.

#### 2.4.3 소프트 바인딩
암시적/명시적 바인딩 기법을 통해 임의로 this 바인딩을 하는 동시에 전역객체나 undefined가 아닌가 다른 기본 바인딩 값을 세팅할 수 있다면 바랄게 없을 것 같다. 그래서 소프트 바인딩 이라는 유틸리티를 고안했다.
```javascript
if (!Function.prototype.softBind) {
    Function.prototype.softBind = function(obj) {
        var fn = this,
        // 커링된 인자는 죄다 포착한다.

            curried = [].slice.call( arguments, 1 ),
            bound = function bound() {
                return fn.apply(
                    (!this ||
                        (typeof window !== "undefined" &&
                            this === window) ||
                        (typeof global !== "undefined" &&
                            this === global)
                    ) ? obj : this,
                    curried.concat.apply( curried, arguments )
                );
            };
        bound.prototype = Object.create( fn.prototype );
        return bound;
    };
}

function foo(){
  console.log("name: " + this.name);
}

var obj = {name: "obj"},
    obj2 = {name: "obj2"},
    obj3 = {name: "obj3"};

var fooOBJ = foo.softBind(obj);

fooOBJ(); // name: obj

obj2.foo = foo.softBind(obj);
obj2.foo(); // name: obj2  <- 여기 주목!! (암시적 바인딩)

fooOBJ.call(obj3); // name: obj3  <- 여기 주목!! (명시적 바인딩)

setTimeout(obj2.foo, 10);
// name: obj  <- 소프트 바인딩 적용. (기본바인딩)
```
소프트 바인딩이 탑재된 foo() 함수는 this를 obj2나 obj3으로 수동 바인딩 할 수 있고 기본 바인딩 규칙이 적용되어야 할때 obj로 되돌린다.

***
### 2.5 어휘적 this
화살표 함수(ES6)는 지금까지 살펴본 4가지 규칙 대신 에두른 스코프(함수 또는 전역)를 보고 this를 알아서 바인딩 한다.
```javascript
function foo(){
  // 화살표 함수를 반환한다.
  return (a) => {
          // 여기 'this'는 어휘적으로 'foo()'에서 상속된다.
          console.log(this.a);
  };
}

var obj1 = {
  a: 2
};

var obj2 = {
  a: 3
};
var bar = foo.call(obj1); // foo() 호출 당시 this를 무조건 어휘적으로 포착
bar.call(obj2); // 2. 3이 아니다!
```
foo() 내부에서 생성된 화살표 함수는 foo() 호출 당시 this를 무조건 어휘적으로 포착한다. 화살표 함수의 어휘적 바인딩은 절대로(심지어 new로도!) 오버라이드할 수 없다.<br>

화살표 함수는 이벤트 처리기나 타이머등의 콜백에 가장 널리 쓰인다.
```javascript
function foo(){
  setTimeout(() => {
    // 여기서 'this'는 어휘적으로 'foo()'에서 상속된다.
    console.log(this.a);
  },100);
}

var obj = {
  a: 2
};

foo.call(obj); // 2
```
화살표 함수는 this를 확실히 보장하는 수단으로 bind()를 대체하고 끌리지만, 렉시컬 스코프를 쓰겠다고 기존의 this 체계를 포기하는 형국이다.
ES6 이전에도 화살표 함수의 기본 기능과 크게 다르지 않은, 많이 쓰이던 패턴이 있었다.
```javascript
function foo(){
  var self = this; // 'this'를 어휘적으로 포착한다.
  setTimeout(function(){
    console.log(self.a);
  },100);
}

var obj = {
  a: 2
};

foo.call(obj); // 2
```
self = this나 화살표 함수 모두 bind() 대신 사용하는 좋은 해결책이지만 골치아픈 this에서 도망치려는 꼼수이다.
필요하면 bind()까지 포함한 완전한 this 스타일의 코드를 구사하되 sefl=this나 화살표 함수 같은 '어휘적 this'꼼수는 삼가야 한다.

