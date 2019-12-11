- Constructor Injection

```Java
@Controller
public class IndexController {
    private final UserService userService;

    public IndexContoller(UserService userService) {
        this.userService = userService;
    }
}    
```

- return 이 있을 경우
    - return 만 있을 경우 메서드에 붙여서 사용
    - return 만 있지 않을 경우 한 칸의 공백을 주고 사용

```Java
@Controller
public class IndexController {
    ...

    // return 만 있을 경우
    @GetMapping
    public String index() {
        return "index";
    }

    // return 외의 로직이 있을 경우
    @PostMapping
    public String logout(HttpSession httpSession) {
        httpSession.invalidate();

        return "index";
    }
}
```

- 클래스
    - annotation과 같은 것들이 없을 경우 붙여서 작성
    - annotation이 있을 경우 한 칸의 공백을 주고 작성

```Java
@Entity
public class ArticleFeature {
    // annotation이 없을 경우
    private static final String ....

    @Column
    ....
}


@Entity
public class Article extends BaseEntity {
    
    // annotation이 있을 경우
    @Embedded
    private ArticleFeature articleFeature
    ....
}
```

```Java
public void validCheck(Long id) {
    if (!this.id.equals(id)) {
        throw new MismatchException();
    }
}
```

- Controller -> Service 데이터 전송 시 Dto / VO 로 보낸다.
- R(Read, GET) C(Create, POST) U(Update, PUT) D(Delete, DELETE) 순으로 메서드를 작성한다.
    - Controller / Service 메서드 순서를 통일한다.
    - public / 해당 메서드에 해당하는 private / protected 순으로 통일한다.
    - CRUD 보다 GET, POST, PUT, DELETE 로 맞추자는 의견이 많았다.

- Mock
    - InjectMock은 명시적으로 각 테스트 클래스에서 가지고 있는다.
    - 나머지 Mock annotation을 작성한 필드는 MockStorage에 저장하고 접근 제어자는 protected를 사용한다.

```Java
@ExtendWitn(SpringExtension.class)
class MockStroage {
    ...

    @Mock
    protected Comment comment;

    @Mock
    protected User user;

    ...
}

class CommentServiceTest extends MockStorage {
    private static final Long ID = 1L;

    @InjectMocks
    private CommentService injectCommentService;

    ...
```

- JPA
    - JPA Entity에서 원시 타입 사용 금지 (Wrapper Type 사용)

- URI
    - URI convention은 해당 링크의 convention을 따른다. https://www.slipp.net/questions/79
    - URI prefix(base)는 entity의 복수형을 사용한다.
    - URI는 entitiy의 복수형을 사용한다.

- Dto
    - Request, Response라는 단어는 이름에 사용 금지
    - 중첩 클래스 쓰지 맙시다!

- Test
    - DisplayName에 상세히 테스트 내용을 작성한다.
    - 예시) 조건 + 결과
        - 4 이상일 경우 자동차 이동
        - 중복된 이름이 있을 경우 예외 발생
    - test 메서드, class 앞에 접근제한자 없이 생성한다.

- HTTP STATUS CODE
    - 성공 시 OK(200)만 사용
    - 에러 시 403, 404, 500 등 사용

- 메서드
    - Lombok은 쓴다.
        - https://kwonnam.pe.kr/wiki/java/lombok/pitfall
    - Lombok 선언 순서 convention 지킬 것
        - 클래스 선언과 동일하게 순서를 지킬 것
    - Repository에서 custom 메서드의 이름에는 자료형을 사용하지 않기 ex) findUserByEmail (x) -> findByEmail (o)
    - Service Layer의 이름 : Repository의 메서드와 통일시킬 것
    - Controller Layer의 이름 : https://www.slipp.net/questions/79 를 준수할 것

- 기타
    - 데미테르 법칙 준수
    - validation은 메인은 Entity에서 처리, 필요할 시 Dto에 추가
    - validation 로직에 대한 중복 제거는 확실히!
    - indent는 space 4
    - import는 * 없이 작성한다.

- package 관리
    - domain 별로

- 인수 테스트 작성 시
    - Controller에 RequestMapping Url과 동일하게 상수로 작성한다.
    - 상수명은 URL의 순서로 작성한다.
    - 마지막에 /는 작성하지 않는다.
        - ex) API_USERS = "/api/users"

- 같은 클래스의 다른 인스턴스의 field 접근 시, 해당 field를 직접 접근
```java
public class User {
    private String name;
    // ...

    public boolean equalsName(User user) {
        return this.name.equals(user.name);
    }
}
```

- foreignkey 컨벤션 : fk_myTable_referenceTable