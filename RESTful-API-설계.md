분류 | URL | Method | Code | 목적
----|----|----|----|----
공통 | | | 409 | 중복 에러
 | | | 412 | 유효성 에러
User | /user | POST | 201 | 회원가입
 | /user/update | POST | | 회원정보수정
Group | /groups | GET | 200 | 가입된 그룹 조회
 | /groups | POST | 201 | 새 그룹 생성
 | /groups/{groupId} | DELETE | 200 | 그룹 삭제
 | /groups/update | POST | | 그룹 업데이트
 | /groups/members/{groupId} | GET | 200 | 그룹 멤버 조회
 | /groups/members/delete | POST | 200 | 그룹 멤버 삭제(관리자만 가능)
 | /groups/members/leave | POST | 200 | 그룹 탈퇴(관리자일경우 불가능)
 | /groups/members/join | POST | 200 | 그룹 가입요청
 | /groups/members/accept | POST | 200 | 그룹 가입요청 승인
 | /groups/members/invite | POST | 200 | 그룹에 초대
Note | /notes/ | POST | 201 | 노트 생성
Note | /notes/{noteId} | GET | 200 | 노트 조회
Note | /notes/{noteId} | PUT |  | 노트 수정
Note | /notes/{noteId} | DELETE | | 노트 삭제
PComment | /pComments | POST | 201 | 부분코멘트 생성
||| GET | 200 | 부분코멘트 조회
||| PUT | 201 | 부분코멘트 수정
||| DELETE | 204 | 부분코멘트 삭제
|| /pComments/readCountByP | GET | 200 | 문단별 부분코멘트 카운트 반환
