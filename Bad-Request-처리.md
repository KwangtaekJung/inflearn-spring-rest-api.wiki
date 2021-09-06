### Event 생성 API 구현: Bad Request 처리하기

- @Valid와 BindingResult (또는 Errors)
  - BindingResult는 항상 @Valid 바로 다음 인자로 사용해야 함. (스프링 MVC)
  - @NotNull, @NotEmpty, @Min, @Max, ... 사용해서 입력값 바인딩할 때 에러 확인할 수 있음
  - 참고: [Annotation으로 Enum 검증하기](https://velog.io/@hellozin/Annotation%EC%9C%BC%EB%A1%9C-Enum-%EA%B2%80%EC%A6%9D%ED%95%98%EA%B8%B0)
- 도메인 Validator 만들기
  - Validator 인터페이스 없이 만들어도 상관없음

- 테스트 설명 용 애노테이션 만들기 `=>JUnit5에서는 @DisplayName 지원함.`
  - @Target, @Retention

- 테스트 할 것
- 입력 데이터가 이상한 경우 Bad_Request로 응답
  - 입력값이 이상한 경우 에러
  - 비즈니스 로직으로 검사할 수 있는 에러
  - 에러 응답 메시지에 에러에 대한 정보가 있어야 한다.

```
#### 주의점 
- @Valid로 이용하여 검증을 할 수 있는 시점이 정해져있다. 사용자 정의 validator를 이용하면 내가 원하는 시점에 검증할 수 있다.
  - @Controller에서 WebBinder가 바인딩할 때...
  - Spring Jave Bean 매소드가 호출될 때 (매소드의 파라미터 혹은 return에 @Valid를 붙이고 Java Bean에는 @Validated가 붙어 있는 경우 가능)
  - ??

#### 생각할 점
- 사용자가 만든 validator를 등록하는 방법은 @Controller에만 @InitBinder에서만 가능한가?? 이게 의미가 있나??
- Enum validation 은 별도로 만드는것이 의미가 있나?
  - VO에 Enum으로 지정하면, 그 외 값이 들어올 때 바인딩 에러 날것 같음. 그러면 굳이 @Enum을 체크하는 constraint를 만드는 게 의미가 있을까??
    - 확인결과 바인딩 과정에서 exception 발생함. org.springframework.http.converter.HttpMessageNotReadableException
      validation에서는 org.springframework.web.bind.MethodArgumentNotValidException 발생함.


#### 방법1) 
- validator를 등록하지 말고 conatraint를 등록해서 annotation으로 검증을 수행하는 방식을 사용한다.

#### 방법2) 
- @Valid로는 JSR-380 기반의 constraint로 검증하고 사용자 정의 validator로 한번 더 검증한다.
  - 앞에서 exception이 발생하면 뒤쪽 내용은 확인이 안되므로 주의할 것...... 
```