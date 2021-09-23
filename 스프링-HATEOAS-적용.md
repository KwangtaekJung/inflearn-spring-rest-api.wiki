### 스프링 HATEOAS 적용
- 버전 업되면서 많이 변경됨. (현재 HATEOAS 1.3.3 기준)
  - https://docs.spring.io/spring-hateoas/docs/current/reference/html/#fundamentals.representation-models

- EvnetResource 만들기 (현재 삭제됨.)
  - extends ResourceSupport의 문제
    - @JsonUnwrapped로 해결
    - extends Resource<T>로 해결
  - The Changes: Presentation models
    ```
    ResourceSupport is now RepresentationModel
    Resource is now EntityModel
    Resources is now CollectionModel
    PagedResources is now PagedModel
    ```
```java
    @PostMapping
    public ResponseEntity createEvent(@RequestBody @Valid EventDto eventDto, Errors errors) {
        if (errors.hasErrors()) {
            return ResponseEntity.badRequest().body(errors);
        }

        eventValidator.validate(eventDto, errors);
        if (errors.hasErrors()) {
            return ResponseEntity.badRequest().body(errors);
        }

        Event event = modelMapper.map(eventDto, Event.class);
        event.update();
        Event newEvent = eventRepository.save(event);

//      URI createdUri = linkTo(EventController.class).slash("{id}").toUri();
        WebMvcLinkBuilder linkBuilder = linkTo(EventController.class).slash(newEvent.getId());

        EntityModel<Event> model = EntityModel.of(newEvent);
        model.add(linkBuilder.withSelfRel());
        model.add(linkBuilder.withRel("query-events"));
        model.add(linkBuilder.withRel("update-event"));

        return ResponseEntity.created(linkBuilder.toUri()).body(model);
    }
```


- 테스트 할 것
  - 응답에 HATEOA와 profile 관련 링크가 있는지 확인.
    - self (view)
    - update (만든 사람은 수정할 수 있으니까)
    - events (목록으로 가는 링크)

```java
    @Test
    @DisplayName("정상적으로 이벤트를 생성하는 테스트")
    @TestDescription("정상적으로 이벤트를 생성하는 테스트") // Junit5에서 @DisplayName으로 변경하면 된다.
    public void createEvent() throws Exception {
        EventDto event = EventDto.builder()
                .name("Spring")
                .description("REST API Development with Spring")
                .beginEnrollmentDateTime(LocalDateTime.of(2018, 11, 23, 14, 21))
                .closeEnrollmentDateTime(LocalDateTime.of(2018, 11, 24, 14, 21))
                .beginEventDateTime(LocalDateTime.of(2018, 11, 25, 14, 21))
                .endEventDateTime(LocalDateTime.of(2018, 11, 26, 14, 21))
                .basePrice(100)
                .maxPrice(200)
                .limitOfEnrollment(100)
                .location("강남역 D2 스타텁 팩토리")
                .build();

        mockMvc.perform(post("/api/events/")
                        .contentType(MediaType.APPLICATION_JSON)
                        .accept(MediaTypes.HAL_JSON)
                        .content(objectMapper.writeValueAsString(event)))
                .andDo(print())
                .andExpect(status().isCreated())
                .andExpect(jsonPath("id").exists())
                .andExpect(header().exists("Location"))
                .andExpect(header().string("Content-Type", "application/hal+json"))
                .andExpect(header().string(HttpHeaders.CONTENT_TYPE, MediaTypes.HAL_JSON_VALUE))  // 좀 더 type safe 한 방법
                .andExpect(jsonPath("id").value(Matchers.not(100)))
                .andExpect(jsonPath("free").value(false))
                .andExpect(jsonPath("offline").value(true))
                .andExpect(jsonPath("eventStatus").value(EventStatus.DRAFT.name()))
                .andExpect(jsonPath("_links.self").exists())
                .andExpect(jsonPath("_links.query-events").exists())
                .andExpect(jsonPath("_links.update-event").exists())
        ;
    }
```