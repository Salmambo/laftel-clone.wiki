## auth 페이지
### 이메일 중복검사 및 인증 번호 발급
```javascript
POST /api/main/auth/email

req.body { email: String }

res.status(201)
```
### 이메일 인증 번호 검사
```javascript
POST /api/main/auth/certify

req.body { email: String, number: Number }

res.status(200)
```
### 회원가입
```javascript
POST /api/main/auth/join

req.body { email: String, password: String, isLaftel: Boolean, isInfo: Boolean, isEvent: Boolean }

res.status(201)
```
### 로그인
```javascript
POST /api/main/auth/login

req.body { email: String, password: String }

res.status(200).json(
            {
                // 만료됐든 아니든 로그인된 유저면 헤더로 보내줄 토큰
                accesstoken: String,
                // 로컬에 저장하고 accesstoken 만료시 헤더로 보내줄 토큰
                refreshtoken: String,
                // 이메일
                email: String,
            }
        )
```
### 토큰 검사
```javascript
// 1. 로그인이 필요한 api 요청
req.headers { accesstoken: String }


// 2. 401 에러로 accesstoekn 재발급 요청
GET /api/main/auth/refresh

req.headers { accesstoken: String, refreshtoken: String }

req.status(200).json(
{
    // 새로 발급된 어세스토큰
    accesstoken: String
}
)


// 3. 에러 없이 어세스토큰을 받았으면 다시 1번으로 요청
```

## main 페이지
### 메인
```javascript
GET /api/main

res.status(200).json(
{
    // 슬라이드
    "posters": [
        {
            // 슬라이드에 나온 애니메이션의 id 혹은 외부링크(현재 사전예약 사이트)
            "item" || "link": String,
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
    // 테마별 (현재 5개 묶음 5개)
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

            // description, _id, createdAt, updatedAt, __v도 전달되긴 함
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
### 장르/태그 검색 (현재 최대 20개 응답)
```javascript
GET /api/main/finder

req.headers {
    // 다음 스크롤에 뿌리기 위해, 먼저 주어진 데이터 배열 중 가장 마지막 요소의 _id
    itemId?: String,
    // +로 선택된 장르
    genre?: "String String ......", // 장르가 여러 개면 공백으로 구분 **base64
    // -로 선택된 장르
    xgenre?: "String String ......", // 장르가 여러 개면 공백으로 구분 **base64
    // +로 선택된 태그
    tags?: "String String ......", // 태그가 여러 개면 공백으로 구분 **base64
    // -로 선택된 태그
    xtags?: "String String ......", // 태그가 여러 개면 공백으로 구분 **base64
}

// req.headers.itemId가 있는 경우 - 스크롤을 내렸을 때
res.status(200).json(
[
    {
        // 애니메이션 id
        "_id": String,
        // 애니메이션 제목
        "title": String,
        // 독점 여부
        "isOnly": Boolean,
        // 성인 여부
        "isAdult": Boolean,
        // 이미지
        "image": String
    }, ........
]
)

// req.headers.itemId가 없는 경우 - 태그 검색을 했을 때
res.status(200).json(
{
    // 검색 결과 총 수량
    count: Number,
    // 검색된 애니들
    items: [
              {
                  // 애니메이션 id
                  "_id": String,
                  // 애니메이션 제목
                  "title": String,
                  // 독점 여부
                  "isOnly": Boolean,
                  // 성인 여부
                  "isAdult": Boolean,
                  // 이미지
                  "image": String
              }, ........
          ]
}
)
```
### 테마 추천 (현재 7개)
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
### 테마 상세 (현재 5개씩)
```javascript
GET /api/main/themes/:themeId

req.params { themeId: String } // 테마 id

res.status(200).json(
{
    // 테마 제목
    "title": String,
    // 테마 설명
    "description": String,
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
            "stars": Number,
            // 지금 재생 - 링크
            "first": String
        },
    ]
}
)
```

## detail 페이지
### 애니 정보
```javascript
GET /api/main/item/:itemId

req.params { itemId: String } // 아이템 id

res.status(200).json(
{
        // 애니메이션 id
        "_id": String,
        // 애니메이션 제목
        "title": String,
        // 애니메이션 장르
        "genre": [String],
        // TVA인지 라이트애니인지 등
        "releaseType": String,
        // 독점 여부
        "isOnly": Boolean,
        // 광고 여부
        "isAd": Boolean,
        // 성인 여부
        "isAdult": Boolean,
        // 포스터 모양의 기본 이미지
        "image": String,
        // 줄거리
        "story": String,
        // 평균 평점
        "stars": Number,
        // 사용자평 개수
        "reviewAmount": Number,
        // 1화 무료보기 - 링크
        "first": String
}
)
```
### 에피소드 (현재 나히아 6기만 가능)
```javascript
GET /api/main/item/:itemId/episodes

req.params { itemId: String } // 아이템 id

res.status(200).json(
[
    {
        // 화수? 편수? 1화, 2화, 3화 등등
        "number": Number,
        // 해당 편 제목
        "title": String,
        // 해당 편 썸네일 (현재 "#"으로 저장됨)
        "thumbnail": String,
        // 해당 편 스트리밍 링크
        "link": String,
        // 등록일 (toDateString()으로 뽑거나 slice(0, 10)으로 잘라서 쓸 수 있음)
        "createdAt": String,

        // _id, item, updatedAt, __v도 전달되긴 함
    }, ........
]
)
```
### 스트리밍 링크 접속시 조회수 반영
```javascript
PUT /api/main/item/:itemId/episodes

req.params { itemId: String } // 아이템 id

res.status(200)
```
### 사용자 평 작성
```javascript
POST /api/main/item/:itemId/reviews

req.params { itemId: String } // 아이템 id
req.body { content?: String, star?: Number }
req.headers { accesstoken: String }
// 401 에러가 한 번 떴을 때
req.headers { accesstoken: String, refreshtoken: String }

res.status(201)
```
### 사용자 평 조회
```javascript
GET /api/main/item/:itemId/reviews

req.params { itemId: String } // 아이템 id
req.headers { accesstoken: String }
// 401 에러가 한 번 떴을 때
req.headers { accesstoken: String, refreshtoken: String }

res.status(200).json(
{
    // 로그인한 유저가 리뷰를 남긴 적이 있으면 키값이 있고, 없으면 빈 객체
    user: {
        // reviewId. 별점만 남겼을 땐 존재하지 않음
        _id?: String,
        // 글쓴이 이메일
        author: String,
        // 댓글. 별점만 남겼을 땐 존재하지 않음
        content?: String,
        // 좋아요. 별점만 남겼을 땐 존재하지 않음
        likes?: Number,
        // 등록일 (updatedAt과 다르면 수정됨 메시지 출력하는 용도). 별점만 남겼을 땐 존재하지 않음
        createdAt?: String,
        // 수정일 (현재 일자와 비교해서 작성일이 얼마 전인지 출력하는 용도). 별점만 남겼을 땐 존재하지 않음
        updatedAt?: String,
        // 평점. 댓글만 남겼을 땐 존재하지 않음
        star?: Number
    },
    // user의 키값이 있으면 해당 리뷰 빼고 반환
    reviews: [
        {
            // reviewId. 별점만 남겼을 땐 존재하지 않음
            _id?: String,
            // 글쓴이 이메일
            author: String,
            // 댓글. 별점만 남겼을 땐 존재하지 않음
            content?: String,
            // 좋아요. 별점만 남겼을 땐 존재하지 않음
            likes?: Number,
            // 등록일 (updatedAt과 다르면 수정됨 메시지 출력하는 용도). 별점만 남겼을 땐 존재하지 않음
            createdAt?: String,
            // 수정일 (현재 일자와 비교해서 작성일이 얼마 전인지 출력하는 용도). 별점만 남겼을 땐 존재하지 않음
            updatedAt?: String,
            // 평점. 댓글만 남겼을 땐 존재하지 않음
            star?: Number
        }, ........
    ],
    // 별점 남긴 인원수. 한 명도 별점을 안 남겼으면 존재하지 않음.
    starsCount?: number
}
)
```
### 사용자 평 수정
```javascript
PUT /api/main/item/:itemId/reviews/:reviewId

req.params { itemId: String, reviewId: String }
req.body { content?: String, star?: Number }
req.headers { accesstoken: String }
// 401 에러가 한 번 떴을 때
req.headers { accesstoken: String, refreshtoken: String }

res.status(200)
```
### 사용자 평 삭제 - 댓글
```javascript
DELETE /api/main/item/:itemId/reviews/:reviewId/review

req.params { itemId: String, reviewId: String }
req.headers { accesstoken: String }
// 401 에러가 한 번 떴을 때
req.headers { accesstoken: String, refreshtoken: String }

res.status(200)
```
### 사용자 평 삭제 - 별점
```javascript
DELETE /api/main/item/:itemId/reviews/:reviewId/star
// reviewId는 쓰지 않기 때문에 uri에서 빼려고 했지만, 뺐더니 에러 뜸.
// 이유를 전혀 모르겠어서 그냥 이 상태로 사용.

req.params { itemId: String, reviewId: String } // reviewId는 아무렇게 적어 보내도 됨.
req.headers { accesstoken: String }
// 401 에러가 한 번 떴을 때
req.headers { accesstoken: String, refreshtoken: String }

res.status(200)
```
### 사용자 평 좋아요
```javascript
// 로그인만 하면 같은 리뷰에 무한히 누를 수 있음... 본인 거에도...
// 여기도 itemId는 사실 쓰이지 않음. 단순히 uri 통일하기 위함... v2에 변경 예정.
PATCH /api/main/item/:itemId/reviews/:reviewId

req.params { itemId: String, reviewId: String }
req.headers { accesstoken: String }
// 401 에러가 한 번 떴을 때
req.headers { accesstoken: String, refreshtoken: String }

res.status(200)
```
### 비슷한 작품 (현재 최대 6개 응답)
```javascript
GET /api/main/item/:itemId/related

req.params { itemId: String } // 아이템 id

res.status(200).json(
[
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
    }, ........
]
)
```