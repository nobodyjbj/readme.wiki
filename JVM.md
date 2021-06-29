## 목차

- [JVM이란 무엇인가?](#JVM이란-무엇인가)
- [컴파일 하는 방법](#컴파일-하는-방법)
- [실행하는 방법](#실행하는-방법)
- [바이트코드란 무엇인가?](#바이트코드란-무엇인가)
- [JIT 컴파일이란 무엇이며 어떻게 동작하는가?](#JIT-컴파일이란-무엇이며-어떻게-동작하는가)
- [JVM 구성 요소](#JVM-구성-요소)
- [JDK와 JRE의 차이](#JDK와-JRE의-차이)

## JVM이란 무엇인가?

![image](https://user-images.githubusercontent.com/21189169/123650643-b848b000-d865-11eb-911b-0b6d18d8dda2.png)

Credit: http://www.tcpschool.com/java/java_intro_programming

- 자바 가상머신은 컴퓨터가 자바 프로그램을 실행할 수 있도록 도와준다.
- .class 코드(바이트코드)를 실행시켜주는 자바 가상머신이다. 
- 자바 가상머신이라는 것은 운영체제(OS)가 다르더라도 자바 가상머신만 설치되어 있다면, 프로그램을 추가 조건 없이 실행 가능하도록 하는 것이다.
- 단, 자바 가상머신은 운영체제(OS)에 종속적이며 각 운영체제에 맞는 자바 가상머신을 설치해야 한다.

## 컴파일 하는 방법
- javac 는 jdk안에 포함되어 있다.
- java9 버전부터는 JRE가 없어지고 JDk(Java Develpment Kit) 안에 포함된다.
- java 다운로드 경로 -> /home/bin 으로 이동
- Hello.class 파일 생성
``` 
$ >> ./javac Hello.java

```
 
## 실행하는 방법
- java 다운로드 경로 -> /home/bin 으로 이동
```
$ >> java Hello
```

## 바이트코드란 무엇인가?
- 자바 바이트코드는 자바 가성머신(JVM)이 이해할 수 있는 언어로 변환된 자바 소스 코드를 의미한다.
- 자바 바이트코드의 확장자는 .class 이다.
- 자바 바이트코드는 자바 가상머신만 설치되어 으면, 어떤 운영체제에서라도 실행이 가능하다.

## JIT 컴파일이란 무엇이며 어떻게 동작하는가?
- JVM 이 바이트코드를 기계어로 interpret(해석) 할 때, 반복되는 내용은 컴파일해서 사용한다. 이 과정을 JIT 컴파일링이라고 한다.

## JVM 구성 요소

![image](https://user-images.githubusercontent.com/21189169/123657482-c994bb00-d86b-11eb-9892-3a53bc84c458.png)

Credit: JavaWorld/ IDG

- 자바 인터프리터(interpreter)
  - 자바 컴파일러에 의해 변환된 바이트 코드(.class)를 읽고 해석하는 역할을 한다.

- 클래스 로더(class loader)
  - 확장자가 .class 클래스 파일의 위치를 찾아 그것을 JVM이 운영체제로 부터 할당받은 메모리 영역인 Runtime Data Area에 올려놓는 과정을 뜻한다. 
  - 확장 클래스 로더(Extenstion Class Loader)는 $JAVA_HOME/jre/lib/ext 경로에 위치해 있는 자바의 확장 클래스들을 로딩하는 역할을 한다. 
  - 시스템 클래스 로더(System Class Loader)는 $CLASSPATH에 설정된 경로를 탐색하여 그곳에 있는 클래스들을 로딩하는 역할을 한다. .class 확장자 파일을 로딩한다.

- JIT 컴파일러(Just-In-Time compiler)
  - 프로그램이 실행중(런타임)중에 실제 기계어로 변환해주는 컴파일러를 말한다. 동적 번역(dynamic translation)이라고도 불리는 이 기법은 프로그램의 실행속도를 높이기 위해 개발되었다.
  - 동적 번역인 이유는 JIT컴파일러를 사용하는 JVM은 내부적으로 해당 메서드가 얼마나 자주 수행되는지 체크하고 일정 정도를 넘을때만 컴파을을 수행하기 때문이다.

- 가비지 컬렉터(garbage collector)
  - JVM에서는 GC에 의해 Unreachable 오브젝트를 우선적으로 메모리에서 제거하여 메모리 공간을 확보한다.
  - Mark And Sweep 이라고도 한다. JVM의 Garbage Collector가 스택의 모든 변수를 스캔하면서 각가 어떤 오브젝트를 레퍼런스하고 있는지 찾는 과정이 Mark이다. 그리고 Mark되어 있지 않는 모든 오브젝트들을 힙에서 제거하는 과정이 Sweep 이다.
  - GC는 레퍼런스 되고 있지 않는 오브젝트(grabage)를 수집하여 제거할 것 같지만, 실제로는 리퍼런스되고 있는 오브젝트를 Mark하고 그 외의 것들을 힙에서 제거하는 방식으로 동작한다. 

- 힙(Heap)
  - 힙은 객체가 할당되는 JVM의 메모리 영역이다. JVM은 각 클래스 파일에 대한 객체를 생성한다.

- 스택(Stack)
  - 스택은 JVM의 메모리 영역이지만 힙과는 다르게 메소드 파라미터와 같은 임시 변수를 저장하는데 사용한다.

## JDK와 JRE의 차이

![image](https://user-images.githubusercontent.com/21189169/123658218-796a2880-d86c-11eb-9a99-e70430c016fa.png)

Credit: https://www.oracle.com

- JRE(Java Runtime Environment) 란?
  - 이름에서 알 수 있듯이 환경이다. 컴파일된 자바 프로그램을 실행시킬 수 있는 자바 환경을 의미한다.
  - .class파일을 생성할 수는 없다.
  - 하지만 이클립스에서 JRE 만 설치해도 컴파일이 되는 경우가 있는데, 이 것은 툴에서 기본적으로 컴파일을 제공하기 때문이다.
  
- JDK(Java Development Kit) 란?
  - JDK에는 javac(컴파일러)가 존재하며 javac로 .class파일을 생성할 수 있다.
  - JDK는 Java를 사용하기 위해 필요한 모든 기능을 갖춘 SDK(Software Development Kit)이다.
  - JRE에 있는 모든 것뿐만 아니라 javac, jdb, javadoc과 같은 도구도 있다. 즉, 프로그램을 생성하고 컴파일 할 수 있다.

java9 버전부터 JRE가 출시되지 않는다. JDK만으로도 자바프로그램을 실행시키고 개발할 수 있는 환경이 제공된다.

