Class명 | URL | Method | Code | 목적
----|----|----|----|----
User | /user | POST | 201 | 회원가입
|||| 409 | 중복 에러 코드
|||| 412 | 유효성 에러 코드
Group | /groups | GET | 200 | 가입된 그룹 조회
PComment | /pComments | POST | 201 | 부분코멘트 생성
|||| 412 | 유효성 에러 코드
||| GET | 200 | 부분코멘트 리스트 반환 성공
|| /pComments/readCountByP | GET | 200 | 문단별 부분코멘트 카운트 반환
||| PUT | 201 | 부분코멘트 수정 성공
|||| 412 | 유효성 에러 코드
||| DELETE | 204 | 부분코멘트 삭제 성공
|||| 412 | 유효성 에러 코드
