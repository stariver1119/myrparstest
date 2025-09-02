# 이미지 매핑 로직

## 📂 이미지 파일 구조
```
public/images/result/
├── b1.png, b2.png, b3.png, b4.png  (Blue - 자유)
├── g1.png, g2.png, g3.png, g4.png  (Green - 안정)  
├── r1.png, r2.png, r3.png, r4.png  (Red - 열정)
└── y1.png, y2.png, y3.png, y4.png  (Yellow - 관계)
```

## 🎯 점수 → 이미지 매핑 로직

### 총점 계산 방식
각 질문별 점수를 합산하여 총점 산출 (최소 4점 ~ 최대 12점)

### 점수 층위 분류
```
총점 4-6점  → 층위 1 → [색상]1.png  (차분하고 내향적)
총점 7-8점  → 층위 2 → [색상]2.png  (균형잡힌)  
총점 9-10점 → 층위 3 → [색상]3.png  (활발하고 외향적)
총점 11-12점 → 층위 4 → [색상]4.png  (역동적이고 열정적)
```

### 색상 결정
Q5(가치관) 질문에서 선택한 값에 따라 결정:
- **A) 끝없는 바다** → `blue` (자유)
- **B) 따뜻한 햇살** → `yellow` (관계) 
- **C) 울창한 숲** → `green` (안정)
- **D) 나만의 공방** → `red` (열정)

## 📋 결과 매핑 예시

| 총점 | 색상 선택 | 파일명 | 성향 해석 |
|------|-----------|---------|-----------|
| 5점 | Blue | b1.png | 고요한 바다, 깊은 자유 |
| 8점 | Yellow | y2.png | 온화한 관계의 중심 |
| 10점 | Red | r3.png | 활발한 열정 전도사 |
| 12점 | Green | g4.png | 강인한 뿌리, 높은 성장 |

## 💻 JavaScript 구현 예시
```javascript
function getResultImagePath() {
    const totalScore = testState.totalScore;
    const coreColor = testState.coreColor;
    
    // 점수 층위 계산
    let scoreLevel;
    if (totalScore >= 4 && totalScore <= 6) scoreLevel = 1;
    else if (totalScore >= 7 && totalScore <= 8) scoreLevel = 2;
    else if (totalScore >= 9 && totalScore <= 10) scoreLevel = 3;
    else if (totalScore >= 11 && totalScore <= 12) scoreLevel = 4;
    
    // 색상 코드 변환
    const colorMap = {
        'blue': 'b',
        'yellow': 'y', 
        'green': 'g',
        'red': 'r'
    };
    
    const colorCode = colorMap[coreColor];
    return `public/images/result/${colorCode}${scoreLevel}.png`;
}
```

이 파일을 참조하여 나중에 정확한 이미지 매핑을 구현할 수 있습니다.