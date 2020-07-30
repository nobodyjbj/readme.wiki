## Strategy Pattern

### What is Strategy Pattern?

* 변경되는 부분과 변경되지 않는 부분을 관점에 의해 분리하고 변경되는 부분(행동, 알고리즘)을 캡슐화고 관리할 수 있다.  이렇게 하면 로직을 독립적으로 관리할 수 있는 장점이 있다.

### Design Principles

* 애플리케이션에서 달라지는 부분을 찾아내고, 달라지지 않는 부분으로부터 분리시킨다.
  즉, 바뀌는 부분은 따로 뽑아서 '캡슐화'시킨다. 그렇게 하면 나중에 바뀌지 않는 부분에는 영향을 미치지 않은 채로 그 부분만 고치거나 확장할 수 있다.
* 구현체에 의존하는 것이 아닌 추상체에 의존하여 프로그래밍 해야 한다.
* 상속보다 구성을 사용한다 ( 'A는 B이다.' 보다 'A에는 B가 있다.' 가 더 좋을 수 있다. )
  Composition이라고 한다.

### Example Code

* [Duck Sample](https://github.com/nobodyjbj/Algorithm/tree/master/Algorithm/src/main/java/org/designpattern/strategy)

### Class Diagram

![strategy-pattern](https://user-images.githubusercontent.com/21189169/88889707-7ee57a00-d27b-11ea-8d76-09d229f9b603.JPG)
