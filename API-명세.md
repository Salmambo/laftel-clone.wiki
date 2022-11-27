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
            "buttonText": "보러가기",

            // _id, createdAt, updatedAt, __v도 전달되긴 함
        }, ........
    ],
    // 요일별
    "days": {
        "mon": [
            {
                // 애니메이션 id
                "_id": String,
                // 썸네일 이미지
                "thumnail": String,
                // 애니메이션 제목
                "title": String,
                // TVA인지 라이트애니인지 등
                "releaseType": "TVA",
                // 독점 여부
                "isOnly": false,
                // 더빙 여부
                "isDubbing": false,
                // 무삭제 여부
                "isUncut": false,
                // 성인 여부
                "isAdult": false,

                // image, story, genre, tags, updateDay, stars, createdAt, updatedAt, __v도 전달되긴 함
            }, ........
        ], .........
    },
    // 테마별 ...업데이트 예정
    "themes": [],
    // 인기 애니
    "hots": {
        // 실시간 ...하루 기준
        "daily": [
            {
                "item": {
                    // 애니메이션 id
                    "_id": "63836cf39d1f222aa686afdc",
                    // 썸네일 이미지
                    "thumnail": "https://thumbnail.laftel.net/items/full/f49a79d9-4e0d-49ff-8720-262b1b185d6e.jpg",
                    // 애니메이션 제목
                    "title": "모브사이코 100 3기",
                    "releaseType": "TVA",
                    // 독점 여부
                    "isOnly": false,
                    // 더빙 여부
                    "isDubbing": false,
                    // 무삭제 여부
                    "isUncut": false,
                    // 성인 여부
                    "isAdult": false,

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
                    "_id": "63836cf39d1f222aa686afdc",
                    // 썸네일 이미지
                    "thumnail": "https://thumbnail.laftel.net/items/full/f49a79d9-4e0d-49ff-8720-262b1b185d6e.jpg",
                    // 애니메이션 제목
                    "title": "모브사이코 100 3기",
                    "releaseType": "TVA",
                    // 독점 여부
                    "isOnly": false,
                    // 더빙 여부
                    "isDubbing": false,
                    // 무삭제 여부
                    "isUncut": false,
                    // 성인 여부
                    "isAdult": false,

                    // image, story, genre, tags, updateDay, stars, createdAt, updatedAt, __v도 전달되긴 함
                },

                // _id, dailyView, totalView, createdAt, updatedAt, __v도 전달되긴 함
            }, .........
        ],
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