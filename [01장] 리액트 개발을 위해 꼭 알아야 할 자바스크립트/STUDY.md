# [01장] 리액트 개발을 위해 꼭 알아야 할 자바스크립트

## Javascript의 데이터 타입

### 원시 타입 (Primitive)

객체가 아닌 다른 모든 타입을 의미한다. 객체가 아니므로 이러한 타입들은 메서드를 갖지 않는다. ES2020와 같은 자바스크립트에서는 총 7개의 원시타입이 있다.

- `Boolean`
  - 참(`true`)과 거짓(`false`)만을 가질 수 있는 데이터 타입이며 주로 조건문에서 많이 쓰임
  - `truthy`, `falsy` 값이 존재
  - 
- `null`
  - 아직 값이 없거나 비어 있는 값을 표현할 때 사용
  - 특별한 점은 다른 원시값과 다르게 `typeof`로 `null`을 확인했을 때 해당 타입이 아닌 `object`라는 결과가 반환된다는 것
  - `undefined`는 선언됐지만 할당되지 않은 값이고, `null`은 명시적으로 비어 있음을 나타내는 값
- `undefined`
  - 선언한 후 값을 할당하지 않은 변수 또는 값이 주어지지 않은 인수에 자동으로 할당되는 값
  - 후술한 원시값 중 `null`과 `undefined`는 오직 각각 null과 undefined라는 값만 가질 수 있으며, 그 밖의 타입은 가질 수 있는 값이 두 개 이상(`boolean`의 `true`, `false`와 같이) 존재
- `Number`
- `String`
- `Symbol`
  - `Symbol`함수에 같은 인수를 넘겨주더라도 이는 동일한 값으로 인정되지 않음
  - 동일한 값을 사용하기 위해서는 `Symbol.for`을 사용해야함
- `Bigint`
  - ES2020에 새로 나왔으며, `Number`의 상위호환

### 객체 타입 (Object)

앞서 7가지 원시 타입 이외의 모든 것. 즉, 자바스크립트를 이루고 있는 대부분의 타입이 바로 객체 타입이다. 여기에는 배열, 함수, 정규식, 클래스 등이 있다. 객체 타입은 참조를 전달한다고 해서 참조 타입으로 불린다.
 즉, 육안으로 참조하는 부분이 같아 보여도 참조가 다르면 `false`가 반환된다.

- `object`

## 값을 저장하는 방식의 차이

원시 타입과 객체 타입의 가장 큰 차이점은 **값을 저장하는 방식**이다. 원시 타입은 불변 형태의 값으로 저장된다. 그리고 이 값은 변수 할당 시점에 메모리 영역을 차지하고 저장된다.

#### 예제 코드

```javascript
let hello = 'hello world';
let hi = hello;

console.log(hello === hi); // true
```

당연히 이 두 값을 비교하면 `true`가 나온다. `hello`의 `'hello world'`라는 값이 `hi`에 복사해 전달됐기 때문이다. 값을 비교하기 때문에, 값을 전달하는 방식이 아닌 각각 선언하는 방식으로도 동일한 결과를 볼 수 있다.

반면 객체는 프로퍼티[^property]를 삭제, 추가, 수정할 수 있으므로 원시값과 다르게 변경 가능한 형태로 저장되며, 값을 복사할 때도 값이 아닌 참조를 전달하게 된다.

#### 예제 코드

```javascript
var hello = {
  greet: 'hello, world',
}

var hi = {
  greet: 'hello, world',
}

console.log(hello === hi) // 동등 비교 시 false가 나옴
console.log(hello.greet === hi.greet) // 원시값인 내부 속성값을 비교하면 동일함
```

객체는 값을 저장하는게 아니라 참조를 저장하기 때문에 앞서 동일하게 선언했던 객체라 하더라도 저장하는 순간 다른 참조를 바라보기 때문에 `false`를 반환하게 된다. 따라서, 자바스크립트 개발자는 항상 객체 간에 비교가 발생하면, 이 객체 간의 비교는 우리가
이해하는 내부의 값이 같다 하더라도 결과는 대부분 `true`가 아닐 수 있다는 것을 인지해야 한다.

## Javascript의 또 다른 비교 공식 `Object.is`

두 개의 인수를 받으며, 이 인수 두 개가 동일한지 확인하고 반환하는 메서드다. `Object.is`가 `==`나 `===`와 다른 점은 다음과 같다.

- `==` vs `Object.is`: `==` 비교는 같음을 비교하기 전에 양쪽이 같은 타입이 아니라면 비교할 수 있도록 강제로 형변환을 한 후에 비교한다. 따라서 `5 == '5'`와 같이 형변환 후에 값이 동일하다면 `==`는 `true`를 반환한다. 하지만 `Object.is`는 이러한 작업을 하지 않는다. 즉, `===`와 동일하게 타입이 다르면 그냥 `false`다.
- `===` vs `Object.is`: 흡사하지만 `NaN`비교와 `+0, -0` 비교시에만 다르다.

## 리액트에서의 동등 비교

리액트에서 사용하는 동등 비교는 `==`나 `===`가 아닌 `Object.is`다. `Object.is`는 ES6에서 제공하는 기능이기 때문에 리액트에서는 이를 구현한 폴리필(Pollyfill)[^Pollyfill]을 함께 사용한다.

#### 예제 코드

```javascript
// flow로 구현되어 있어 any가 추가됨. flow에서 any는 ts와 동일하게 어떠한 값도 받을 수 있는 타입을 의미
function is(x: any, y: any) {
  return (
    (x === y && (x !== 0 || 1 / x === 1 / y)) || (x !== x && y !== y) // eslint-disabled-line no-self-compare
  )
}

// 런타임에 Object.is가 있다면 그걸 사용하고 아니면 위 함수를 사용 (인터넷 익스플로러에는 Object.is가 없기 때문에 폴리필을 넣어준 것)
const objectIs: (x: any, y: any) => boolean = typeof Object.is === 'function' ? Object.is : is

export default objectIs
```

리액트에서는 이 `objectIs`를 기반으로 동등 비교를 `shallowEqual`이라는 함수를 만들어 사용한다. 이`shallowEqual`은 의존성 비교 등 리액트의 동등 비교가 필요한 다양한 곳에서 사용된다.

#### 예제 코드

```javascript
import is from './objectIs';
import hasOwnProperty from './hasOwnProperty'; // 객체에 특정 프로퍼티가 있는지 확인하는 메서드

/**
 * 주어진 객체의 키를 순회하면서 두 값이 엄격한 동등성을 가지는지를 확인하고,
 * 다른 값이 있다면 false를 반환한다. 만약 두 객체 간에 모든 키의 값이 동일하다면
 * true를 반환한다.
 */
function shallowEqual(objA: mixed, objB: mixed): boolean {
  if (is(objA, objB)) {
    return true;
  }

  if (
    typeof objA !== 'object' ||
    objA === null ||
    typeof objB !== 'object' ||
    objB === null
  ) {
    return false;
  }

  // 각 키 배열을 꺼낸다.
  const keysA = Object.keys(objA);
  const keysB = Object.keys(objB);

  // 배열의 길이가 다르면 false
  if (keysA.length !== keysB.length) {
    return false;
  }

  // A의 키를 기준으로, B에 같은 키가 있는지, 그리고 그 값이 같은지 확인
  for (let i = 0; i < keysA.length; i++) {
    const currentKey = keysA[i];
    if (
      !hasOwnProperty.call(objB, currentKey) ||
      // $FlowFixMe[incompatible-use] lost refinement of `objB`
      !is(objA[currentKey], objB[currentKey])
    ) {
      return false;
    }
  }

  return true;
}

export default shallowEqual;
```

요약하자면 `Object.is`로 먼저 비교를 수행한 다음에 `Object.is`에서 수행하지 못하는 비교, 즉 객체 간 얕은 비교를 한 번 더 수행하는 것을 알 수 있다. 객체 간 얕은 비교란 객체의 첫 번째 깊이에 존재하는 값만 비교한다는 것을 의미한다.
얕은 비교까지만 구현한 이유는 다음 예제 코드를 보면 알 수 있다.

### 예제 코드

```javascript
type Props = {
  hello: string
}

function HelloComponent(props: Props) {
  return <h1>{props.hello}</h1>
}

function App() {
  return <HelloComponent hello='hi!' />
}
```

위 코드에에서 `props`[^props]는 객체다. 기본적으로 리액트는 `props`에서 꺼내온 값을 기준으로 렌더링[^rendering]을 수행하기 때문에 일반적인 케이스에서는 얕은 비교로도 충분할 것이다. 이러한 특성을 안다면 `props`에 또 다른 객체를 넘겨준다면 리액트 렌더링이 예상치 못하게 작동한다는 것을 알 수 있다.

## 함수

### 함수를 정의하는 4가지 방법

#### 함수 선언문

가장 일반적으로 사용하는 함수다. 표현식이 아닌 일반 문으로 분류된다. 표현 식이란 무언가 산출하는 구문을 의미한다.

```javascript
function add(a, b) {
  return a + b
}
```

위의 예시에서는 어떠한 값도 표현되지 않았으므로 표현식이 아닌 문으로 표현된다. 하지만 선언 후 변수에 함수를 할당하면 표현식처럼 보이게 된다. 자바스크립트에서는 문맥에 따라 이걸 문이 아닌 표현식으로 해석하는 경우가 있다. 따라서 변수로 선언된 형태의 함수 리터럴은 코드 문맥에 따라 선언문이 될수도, 표현식이 될수도 있는 것을 자각하고 있어야 한다.

#### 함수 표현식

'일급 객체'라는 개념을 알고 있어야 한다. 일급 객체란, 다른 객체들에 일반적으로 적용 가능한 연산을 모두 지원하는 객체를 의미한다. 자바스크립트에서 함수가 일급 객체다. 함수는 다른 함수의 매게변수, 반환값 그리고 할당도 가능하기 때문이다.

```javascript
// 단순 예시 코드이므로, 현업에서는 금기시 된 코드 형태다. 참고용으로만.
const sum = function add(a, b) => {
  console.log(arguments.callee.name)
  return a + b
}

sum(10, 24)
add(10, 24) // Uncaught ReferenceError: add is not defined
```
위 함수 표현식 예제를 살펴보면 `sum`이 실사용도인 것을 알 수 있다. `add`는 실 함수 내부에서만 유효한 식별자일 뿐, 함수 외부 호출에는 사용할 수 없는 식별자다. 따라서 함수 표현식에서 함수에 이름을 주는 것은 함수 호출에 도움이 안되는 요소임을 알 수 있다.

#### 함수 표현식과 선언식의 차이

가장 큰 차이점은 호이스팅[^hoisting]의 여부다. 함수의 호이스팅이란, 함수 선언문이 마치 코드 맨 앞단에 작성된 것처럼 작동하는 자바스크립트의 특징을 의미한다.

```javascript
hello()

function hello() {
  console.log('hello')
}

hello()
```

함수를 선언한 `hello`는 코드 중간에 있음에도 불구하고, 맨 앞에서 호출한 `hello()`는 어떠한 에러도 없이 그리고 마치 함수가 미리 만들어지기라도 한 것 처럼 정상적인 함수의 작동을 한다. 함수의 호이스팅은 함수에 대한 선언을 실행 전에 미리 메모리에 등록하는 작업을 의미한다. 함수의 호이스팅 덕분에 함수 선언문이 미리 메모리에 등록됐고 코드의 순서에 상관없이 정상적으로 함수를 호출할 수 있게 된 것이다.

반면 함수 표현식은 함수를 변수에 할당했다. 변수도 마찬가지로 호이스팅이 발생한다. 그러나 함수의 호이스팅과는 다르게 호이스팅이 되는 시점에서 `var`의 경우에는 `undefined`로 초기화한다는 차이가 있다.

```javascript
console.log(typeof hello === 'undefined') // true

hello() // Uncaught TypeError: hello is not a function

var hello = function () {
  console.log('hello')
}

hello()
```


[^property]: 객체 내부에 존재하는 '키(Key)와 값(Value)'으로 구성된 속성(`{ key: value }`)을 의미합니다.
[^Pollyfill]: 구형 환경에서 지원하지 않는 최신 기능(메서드, API 등)을 대신 구현해 채워 넣는 코드(`Object.is`처럼 ES6 이상에서 추가된 기능을 구형 환경에서도 쓰기 위해 사용)
[^props]: 부모 컴포넌트가 자식 컴포넌트에 전달하는 읽기 전용 데이터 객체로, 컴포넌트 내부에서 직접 수정하지 않는 것이 원칙이다.
[^rendering]: 컴포넌트의 현재 `props`와 상태(`state`)를 바탕으로 UI(가상 DOM 등)를 계산해 실제 화면에 반영하는 과정이다.
[^hoisting]: 코드 실행 전 변수, 함수 선언이 스코프 최상단으로 끌어올려진 것처럼 동작하는 현상으로, 함수 선언문은 함수 선언 전 호출이 가능하지만 함수 표현식(`let`, `const`)은 변수 초기화 전 접근 시 에러가 발생할 수 있다.
