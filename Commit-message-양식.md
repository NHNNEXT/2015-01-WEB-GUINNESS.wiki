## 규칙
1. [벌레, 추가, 삭제, 수정] 태그를 사용한 뒤, 세부 항목을 언급한다.
2. [벌레, 수정]은 해당 항목에 대한 Before와 After를 언급한다.
3. [수정]은 [벌레]로 인한 수정이 아닌, 기능, 목적 상의 수정을 의미한다.
4. 각 [벌레, 추가, 삭제, 수정] 뒤, 같은 라인에 관련 사항을 15자 내외로 한 줄 요약한다.

## 예시
[벌레] : 메서드명 오타 수정
* Before
   - User class의 getter 메서드에 qetUserId로 오타 있었음.
* After
   - User class의 getter 메서드의 qetUserId를 getUserId로 수정함.

[추가] : 주요 모델과 테스트 클래스 추가
* 주요 모델 및 테스트 클래스 추가
   - User, Group, Comment, Note 클래스 생성
* 테스트 클래스 추가
   - UserTest, GroupTest, CommentTest, NoteTest 클래스 생성

