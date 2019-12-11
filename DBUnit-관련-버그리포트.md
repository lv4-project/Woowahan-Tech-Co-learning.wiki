#### 연관관계 매핑 관련 버그
- DBUnit을 사용하는 경우, 테스트 메소드가 끝나면서 user를 매번 자동 삭제하게 됩니다. 이 때, study에서 참조하고 있던 user가 cascade 설정 없이 지워지면서 예외가 발생하였습니다. 따라서 OnDelete 속성을 cascade로 설정해 주었습니다.<br>
```java
  @ManyToOne
  @JoinColumn(name = "user_id")
  @OnDelete(action = OnDeleteAction.CASCADE)
  private User user;
```

- Error message
```
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "FKKHCYNGF15W120K4WX6PP21IJN: PUBLIC.STUDY FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USER(ID) (1)"; SQL statement:
delete from USER [23503-200]
```