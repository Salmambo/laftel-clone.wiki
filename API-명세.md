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

### GET /api/main
```javascript
res.status(200).json(
     {
          slides : [
            {
              id : String,
              image : String,
              subImg : String,
              desc : String,
              buttonText: String,
            }, .......
          ],
          days : [
            {
              id : String,
              image : String,
              title : String,
              isOnly : Boolean,
              isDubbing : Boolean,
              isUncut : Boolean,
              updateDay : String,
            }, ........
          ],
          themes : [
            {
              id : String,
              image : String,
              title : String,
              isOnly : Boolean,
              isDubbing : Boolean,
              isUncut : Boolean,
              theme : String,
            }, ..........
          ],
          populs : [
            {
              id : String,
              image : String,
              title : String.
              isOnly : Boolean,
              isDubbing : Boolean,
              isUncut : Boolean,
            }, ..........
         ]
    }
)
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