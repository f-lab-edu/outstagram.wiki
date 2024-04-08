## 프로토타입만 보기
[프로토타입 링크](https://ovenapp.io/project/FB6A6IfhhAefmu0APqO4OGrZVT40nWPr#BkLpL)

## 1️⃣ 로그인 화면
![01_로그인 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/29e3908a-0a70-4f45-8e2a-9dd85a023145)
### 기능 정의

- 아이디, 비밀번호 조합으로 로그인

### API

- 로그인
    
    `POST /login`
    

## 2️⃣ 회원 가입 화면
![2_회원 가입 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/1649f8c1-80d5-409d-8338-e4e6ebb1c41b)

### 기능 정의

- 아이디는 unique한 값 → 중복 확인
    - 8자 이상 가능
    - 이메일 형식만 가능
- 비밀번호는 영문 대/소문자, 숫자, 특수기호 중 택 2 & 8자 이상
- 비밀번호 확인을 위해 2번 입력
- 닉네임도 unique한 값 → 중복 확인
    - 최소 4자 이상 가능

### API

- 회원가입 완료
    
    `POST /signup`
    

## 3️⃣ 메인 화면
![03_메인 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/eaeed612-ae2a-4b57-b021-7738fbdd61a5)

### 기능 정의

- 로그인한 유저의 게시물과 팔로우한 유저들의 게시물 리스트 가져오기

### 게시물 당 정보

- 게시물 ID
- 게시물 이미지
- 게시물 내용
- 좋아요 여부
- 좋아요 갯수
- 댓글 갯수
- 북마크 여부
- 게시물 작성한 유저의 프로필 & 닉네임
- 생성 순으로 정렬해서 리턴
- 게시물 클릭 시, 게시물 상세 화면으로

### API

- 유저의 홈 화면 불러오기
    
    `GET /home`
    

## 4️⃣ 게시물 상세 화면
![04_게시물 상세 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/da0ce012-4273-48a2-9593-c427573b039b)

### 기능 정의

- 유저가 클릭한 게시물의 상세 내용과 댓글 및 대댓글을 보여준다

### 보여줄 정보

- 게시물 작성자 썸네일
- 게시물 작성자 닉네임
- 게시물 이미지
- 게시물 내용
- 좋아요 여부
- 좋아요 갯수
- 북마크 여부
- 게시물의 댓글
    - 게시물 대댓글

### API

- 게시물 상세 정보
    
    `GET 
    /users/{userId}/posts/{postID}`
    
- 게시물에 댓글 달기
    
    `POST /users/{userId}/posts/{postId}/comments`
    
- 게시물 대댓글 달기
    
    `POST /users/{userId}/posts/{postId}/comments/{commentId}`
    
- 게시물 북마크하기
    
    `POST /bookmarks`
    
- 게시물 북마크 취소하기
    
    `DELETE /bookmarks`
    

## 5️⃣ 게시물 수정 화면
![05_게시물 수정 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/80802bdf-1a32-46af-95b5-8613451d6679)

### 기능 정의

- 현재 로그인한 유저 ID와 게시물 작성자 ID 같을 시, 수정 및 삭제 가능
- 업로드한 사진은 수정 불가능
- 게시물 내용만 수정 가능

### API

- 게시물 수정 화면 불러오기
    
    `GET /users/{userId}/posts/{postId}/edit`
    
- 게시글 수정
    
    `PATCH /users/{userId}/posts/{postId}`
    

## 6️⃣ 게시물 삭제 화면
![06_게시글 삭제 팝업 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/2771d1b9-f1cf-4eda-9652-5808549e2526)

### 기능 정의

- 현재 로그인한 유저 ID와 게시물 작성자 ID가 같을 때 삭제 가능

### API

- 게시물 삭제
    
    `DELETE /users/{userId}/posts/{postId}`
    

## 7️⃣ 게시물 작성 화면
![07_게시물 추가 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/eb4f5409-3e1f-481f-9760-4d3340654ea3)

### 기능 정의

- 게시물 사진 업로드(필수)
    - 1장만 가능..?
- 게시물 내용 입력
    - 255자

### API

- 게시물 등록
    
    `POST /posts`
    

## 8️⃣ 프로필 - 나의 게시물 화면
![08_프로필 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/a0908c48-1d9e-4e2b-bcb4-beda7555a1d2)

### 기능 정의

- 로그인 유저 정보와 나의 게시물 목록을 보여준다
    - 게시물을 최신 생성 순으로 나열
- 나의 게시물 보여주는게 default

### API

- 프로필 화면 가져오기
    - 단일 요청
        
        `GET /profile/`
        
    - 별도 요청
        
        `GET /profile`
        
        `GET /posts`
        
    - 둘 중 뭐가 맞는지 모르겠습니다!

## 9️⃣ 프로필 - 북마크한 게시물 화면
![09_북마크한 게시물 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/f6f5f363-6a04-4694-ace6-8a1e4fc28289)

### 기능 정의

- 내가 북마크한 게시물들의 목록을 보여준다

### API

- 프로필에서 북마크한 게시물 가져오기
    - `GET /bookmarks`
    - `GET /profile/bookmarks`
    - 둘 중 뭐가 맞는건지 모르겠슴다!

## 🔟 좋아요한 게시물 화면
![10_좋아요한 게시물 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/4fd34e0e-2a9c-4562-bd74-437cf7c840ac)

### 기능 정의

- 내가 좋아요 누른 게시물 목록 보여주기

### API

- 내가 좋아요 누른 게시물 목록 가져오기
    `GET /likes`


## 1️⃣1️⃣ 내 정보 수정 검증 화면
![11_내 정보 수정 검증 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/d464b451-936a-41f8-b9bd-d96737a5bf3a)

### 기능 정의

- 내 정보 수정 전, 보안을 위해 유저 확인 절차 진행

### API

- 비밀번호 입력을 통해 유저 검증
    
    `POST /sessions/verification`
    

## 1️⃣2️⃣ 내 정보 수정 화면
![12_내 정보 수정 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/65779fd2-5db1-4c3a-a0d2-edb052cb37f4)

### 기능 정의

- 현재 유저의 프로필 정보를 불러온다
- 아이디는 수정 불가능
- 사진, 비밀번호, 닉네임 수정 가능
- 닉네임은 중복 확인 절차 필요

### API

- 내 정보 불러오기
    
    `GET /profile`
    
- 내 정보 수정하기
    
    `PATCH /profile`
    

## 1️⃣3️⃣ 알림 화면
![13_알림 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/ab0ee6d9-b752-4f62-8ae1-ec9dfd522eeb)

### 기능 정의

- 본인의 게시물에 좋아요 눌리거나 댓글이 달리거나 누군가가 본인을 팔로우할 때 유저에게 알림 메시지 전송
- 해당 알림 클릭 하면 읽은걸로 간주
- 모두 읽음 버튼을 통해 모든 알림 읽음 처리 
- 최신 순으로 정렬

### API

- 유저 알림 목록 가져오기
    
    `GET /notifications`
    
- 해당 알림 클릭 시
    `PATCH /notifications/{notification_id}/read` -> read는 동사인데 URL에 넣으면 restful 하지 않은거 같은데...
    - 게시물 좋아요, 댓글 알림
        
        `GET /posts/{postId}`
        
    - 팔로우 알림 클릭 시
        
        `GET /followers`

- 모두 읽음 처리
    `PATCH /notifications/readall` -> readall도  동사인데 URL에 넣으면 restful 하지 않은거 같은데...

## 1️⃣4️⃣ 팔로워 화면
![14_팔로워 목록 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/93ff6585-4eec-4291-947c-a84d2ba05c58)

### 기능 정의

- 현재 유저를 팔로우하고 있는 유저 목록을 보여준다
- 최신에 팔로우한 순서대로
- 삭제 버튼을 통해 날 팔로우하는 유저 삭제 가능

### API

- 팔로워 목록 가져오기
    
    `GET /follwers`
    
- 팔로워 삭제하기
    
    `DELETE /follwers/{follwerId}`
    

## 1️⃣5️⃣ 팔로우 화면
![15_팔로우 목록 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/c04d010c-d02b-4e82-8b78-4a5949a1c9b0)

### 기능 정의

- 내가 팔로우하고 있는 유저 목록 보여준다
- 팔로잉 버튼을 통해 팔로우를 취소할 수 있다

### API

- 팔로우 목록 가져오기
    
    `GET /followings`
    
- 팔로잉 취소
    
    `DELETE /followings/{followingId}`
    

## 1️⃣6️⃣ 다른 유저 프로필 화면
![16_다른 유저 프로필 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/7bcc5119-aa47-43fd-bd1f-c305a7e74f21)

### 기능 정의

- 게시물, 팔로워, 팔로잉 등을 통해 다른 유저 클릭 시 해당 유저의 프로필 화면으로 이동
- 해당 유저의 정보와 게시글 목록 보여준다

### API

- 단일 point
    
    `GET /users/{userId}/profile`
    
- 유저 정보와 게시글 목록 별도로 처리
    
    `GET /users/{userId}/profile`
    
    `GET /users/{userId}/posts`
    

## 1️⃣7️⃣ 설정 화면
![17_설정 화면](https://github.com/f-lab-edu/outstagram/assets/123347183/840f2ef0-0f77-4944-bd79-1f7c903deb38)

### 기능 정의

- 로그아웃, 회원 탈퇴 버튼

### API

- 로그아웃
    
    `PATCH /settings/logout`
    
- 회원 탈퇴
    
    `DELETE /settings/signout`
