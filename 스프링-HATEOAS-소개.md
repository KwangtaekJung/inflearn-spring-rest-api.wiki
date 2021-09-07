### 스프링 HATEOAS 소개
- Wiki 기반 설명
  - 출처: https://engkimbs.tistory.com/866 [새로비]
```
HATEOAS는 Hypermedia As The Engine Of Application State 의 쟉자로 REST 아키텍처의 한 구성요소입니다.   
이 HATEOAS를 통해서 어플리케이션의 상태를 전이할 수 있는 메커니즘을 제공할 수 있습니다.    


예로 들어, 송금 어플리케이션이 현재 Home 화면을 나타내는 상태에 있다고 생각해 봅시다.  
이 Home 화면에는 입금, 출금, 송금 등 다른 화면 혹은 기능, 리소스로 갈 수 있는 링크들이 존재할 것입니다.  
이 링크를 통해서 다른 페이지로 가는 것을 다른 상태로 전이한다고 보고 이 링크들에 대한 레퍼런스를 서버 측에서 전송합니다. 
그럼으로서 클라이언트가 명시적으로 링크를 작성하지 않고도 서버 측에서 받은 링크의 레퍼런스를 통해 어플리케이션의 상태 및 전이를 표현할 수 있습니다.  
이것이 바로 올바른 REST 아키텍처에서의 HATEOAS 구성법입니다.
```
For example, this GET request fetches an account resource, requesting details in a JSON representation:
```
GET /accounts/12345 HTTP/1.1
Host: bank.example.com
...
```
The response is:
```
HTTP/1.1 200 OK

{
    "account": {
        "account_number": 12345,
        "balance": {
            "currency": "usd",
            "value": 100.00
        },
        "links": {
            "deposits": "/accounts/12345/deposits",
            "withdrawals": "/accounts/12345/withdrawals",
            "transfers": "/accounts/12345/transfers",
            "close-requests": "/accounts/12345/close-requests"
        }
    }
}
```


- 스프링 HATEOAS
  - https://docs.spring.io/spring-hateoas/docs/current/reference/html/
  - 링크 만드는 기능
    - 문자열 가지고 만들기
    - 컨트롤러와 메소드로 만들기
  - 리소스 만드는 기능
    - 리소스: 데이터 + 링크
  - 링크 찾아주는 기능
    - Traverson
    - LinkDiscoverers
  - 링크
    - HREF
    - REL (링크와의 관계)
      - self
      - profile
      - update-event
      - query-events
      - ...
