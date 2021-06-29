## 목차

- [프리미티브 타입 종류와 값의 범위 그리고 기본 값](#프리미티브-타입-종류와-값의-범위-그리고-기본-값)
- [프리미티브 타입과 레버런스 타입](#프리미티브-타입과-레버런스-타입)
- [리터럴](#리터럴)
- [변수 선언 및 초기화하는 방법](#변수-선언-및-초기화하는-방법)
- [변수의 스코프와 라이프타임](#변수의-스코프와-라이프타임)
- [타입 변환과 캐스팅 그리고 타입 프로모션](#타입-변환과-캐스팅-그리고-타입-프로모션)
- [1차 및 2차 배열 선언하기](#1차-및-2차-배열-선언하기)
- [타입 추론과 var](#타입-추론과-var)

## 프리미티브 타입 종류와 값의 범위 그리고 기본 값

### Primitive Type

<img width="1077" alt="스크린샷 2021-06-30 오전 12 22 05" src="https://user-images.githubusercontent.com/21189169/123824728-43df4100-d939-11eb-8cf0-8760933f268c.png">

- unisigned int (22 억 표현하기)
  ```
  int unsigned = 2200000000; // 컴파일 에러
  System.out.println(unsiged + 100000000);
  // result : error -> integer number to large
  ```
  ```
  int unsigned = 2100000000; // 컴파일 에러
  System.out.println(unsiged + 100000000);
  // result : error -> integer number to large
  ```
  ```
  int unsigned = Integer.parseUnsignedInt("2200000000"); // 오버플로우
  System.out.println(unsiged);
  // result : -2094967296
  ```
  ```
  int unsigned = Integer.parseUnsignedInt("2200000000"); // 오버플로우
  System.out.println(Integer.toUnsignedString(unsigned));
  // result : 2200000000
  ```
  - 결론은 BigInteger를 사용하자.


## 프리미티브 타입과 레버런스 타입

- **Primitive type**
  - byte, short, signed/unsigned int, signed/unsigned long, float, double, boolean, char
  - not object
  - 값 저장
  - JVM메모리 영역 중 Stack에 저장
  - 초기화 값은 자동으로 0이된다.

- **Reference type**
  - class, interface, enum, array, String type
  - 주소 저장
  - JVM메모리 영역 중 Heap에 저장
  - Primitive type 을 Reference type으로 바꾸는 타입을 wrpper class라고 한다.
  - 초기화 값은 자동으로 null이 된다.

## 리터럴

- 변수나 상수에 저장되는 값 자체를 의미한다. 변하지 않는 데이터를 의미한다.
- Primitive 타입과 Reference Type 에서는 String 리터럴이 존재한다.
- 얘들 들면,
  ```
  int a = 10 // 10이 리터럴이다.
  ```

### 정수 리터럴

- 정수를 표현하는 방법은 여러가지가 있다. 일반적으로 사용하는 10진법 부터 2진법 8진법 과 같은 방법이 있고 자바에서는 다양한 진법을 지원한다.
- 10진수 26을 다양한 리터럴로 표현해보자.
  ```
  int decimal = 26;	     // 일반적인 형태 10진법
  int ocatal = 032;        // 제일 앞에 0 이 붙으면 8진법 
  int heaxaDecimal = 0x1a; // 0x가 붙으면 16진법 
  int binary = 0b11010;    // 0b가 붙으면 2진법 
  ``` 

### 실수 리터럴

- 실수 타입의 리터럴은 기본적으로 double 타입이고, float 타입으로 표현하려면 f를 명시적으로 붙여야한다.
  ```
  double a = 0.1;    // 0.1
  double b = 1E-1;   // 0.1
  float c = 0.1f;    // 0.1
  ```

### 문자 리터럴

- 문자는 작은따옴표(')안에 표현할 수 있다
  ```
  char a = 'a';    // a 
  ```

또 한, 특수문자를 위한 리터럴들도 있다.

특수문자 리터럴 | 의미 |
:----------:|:----|
 '\b' | 백스페이스(back space)
 '\t' | 탭(tab)
 '\n' | 라인피드(line feed)
 '\f' | 폼피드(form feed)
 '\r' | 캐리지 리턴(carriage return)
 '\"' | 이중 인용 부호(double quote)
 '\'' | 단일 인용 부하(single quote)
 '\\' | 백슬래시(backslash)

### 문자열 리터럴

- 문자열은 큰따옴표(")안에 표현할 수 있다.
  ```
  String a = "abc";    // abc, 데이터가 Heap 공간의 String constant pool에 저장
  String b = "abc";    // abc가 String constant pool에 있기때문에 그대로 참조한다. 즉 abc는 1개만 존재한다.
  String c = new String("abc");  // 이 형태는 리터럴이 아니다. heap에 독립적인 객체 생성
  ```

### boolean 리터럴

- true, false로 표현할 수 있다.
  ```
  boolean a = true;
  boolean b = false; 
  ```

## 변수 선언 및 초기화하는 방법
ㅁㅁ

## 변수의 스코프와 라이프타임

### Scope? LifeTime?

- 변수의 스코프란 해당 변수를 사용할 수 있는 영역범위를 뜻하고 라이프타임은 해당 변수가 메모리에 언제까지 살아있느지를 의미한다. 변수의 경우 scope 에 따라 Instance Variables, Class Variables, Local Variables 로 나눌 수 있다.

### Instance Variables

- 클래스 안에서 선언되어있고, 어떠한 method나 block안에서 선언되지 않은 변수
- scope - static method를 제외한 클래스 전체
- lifetime - 클래스를 인스턴스화한 객체가 메모리에서 사라질 때 까지

### Class Variables

- 클래스 안에서 선언되어있고, 어떠한 메서드나 블럭안에서 선언되지 않았으며 static 키워드가 포함되어 선언된 변수
- scope - 클래스 전체
- lifetime - 프로그램 종료시 까지

### Local Variables

- 인스턴스 변수, 클래스 변수가 아닌 모든 변수
- scope - 변수가 선언된 block 내부
- lifetime - control 이 변수가 선언된 block 내부에 있는 동안

  ```
  public class scope_and_lifetime {
      int num1, num2;          //Instance Variables
      static int result;       //Class Variable
      int add(int a, int b) {  //Local Variables
          num1 = a;
          num2 = b;
          return a+b;
      }
  }
  ```

## 타입 변환과 캐스팅 그리고 타입 프로모션

### Type casting?

- 타입캐스팅이란 크기가 더 큰 자료형을 크기가 더 작은 자료형에 대입하는 것을 의미한다. 예를들어 int(4byte)타입의 데이터를 byte(1byte) 타입에 대입하는 경우가 있을 수 있겠다. 물론, 데이터 크기가 더 크기 때문에 변환과정에서 데이터의 손실이나 변형이 올 수도 있다.

  ```
  int a = 10;     
  byte b = (byte)a;
  System.out.println(b); //  -> 10
  // byte 는 -256~255까지 표현할 수 있음으로 타입캐스팅을 했음에도 데이터 변형이나 손실은 오지 않았다) 
	
  int a = 10000;     
  byte b = (byte)a;
  System.out.println(b); //  -> 16
  // 표현범위를 벗어나는 값을 강제로 타입캐스팅해 데이터에 변형이 생겼다) 
  ```

### Type promotion?

- 타입캐스팅과 반대로 크기가 더 작은 자료형을 더 큰 자료형에 대입하는 것을 의미한다. 예를들어 byte(1byte)타입의 데이터를 int(4byte) 타입에 대입하는 경우이다. 그리고 이 경우에는 데이터 손실이나, 변형이 오지 않음으로 캐스팅할 때 처럼 명시적으로 적지 않아도 자동으로 변환이 가능하다.

  ```
  byte a = 10;
  int b = a;
  System.out.println(b); //  -> 10
  ```

위와 같은 타입변환은 프리미티브 타입뿐만 아니라 레퍼런스 타입에서도 가능하다. 그런데 레퍼런스 타입에도 크기라는 개념으로 캐스팅과 프로모션을 구분지어 생각하면 햇갈릴 수 있다. 부모클래스로의 타입변환은 자동적으로 가능하지만 자식클래스로의 타입변환은 타입캐스팅이 필요하다. 조금만 생각해보면 당연한 이유인데, 자식클래스는 부모클래스의 필드나 메소드를 물려받음으로 자식클래스타입의 객체를 부모클래스타입으로 바꾼다고 해서 데이터의 손실이나 변형이 일어나진 않기 때문이다.

## 1차 및 2차 배열 선언하기
ㅁㅁ

## 타입 추론과 var
ㅁㅁ

