### 25.인덱스 핸들러 만들기
#### 현재 버전 기준으로 많이 변경됨.
- https://docs.spring.io/spring-hateoas/docs/current/reference/html/#migrate-to-1.0.changes
- 참고: https://halfstorage.tistory.com/60
```java
    @PostMapping
    public ResponseEntity createEvent(@RequestBody @Valid EventDto eventDto, Errors errors) {
        if (errors.hasErrors()) {
            EntityModel<Errors> errorsEntityModel = EntityModel.of(errors);
            errorsEntityModel.add(linkTo(methodOn(IndexController.class).index()).withRel("index"));
            return ResponseEntity.badRequest().body(errorsEntityModel);
        }

        eventValidator.validate(eventDto, errors);
        if (errors.hasErrors()) {
            // 위의 내용과 실제 구현 내용은 동일함.
            return ResponseEntity.badRequest().body(ErrorsResource.modelOf(errors));
        }

        Event event = modelMapper.map(eventDto, Event.class);
        event.update();
        Event newEvent = eventRepository.save(event);

        WebMvcLinkBuilder linkBuilder = linkTo(EventController.class).slash(newEvent.getId());

        EntityModel<Event> model = EntityModel.of(newEvent);
        model.add(linkBuilder.withSelfRel());
        model.add(linkBuilder.withRel("query-events"));
        model.add(linkBuilder.withRel("update-event"));
        model.add(linkTo(EventController.class).slash("docs/index.html#resources-events-create").withRel("profile"));

        return ResponseEntity.created(linkBuilder.toUri()).body(model);
    }
```
```java
public class ErrorsResource extends EntityModel<Errors> {

    public static EntityModel<Errors> modelOf(Errors errors) {
        EntityModel<Errors> errorsModel = EntityModel.of(errors);
        errorsModel.add(linkTo(methodOn(IndexController.class).index()).withRel("index"));
        return errorsModel;
    }
}
```
- 인덱스 핸들러
  - 다른 리소스에 대한 링크 제공
  - 문서화
```java
@GetMapping("/api")
    public ResourceSupport root() {
        ResourceSupport index = new ResourceSupport();
        index.add(linkTo(EventController.class).withRel("events"));
        return index;
    }
```

- 테스트 컨트롤러 리팩토링
  - 중복 코드 제거

- 에러 리소스
  - 인덱스로 가는 링크 제공
