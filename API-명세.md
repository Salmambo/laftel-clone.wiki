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
  id,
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
      badge: []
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
      badge: []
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
      badge: []
    }
  ],
  week: [
    {
      id,
      img,
      title,
      badge: []
    }
  ]
}
```

## 메인 페이지, 태그 검색 페이지
### 태그 검색, 검색 API
```javascript
REQ GET
header["genre"] = ["drama", "comic"]
```
안되면 파라미터로 변경
```javascript
RES GET {
  animes: [
    {
      id,
      img,
      title,
      badge: []
    }
  ]
}
```

## 디테일 페이지
### 디테일 API
```javascript
RES GET {
  img
  title,
  star,
  genre,
  age,
  story,
  tags: []
  episodes: [
    {
      titile,
      date,
      src
    }
  ],
  comments: [
    name,
    date,
    star,
    comment,
    production,
    release
  ]
}
```