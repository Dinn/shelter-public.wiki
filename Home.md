## 프로젝트명
Shelter


## 팀명
D2C2(개둘냥이둘)


## 팀원
* [박정혁](https://github.com/codestates/shelter/wiki/박정혁)
* [변민우](https://github.com/codestates/shelter/wiki/변민우)
* [이상아](https://github.com/codestates/shelter/wiki/이상아)
* [함석호](https://github.com/codestates/shelter/wiki/황석호)


## 포지션 분배
### Front-end
**박정혁**, 이상아, 변민우

### Back-end
**변민우**, 이상아, 함석호


## Requirements
### Bare Minimum
1. **Look up map**
    * 지도 상 쉼터의 위치를 보여준다.
2. **Filter shelters**
    * 쉼터 목록을 필터링하여 보여준다.
3. **Show details for a shelter**
    * 쉼터의 이름, 연락처, 주소, 성별, 기간별 유형 정보를 보여준다.
4. **Sign up**
    * 직원은 이메일, 이름, 비밀번호, 생년월일, 연락처, 근무 중인 쉼터를 입력하고 회원가입한다.
5. **Sign in**
    * 이메일과 비밀번호를 입력해서 로그인한다.
    * 세션 로그인 방식을 사용한다.
6. **Sign out**
    * 로그아웃한다.
7. **Chat**
    * 채팅하고 싶은 쉼터를 지정한다.
    * 청소년과 지정된 쉼터 직원은 채팅으로 메세지를 주고 받는다.
    * 채팅을 시작하기 위해선 이름, 나이, 성별, 연락처를 입력한다.
    * 채팅 메세지는 데이터베이스에 저장되지만 채팅장은 이전 채팅 기록을 불러오지 않는다.

### Advance
1. 지정한 쉼터를 즐겨찾기로 관리한다.
1. 관리자권한을 만들고 관리자(쉼터장)는 직원(staff)을 승인한다.
1. 관리자페이지를 추가한다.
1. 서버가 쉼터 정보를 주기적으로 받아서 데이터베이스에 저장한다.
1. 외부 라이브러리나 모듈을 이용한 인증 방식 <sub>OAuth, firebase, google suite, ... </sub>을 정하고 적용한다.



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

## Schema
![shelter-db-diagram](https://user-images.githubusercontent.com/35102081/86512925-e22ce980-be40-11ea-927f-1dcd827d9ba5.png)

## 서버 API
[https://app.gitbook.com/@bmwismw/s/shelt/v/shelter/](https://app.gitbook.com/@shelter-shelter/s/shelt/v/shelter/)

> 청소년은 회원가입 없이도 서비스를 이용할 수 있지만 채팅기능을 사용하기 위해 입력하는 신상정보는 Sign up 라우터에서 담당한다.

## 포지션 내 기능별 분배
### Sprint 2 - map
#### client
* client 개발 환경 / 프레임 구축 - 정혁
* `map` - 상아
* `filter` - 정혁

#### server
* server 개발 환경 / 프레임 구축 - 민우 / 석호
* `get map` - 민우
* `get shelter` - 석호
* `get shelter imformation` - 석호

#### database
* 초기 데이터베이스 설정(RDS) - 민우
* `shelter`, `staff`, `teens` 테이블 생성 - 민우


### Sprint 3 - authorization / chat
#### client
* `chat` - 민우
* `authorization` - 정혁

#### server
* `post chats` - 석호
* `get most recent chat` - 석호
* `get 'number' of most recent chats` - 석호
* `post signup` - 상아
* `post signin` - 상아

#### database
* `chatRooms`, `messages` 테이블 생성 - 상아

## Team Rules
### 개발
* commit rules
  * `[client]` / `[server]` / `[database]` 머릿말 삽입
  * [Git Commit Message Rule](https://hyeran-story.tistory.com/99)을 따라서 작성한다.
* PR rules
  * `feature / number / 이슈 이름`
* Coding style
  * vscode extension [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) 를 따른다.
  * css naming rule은 [BEM — Block Element Modifier](http://getbem.com/naming/) 을 따른다.
* Node version
  * 12.16.3 

### 시간약속
* Stand up meeting: 매일 오전 10시 10분
* 일과 시간(10시~18시) 사이에 30분 이상 자리를 비울 일이 있다면 팀원들이게 미리 알려준다.