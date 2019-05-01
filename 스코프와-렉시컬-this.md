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
ES6에서 키워드 `let`을 지원하면서 자바스크립트도 완전히 제한 없는 블록 스코핑을 지원하게 됐다. 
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
ES6 환경으로 넘어갈 때 권하는 방식은 ES6 이전 환경에서 ES6로 이행하는 기간 동안 변형 컴파일러를 통행 ES6 코드를 ES5 호환 코드로 변경해서 사용하는 것이다.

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

