### 스프링 REST Docs 적용
- REST Docs 자동 설정
  - @AutoConfigureRestDocs

- RestDocMockMvc 커스터마이징
  - 기본으로 만들어지는 문서는 포멧팅이 되어 있지 않아서 보기 불편하다.
  - RestDocsMockMvcConfigurationCustomizer 구현한 빈 등록
  - @TestConfiguration `=>Test에서만 사용하는 Configuration임을 명시하는 애너테이션`
  - @Import(RestDocsConfiguration.class)

```java
@TestConfiguration
public class RestDocsConfiguration {

    @Bean
    public RestDocsMockMvcConfigurationCustomizer restDocsMockMvcConfigurationCustomizer() {  //lambda로 변환 가능
        return new RestDocsMockMvcConfigurationCustomizer() {
            @Override
            public void customize(MockMvcRestDocumentationConfigurer configurer) {
                configurer.operationPreprocessors().withRequestDefaults(Preprocessors.prettyPrint());
                configurer.operationPreprocessors().withResponseDefaults(Preprocessors.prettyPrint());
            }
        };
    }
}
```
- Import 해준다.
```java
@SpringBootTest
@AutoConfigureMockMvc
@AutoConfigureRestDocs
@Import(RestDocsConfiguration.class)
public class EventControllerTest {
...
}
```

- 테스트 할 것
  - API 문서 만들기
    - `요청 본문 문서화`
    - `응답 본문 문서화`
    - 링크 문서화
      - profile 링크 추가
  - 응답 헤더 문서화
  
