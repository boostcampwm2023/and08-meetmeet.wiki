## 숙제 검사

### 1. 이슈 나누기

- 세찬님 : 이슈 이렇게 나누면 이거 커밋 하나 날리고 이슈 닫아야하나… 라는 찬민님 말씀
    
    그렇게 되면 너무 귀찮을 것 같다. 여러 개로 묶어서 해도 될 것 같다… 큰 단위로 해도 괜찮지 않을까??? 저희가 맞춰서 큰 태스크로 묶어서 하고 싶다…
    
    depth가 너무 깊어지면 관리하기 힘들 것 같아서 최대 깊이를 2로 고정하는게 좋지 않을까.
    
- 근범님 : 여러팀을 염탐하면서.. 제일 좋았던 팀의 예시 → 화면단의 기능단위로 하나씩 나눈다.
    - 사용자가 자체 로그인을 한다.
    - 사용자가 회원가입을 한다.
    - 사용자가 카카오 로그인을 한다.
    - 사용자가 달력을 통해 일정을 확인한다.
    - 사용자가 달력에 일정을 추가한다.
        - 일정 추가 페이지로 이동
        - 각각의 제한에 맞게 값 입력 받기(필수 체크, 각 입력에 유효성 검사)
        - 일정 추가를 서버에 요청
        - 서버에서 날아온 응답에 따라 ui 변경
            - 실패인 경우 일정 추가 페이지에서 오류 메시지 띄워주기
            - 성공인 경우 성공 메시지와 함께 달력 페이지로 돌아가기
- 졸린 찬민님 : 근범님 보다 좀 더 이슈를 크게 잡아야 한다. 달력 기능 하나를 이슈로 잡는다면 달력 하나에서 여러 기능이 있다. 좀 더 단위를 크게 한다. 근범님 보다는 이슈가 좀 더 크면 좋겠다. 세세하게 나누면 이슈가 많아져서 관리가 어려운 측면도 있을 것 같다.
    
    잘나눠야할 것 같다
    
- 해림님 : 근범님이랑 비슷하다. 아래 예시 준비
    - 카카오 로그인
        - [ ]  카카오 로그인 api를 통해 카카오 로그인
        - [ ]  해당 로그인 정보가 있는 지 확인하기 위한 서버 요청
            - [ ]  최초 로그인일 경우
                - [ ]  서버에 로그인 정보를 보낸다.
                - [ ]  성공 여부에 따라 프로필 설정 페이지로 화면이 전환된다.
            - [ ]  최초 로그인이 아닌 경우 캘린더 페이지(메인)로 화면이 전환된다.
- 다정님 : 해림님처럼 스토리 하나하나를 이슈 단위로 생각.(하나의 기능) 그 안에 세부적인 테스크를 나누자.

정리하자면

→ 화면단위로 나누자

→ 명확하게 해야한다.

→ 사용자를 고려했을때 이슈 단위로 나누자

→ 이슈-테스크를 2단위로 나누자

### 2. 앱 로고

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/c37d2a08-f9f7-4e0d-afd0-b71e701fd047/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/74b9f446-5dd3-4f24-8e93-e1911f0edcd2/Untitled.png)

🍄

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/c4144bf4-5ba5-4419-912d-567f119f19e3/Untitled.png)

🍄

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/c3ec4627-6212-409f-aa35-559d89a7417c/Untitled.png)

![meetmeet-high-resolution-logo (1).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/48574357-342f-4bed-9a37-9292736767d2/meetmeet-high-resolution-logo_(1).png)

🍄

![IMG_2604.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/0042149e-b18f-45da-a91f-409c59db241b/IMG_2604.png)

🍄🍄

![meetmeet-high-resolution-logo.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/93f0dfb2-e672-485c-a7fd-9c8b488ccc1e/meetmeet-high-resolution-logo.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/2dac34f7-e83b-484f-b52e-348856b6e1da/Untitled.png)

🍄

![IMG_2604.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/0042149e-b18f-45da-a91f-409c59db241b/IMG_2604.png)

🍄🍄

![meetmeet-high-resolution-logo.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/9233c273-517e-46d5-83eb-f6e2b7bb0125/93f0dfb2-e672-485c-a7fd-9c8b488ccc1e/meetmeet-high-resolution-logo.png)

### 3. 알림

- 해림님 : 서버에서 받는 알림 → FCM
    
    알림은 내장 캘린더에 위임 하자 ㅎㅎ… 날로 먹자
    
    안드로이드 단에서 알아서 가능
    
- 찬민님 : 검색하니 FCM만 나온다… pub/sub 검색하니 안드로이드 인앱 결제만 나옴… 알림 할거면 FCM
    
    채팅은 웹소켓 써서 하는 것 찾아봄. 어려우면 파이어베이스 리얼타임데이터베이스 써도 될듯
    
- 근범님 : 비슷하게 알림은 서버를 거치는건 fcm에 대해서 탐색함. 일정을 했을때 알림에 관한건 서버에 저장안하고 로컬 데이터베이스에 저장한다고 했던 것 같아 이걸 어캐하지 했는데, 안드로이드 알람매니저로 지정한 시간에 알람을 할 수 있는 게 있는 것 같아 그걸 써보면 어떤가…
- 세찬님 : FCM 하면 단점은 안드로이드 기기에 정보를 저장하고 나중에 다중 기기로 접속했을 때 어떻게 해야할까… pub/sub은 보안 취약 + 러닝 커브가 크다….
    
    FCM을 쓰는 쪽이 조금 더 좋을 것 같다.
    
- 다정님  : FCM이 제일 많이 레퍼런스가 있었다. 어떻게 사용하는 지 찾아봄. 알림하는 것은 서버에서 알려줄 수 없다… 오프라인에 접속하면 어떻게 할 지에 대해 고민해 봄… 로컬 데이터베이스 활용이 필요할 것으로 보인다.

### 오늘 할 일

- [x]  이슈 나누기
- [x]  이슈 기간 예상하기
- [x]  이슈 등록하기(스프린트)
- [ ]  ~~역할 분배~~
- [ ]  프로젝트 설정
    - [ ]  Android
    - [ ]  Backend

---

- 내일 스크럼 때 역할 배분 및 프로젝트 설정