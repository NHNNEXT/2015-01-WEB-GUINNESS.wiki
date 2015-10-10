Class명 | URL | Method | Code | 목적
----|----|----|----|----
User | /user | POST | 201 | 회원가입
User | /user/update | POST | | 회원정보수정
|||| 409 | 중복 에러 코드
|||| 412 | 유효성 에러 코드
Group | /groups | GET | 200 | 가입된 그룹 조회
Group | /groups | POST | 201 | 새 그룹 생성
Group | /groups/{groupId} | DELETE | 200 | 그룹 삭제
Group | /groups/update | POST | | 그룹 업데이트
Group | /groups/members/{groupId} | GET | 200 | 그룹 멤버 조회
Group | /groups/members/delete | POST | 200 | 그룹 멤버 삭제(관리자만 가능)
Group | /groups/members/leave | POST | 200 | 그룹 탈퇴(관리자일경우 불가능)
Group | /groups/members/join | POST | 200 | 그룹 가입요청
Group | /groups/members/accept | POST | 200 | 그룹 가입요청 승인
Group | /groups/members/invite | POST | 200 | 그룹에 초대
PComment | /pComments | POST | 201 | 부분코멘트 생성
|||| 412 | 유효성 에러 코드
||| GET | 200 | 부분코멘트 리스트 반환 성공
|| /pComments/readCountByP | GET | 200 | 문단별 부분코멘트 카운트 반환
||| PUT | 201 | 부분코멘트 수정 성공
|||| 412 | 유효성 에러 코드
||| DELETE | 204 | 부분코멘트 삭제 성공
|||| 412 | 유효성 에러 코드
