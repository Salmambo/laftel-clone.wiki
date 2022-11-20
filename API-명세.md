## 로그인 페이지
### 로그인
```javascript
RES POST BODY {
  email,
  password
}
```

## 회원가입 페이지
### 회원가입
```javascript
RES POST BODY {
  email,
  password
}
```
## 메인 페이지
밑에 API를 한번에 묶어서 서버에서 응답

### 메인 슬라이드
```javascript
RES GET {
  mainImg,
  subImg,
  desc,
  buttonText,
}
```

### 요일별 신작
```javascript
RES GET {
  day: [
    {
      id,
      img,
      title,
    }
  ]
}
```

### 테마별 애니
```javascript
RES GET {
  theme: [
    {
      id,
      img,
      title,
    }
  ]
}
```

### 인기 애니
```javascript
RES GET {
  realTime: [
    {
      id,
      img,
      title,
    }
  ],
  week: [
    {
      id,
      img,
      title,
    }
  ]
}
```