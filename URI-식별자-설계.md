## URI 식별자 설계

#### 참고 문헌 : HAND_REST_API_DESIGN_RULEBOOK

### URI

REST API는 리소스를 나타낼 때 URI를 사용한다.

REST API설계자는 URI를 만들 때부터 REST API 리소스 모델을 클라이언트에게 전달할 수 있어야 한다.

> 식별자로 할 수 있는 유일한 일은 대상을 나타내는 것이다. 역참조를 할 때가 아니라면 다른 정보를 얻기 위해서 URI의 내용을 들여다 보지 말아야 한다. - 팀 버너스리 -

### URI 형태 

`URI = scheme “ :// ” authority “ / ” path [“ ? ” query] [“ # ” fragment ]`

