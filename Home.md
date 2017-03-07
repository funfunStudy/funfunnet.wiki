
##Planning

* 초기멤버: 백규, 명인, 형석, 재용
* 담당: Backend(백규, 재용), Frontend(형석, 명인), Devops(재용, 명인), 안드로이드(추후협의) 
* 프로젝트 이름: 뻔뻔넷
* 비용처리: 월 회비 만원
* 브랜칭 모델: master, develop, release, bugfix, hotfix
* 코드리뷰: 디자인 리뷰(오프라인), 코드리뷰(2명 - 필요시, kevin or 성큼이님 중 한분 추가)
* 개발 프로세스: ToDo, InProgress, Resolved, Reopen, Closed
* 코딩 컨벤션 
  * [Databricks Scala Coding Style Guide](https://github.com/databricks/scala-style-guide/blob/master/README-KO.md)
  * IntelliJ 기본 스타일 활용 
  * 코드 정적분석 툴(checkstyle 등 검토)  
* 마일스톤
초기셋업(2.9 ~ 4.18): 개발환경 셋팅, 요구사항 구체화, Hello World Project, 화면 레이아웃 디자인
v0.1(4.19 ~ 7월): 크롤링 기능, 

##Environment

* 클라우드: AWS
* 프로젝트 관리: GitHub (필요시 별도의 툴 사용)
* 소스코드 저장소: GitHub
* CI: GitLab CI
* 개발 의존성 관리: 추가 필요한 시점에 적용
* 문서 관리: GitHub

##Stack

* 개발 언어: 
  * frontend: elm
  * backend: scala
* 개발 프레임워크: Play! scala

##Requirement

* 뻔뻔넷은 페이스북, 트위터, 유명 커뮤니티 등에 올라온 개발 관련 컨텐츠 크롤링할 수 있다.
* 사용자는 컨텐츠 평점을 줄 수 있다.
* 뻔뻔넷은 컨텐츠를 자동으로 분석 및 분류해서 Display할 수 있다. 
* 사용자는 필터링 기능을 활용하여 빠르고 쉽게 원하는 데이터를 찾을 수 있다. 
* 뻔뻔넷은 비슷한 관심사를 가진 사람들을 맵핑하여 스터디 그룹 추천할 수 있다.
* O2O 서비스로 스터디 그룹과 모임공간을 연계할 수 있다.
* 사용자가 컨텐츠를 직접 추가 작성할 수 있다. 
* 모바일에서도 뻔뻔넷 컨텐츠를 동일하게 볼 수 있다.
* 사용자는 컨텐츠에 책갈피 기능을 사용할 수 있다.
* 뻔뻔넷은 사용자가 이미 읽은 컨텐츠 사용자가 인지할 수 있도록 표시할 수 있다.
* 사용자는 컨텐츠에 댓글을 달 수 있다. 
* 뻔뻔넷은 스터디, 해외취업, 구직, 자유 게시판을 제공한다.
* 뻔뻔넷의 모든 컨텐츠 및 업로드된 글은 Hash Tag를 기반으로 검색하여 볼 수 있다.
* 사용자는 뻔뻔넷에 로그인/로그아웃할 수 있다. (구글, 페이스북 연동)

* 크롤링 기능 
 * v0.1 - 정해진 도메인 기반 크롤링(유투브, 미디엄)
* 프론트엔드 
 * v0.1 - 크롤링된 데이터를 정해진 포멧으로 display, 모바일에서 볼수 있도록..
* API, DB
 * v0.1 - 크롤링된 데이터 모델링 및 구현
* Slack 연동
 * v0.1 - 업데이트된 내용 Slack을 전송
* 검색 기능
 * v0.1 - 크롤링된 데이터 Hash Tag 기반으로 검색 기능
* 데이터 분석(v0.2)



# 리서치 자료
* [Elm with Paly (명인)](https://github.com/funfunStudy/funfunnet/wiki/elm-with-play)