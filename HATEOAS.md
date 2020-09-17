## HATOAS ( Hypermedia As The Engine Of Application State ) 

#### 참고 블로그 : [REST의 영광을 향한 단계들](https://jinson.tistory.com/190)

HATOAS 를 이해하기 위해서 다시 REST API 에 대해 알고가자.  
REST API 를 내가 이해하기 쉽게 아주 간단히 이야기 하자면 '클라이언트가 어떤 형식의 데이터를 서버에 요청하면 서버에서 응답 값을 [지정된 형식](https://github.com/nobodyjbj/Algorithm/wiki/RestApi-Intro)에 맞춰서 보내주는 것이다.'라고 설명 해보겠다.  

이렇게 이해를 하고 있는 상태에서 HATOAS의 역할을 생각해 보자면 State를 변화시킬수 있는 URI을 서버로부터 받고 그 URI로 State를 변화시키는것이 바로 HATEOAS의 개념이다.
이름을 찾는 요청을 보내면 응답으로 HttpStatus.OK 외에도 삭제, 수정을 할 수 있는 URL이 같이 오게된다. 즉, HATEOAS를 적용해서 어플리케이션을 만든다면 클라이언트가 요청하는 모든 URL은 서버로 부터 받은 Response 범위 안에 표현된다. 
이렇게 하면 리소스로 무엇을 할 수 있는지 알 수 있을 뿐더러 무엇을 어떻게 해야하는지 정보를 받을 수도 있다는 장정을 갖게 된다.

REST API 응답 데이터
```json
{
  "name": "jun"
}
```

HATOAS 도입 응답 데이터
```json
{
  "name": "jun",
  "links": [
    {
      "rel": "self",
      "href": "http://localhost:8080/user"
    },
    {
      "rel": "delete",
      "href": "http://localhost:8080/user/delete"
    },
    {
      "rel": "update",
      "href": "http://localhost:8080/user/update"
    }
  ]
}
```

실은 이제 막 이해한 개념으로 더욱 정리하는 것은 어려울 것 같다. 실제 어떻게 구현해야 위와 같은 응답을 받을 수 있는지 실습으로 이해하려 한다. 실습에는 Spring HATOAS와 Spring Data Api를 함께 도입하여 토이 프로젝트를 구현해 볼 생각이다.