# login service
* 역할: login 기본기능 제공
##  기능
* user account 생성: UserCreate
* user account 조회: UserSearch
* user account 삭제: UserDelete

# main list service
* 역할: main list 기본기능 제공
##  기능
* main list 조회 : mainListSearch
* 개별 list 조회: subListSerch

# list1 service
* 역할: 개별 정보제공 게시판
##  기능
* 개별정보제공 list 조회 : personalBoardSearch

# list2 service
* 역할: 이슈 등록 게시판
##  기능
* IssueList2Add : 이슈 등록
* IssueList2Modify : 이슈 수정
* IssueList2Delete : 이슈 삭제
* IssueList2GetOne : 이슈 조회
* IssueList2GetList : 이슈 리스트 조회

# list3 service
* 역할: 선별 이슈 게시판
##  기능
* SortIssueModify : 선별된 이슈 수정
* SortIssueGetOne : 선별된 이슈 조회
* SortIssueGetList : 선별된 이슈 리스트 조회
