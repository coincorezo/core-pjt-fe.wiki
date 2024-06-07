# Javascript와 Typescript

Javascript와 Typescript의 가장 핵심적인 차이는 <u>타입</u>이 있느냐 없느냐 차이이다.

``` js
const a = 1;
const b = 2;

const c = a + b;
```

``` ts
const a:number = 1;
const b:number = 2;

const c:number = a + b
```

Javascript는 변수를 선언할 때 자료형을 명시하지 않아도 된다.  
Typescript는 변수 옆에 자료형을 명시해야 한다. 이걸 바로 <u>타입</u>이라고 한다.

---

# `type`과 `interface`

객체 타입을 정의하는데 사용

- `interface`는 원시 자료형에 대한 타입 선언 불가능 (인터페이스는 객체 형태)

``` ts
interface User {
  name: string
  age: number
}
```

``` ts
// Username의 type은 string
type Username = string

// 정해진 입력 값을 받을 수 있다. (UserType은 'member' 또는 'admin' 만 가질 수 있다.)
type UserType = 'member' | 'admin'
```
