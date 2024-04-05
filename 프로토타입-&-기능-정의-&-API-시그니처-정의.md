## 1️⃣ 로그인 화면

![01_로그인 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/3f331ad5-465b-40ca-b2ba-ba47b1d70669/01_%EB%A1%9C%EA%B7%B8%EC%9D%B8_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 아이디, 비밀번호 조합으로 로그인

### API

- 로그인
    
    `POST /login`
    

## 2️⃣ 회원 가입 화면

![2_회원 가입 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/cd90d3e0-62ac-4c5c-912a-cd94a7ebdfc9/2_%ED%9A%8C%EC%9B%90_%EA%B0%80%EC%9E%85_%ED%99%94%EB%A9%B4.jpg)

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

![03_메인 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/1db3fe78-d8e3-4f35-9256-62bd98223f2b/03_%EB%A9%94%EC%9D%B8_%ED%99%94%EB%A9%B4.jpg)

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

![04_게시물 상세 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/e2987bc9-b8e7-46b8-b2fb-e3f9fbd2b6e3/04_%EA%B2%8C%EC%8B%9C%EB%AC%BC_%EC%83%81%EC%84%B8_%ED%99%94%EB%A9%B4.jpg)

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

![05_게시물 수정 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/5645a798-79fb-41b9-8da5-aac989e92514/05_%EA%B2%8C%EC%8B%9C%EB%AC%BC_%EC%88%98%EC%A0%95_%ED%99%94%EB%A9%B4.jpg)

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

![06_게시글 삭제 팝업 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/6752383d-31de-4fb7-8f67-835eee4e41e4/06_%EA%B2%8C%EC%8B%9C%EA%B8%80_%EC%82%AD%EC%A0%9C_%ED%8C%9D%EC%97%85_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 현재 로그인한 유저 ID와 게시물 작성자 ID가 같을 때 삭제 가능

### API

- 게시물 삭제
    
    `DELETE /users/{userId}/posts/{postId}`
    

## 7️⃣ 게시물 작성 화면

![07_게시물 추가 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/c0ad883c-84b6-48a5-a907-3961b60b92f4/07_%EA%B2%8C%EC%8B%9C%EB%AC%BC_%EC%B6%94%EA%B0%80_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 게시물 사진 업로드(필수)
    - 1장만 가능..?
- 게시물 내용 입력
    - 255자

### API

- 게시물 등록
    
    `POST /posts`
    

## 8️⃣ 프로필 - 나의 게시물 화면

![08_프로필 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/18dbce86-1eaa-4a51-998a-28f8446a75d4/08_%ED%94%84%EB%A1%9C%ED%95%84_%ED%99%94%EB%A9%B4.jpg)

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

![09_북마크한 게시물 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/b7880d9e-4308-4919-8a6c-fc92c12ae28a/09_%EB%B6%81%EB%A7%88%ED%81%AC%ED%95%9C_%EA%B2%8C%EC%8B%9C%EB%AC%BC_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 내가 북마크한 게시물들의 목록을 보여준다

### API

- 프로필에서 북마크한 게시물 가져오기
    - `GET /bookmarks`
    - `GET /profile/bookmarks`
    - 둘 중 뭐가 맞는건지 모르겠슴다!

## 🔟 내 정보 수정 검증 화면

![10_내 정보 수정 검증 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/ea69baab-714c-4ccf-b3a3-ec891f9af5df/10_%EB%82%B4_%EC%A0%95%EB%B3%B4_%EC%88%98%EC%A0%95_%EA%B2%80%EC%A6%9D_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 내 정보 수정 전, 보안을 위해 유저 확인 절차 진행

### API

- 비밀번호 입력을 통해 유저 검증
    
    `POST /sessions/verification`
    

## 1️⃣1️⃣ 내 정보 수정 화면

![11_내 정보 수정 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/5096c2e6-ce82-4566-953c-331e23045acb/11_%EB%82%B4_%EC%A0%95%EB%B3%B4_%EC%88%98%EC%A0%95_%ED%99%94%EB%A9%B4.jpg)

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
    

## 1️⃣2️⃣ 알림 화면

![12_알림 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/4a502d3e-0823-4c20-9f80-b30a98cd121b/12_%EC%95%8C%EB%A6%BC_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 본인의 게시물에 좋아요 눌리거나 댓글이 달리거나 누군가가 본인을 팔로우할 때 유저에게 알림 메시지 전송
- 최신 순으로 정렬

### API

- 유저 알림 목록 가져오기
    
    `GET /notifications`
    
- 해당 알림 클릭 시
    - 게시물 좋아요, 댓글 알림
        
        `GET /posts/{postId}`
        
    - 팔로우 알림 클릭 시
        
        `GET /followers`
        

## 1️⃣3️⃣ 팔로워 화면

![13_팔로워 목록 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/5930918c-b61d-4209-8aba-008bc08d0c0f/13_%ED%8C%94%EB%A1%9C%EC%9B%8C_%EB%AA%A9%EB%A1%9D_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 현재 유저를 팔로우하고 있는 유저 목록을 보여준다
- 최신에 팔로우한 순서대로
- 삭제 버튼을 통해 날 팔로우하는 유저 삭제 가능

### API

- 팔로워 목록 가져오기
    
    `GET /follwers`
    
- 팔로워 삭제하기
    
    `DELETE /follwers/{follwerId}`
    

## 1️⃣4️⃣ 팔로우 화면

![14_팔로우 목록 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/ae6ee9fa-410a-4b9c-a5c5-722858575512/14_%ED%8C%94%EB%A1%9C%EC%9A%B0_%EB%AA%A9%EB%A1%9D_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 내가 팔로우하고 있는 유저 목록 보여준다
- 팔로잉 버튼을 통해 팔로우를 취소할 수 있다

### API

- 팔로우 목록 가져오기
    
    `GET /followings`
    
- 팔로잉 취소
    
    `DELETE /followings/{followingId}`
    

## 1️⃣5️⃣ 다른 유저 프로필 화면

![16_다른 유저 프로필 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/22c7bd1d-22f9-4011-8313-0675ddeee2ae/16_%EB%8B%A4%EB%A5%B8_%EC%9C%A0%EC%A0%80_%ED%94%84%EB%A1%9C%ED%95%84_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 게시물, 팔로워, 팔로잉 등을 통해 다른 유저 클릭 시 해당 유저의 프로필 화면으로 이동
- 해당 유저의 정보와 게시글 목록 보여준다

### API

- 단일 point
    
    `GET /users/{userId}/profile`
    
- 유저 정보와 게시글 목록 별도로 처리
    
    `GET /users/{userId}/profile`
    
    `GET /users/{userId}/posts`
    

## 1️⃣6️⃣ 설정 화면

![16_설정 화면.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/b75d8156-d04b-419f-9786-54ee30967d75/6d54b028-6516-4b9b-81c1-1c8e82657c1d/16_%EC%84%A4%EC%A0%95_%ED%99%94%EB%A9%B4.jpg)

### 기능 정의

- 로그아웃, 회원 탈퇴 버튼

### API

- 로그아웃
    
    `PATCH /settings/logout`
    
- 회원 탈퇴
    
    `DELETE /settings/signout`
