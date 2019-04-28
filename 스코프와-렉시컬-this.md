```javascript
 function foo(){
  console.log(a); // 동적 스코프를 사용했다면 2가 아니라 3
}

function bar(){
  var a = 3;
  foo();
}

var a = 2;

bar();
```