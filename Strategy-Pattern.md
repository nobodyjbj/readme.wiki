## Strategy Pattern

### What is Strategy Pattern?

* Structure에 해당하는 Design Pattern이다. 전략패턴 이라고 부른다.
* 객체들이 할 수 있는 행위를 전략 클래스로 생성하고, 유사한 행위들을 캡슐화 하는 인터페이스를 정의하며, 객체의 행위를 동적으로 바꾸고 싶은 경우 직접 행위를 수정하지 않고 전략 클래스만 바꿔주기만 함으로써 행위를 확장할 수 있게 하는 방법이다.

### Design Principles

* 애플리케이션에서 달라지는 부분을 찾아내고, 달라지지 않는 부분으로부터 분리시킨다.
  즉, 바뀌는 부분은 따로 뽑아서 '일반화' 및 '캡슐화'시킨다. 그렇게 하면 나중에 바뀌지 않는 부분에는 영향을 미치지 않은 채로 그 부분만 고치거나 확장할 수 있다.
* 구현체에 의존하는 것이 아닌 추상체에 의존하여 프로그래밍 해야 한다.
* 상속보다 구성을 사용한다 ( 'A는 B이다.' 보다 'A에는 B가 있다.' 가 더 좋을 수 있다. )
  Composition이라고 한다.

### Example Code

* [Duck Sample](https://github.com/nobodyjbj/Algorithm/tree/master/Algorithm/src/main/java/org/designpattern/strategy)

### Class Diagram

![strategy-pattern](https://user-images.githubusercontent.com/21189169/88889707-7ee57a00-d27b-11ea-8d76-09d229f9b603.JPG)
