### B.1 동적 스코프
```javascript
function foo(){
  console.log(a); // 동적 스코프라면.. 2가 아니라 3
}

function bar(){
  var a = 3;
  foo(); // 동적 스코프라면.. foo()는 bar()안에서 호출되었으므로 엔진은 bar()의 스코프에서 변수를 찾음  
}

var a = 2;

bar();
```

> 자바스크립트는 동적 스코프는 사용하지 않지만 this 메커니즘이 동적 스코프와 비슷하다.

* 렉시컬 스코프는 작성할 때, 동적 스코프(this)는 런타임에 결정된다.
* 렉시컬 스코프는 어디서 함수가 선언 되었는지 관련 있지만, 동적 스코프(this)는 어디서 함수가 호출됐는지와 관련 있다.

***

### B.2 폴리필링 블록 스코프
ES6에서 키워드 `let`을 지원하게되면서 자바스크립트도 완전히 제한 없는 블록 스코핑을 지원하게 됐다. 
```javascript
// ES6환경. let을 사용한 블록 스코핑
{
  let a = 2;
  console.log(a); //2
}
console.log(a) // ReferenceError
```

ES6 이전 환경에서 블록 스코프를 사용하고 싶다면 어떻게 할까?
```javascript
// ES6이전 환경.
try{throw 2}catch(a){
  console.log(a); //2
}
console.log(a);  // ReferenceError
```
catch문이 ES6이전 환경에서도 블록 스코프 역활을 할 수 있었다.<br>
ES6 환경으로 넘어갈 때 권하는 방식은 변형 컴파일러를 통해 ES5 호환 코드로 변경해서 사용하는 것이다.

#### B.2.1 트레이서
구글은 트레이서라는 프로젝트를 진행하고 있다. ES6특성을 변형 컴파일해서 ES6 이전 환경에서 이용하게 하는 것이다.<br>
http://google.github.io/traceur-compiler/demo/repl.html
```javascript
// 앞의 못생긴 코드를 트레이서에서 생성한다면..
{
  try {
    throw undefined;
  } catch(a) {
   a = 2;
   console.log(a); // 2
  }
}
console.log(a); // ReferenceError
```

#### B.2.2 암시적 블록 vs 명시적 블록
블록 스코프를 활용하며 단점을 최소화하는 대안적인(`let`선언문과 비교하여) `let`블록 또는 `let`구문 활용법을 살표보자.<br>
`let`구문은 자신의 스코프에 해당하는 명시적은 블록을 생성한다. 명시적 블록은 알아보기 쉽고 리펙토링도 쉽다.<br>
문제는 ES6에서 지원하지 않는다는 것이다.
```javascript
let(a = 2){
  console.log(a); //2  //ES6 미지원. SyntaxError
}
console.log(a) //2
```
두가지 해결법 중 하나는 ES6에서 유효한 문법을 사용해 서식을 만들고 그에 따라 코딩하는 습관을 들이는 것이다.<br> 
다른 하나는 명시적 `let`블록을 사용하고 도구를 이용해 유효한 코드로 전환하는 것이다.<br> 
let-er(빌드 단계 변경 컴파일러로 let구문형태를 찾아 변형하는 일을 한다) 라는 도구를 만들어 해결하면 try/catch 같은 폴링필링 꼼수를 사용하지 않고도 ES6규약 코드로 변경한다.
```javascript
// let-er로 ES6규약 준수 코드로 변경?
{
  let a = 2;
  console.log(a); //2
}
console.log(a) // ReferenceError
```

#### B.2.3 성능
`try/catch` 성능이 느리다. 언제까지 느릴지 추정이 어렵다.(크롬팀의 의해 개선될 수도 있음)<br>
`IIFE`(즉시 실행 함수 표현)사용해서 스코프를 생성하지 않는 이유는? 특정 코드를 함수로 감싸면 내부 코드 속의 `this, return, break, continue` 같은 명령의 의미가 달라진다. 따라서 대체물이 될수 없고 특정 상황에서 오직 수동으로 수정해 사용해야 한다.<br>
**블록 스코핑을 원한다면 도구를 이용하고 아니라면 계속 `var`를 사용해서 코딩하면 된다!**

***

### B.3 렉시컬 this
ES6에서는 this와 렉시컬 스코프를 중요한 방식으로 연결한다.<br> 
ES6는 '화살표 함수'라는 특별한 함수 선언문 문법을 추가했다.
```javascript
var foo = a => {  // function키위드를 => 로 줄임.
  console.log(a);
};
foo(2) //2
```
화살표 함수는 키보드 몇번 덜 치는 것보다 중요한 요소가 있다.

```javascript
var obj = {
  id: "awesome",
  cool: function coolFn(){
    console.log(this.id);
  }
  
};

var id = "not awesome"
obj.cool(); // awesome
setTimeout(obj.cool, 100) // not awesome
```
위 코드의 문제점은 cool()함수에 묶인 this가 사라진다. 이 문제를 해결할 방법은 `var = self = this;` 다.
```javascript
var obj = {
  count: 0,
  cool: function coolFn(){
    var self = this;
    
    if(self.count < 1){
      setTimeout(function timer(){
        self.count++;
        console.log("awesome?");
      }, 100);
    }
  }
};

obj.cool(); // awesome?
```
렉시컬 스코프와 클로저를 이용해 얻을 수 있는 `self`를 사용하면 `this`바인딩이 어떻게 되는지에 대한 고민이 사라져 버린다.<br>
ES6는 장황하고 반복적인으로 써야하는 문제를 고치기 위해 화살표 함수는 '렉시컬 this'라고 부르는 개념을 도입했다.
```javascript
var obj = {
  count: 0,
  cool: function coolFn(){
    if(this.count < 1){
      setTimeout( () => { // arrow-function ftw?
        this.count++;
        console.log("awesome?");
      }, 100);
    }
  }
};

obj.cool() // awesome?
```

화살표 함수는 this 바인딩과 연계될 때는 일반 함수처럼 작동 하지 않는다. 화살표 함수는 모든 this 바인딩에 대한 일반 규칙을 폐기하고, 대신 자신 가까이의 둘러싼 렉시컬 스코프에서 this 값을 받아온다. 그래서 앞의 코드에서 화살표 함수는 this 바인딩이 해제되는 일 없이 cool() 함수의 this 바인딩을 승계한다. <br>
저자의 생각엔 화살표 함수는 코드를 짧게 쓰는 용도도 있지만 'this 바인딩' 규칙과 '렉스컬 스코프' 규칙을 착각하고 혼합해 쓰는 개발자들의 흔한 실수를 성문화하여 언어의 문법으로 받아들인 것 뿐이다.

```javascript
var obj = {
  count: 0,
  cool: function coolFn(){
    if(this.count < 1){
      setTimeout( function timer(){
        this.count++; // 'this' is safe
        // because of 'bind(...)'
        console.log("more awesome");
      }.bind(this), 100); // look, 'bind()'!
    }
  }
};

obj.cool(); // moer awesome
```
화살표 함수의 새로운 동작인 렉시컬 this를 선호하든, 이미 증명된 bind()함수를 선호하든 화살표 함수가 단순히 'function'의 줄임말은 아니다. 키워드 function과 화살표 함수의 작용방식의 차이점을 배우고 이해해야 필요할 때 사용할 수 있다.