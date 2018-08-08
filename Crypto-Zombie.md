# Crypto Zombie

솔리디티를 게임으로 학습할 수 있는 서비스. 크립토 키티를 본뜬 크립토 좀비를 만들면서 솔리디티의 문법과 구조, 사용법에 대해 익힐 수 있다.

## Contents
  - [Chapter1: 솔리디티와 스마트컨트랙트 기본 Part 1](#chapter1-%EC%86%94%EB%A6%AC%EB%94%94%ED%8B%B0%EC%99%80-%EC%8A%A4%EB%A7%88%ED%8A%B8%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8-%EA%B8%B0%EB%B3%B8-part-1)
    - [Contract](#contract)
    - [상태 변수와 정수](#%EC%83%81%ED%83%9C-%EB%B3%80%EC%88%98%EC%99%80-%EC%A0%95%EC%88%98)
      - [부호 없는 정수(uint)](#%EB%B6%80%ED%98%B8-%EC%97%86%EB%8A%94-%EC%A0%95%EC%88%98uint)
    - [수학 연산](#%EC%88%98%ED%95%99-%EC%97%B0%EC%82%B0)
    - [구조체](#%EA%B5%AC%EC%A1%B0%EC%B2%B4)
    - [배열](#%EB%B0%B0%EC%97%B4)
      - [Public 배열](#public-%EB%B0%B0%EC%97%B4)
    - [함수 선언](#%ED%95%A8%EC%88%98-%EC%84%A0%EC%96%B8)
    - [구조체와 배열 활용](#%EA%B5%AC%EC%A1%B0%EC%B2%B4%EC%99%80-%EB%B0%B0%EC%97%B4-%ED%99%9C%EC%9A%A9)
    - [Private/Public 함수](#privatepublic-%ED%95%A8%EC%88%98)
    - [함수 더 알아보기](#%ED%95%A8%EC%88%98-%EB%8D%94-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0)
      - [반환값](#%EB%B0%98%ED%99%98%EA%B0%92)
      - [함수 제어자](#%ED%95%A8%EC%88%98-%EC%A0%9C%EC%96%B4%EC%9E%90)
    - [Keccak256과 형 변환](#keccak256%EA%B3%BC-%ED%98%95-%EB%B3%80%ED%99%98)
      - [형 변환](#%ED%98%95-%EB%B3%80%ED%99%98)
    - [이벤트](#%EC%9D%B4%EB%B2%A4%ED%8A%B8)
    - [web3 예제](#web3-%EC%98%88%EC%A0%9C)
  - [Chapter2: 솔리디티와 스마트컨트랙트 기본 Part 2](#chapter2-%EC%86%94%EB%A6%AC%EB%94%94%ED%8B%B0%EC%99%80-%EC%8A%A4%EB%A7%88%ED%8A%B8%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8-%EA%B8%B0%EB%B3%B8-part-2)
    - [매핑과 주소](#%EB%A7%A4%ED%95%91%EA%B3%BC-%EC%A3%BC%EC%86%8C)
      - [주소](#%EC%A3%BC%EC%86%8C)
      - [매핑(Mapping)](#%EB%A7%A4%ED%95%91mapping)
    - [Msg.sender](#msgsender)
    - [Require](#require)
    - [상속](#%EC%83%81%EC%86%8D)
    - [import](#import)
    - [Storage vs Memory](#storage-vs-memory)
    - [함수 접근 제어자 더 알아보기](#%ED%95%A8%EC%88%98-%EC%A0%91%EA%B7%BC-%EC%A0%9C%EC%96%B4%EC%9E%90-%EB%8D%94-%EC%95%8C%EC%95%84%EB%B3%B4%EA%B8%B0)
      - [internal과 external](#internal%EA%B3%BC-external)
    - [다른 컨트랙트와 상호작용하기](#%EB%8B%A4%EB%A5%B8-%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8%EC%99%80-%EC%83%81%ED%98%B8%EC%9E%91%EC%9A%A9%ED%95%98%EA%B8%B0)
    - [인터페이스 활용하기](#%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-%ED%99%9C%EC%9A%A9%ED%95%98%EA%B8%B0)
    - [다수의 반환값 처리하기](#%EB%8B%A4%EC%88%98%EC%9D%98-%EB%B0%98%ED%99%98%EA%B0%92-%EC%B2%98%EB%A6%AC%ED%95%98%EA%B8%B0)
    - [if 문](#if-%EB%AC%B8)
  - [Chapter3: 솔리디티와 스마트컨트랙트 고급 Part1](#chapter3-%EC%86%94%EB%A6%AC%EB%94%94%ED%8B%B0%EC%99%80-%EC%8A%A4%EB%A7%88%ED%8A%B8%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8-%EA%B3%A0%EA%B8%89-part1)
    - [컨트랙트의 불변성](#%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8%EC%9D%98-%EB%B6%88%EB%B3%80%EC%84%B1)
    - [소유 가능한 컨트랙트](#%EC%86%8C%EC%9C%A0-%EA%B0%80%EB%8A%A5%ED%95%9C-%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8)
      - [OpenZeppelin의 Ownalble 컨트랙트](#openzeppelin%EC%9D%98-ownalble-%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8)
    - [함수 제어자](#%ED%95%A8%EC%88%98-%EC%A0%9C%EC%96%B4%EC%9E%90-1)
    - [가스(Gas)](#%EA%B0%80%EC%8A%A4gas)
      - [가스 - 이더리움 DApp이 사용하는 연료](#%EA%B0%80%EC%8A%A4---%EC%9D%B4%EB%8D%94%EB%A6%AC%EC%9B%80-dapp%EC%9D%B4-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94-%EC%97%B0%EB%A3%8C)
      - [가스는 왜 필요한가?](#%EA%B0%80%EC%8A%A4%EB%8A%94-%EC%99%9C-%ED%95%84%EC%9A%94%ED%95%9C%EA%B0%80)
      - [가스를 아끼기 위한 구조체 압축](#%EA%B0%80%EC%8A%A4%EB%A5%BC-%EC%95%84%EB%81%BC%EA%B8%B0-%EC%9C%84%ED%95%9C-%EA%B5%AC%EC%A1%B0%EC%B2%B4-%EC%95%95%EC%B6%95)
    - [시간 단위](#%EC%8B%9C%EA%B0%84-%EB%8B%A8%EC%9C%84)
    - [구조체를 인수로 전달하기](#%EA%B5%AC%EC%A1%B0%EC%B2%B4%EB%A5%BC-%EC%9D%B8%EC%88%98%EB%A1%9C-%EC%A0%84%EB%8B%AC%ED%95%98%EA%B8%B0)
    - [인수를 가지는 함수 제어자](#%EC%9D%B8%EC%88%98%EB%A5%BC-%EA%B0%80%EC%A7%80%EB%8A%94-%ED%95%A8%EC%88%98-%EC%A0%9C%EC%96%B4%EC%9E%90)
    - [view 함수를 사용하여 가스를 절약하기](#view-%ED%95%A8%EC%88%98%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-%EA%B0%80%EC%8A%A4%EB%A5%BC-%EC%A0%88%EC%95%BD%ED%95%98%EA%B8%B0)
    - [메모리에 배열 선언하기](#%EB%A9%94%EB%AA%A8%EB%A6%AC%EC%97%90-%EB%B0%B0%EC%97%B4-%EC%84%A0%EC%96%B8%ED%95%98%EA%B8%B0)
  - [Chapter4: 솔리디티와 스마트컨트랙트 고급 Part2](#chapter4-%EC%86%94%EB%A6%AC%EB%94%94%ED%8B%B0%EC%99%80-%EC%8A%A4%EB%A7%88%ED%8A%B8%EC%BB%A8%ED%8A%B8%EB%9E%99%ED%8A%B8-%EA%B3%A0%EA%B8%89-part2)
    - [payable](#payable)
    - [출금](#%EC%B6%9C%EA%B8%88)

## Chapter1: 솔리디티와 스마트컨트랙트 기본 Part 1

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

### 상태 변수와 정수

- 상태 변수는 컨트랙트 저장소에 영구적으로 저장된다. 즉, 이더리움 블록체인에 기록된다는 뜻
- 데이터베이스에 데이터를 쓰는 것과 동일하다.
- 아래의 예제 컨트랙트는 myUnsignedInteger라는 uint를 생성하여 100이라는 값을 배정한 것이다.

```sol
contract Example {
    // 이 변수는 블록체인에 영구적으로 저장된다.
    uint myUnsignedInteger = 100;
}
```

#### 부호 없는 정수(uint)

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
- 참고: array.push()는 원소를 배열의 끝에 추가해서 모든 원소가 순서를 유지하도록하며, 배열의 새로운 길이를 uint형으로 반환한다.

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
- 참고: 블록체인에서 안전한 의사 난수 발생기는 어려운 문제이다. keccak256도 이에 포함된다.

```sol
//6e91ec6b618bb462a4a6ee5aa2cb0e9cf30f7a052bb467b0ba58b8748c00d2e5
keccak256("aaaab");
//b1f078126895a1424524de5321b339ab00408010b7cf0e6ed451514981e58aa9
keccak256("aaaac");
```

#### 형 변환

- 스마트 컨트랙트를 구현중에는 자료간에 형 변환을 할 필요가 있다.
- 아래 예시에서 a *b는 uint를 반환한다. 하지만 이 값을 uint8에 저장하려고하니 잠재적으로 문제를 야기할수 있다.
- 반환값을 uint8 형으로 형 변환하면 코드가 제대로 작동하고 컴파일러에도 에러 메세지를 주지 않을것이다.

```sol
uint8 a = 5;
uint b = 6;
// a * b가 uint8이 아닌 uint를 반환하기 때문에 에러 메시지가 난다:
uint8 c = a * b; 
// b를 uint8으로 형 변환해서 코드가 제대로 작동하도록 해야 한다:
uint8 c = a * uint8(b);
```

### 이벤트

- 이벤트는 컨트랙트가 블록체인 상에서 앱의 사용자 단에서 액션이 발생 했을 때  의사소통하는 방법이다.
- 컨트랙트는 특정 이벤트가 일어나는지 귀를 기울이고(watch) 그 이벤트가 발생하면 행동을 취한다.

```sol
// 이벤트를 선언한다
event IntegersAdded(uint x, uint y, uint result);

function add(uint _x, uint _y) public {
  uint result = _x + _y;
  // 이벤트를 실행하여 앱에게 add 함수가 실행되었음을 알린다:
  IntegersAdded(_x, _y, result);
  return result;
}
```

- 앱의 사용자 단은 해당 이벤트가 일어나는지 귀를 기울인다. 이 부분을 자바스크립트로 표현하면 아래와 같다

```js
YourContract.IntegersAdded(function(error, result) { 
  // 결과와 관련된 행동을 취한다
}
```

### web3 예제

- 이더리움은 web3.js라고하는 자바스크립트 라이브러리를 가지고 있다.
- web3의 사용 방법에 대해 알지 못하더라도 우선 아래의 예제 코드를 훑어보도록하자
- 예제 코드는 컨트랙트와 상호작용하는 방법이다.

```js
// 여기에 우리가 만든 컨트랙트에 접근하는 방법을 제시한다:
var abi = /* abi generated by the compiler */
var ZombieFactoryContract = web3.eth.contract(abi)
var contractAddress = /* our contract address on Ethereum after deploying */
var ZombieFactory = ZombieFactoryContract.at(contractAddress)
// `ZombieFactory`는 우리 컨트랙트의 public 함수와 이벤트에 접근할 수 있다.

// 일종의 이벤트 리스너가 텍스트 입력값을 취한다:
$("#ourButton").click(function(e) {
  var name = $("#nameInput").val()
  // 우리 컨트랙트의 `createRandomZombie`함수를 호출한다:
  ZombieFactory.createRandomZombie(name)
})

// `NewZombie` 이벤트가 발생하면 사용자 인터페이스를 업데이트한다
var event = ZombieFactory.NewZombie(function(error, result) {
  if (error) return
  generateZombie(result.zombieId, result.name, result.dna)
})

// 좀비 DNA 값을 받아서 이미지를 업데이트한다
function generateZombie(id, name, dna) {
  let dnaStr = String(dna)
  // DNA 값이 16자리 수보다 작은 경우 앞 자리를 0으로 채운다
  while (dnaStr.length < 16)
    dnaStr = "0" + dnaStr

  let zombieDetails = {
    // 첫 2자리는 머리의 타입을 결정한다. 머리 타입에는 7가지가 있다. 그래서 모듈로(%) 7 연산을 하여
    // 0에서 6 중 하나의 값을 얻고 여기에 1을 더해서 1에서 7까지의 숫자를 만든다. 
    // 이를 기초로 "head1.png"에서 "head7.png" 중 하나의 이미지를 불러온다:
    headChoice: dnaStr.substring(0, 2) % 7 + 1,
    // 두번째 2자리는 눈 모양을 결정한다. 눈 모양에는 11가지가 있다:
    eyeChoice: dnaStr.substring(2, 4) % 11 + 1,
    // 셔츠 타입에는 6가지가 있다:
    shirtChoice: dnaStr.substring(4, 6) % 6 + 1,
    // 마지막 6자리는 색깔을 결정하며, 360도(degree)까지 지원하는 CSS의 "filter: hue-rotate"를 이용하여 아래와 같이 업데이트된다:
    skinColorChoice: parseInt(dnaStr.substring(6, 8) / 100 * 360),
    eyeColorChoice: parseInt(dnaStr.substring(8, 10) / 100 * 360),
    clothesColorChoice: parseInt(dnaStr.substring(10, 12) / 100 * 360),
    zombieName: name,
    zombieDescription: "A Level 1 CryptoZombie",
  }
  return zombieDetails
}
```

## Chapter2: 솔리디티와 스마트컨트랙트 기본 Part 2

### 매핑과 주소

#### 주소

- 이더리움 블록체인은 **은행 계좌와 같은 계정들**로 이루어져 있다.
- 계정은 이더리움 블록체인상의 통화인 이더의 잔액을가지며, 계정을 통해 다른 계정과 이더를 주고 받을 수 있다.
- **주소는 특정 유저(혹은 스마트 컨트랙트)가 소유**한다
- 다시말해, 주소를 소유권을 나타내는 고유 ID로 활용할 수 있다.

#### 매핑(Mapping)

- 매핑은 솔리디티에서 구조화된 데이터를 저장하는 또 다른 방법이다.
- 매핑은 기본적으로 key-value 저장소로, 데이터를 저장하고 검색하는데 이용된다.
- 아래 예제의 첫번째에서 키는 address이고 값은 uint이다. 두번째 예시에서 키는 uint이고 값은 string이다.

```sol
// 금융 앱용으로, 유저의 계좌 잔액을 보유하는 uint를 저장한다: 
mapping (address => uint) public accountBalance;
// 혹은 userID로 유저 이름을 저장/검색하는 데 매핑을 쓸 수도 있다 
mapping (uint => string) userIdToName;
```

### Msg.sender

- 솔리디티에서 모든 함수에서 이용 가능한 특정 전역 변수들이 있는데, 그 중 하나가 현재 함수를 호출한 사람(혹은 스마트 컨트랙트)의 주소를 가리키는 **msg.sender** 이다
- 참고 : 솔리디티에서 함수 실행은 항상 외부 호출자가 시작한다. 컨트랙트는 누군가가 컨트랙트의 함수 호출을 할 때까지 블록체인 상에서 아무것도 하지 않으므로, 항상 msg.sender가 있어야한다.
- 아래의 예시에서 누구나 setMyNumber를 호출하여 본인의 주소와 연결된 우리 컨트랙트 내에 uint를 저장할 수 있다.
- 또한 msg.sender를 사용하게 되면 이더리움 블록체인의 보안성을 이용할 수 있게 된다.(즉, 누군가가 이더리움 개인키를 훔쳐야지 데이터 변경이 가능)

```sol
mapping (address => uint) favoriteNumber;

function setMyNumber(uint _myNumber) public {
  // `msg.sender`에 대해 `_myNumber`가 저장되도록 `favoriteNumber` 매핑을 업데이트한다 `
  favoriteNumber[msg.sender] = _myNumber;
  // ^ 데이터를 저장하는 구문은 배열로 데이터를 저장할 떄와 동일하다 
}

function whatIsMyNumber() public view returns (uint) {
  // sender의 주소에 저장된 값을 불러온다 
  // sender가 `setMyNumber`을 아직 호출하지 않았다면 반환값은 `0`이 될 것이다
  return favoriteNumber[msg.sender];
}
```

### Require

- require를 활용하면 특정 조건이 참이 아닐떄 함수가 에러 메세지를 발생하고 실행을 멈추게된다.
- 이를 통해, 불필요하게 낭비되는 가스를 줄일수 있으며, 예상치 못한 에러를 방지할 수 있다.

```sol
function sayHiToVitalik(string _name) public returns (string) {
  // _name이 "Vitalik"인지 비교한다. 참이 아닐 경우 에러 메시지를 발생하고 함수를 벗어난다
  // (참고: 솔리디티는 고유의 스트링 비교 기능을 가지고 있지 않기 때문에 
  // 스트링의 keccak256 해시값을 비교하여 스트링 값이 같은지 판단한다)
  require(keccak256(_name) == keccak256("Vitalik"));
  // 참이면 함수 실행을 진행한다:
  return "Hi!";
}
```

### 상속

- 엄청나게 긴 컨트랙트를 하나 만들기 보다는 코드를 잘 정리해서 여러 컨트랙트에 코드 로직을 나누는 것이 합리적일 때가 있다. 이를 보다 관리하기 쉽도록 하는 솔리디티 기능이 바로 컨트랙트 **상속**이다.
- 상속 개념은 '**고양이**는 **동물**이다'의 경우처럼 부분집합 클래스가 있을 때 논리적 상속을 위해 활용할 수 있다.

```sol
contract Doge {
  function catchphrase() public returns (string) {
    return "So Wow CryptoDoge";
  }
}

contract BabyDoge is Doge {
  function anotherCatchphrase() public returns (string) {
    return "Such Moon BabyDoge";
  }
}
```

- BabyDoge 컨트랙트는 Doge 컨트랙트를 상속한다. 
- 즉, BabyDoge 컨트랙트를 컴파일해서 구축할 때, BabyDoge 컨트랙트가 catchphrase() 함수와 anotherCatchphrase() 함수에 모두 접근 할 수 있다는 뜻이다.

### import

- 컨트랙트의 코드가 점점 길어질 때 여러파일로 정리할 수 있다. 보통 이런방식으로 솔리디티의 코드들을 정리한다.
- 다수의 파일이 있고 어떤 파일을 다른 파일로 불로오고 싶을때, 솔리디티는 **import라는 키워드**를 사용한다.

```sol
import "./someothercontract.sol";

contract newContract is SomeOtherContract {

}
```

### Storage vs Memory

- 솔리디티에서 변수를 저장할 수 있는 공간은 Storage와 Memory 두가지가 있다.
- Storage는 블록 체인상에서 영구적으로 저장되는 변수를 의미하며, Memory는 임시적으로 저장되며 컨트랙트와 외부 호출들이 일어나는 사이에 지워진다.
- 대부분의 경우 솔리디티가 알아서 처리해주므로 이런 키워드들을 이용할 필요가 없다.
- 상태변수(함수 외부에 선언된 변수)는 초기 설정상 storage로 선언되어 블록체인에 저장되는 반면, 함수 내에 선언된 변수는 memory로 자동 선언되어서 함수 호출이 종료되면 사라진다.
- 하지만 이 키워드들을 사용해야하는 때가 있는데, 바로 함수 내의 **구조체**와 **배열**을 처리할 때이다.

```sol
contract SandwichFactory {
  struct Sandwich {
    string name;
    string status;
  }

  Sandwich[] sandwiches;

  function eatSandwich(uint _index) public {
    // Sandwich mySandwich = sandwiches[_index];

    // ^ 꽤 간단해 보이나, 솔리디티는 여기서 
    // `storage`나 `memory`를 명시적으로 선언해야 한다는 경고 메시지를 발생한다. 
    // 그러므로 `storage` 키워드를 활용하여 다음과 같이 선언해야 한다:
    Sandwich storage mySandwich = sandwiches[_index];
    // ...이 경우, `mySandwich`는 저장된 `sandwiches[_index]`를 가리키는 포인터이다.
    // 그리고 
    mySandwich.status = "Eaten!";
    // ...이 코드는 블록체인 상에서 `sandwiches[_index]`을 영구적으로 변경한다. 

    // 단순히 복사를 하고자 한다면 `memory`를 이용하면 된다: 
    Sandwich memory anotherSandwich = sandwiches[_index + 1];
    // ...이 경우, `anotherSandwich`는 단순히 메모리에 데이터를 복사하는 것이 된다. 
    // 그리고 
    anotherSandwich.status = "Eaten!";
    // ...이 코드는 임시 변수인 `anotherSandwich`를 변경하는 것으로 
    // `sandwiches[_index + 1]`에는 아무런 영향을 끼치지 않는다. 그러나 다음과 같이 코드를 작성할 수 있다: 
    sandwiches[_index + 1] = anotherSandwich;
    // ...이는 임시 변경한 내용을 블록체인 저장소에 저장하고자 하는 경우이다.
  }
}
```

### 함수 접근 제어자 더 알아보기

#### internal과 external

- public과 private 이외에도 솔리디티에는 internal과 external이라는 함수 접근 제어자가 있다.
- internal은 기본적으로 private와 같지만, 함수가 정의된 컨트랙트를 상속하는 컨트랙트에도 접근이 가능하다.
- external은 기볹거으로 public과 같지만, 함수가 컨트랙트 바깥에만 호출될 수 있고, 컨트랙트 내의 다른 함수에 의해 호출될 수 없다.
- internal과 external 함수를 선언하는건 private와 public 함수를 선언하는 구문과 동일하다.

```sol
contract Sandwich {
  uint private sandwichesEaten = 0;

  function eat() internal {
    sandwichesEaten++;
  }
}

contract BLT is Sandwich {
  uint private baconSandwichesEaten = 0;

  function eatWithBacon() public returns (string) {
    baconSandwichesEaten++;
    // eat 함수가 internal로 선언되었기 때문에 여기서 호출이 가능하다 
    eat();
  }
}
```

### 다른 컨트랙트와 상호작용하기

- 블록체인 상에 있으면서 우리가 소유하지 않은 컨트랙트와 우리 컨트랙트가 상호작용을 하려면 우선 인터페이스를 정의해아한다.
- 아래의 예제는 자신의 행운의 수를 저장할 수 있는 간단한 컨트랙트이다. 각자의 이더리움 주소를 이용해서 누구나 그 사람의 행운의 수를 찾아볼 수 있다.

```sol
contract LuckyNumber {
  mapping(address => uint) numbers;

  function setNum(uint _num) public {
    numbers[msg.sender] = _num;
  }

  function getNum(address _myAddress) public view returns (uint) {
    return numbers[_myAddress];
  }
}
```

- 이제 getNum 함수를 이용하여 이 컨트랙트에 있는 데이터를 읽고자 하는 external 함수가 있다고하자.
- 먼저 LuckyNumber 컨트랙트의 인터페이스를 정의할 필요가 있다.

```
contract NumberInterface {
  function getNum(address _myAddress) public view returns (uint);
}
```

- 약간 다르지만 인터페이스를 정의하는 것이 컨트랙트를 정의하는 것과 유사하다는것을 참고하자
    1. 다른 컨트랙트와 상호작용하고자 하는 함수(여기서는 getNum)만을 선언할 뿐, 다른 함수나 상태변수를 언급하지 않는다.
    2. 함수의 몸체를 정의하지 않는다(중괄호 {,}를 사용하지 않고 함수 선언을 세미콜론으로 끝냄)

### 인터페이스 활용하기

- 이전의 예시인 NumberInterface를 활용하여 설명을 이어나간다. 아래와 같이 인터페이스(NumberInterface)가 정의되면, 다른 컨트랙트(MyContract)에서 인터페이스를 이용할 수 있다.
- 물론 상호작용하는 함수가 public이나 external로 선언되어 있어야한다.
- 컨트랙트 선언시 컨트랙트 인터페이스를 자료형으로 선언해야하며, 인터페이스에 해당 컨트랙트의 주소가 들어간다.

```sol
// 인터페이스
contract NumberInterface {
  function getNum(address _myAddress) public view returns (uint);
}

// 인터페이스를 사용하는 컨트랙트
contract MyContract {
  address NumberInterfaceAddress = 0xab38... 
  // ^ 이더리움상의 FavoriteNumber 컨트랙트 주소이다 
  NumberInterface numberContract = NumberInterface(NumberInterfaceAddress)
  // 이제 `numberContract`는 다른 컨트랙트를 가리키고 있다. Now `numberContract` is pointing to the other contract

  function someFunction() public {
    // 이제 `numberContract`가 가리키고 있는 컨트랙트에서 `getNum` 함수를 호출할 수 있다: 
    uint num = numberContract.getNum(msg.sender);
    // ...그리고 여기서 `num`으로 무언가를 할 수 있다 
  }
}
```

### 다수의 반환값 처리하기

- 다음은 다수의 반환값을 처리하는 예제이다.

```sol
function multipleReturns() internal returns(uint a, uint b, uint c) {
  return (1, 2, 3);
}

function processMultipleReturns() external {
  uint a;
  uint b;
  uint c;
  // 다음과 같이 다수 값을 할당한다:
  (a, b, c) = multipleReturns();
}

// 혹은 단 하나의 값에만 관심이 있을 경우: 
function getLastReturnValue() external {
  uint c;
  // 다른 필드는 빈칸으로 놓기만 하면 된다: 
  (,,c) = multipleReturns();
}
```

### if 문

- 솔리디티에서 if 문은 자바스크립트의 if 문과 동일하다

```sol
function eatBLT(string sandwich) public {
  // 스트링 간의 동일 여부를 판단하기 위해 keccak256 해시 함수를 이용해야 한다는 것을 기억하자 
  if (keccak256(sandwich) == keccak256("BLT")) {
    eat();
  }
}
```

## Chapter3: 솔리디티와 스마트컨트랙트 고급 Part1

### 컨트랙트의 불변성

- 이더리움에 컨트랙트가 배포되고 나면, 컨트랙트는 변하지 않는다(Immutable). 즉, 수정 및 업데이트가 불가능하다는 것이다.
- 따라서 이것이 솔리디티에서 보안이 굉장히 큰 이슈인 이유이다.
- 이런 이유로 대개의 경우 Dapp의 중요한 일부를 수정할 수 있도록하는 함수를 만들어놓는다. 예를 들면, DApp에 컨트랙트 주소를 직접 써 넣는 대신 언젠가 컨트랙트에 문제가 생기면 해당 주소를 바꿀수 있도록 해주는 SetContractAddress 함수 등이 있다.
- 아래 코드는 외부 컨트랙트인 crypto kitty를 호출 할때 발생하는 문제점을 예방하기위해 address를 set하는 함수이다.

```
// 기존 코드
address ckAddress = 0x06012c8cf97BEaD5deAe237070F9587f8E7A266d;
KittyInterface kittyContract = KittyInterface(ckAddress);

// 수정된 코드
KittyInterface kittyContract;

function setKittyContractAddress(address _address) external {
    kittyContract = _address;
}

```

### 소유 가능한 컨트랙트

- 앞서 보았던 setKittyContractAddress는 external로 선언되어 누구든 이 함수를 호출할 수 있다. 따라서 이함수를 아무나 호출해서 컨트랙트 주소를 바꿀 수 있고, 이는 보안에 심각한 영향을 준다.
- 우리가 원하는 기능은, 스마트 컨트랙트에서 이 주소를 바꿀 수 있게끔 하고 싶지만, 특정인만 그 기능을 수행할 수 있는 것이다.
- 이런 경우에 대처하기 위해서 최근에 사용하는 방법은 컨트랙트를 **소유 가능**하게 하는 것이다.

#### OpenZeppelin의 Ownalble 컨트랙트

- 아래에 나와있는 것은 OpenZeppelin 솔리디티 라이브러리에서 가져온 Ownable 컨트랙트이다.
- OpenZeppelin은 DApp에서 사용할 수 있는, 안전하고 검증받은 스마트 컨트랙트 전용 라이브러리이다.

```sol
/**
 * @title Ownable
 * @dev The Ownable contract has an owner address, and provides basic authorization control
 * functions, this simplifies the implementation of "user permissions".
 */
contract Ownable {
  address public owner;
  event OwnershipTransferred(address indexed previousOwner, address indexed newOwner);

  /**
   * @dev The Ownable constructor sets the original `owner` of the contract to the sender
   * account.
   */
  function Ownable() public {
    owner = msg.sender;
  }

  /**
   * @dev Throws if called by any account other than the owner.
   */
  modifier onlyOwner() {
    require(msg.sender == owner);
    _;
  }

  /**
   * @dev Allows the current owner to transfer control of the contract to a newOwner.
   * @param newOwner The address to transfer ownership to.
   */
  function transferOwnership(address newOwner) public onlyOwner {
    require(newOwner != address(0));
    OwnershipTransferred(owner, newOwner);
    owner = newOwner;
  }
}
```

- 위의 코드중 앞서 학습하지 못한 내용은 다음과 같다
    - 생성자(Coustructor) : function Ownable()는 생성자이다. 컨트랙트와 동일한 이름을 가진,생략할 수 있는 특별한 함수이며 이 함수는 컨트랙트가 생성될 때 딱 한 번만 실행된다.
    - 함수 제어자(Function Modifier) : modifier onlyOwner(). 제어자는 다른 함수들에 대한 접근을 제어하기 위해 사용되는 일종의 유사 함수이다. 보통 함수 실행 전의 요구사항 충족 여부를 확인하는 데에 사용한다. onlyOwner의 경우에는 접근을 제한해서 오직 컨트랙트의 소유자만 해당 함수를 실행할 수 있도록 하기 위해 사용될 수 있다.
    - indexed 키워드 : 우선 현재로써는 알필요없으며, 필요하지않다.

- Ownble 컨트랙트는 기본적으로 다음과 같은 일들을 한다.
    1. 컨트랙트가 생성되면 컨트랙트의 생성자가 owner에 msg.sender(컨트랙트를 배포한 사람)를 대입한다.
    2. 특정한 함수들에 대해서 오직 소유자만 접근할 수 있도록 제한 가능한 onlyOwner 제어자를 추가한다.
    3. 새로운 소유자에게 해당 컨트랙트의 소유권을 옮길 수 있도록 한다.

### 함수 제어자

- 함수 제어자는 함수처럼 보이지만, function 키워드 대신 modifier 키워드를 사용한다. 그리고 함수를 호출하듯이 직접 호출할 수는 없다. 
- 함수 제어자는 대신 함수 정의부 끝부분에 해당 함수의 작동 방식을 바꾸도록 제어자의 이름을 붙일 수 있다.
- 아래 예제인 onlyOwner를 살펴보도록하자

```sol
/**
 * @dev Throws if called by any account other than the owner.
 */
modifier onlyOwner() {
  require(msg.sender == owner);
  _;
}

// Ownable을 상속받은 컨트랙트
contract MyContract is Ownable {
  event LaughManiacally(string laughter);

  // 아래 `onlyOwner`의 사용 방법을 잘 보게:
  function likeABoss() external onlyOwner {
    LaughManiacally("Muahahahaha");
  }
}
```

- 위의 코드에서 likeABoss 함수를 호출하면, onlyOwner의 코드가 먼저 실행되고 onlyOwner의 _; 부분을 likeABoss 함수로 되돍아가 해당 코드를 실행하게 된다.
- 함수 제어자를 사용할 수 있는 다양한 방법이 있지만, 가장 일반적으로 쓰는 예시 중 하나는 함수 실행 전에 require 체크를 넣는 것이다.
- onlyOwner의 경우에는 함수에 이 제어자를 추ㅏ하면 오직 컨트랙트의 소유자만이 해당 함수를 호출할 수 있다.

### 가스(Gas)

#### 가스 - 이더리움 DApp이 사용하는 연료

- 솔리디티에서는 사용자들이 DApp의 함수를 실행할 때 마다 **가스**라고 불리는 화폐를 지불해아한다.
- 사용자는 이더(ETH)를 이용해서 가스를 사기 때문에 DApp 함수를 실행하려면 사용자들은 ETH를 소모해야한다.
- 함수를 실행하는데 얼마나 많은 가스가 필요한지는 그 함수의 로직이 얼마나 복잡하지에 따라 달라진다. 각각의 연산은 소모되는 가스비용(gas cost)이 있고, 그 연산을 수행하는데 소모되는 컴퓨팅 자원의 양이 이 비용을 결정한다.
- 따라서 이더리움에서 코드 최적화가 항상 강조되며, 선행되어야할 요건중에 하나이다.

#### 가스는 왜 필요한가?

- 이더리움은 크고 느린, 하지만 굉장히 안전한 컴퓨터와 같다.
- 그러나 이러한 이더리움을 방해하기 위해 무한반복문이나 자원 소모가 큰 연산을 쓰지 못할 수 있다. 따라서 이더리움 제작자들은 연산 처리에 비용이 들도록 만들었고, 사용자들은 저장 공간 뿐만 아니라 연산 사용시간에 따라서도 비용을 지불해야한다.

#### 가스를 아끼기 위한 구조체 압축

- 이전에 uint 계열에 다른 타입이 있다는것을 배웠다(uint8, uint16, uint32). 
- 기본적으로 이런 **하위 타입을 쓰는 것은 아무런 이득이 없는데**, 왜냐하면 솔리디티에서는 uint의 크기에 상관없이 256 비트의 저장공간을 미리 잡아놓기 때문이다.
- 하지만 예외가 하나 있는데, 바로 **struct 안에서**이다. 만약 구조체 안에서 여러개의 uint를 만든다면 가능한 더 작은 크기의 uint를 쓰도록하자.
- 또한 동일한 데이터 타입은 하나로 묶어놓자. 즉, 구조체에서 서로 옆에 있도록 선언하면 저장공간을 최소화한다.( 예를 들면, uint c; uint32 a; uint32 b;라는 필드로 구성된 구조체가 uint32 a; uint c; uint32 b; 필드로 구성된 구조체보다 가스를 덜 소모한다)

```sol
struct NormalStruct {
  uint a;
  uint b;
  uint c;
}

struct MiniMe {
  uint32 a;
  uint32 b;
  uint c;
}
```

### 시간 단위

- 솔리디티는 시간을 다룰수 있는 단위계를 기본적으로 제공한다. now 변수를 쓰면 현재 유닉스 타임 스탬프값을 얻을수 있다(1970년 1월 1일부터 지금까지 초 단위의 합)

- 솔리디티는 또한 seconds, minutes, hours, days, weeks, years 같은 시간 단위 또한 포함하고 있다. 이들은 그에 해당하는 길이 만큼의 초 단위 uint 숫자로 변환된다. 즉 1 minutes는 60, 1 hours는 3600과 같이 변환된다.

```sol
uint lastUpdated;

// `lastUpdated`를 `now`로 설정
function updateTimestamp() public {
  lastUpdated = now;
}

// 마지막으로 `updateTimestamp`가 호출된 뒤 5분이 지났으면 `true`를, 5분이 아직 지나지 않았으면 `false`를 반환
function fiveMinutesHavePassed() public view returns (bool) {
  return (now >= (lastUpdated + 5 minutes));
}
```

### 구조체를 인수로 전달하기

- private 또는 internal 함수에 인수로써 구조체의 storage 포인터를 전달할 수 있다.
- 문법은 아래의 예제 코드와 동일하다

```sol
function _doStuff(Zombie storage _zombie) internal {
  // _zombie로 할 수 있는 것들을 처리
}
```

### 인수를 가지는 함수 제어자

- 이전에는 onlyOwner라는 간단한 예시를 살펴 보았다. 하지만 함수 제어자는 사실 인수를 받을수 있다.
- 아래 예제 코드에서 olderthan 제어자가 함수와 비슷하게 인수를 받는 것을 볼 수 있다. 그리고 driveCar 함수는 받은 인수를 제어자로 전달하고 있다.

```sol
// 사용자의 나이를 저장하기 위한 매핑
mapping (uint => uint) public age;

// 사용자가 특정 나이 이상인지 확인하는 제어자
modifier olderThan(uint _age, uint _userId) {
  require (age[_userId] >= _age);
  _;
}

// 차를 운전하기 위햐서는 16살 이상이어야 하네(적어도 미국에서는).
// `olderThan` 제어자를 인수와 함께 호출하려면 이렇게 하면 되네:
function driveCar(uint _userId) public olderThan(16, _userId) {
  // 필요한 함수 내용들
}
```

### view 함수를 사용하여 가스를 절약하기

- view 함수는 **사용자에 의해 외부에 호출되었을 때 가스를 전혀 소모하지 않는다**.
- 이는 view 함수가 블록체인 상에서 실제로 어떤 것도 수정하지 않기 때문이다.
- view를 표기하는 것은 다음과 같은 의미이다 -> 이 함수는 실행할 때 로컬 이더리움 노드에 질의만 날리고 블록체인에 어떤 트랜잭션도 만들지 않는다(트랜잭션은 모든 개별 노드에서 실행되어야하고, 가스를 소모한다)

### 메모리에 배열 선언하기

- 솔리디티에서 비싼 연산 중 하나는 storage를 사용하는 것이다(그중에서도 쓰기 연산).
- 비용을 최소화 하기 위해서는 storage에 데이터 쓰는 것을 지양해야한다. 이를 위해 때때로 겉보기에 비효율적으로 보이는 프로그래밍 구성을 할 필요가 있다. -> 어떤 배열에서 내용을 빠르게 찾기 위해 단순히 변수에 저장하는 것 대신 함수가 호출될 때 마다 배열을 memory에 만드는 등.
- 다시 말해, Storage에 아무것도 쓰지 않고도 함수안에 새로운 배열을 만들려면 memory 키워드를 쓰면된다. 이 배열은 **함수가 끝날때 까지만 존재하고, 이는 storage의 배열을 직접 업데이트하는 것보다 가스 소모 측면에서 훨씬 저렴하며 외부에서 호출되는 view 함수라면 무료**이다. 

```sol
function getArray() external pure returns(uint[]) {
  // 메모리에 길이 3의 새로운 배열을 생성한다.
  uint[] memory values = new uint[](3);
  // 여기에 특정한 값들을 넣는다.
  values.push(1);
  values.push(2);
  values.push(3);
  // 해당 배열을 반환한다.
  return values;
}
``

- 참고: 메모리 배열은 반드시 길이 인수와 함께 생성되어야하며(위의 예시에서는 3), 메모리 배열은 현재로서는 storage 배열처럼 array.push()로 크기가 조절되지는 않는다. 

### for 반복문

- for 반복문은 자바스크립트의 문법과 비슷하다.
- 아래의 예시는 짝수로 구성된 배열을 만드는 코드이다.

```sol
function getEvens() pure external returns(uint[]) {
  uint[] memory evens = new uint[](5);
  // 새로운 배열의 인덱스를 추적하는 변수
  uint counter = 0;
  // for 반복문에서 1부터 10까지 반복함
  for (uint i = 1; i <= 10; i++) {
    // `i`가 짝수라면...
    if (i % 2 == 0) {
      // 배열에 i를 추가함
      evens[counter] = i;
      // `evens`의 다음 빈 인덱스 값으로 counter를 증가시킴
      counter++;
    }
  }
  return evens;
}

```

## Chapter4: 솔리디티와 스마트컨트랙트 고급 Part2

### payable

- payable 제어자는 이더를 받을수 있는 특별한 함수 유형이다.
- 일반적인 웹서버에서 API 함수를 실행할 때, 함수 호출을 통해서 US 달러 등을 보낼수 없다. 그러나 이더리움에서는 돈(이더), 데이터(transaction payload), 그리고 컨트랙트 코드 자체 모두 이더리움 위에서 존재하기 떄문에 함수를 실행하는 동시에 돈을 지불하는 것이 가능하다.
- 아래의 예시를 보자

```sol
contract OnlineStore {
  function buySomething() external payable {
    // 함수 실행에 0.001이더가 보내졌는지 확실히 하기 위해 확인:
    require(msg.value == 0.001 ether);
    // 보내졌다면, 함수를 호출한 자에게 디지털 아이템을 전달하기 위한 내용 구성:
    transferThing(msg.sender);
  }
}
```
- 여기서 msg.value는 컨트랙트로 얼마나 많은 이더가 보내졌는지 확인하는 방법이고, ether는 기본적으로 포함된 단위이다.
- 트랜잭션을 봉투로 생각하고, 함수 호출에 전달하는 매개 변수를 편재의 내용이라고 생각한다면, value는 봉투 안에 현금을 넣는것과 같다.
- 참고: 만약 함수가 payable로 표시되지 않았는데 이더를 보내려고한다면, 함수에서 트랜잭션이 거부당한다.

### 출금

- 컨트랙트에 이더를 보내면 해당 컨트랙트의 이더리움 계좌에 이더가 저장되고 거기에 갇히게 된다. 따라서 이를 인출하는 함수를 만들어야한다.

```sol
contract GetPaid is Ownable {
  function withdraw() external onlyOwner {
    owner.transfer(this.balance);
  }
}
```

- 우리가 ownable 컨트랙트를 import 했다고 가정하고 owner와 onlyOwner를 사용하고 있다는것을 고려하자.
- transfer 함수를 사용해서 이더를 특정 주소로 전달할 수 있다. 그리고 this.balance는 컨트랙트에 저장되어있는 전체 잔액을 반환한다.
- 예를 들면 100명의 사용자가 해당 컨트랙트에 1이더씩 지불했다면 this.balance는 100이더가 된다.
