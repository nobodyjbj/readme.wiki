## Observer Pattern

### What is Observer Pattern?

* 한 객체의 상태가 바뀌면 그 객체에 의존하는 다른 객체들한테 연락이 가고 자동으로 내용이 갱신되는 방식으로 일대다 객체 의존 관계를 구성하는 패턴이다.

### Design Principles

* 서로 상호작용을 하는 객체 사이에서는 가능하면 느슨하게 결합하는 디자인을 사용해야 한다.
  느슨하게 결합하는 디자인을 사용하면 변경 사항이 생겨도 무난히 처리할 수 있는 유연한 객체지향 시스템을 구축할 수 있다. 객체 사이의 상호의존성을 최소화 할수 있기 때문이다.

### Example Code

* [WeatherData Sample](https://github.com/nobodyjbj/Algorithm/tree/master/Algorithm/src/main/java/org/pattern/observer)
