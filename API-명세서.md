# API 명세서

## 유저 도메인
### 유저 정보 조회
- method: get
- token: 필요
- request fields: 
  Authorization: "accessToken"
- response fields:
  {
  "data": {
    "id": 2,
    "username": "김민수",
    "password": "비밀번호123",
    "email": "email@gmail.com",
    "birth": "1995-05-15",
    "gender": "MALE",
    "categoryType": "DEVELOPMENT",
    "userRole": "USER",
    "profileImage": "https://example.com/images/profile.jpg",
    "rankTier": "Bronze",
    "createdAt": "2025-08-24T19:08:45.706328",
    "updatedAt": "2025-08-24T19:08:45.706328"
  }

### 유저 비밀번호 수정
- method: patch
### 유저 프로필 수정
- method: patch