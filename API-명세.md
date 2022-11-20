### 회원가입
```javascript
POST BODY {
  email,
  password
}
```

### 메인 슬라이드
```javascript
GET {
  mainImg,
  subImg,
  desc,
  buttonText,
}
```

### 요일별 신작
```javascript
GET {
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
GET {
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
GET {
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