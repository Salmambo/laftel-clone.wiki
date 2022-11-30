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

### 메인
```javascript
GET /api/main

res.status(200).json(
{
    // 슬라이드
    "posters": [
        {
            // 슬라이드에 나온 애니메이션의 id
            "item": String,
            // 슬라이드의 큰 이미지
            "image": String,
            // 슬라이드의 제목 이미지
            "logo": String,
            // 슬라이드의 광고 문구
            "content": String,
            // 슬라이드의 버튼 문구
            "buttonText": String,

            // _id, createdAt, updatedAt, __v도 전달되긴 함
        }, ........
    ],
    // 테마별 ...업데이트 예정
    "themes": [],
    // 인기 애니
    "hots": {
        // 실시간 ...하루 기준
        "daily": [
            {
                "item": {
                    // 애니메이션 id
                    "_id": String,
                    // 썸네일 이미지
                    "thumnail": String,
                    // 애니메이션 제목
                    "title": String,
                    // TVA인지 라이트애니인지 등
                    "releaseType": String,
                    // 독점 여부
                    "isOnly": Boolean,
                    // 더빙 여부
                    "isDubbing": Boolean,
                    // 무삭제 여부
                    "isUncut": Boolean,
                    // 성인 여부
                    "isAdult": Boolean,

                    // image, story, genre, tags, updateDay, stars, createdAt, updatedAt, __v도 전달되긴 함
                },

                // _id, dailyView, totalView, createdAt, updatedAt, __v도 전달되긴 함
            }, .........
        ],
        // 역대
        "total": [
            {
                "item": {
                    // 애니메이션 id
                    "_id": String,
                    // 썸네일 이미지
                    "thumnail": String,
                    // 애니메이션 제목
                    "title": String,
                    // TVA인지 라이트애니인지 등
                    "releaseType": String,
                    // 독점 여부
                    "isOnly": Boolean,
                    // 더빙 여부
                    "isDubbing": Boolean,
                    // 무삭제 여부
                    "isUncut": Boolean,
                    // 성인 여부
                    "isAdult": Boolean,

                    // image, story, genre, tags, updateDay, stars, createdAt, updatedAt, __v도 전달되긴 함
                },

                // _id, dailyView, totalView, createdAt, updatedAt, __v도 전달되긴 함
            }, .........
        ],
    }
}
)
```
### 요일별
```javascript
GET /api/days

res.status(200).json(
{
    "mon": [
        {
            // 애니메이션 id
            "_id": String,
            // 썸네일 이미지
            "thumnail": String,
            // 애니메이션 제목
            "title": String,
            // TVA인지 라이트애니인지 등
            "releaseType": String,
            // 독점 여부
            "isOnly": Boolean,
            // 더빙 여부
            "isDubbing": Boolean,
            // 무삭제 여부
            "isUncut": Boolean,
            // 성인 여부
            "isAdult": Boolean,

            // image, story, genre, tags, updateDay, stars, createdAt, updatedAt, __v도 전달되긴 함
        }, ........
    ], .........
},
)
```

## 메인 페이지, 태그 검색 페이지
### 메인 검색
```javascript
GET /api/main/search

req.query { keyword : String }

res.status(200).json(
[
    {
        // 애니메이션 id
        "_id": String,
        // 썸네일 이미지
        "thumnail": String,
        // 애니메이션 제목
        "title": String,
        // TVA인지 라이트애니인지 등
        "releaseType": String,
        // 독점 여부
        "isOnly": Boolean,
        // 더빙 여부
        "isDubbing": Boolean,
        // 무삭제 여부
        "isUncut": Boolean,
        // 성인 여부
        "isAdult": Boolean,

        // image, story, genre, tags, updateDay, stars, createdAt, updatedAt, __v도 전달되긴 함
    }, ........
]
)
```
### 태그 검색
```javascript
GET /api/main/finder

req.headers {
    // 다음 스크롤에 뿌리기 위해, 먼저 주어진 데이터 배열 중 가장 마지막 요소의 _id
    _id?: String,
    // +로 선택된 장르
    genre: "String String ......", // 장르가 여러 개면 공백으로 구분
    // -로 선택된 장르
    xgenre: "String String ......", // 장르가 여러 개면 공백으로 구분
    // +로 선택된 태그
    tags: "String String ......", // 태그가 여러 개면 공백으로 구분
    // -로 선택된 태그
    xtags: "String String ......", // 태그가 여러 개면 공백으로 구분
}

// req.headers._id가 없는 경우 - 태그 검색을 했을 때
res.status(200).json(
[
    {
        // 애니메이션 id
        "_id": String,
        // 썸네일 이미지
        "thumnail": String,
        // 애니메이션 제목
        "title": String,
        // TVA인지 라이트애니인지 등
        "releaseType": String,
        // 독점 여부
        "isOnly": Boolean,
        // 더빙 여부
        "isDubbing": Boolean,
        // 무삭제 여부
        "isUncut": Boolean,
        // 성인 여부
        "isAdult": Boolean,

        // image, story, genre, tags, updateDay, stars, createdAt, updatedAt, __v도 전달되긴 함
    }, ........
]
)

// req.headers._id가 있는 경우 - 스크롤을 내렸을 때
res.status(200).json(
{
    // 검색 결과 총 수량
    count: Number,
    items: [
              {
                  // 애니메이션 id
                  "_id": String,
                  // 썸네일 이미지
                  "thumnail": String,
                  // 애니메이션 제목
                  "title": String,
                  // TVA인지 라이트애니인지 등
                  "releaseType": String,
                  // 독점 여부
                  "isOnly": Boolean,
                  // 더빙 여부
                  "isDubbing": Boolean,
                  // 무삭제 여부
                  "isUncut": Boolean,
                  // 성인 여부
                  "isAdult": Boolean,

                  // image, story, genre, tags, updateDay, stars, createdAt, updatedAt, __v도 전달되긴 함
              }, ........
          ]
}
)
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