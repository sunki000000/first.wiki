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