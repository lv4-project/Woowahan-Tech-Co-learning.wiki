### mockito 사용할 때 thenReturn 또는 willReturn 안에서 다시 다른 mocking 작업을 시작하는 경우 예외 발생
에러메시지
```
Examples of correct stubbing:
    when(mock.isOk()).thenReturn(true);
    when(mock.isOk()).thenThrow(exception);
    doThrow(exception).when(mock).someVoidMethod();
Hints:
 1. missing thenReturn()
 2. you are trying to stub a final method, which is not supported
 3. you are stubbing the behaviour of another mock inside before 'thenReturn' instruction is completed
```

어떤 mock 객체에 대한 mocking작업이 마무리되지 않은 상태에서 다른 mock 객체의 mocking을 시작하는 경우 해당 예외가 발생할 수 있습니다.  

예시)
```
    @Test
    @DisplayName("StudyInfoDto를 page단위로 조회한다.")
    void findInfoDtoPage() {
        // Given
        int offset = 0;
        int pageSize = 10;
        Sort sort = by(Sort.Direction.ASC, "createdDate");
        PageRequest pageRequest = PageRequest.of(offset, pageSize, sort);
        given(studyRepository.findAll(pageRequest)).willReturn(getPageOfStudy(pageSize));   => 문제가 되는 부분

        // When
        List<StudyInfoDto> studyInfoDtoPage = injectStudyService.findInfoDtoPage(pageRequest);

        // Then
        assertThat(studyInfoDtoPage.size()).isEqualTo(pageSize);
    }

    private Page<Study> getPageOfStudy(int pageSize) {
        List<Study> studies = new ArrayList<>();

        for (int i = 0; i < pageSize; i++) {
**            studies.add(getMockStudy());**
        }
        return new PageImpl<>(studies);
    }

    private Study getMockStudy() {
        Study mockStudy = mock(Study.class);

        given(mockStudy.getId()).willReturn(1L);      => willReturn 안에서 또 willReturn이 등장하는 부분
        given(mockStudy.getPresenter()).willReturn(user);

        return mockStudy;
    }

```
위와 같은 경우에 getPageOfStudy 메서드를 willReturn 밖에서 호출해서 결과를 먼저 받고, 그 뒤에 받은 결과를 willReturn의 인자로 넘겨주는 방식으로 해결해야 합니다.  

참고 링크 : https://stackoverflow.com/questions/26318569/unfinished-stubbing-detected-in-mockito