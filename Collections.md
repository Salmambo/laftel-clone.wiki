## infoes
### 애니메이션 기본 정보
```javascript
// _id, createdAt(첫 등록일), updatedAt(최근 등록일) - 자동 생성
const infoSchema = new Schema(
  {
    // 이슈에 기록한 애니메이션 포스터
    image: { type: String, required: "info has image:String" },
    // 애니메이션 제목
    title: { type: String, required: "info has title:String" },
    // 애니메이션 줄거리
    story: { type: String, required: "info has story:String" },
    // 메인페이지에서 분류될 테마
    theme: String,
    // 애니메이션 장르
    genre: { type: [String], required: "info has genre:[String]" },
    // 애니메이션 태그
    tags: { type: [String], required: "info has tags:[String]" },
    // 애니메이션 출시타입 - enum 참고
    releaseType: {
      type: String,
      required: false,
      enum: ["TVA", "극장판", "OVA", "라이트애니"],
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
    // 메인페이지에서 대문 슬라이드로 쓰이는지
    isMain: Boolean,
    // 대문 슬라이드로 쓰일 때 들어갈 제목 이미지
    subImg: String,
    // 대문 슬라이드로 쓰일 때 들어갈 한 줄 소개
    desc: String,
    // 평균 평점
    stars: { type: Number, required: true, default: 0 },
    // 누적 조회수
    views: { type: Number, required: true, default: 0 },
  },
  {
    collection: "infoes",
    timestamps: true,
  }
);
```