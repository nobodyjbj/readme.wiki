## HATOAS ( Hypermedia As The Engine Of Application State )

HATOAS 를 이해하기 위해서 다시 REST API 에 대해 알고가자.  
REST API 를 내가 이해하기 쉽게 아주 간단히 이야기 하자면 '클라이언트가 어떤 형식의 데이터를 서버에 요청하면 서버에서 응답 값을 [지정된 형식](https://github.com/nobodyjbj/Algorithm/wiki/RestApi-Intro)에 맞춰서 보내주는 것이다.'라고 설명 해보겠다.  

이렇게 이해를 하고 있는 상태에서 HATOAS의 역할을 생각해 보자면 State를 변화시킬수 있는 URI을 서버로부터 받고 그 URI로 State를 변화시키는것이 바로 HATEOAS의 개념입니다.
이름을 찾는 요청을 보내면 응답으로 HttpStatus.OK 외에도 삭제, 수정을 할 수 있는 URL이 같이 오게 됩니다. 즉 HATEOAS를 적용해서 어플리케이션을 만든다면 클라이언트가 요청하는 모든 URL은 서버로 부터 받은 Response 범위 안에 있을것이고 안정적인 URL일것입니다. 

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

실은 이제 이해한 이야기로 더 좋은 포스팅을 할 수는 없지만 앞으로 나아가야 하므로 다음엔 Spring에서 HATOAS를 사용하는 방법을 해보고 Spring Data Api 와 함께 사용 해보도록 하자.