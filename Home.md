## 프로젝트 명
Shelter

## 팀 이름
D2C2(개둘냥이둘)

## 포지션 분배
### Front-end
**박정혁**, 이상아, 변민우

### Back-end
**변민우**, 이상아, 함석호

## 기능 리스트업

### Look up map
민우: 왼쪽 탭
상아: 플로팅 버튼
왼쪽 검색 결과 노출, 저장된 쉼터(advance)

### Search shelters
open api, database
search -> filter

### Show details for a shelter
이름, 연락처, 주소, 성별, 기간별 유형
UI: 상아님 기반에 채팅, 전화 처리 어떻게 할지 나중에 정하고 배치 다시 정하기

### Sign in
email, password 입력

### Sign out

### Sign up
가입할 때 입력하는 정보
email, 이름, 패스워드, 연락처, 센터명

게스트
이름, 나이, 성별, 연락처

#### advance
staff 인증과정
admin(센터장) 계정 추가
관리자페이지 추가
쉼터 관리 장이 admin, admin이 나머지 staff 가입시 승인

### Chat
센터 정보에 채팅 아이콘이 같이 있는거 + 지도 화면 하단에 채팅 프로팅 버튼이 있는거

채팅 대상 청소년-해당 센터 직원

#### 두 가지 방법 중 뭐할지 오피스 아워에서 질문
쉼터 목록에서 채팅 버튼을 누르면 해당 쉼터 직원과 채팅방이 열리고 채팅이 가능해진다.
-> 선택된 쉼터에 어떤 직원에 근무하는지 알아야한다.
-> open api로 쉼터 정보를 알아오기 때문에 직원과 쉼터 사이에서 릴레이션을 정의하기가 어렵다. 
1. **쉼터 정보를 디비에 저장하고 스태프와 릴레이션을 만드는 것**
2. 클라이언트에서 쉼터 이름/주소 등을 서버에 보내고, 스태프 테이블에 쉼터 이름/주소 등 정보를 미리 갖고 있고, 정보에 맞는 스태프와 채팅을 개설

#### advance
쉼터 정보를 주기적으로 받아오는 기능 추가



## UI
### Web
<img src="https://github.com/codestates/shelter/blob/dev/wiki-resource/ui-web.png" width="70%">

### Mobile
<img src="https://github.com/codestates/shelter/blob/dev/wiki-resource/ui-mobile.png" width="70%">

### Description
* Filter
```
- FilterComponent
   - FilterConditionComponent
   - FilterListComponent
      - FilterKeywordComponent
      - FilterItemComponent
   - FilterItemDetailComponent
```

* Map
```
- MapComponent
   - ShelterComponent
      - ShelterDetailComponent
```

* Chat
```
- ChatComponent
   - ChatLoginComponent
   - ChatRoomListComponent
      - ChatRoomItemComponent
   - ChatRoomComponent
```


## 기능 플로우
![work-flow](https://user-images.githubusercontent.com/57708971/86101360-1f1d7700-baf5-11ea-93a9-71439562613d.png)

## 스키마 작성
![shelter-db-diagram](https://user-images.githubusercontent.com/35102081/86101131-c77f0b80-baf4-11ea-841e-24de983511e2.png)

## 서버 API 문서
[https://app.gitbook.com/@bmwismw/s/shelt/v/shelter/](https://app.gitbook.com/@bmwismw/s/shelt/v/shelter/)

## 포지션 내 기능별 분배
### Sprint 2 - map
#### client
* client 개발 환경 / 프레임 구축 - 정혁
* map - 상아
* filter - 정혁

#### server
* server 개발 환경 / 프레임 구축 - 민우 / 석호
* get map - 민우
* get shelter - 석호
* get shelter imformation - 석호

#### database
* 기본 테이블 작성 - 민우


### Sprint 3 - authorization, chat
#### client
#### server
#### database

## Team Rules
### 개발
* commit rules
  * [client] / [server] / [database] 머릿말 삽입
  * [Git Commit Message Rule](https://hyeran-story.tistory.com/99)을 따라서 작성한다.
* PR rules
  * feature / number / 이슈 이름
* Node version
  * 12.16.3 

### 시간약속
* 일과 시간(10시~18시) 사이에 30분 이상 자리를 비울 일이 있다면 팀원들이게 미리 알려주기


## 06/29 숙제
1. 기능들 디테일 생각해보기
```
Look up map
Search shelters
Show details for a shelter
Chat
Sign in
Sign out
Sign up
Approve staff
```
2. 지도 api 혼자서 사용해보기
3. 커밋 룰 찾아보기
4. (샤워하면서) 데이터베이스 테이블 생각해보기

## 06/30 숙제
각자 맡은 task 카드 작성하기
socket.io - 석호, 민우
map api - 상아, 정혁 



