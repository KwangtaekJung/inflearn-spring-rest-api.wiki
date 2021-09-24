### Account 도메인 추가
- OAuth2로 인증을 하려면 일단 Account 부터
  - id
  - email
  - password
  - roels

- AccountRoles
  - ADMIN, USER

- JPA 맵핑
  - @Table(“Users”) `=> 여기서는 그냥 Account로 만든다.`

- JPA enumeration collection mapping
```java
    @ElementCollection(fetch = FetchType.EAGER)
    @Enumerated(EnumType.STRING)
    private Set<AccountRole> roles;
```

- Event에 owner 추가
```java
    @ManyToOne
    Account manager;
```
