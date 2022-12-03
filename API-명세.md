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
    "themes": [
        {
            // 테마에 든 애니들
            "items": [
                {
                    // 디테일을 불러오기 위한 애니 id
                    "_id": String,
                    // 썸네일
                    "thumbnail": String,
                    // 애니 제목
                    "title": String,
                    // 애니 출시타입
                    "releaseType": String,
                    // 독점 여부
                    "isOnly": Boolean,
                    // 더빙 여부
                    "isDubbing": Boolean,
                    // 무삭제 여부
                    "isUncut": Boolean,
                    // 광고 여부
                    "isAd": Boolean,
                    // 청불 여부
                    "isAdult": Boolean,

                    // genre, tags, updateDay, createdAt, updatedAt, __v도 전달되긴 함
                },
            // 테마 제목
            "title": "first",

            // _id, createdAt, updatedAt, __v도 전달되긴 함
        }, ........
    ],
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
                    // 광고 여부
                    "isAd": Boolean,
                    // 성인 여부
                    "isAdult": Boolean,

                    // genre, tags, updateDay, createdAt, updatedAt, __v도 전달되긴 함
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
                    // 광고 여부
                    "isAd": Boolean,
                    // 성인 여부
                    "isAdult": Boolean,

                    // genre, tags, updateDay, createdAt, updatedAt, __v도 전달되긴 함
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
GET /api/main/days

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
            // 광고 여부
            "isAd": Boolean,
            // 성인 여부
            "isAdult": Boolean,

            // genre, tags, updateDay, createdAt, updatedAt, __v도 전달되긴 함
        }, ........
    ], .........
}
)
```
### 제목 검색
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
        // 광고 여부
        "isAd": Boolean,
        // 성인 여부
        "isAdult": Boolean,

        // genre, tags, updateDay, createdAt, updatedAt, __v도 전달되긴 함
    }, ........
]
)
```
### 장르/태그 검색
```javascript
GET /api/main/finder

req.headers {
    // 다음 스크롤에 뿌리기 위해, 먼저 주어진 데이터 배열 중 가장 마지막 요소의 _id
    _id?: String,
    // +로 선택된 장르
    genre: "String String ......", // 장르가 여러 개면 공백으로 구분 **base64
    // -로 선택된 장르
    xgenre: "String String ......", // 장르가 여러 개면 공백으로 구분 **base64
    // +로 선택된 태그
    tags: "String String ......", // 태그가 여러 개면 공백으로 구분 **base64
    // -로 선택된 태그
    xtags: "String String ......", // 태그가 여러 개면 공백으로 구분 **base64
}

// req.headers._id가 있는 경우 - 스크롤을 내렸을 때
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
        // 광고 여부
        "isAd": Boolean,
        // 성인 여부
        "isAdult": Boolean,

        // genre, tags, updateDay, createdAt, updatedAt, __v도 전달되긴 함
    }, ........
]
)

// req.headers._id가 없는 경우 - 태그 검색을 했을 때
res.status(200).json(
{
    // 검색 결과 총 수량
    count: Number,
    // 검색된 애니들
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
                  // 광고 여부
                  "isAd": Boolean,
                  // 성인 여부
                  "isAdult": Boolean,

                  // genre, tags, updateDay, createdAt, updatedAt, __v도 전달되긴 함
              }, ........
          ]
}
)
```
### 테마 추천
```javascript
GET /api/main/themes

res.status(200).json(
[
    {
        // 이 테마 속에 어떤 애니들이 있는지 볼 수 있는 테마 id
        "_id": String,
        // 이 테마를 대표하는 이미지 세 개
        "images": [ String, String, String ],
        // 테마 제목
        "title": String
    }, ........
]
)
```
### 테마 상세
```javascript
GET /api/main/themes/:_id

req.params { _id: String } // 테마 id

res.status(200).json(
{
    // 테마 제목
    "title": String,
    // 테마에 든 애니들
    "items": [
        {
            // 애니 id
            "_id": String,
            // 애니 제목
            "title": String,
            // 애니 장르
            "genre": [ String ],
            // 포스터 모양의 대표 이미지
            "image": String,
            // 애니 줄거리
            "story": String,
            // 평균 평점
            "stars": Number
        },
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