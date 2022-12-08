## items
### 애니메이션 기본 정보
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const itemSchema = new Schema(
  {
    // 썸네일 이미지
    thumnail: { type: String, required: "item has thumnail:String" },
    // 애니메이션 제목
    title: { type: String, required: true, default: [] },
    // 애니메이션 장르
    genre: { type: [String], required: true, default: [] },
    // 애니메이션 태그
    tags: { type: [String], required: "item has tags:[String]" },
    // 애니메이션 출시타입 - enum 참고
    releaseType: {
      type: String,
      required: false,
      enum: ["TVA", "극장판", "OVA", "라이트애니", "기타"],
    },
    // 메인페이지에서 분류될 요일 - enum 참고
    updateDay: {
      type: String,
      required: false,
      enum: ["mon", "tue", "wed", "thu", "fri", "sat", "sun"],
    },
    // 독점 여부
    isOnly: Boolean,
    // 더빙 여부
    isDubbing: Boolean,
    // 무삭제 여부
    isUncut: Boolean,
    // 광고 여부
    isAd: Boolean,
    // 청불 여부
    isAdult: Boolean,
  },
  {
    collection: "items",
    timestamps: true,
  }
);
```
## posters
### 메인 슬라이드
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const posterSchema = new Schema(
  {
    // 연결될 애니 id
    item: { type: Schema.Types.ObjectId, ref: "items", required: false },
    // 연결될 외부 링크
    link: { type: String, required: false },
    // 슬라이드에 쓰일 이미지
    image: { type: String, required: true },
    // 슬라이드에 들어갈 제목 이미지
    logo: { type: String, required: true },
    // 광고문구?
    content: { type: String, required: true },
    // 보러가기 등
    buttonText: { type: String, required: true },
  },
  {
    collection: "posters",
    timestamps: true,
  }
);
```
## themes
### 테마
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const themeSchema = new Schema(
  {
    // 각 테마에 분류될 아이템 리스트
    items: [{ type: Schema.Types.ObjectId, ref: "items", required: true }],
    // 그 테마의 제목
    title: { type: String, required: true },
    // 테마 설명
    description: { type: String, required: true },
  },
  {
    collection: "themes",
    timestamps: true,
  }
);
```
## views
### 조회수
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const viewSchema = new Schema(
  {
    // 아이템마다 배당하기 위한 item._id
    item: { type: Schema.Types.ObjectId, ref: "items", required: true },
    // 실시간 인기순을 위한 조회수
    dailyView: { type: Number, required: true, default: 0 },
    // 역대 인기순을 위한 조회수
    totalView: { type: Number, required: true, default: 0 },
  },
  {
    collection: "views",
    timestamps: true,
  }
);
```
## videos
### 애니메이션 상세 정보
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const videoSchema = new Schema(
  {
    // 상세를 찾아올 item._id
    item: { type: Schema.Types.ObjectId, ref: "items", required: true, index: true },
    // 포스터 모양의 이미지
    image: { type: String, required: true },
    // 애니메이션 줄거리
    story: {
      type: String,
      required: "item has story:String",
      default: "줄거리 정보가 없는 작품이에요.",
    },
    // 평균 평점
    stars: { type: Number, required: true, default: 0 },
    // 사용자평 개수
    reviewAmount: { type: Number, required: true, default: 0 },
  },
  {
    collection: "videos",
    timestamps: true,
  }
);
```
## episodes
### 애니메이션 0화 정보
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const episodeSchema = new Schema(
  {
    // 같은 애니끼리 묶기 위한 item._id
    item: { type: Schema.Types.ObjectId, ref: "items", required: true, index: true },
    // 몇 화인지 번호
    number: { type: Number, required: true },
    // 해당 편의 제목
    title: { type: String, required: true },
    // 해당 편의 썸네일
    thumbnail: { type: String, required: true },
    // 원래는 영상을 담을 곳을 따로 만들어야겠지만... 라프텔 스트리밍 링크
    link: { type: String, required: true },
  },
  {
    collection: "episodes",
    timestamps: true,
  }
);
```
## reviews
### 애니메이션 평가
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const reviewSchema = new Schema(
  {
    // 같은 애니끼리 묶기 위한 item._id
    item: { type: Schema.Types.ObjectId, ref: "items", required: true, index: true },
    // 평가를 쓴 유저 정보 - 이메일
    author: { type: String, required: true },
    // 내용
    content: { type: String, required: true },
    // 평점
    star: { type: Number, required: true },
    // 좋아요
    likes: { type: Number, required: true, default: 0 },
  },
  {
    collection: "reviews",
    timestamps: true,
  }
);
```
## users
### 회원 정보
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const userSchema = new Schema(
  {
    // 이메일 - 아이디로 사용
    email: { type: String, required: true, unique: true, index: true },
    // 비밀번호 - 해시된 암호
    password: { type: String, required: false },
    // 로그인시 저장되고 accessToken 만료시 비교됨
    refreshtoken: { type: String, default: "" },
    // 일반 계정인지 관리자 계정인지
    role: {
      type: String,
      required: true,
      default: "user",
      enum: ["user", "admin"],
    },
    // 구글로 로그인했는지
    isGmail: { type: Boolean, required: true, default: false },
  },
  {
    collection: "users",
    timestamps: true,
  }
);
```