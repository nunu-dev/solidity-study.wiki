# Crypto Zombie

솔리디티를 게임으로 학습할 수 있는 서비스. 크립토 키티를 본뜬 크립토 좀비를 만들면서 솔리디티의 문법과 구조, 사용법에 대해 익힐 수 있다.

## Contents

- [체크리스트](#%EC%B2%B4%ED%81%AC%EB%A6%AC%EC%8A%A4%ED%8A%B8)

## <a name="Chapter1">Chapter1</a>

### Contract

* 컨트랙트는 이더리움 어플리케이션의 기본적인 구성 요소이며 모든 변수와 함수는 특정 컨트랙트에 속한다. 즉, 컨트랙트는 모든 프로젝트의 시작 지점이다.
* 모든 솔리디티 소스 코드는 version pragma로 시작 해야하는데, 이는 솔리디티 버전 선언이다. 이 설정을 통해 새로운 컴파일러 버전이 나와도 기존 코드가 깨지지 않는다.
* 버전 뒤의 세미콜론을 잊지 않도록 하자

```sol
// 솔리디티 버전
pragma solidity ^0.4.19;

// 컨트랙트
contract HelloWorld {
    ...user code
}
```

### 상태 변수 & 정수

- 상태 변수는 컨트랙트 저장소에 영구적으로 저장된다. 즉, 이더리움 블록체인에 기록된다는 뜻
- 데이터베이스에 데이터를 쓰는 것과 동일하다.
- 아래의 예제 컨트랙트는 myUnsignedInteger라는 uint를 생성하여 100이라는 값을 배정한 것이다.

```sol
contract Example {
    // 이 변수는 블록체인에 영구적으로 저장된다.
    uint myUnsignedInteger = 100;
}
```

#### 부호 없는 정수 : uint

- uint 자료형은 부호 없는 정수로, 값이 음수가 아니어야한다는 의미이다.
- 부호가 있는 정수를 위한 int 자료형도 있다.
- 참고: 솔리디티에서 uint는 실제로 uint256(256비트)를 나타내며, uint8, uint16, uint32등이 있다.

### 수학 연산

- **덧셈** : x + y
- **뺄셈** : x - y
- **곱셈** : x * y
- **나눗셈** : x / y
- **나머지** : x % y
- **지수연산** : x ** y (즉, x^y)

### 구조체

- 솔리디티에서는 구조체를 제공하며, 이를 통해 복잡한 자료형을 생성할 수 있다.
- 참고: 아래 예제에서 string을 사용했는데, string은 임의의 길이를 가진 UTF-8 데이터를 위해 활용된다.
- (ex) string greeting = "Hello world!")

```sol
struct Person {
  uint age;
  string name;
}
```

### 배열

- 동일한 성격을 가진 데이터의 모음이 필요할때 배열을 사용하면 된다.
- 솔리디티에는 **동적 배열**과 **정적 배열** 두 가지 종류의 배열이 있다.

```sol
// 2개의 원소를 담을 수 있는 고정 길이의 배열:
uint[2] fixedArray;
// 또다른 고정 배열으로 5개의 스트링을 담을 수 있다:
string[5] stringArray;
// 동적 배열은 고정된 크기가 없으며 계속 크기가 커질 수 있다:
uint[] dynamicArray;
```

- 또한 **구조체의 배열**을 생성할 수도 있다. 이전 챕터의 **Person 구조체**를 이용하면 아래와 같이 사용이 가능하다.
- 상태 변수는 블록체인에 영구적으로 저장되므로, 구조체의 동적 배열을 생성하면 마치 데이터베이스처럼 컨트랙트에 구조화된 데이터를 저장하는데 유용하다.

```sol
Person[] people; // 이는 동적 배열로, 원소를 계속 추가할 수 있다.
```

#### Public 배열

- public으로 배열을 선언할 수 있다.
- 솔리디티는 이런 배열을 위하여 getter 메소드를 자동적으로 생성한다.
- 다른 컨트랙트들이 이 배열을 읽을 수 있게되지만 쓸 수는 없다.
- 공개 데이터를 저장할 때 유용한 패턴이다.

```sol
Person[] public people;
```

### 함수 선언

- 함수는 아래와 같이 선언한다.
- 함수 내의 인자는 _(언더바)를 붙여서 전역 변수와 구분하는 것이 관례이다.

```sol
// 선언
function eatHamburgers(string _name, uint _amount) {
    ...user code
}

// 호출
eatHamburgers("vitalik", 100);
```

### 구조체와 배열 활용

- 아래의 코드는 이전에 생성했던 person과 public person 배열이다

```sol
struct Person {
  uint age;
  string name;
}

Person[] public people;
```

- 이제 새로운 person을 생성하고 people 배열에 추가하는 방법이다.
- 참고: array.push()는 원소를 배열의 끝에 추가해서 모든 원소가 순서를 유지하도록 한다.

```sol
/* 두줄로 표현 */
Person satoshi = Person(172, "Satoshi"); // 새로운 사람을 생성한다:
people.push(satoshi); // 이 사람을 배열에 추가한다:

/* 한줄로 표현 */
people.push(Person(16, "Vitalik"));
```

### Private/Public 함수

- 솔리디티에서 함수는 기본적으로 public으로 선언된다.
- 그러나 이는 공격에 취약해 질 수 있으므로 바람직하지 못하다. 따라서 기본적으로 함수를 private로 선언하고, 공개할 함수만 public으로 선언하는것이 좋다.
- private 함수도 함수의 인자와 동일하게 _(언더바)로 시작하는것이 관례이다.
- private 함수를 선언하는 방법은 아래와 같다.

```sol
uint[] numbers;

function _addToArray(uint _number) private {
  numbers.push(_number);
}F
```

### 함수 더 알아보기

#### 반환값

- 솔리디티에서 함수 선언은 반환값 종류를 포함한다
- **return이 아니라 returns** 인것에 유의하자.
- 따라서 함수에서 어떤 값을 반환 받으려면 아래와 같이 선언해야한다

```sol
string greeting = "What's up dog";

function sayHello() public returns (string) {
  return greeting;
}
```

#### 함수 제어자

- 앞서 보았던 sayHello 함수는 어떤 값을 변경하거나 무언가를 쓰지 않는다.
- 그러면 이 경우에는 함수를 view함수로 선언해야한다. 이는 함수가 데이터를 보기만 하고 변경하지 않는다는 뜻이다.

```sol
function sayHello() public view returns (string) {}
```

- 솔리디티는 pure 함수도 가지고 있는데, 이는 함수가 앱에서 어떤 데이터도 접근하지 않는다는 뜻이다.
- 아래 예제는 앱에서 읽는것도 하지 않고, 다만 반환값이 함수에 전달된 인자값에 따라서 달라진다.

```sol
function _multiply(uint a, uint b) private pure returns (uint) {
  return a * b;
}
```

### Keccak256과 형 변환

- 우리가 스마트 컨트랙트 로직내에서 랜덤값을 얻기를 원한다면, SHA3의 한 버전인 keccak256을 사용하면 된다.
- solidity는 keccak256를 내장함수로 가지고 있다.
- keccak256는 의사난수 발생기이다.
-

```sol
//6e91ec6b618bb462a4a6ee5aa2cb0e9cf30f7a052bb467b0ba58b8748c00d2e5
keccak256("aaaab");
//b1f078126895a1424524de5321b339ab00408010b7cf0e6ed451514981e58aa9
keccak256("aaaac");
```