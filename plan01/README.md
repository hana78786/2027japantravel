# 2027년 2월 일본여행 안내 페이지

## 이미지 넣는 방법

`img` 폴더 안에 아래 파일명으로 사진을 넣으면 HTML이 자동으로 표시합니다. HTML 코드를 직접 수정할 필요가 없습니다. 파일명은 대소문자와 확장자까지 정확히 맞춰주세요.

```text
repository/
├── index.html
├── README.md
└── img/
    ├── README.txt
    ├── hero.jpg
    ├── cover-asakusa.jpg
    ├── cover-ginza.jpg
    ├── 1-1.jpg ... 1-5.jpg
    ├── 2-1.jpg ... 2-5.jpg
    ├── 3-1.jpg ... 3-9.jpg
    ├── 4-1.jpg ... 4-15.jpg
    └── 5-1.jpg ... 5-4.jpg
```

### 이미지 파일 목록
- `hero.jpg`: 상단 메인 후지산 사진
- `cover-asakusa.jpg`: 3박 4일 선택 카드
- `cover-ginza.jpg`: 4박 5일 선택 카드
- `1-1.jpg`~`1-5.jpg`: DAY 1 공항, 숙소 외관, 객실, 주변 식사, 몬자야키
- `2-1.jpg`~`2-5.jpg`: DAY 2 공항, 코메다, 치이카와 라멘, 이케부쿠로, 히노데유
- `3-1.jpg`~`3-6.jpg`: DAY 3 신칸센, 양조장, 리조트 외관·객실·식사
- `3-7.jpg`~`3-9.jpg`: DAY 3 렌터카 후보(노아, 복시, 하이에이스)
- `4-1.jpg`~`4-15.jpg`: DAY 4 후지산 풍경, 료칸 3곳 외관·객실·식사·온천, 주변 관광
- `5-1.jpg`~`5-4.jpg`: DAY 5 후지산 풍경, 미시마 스카이워크, 고텐바 아울렛, 공항

### 사진 추가 절차
1. `img` 폴더에 사진을 넣습니다.
2. 파일명을 위 목록과 동일하게 변경합니다.
3. GitHub 저장소에 `index.html`과 `img` 폴더를 함께 업로드합니다.
4. 사이트를 새로고침합니다.

사진이 없거나 파일명이 틀리면 안내용 플레이스홀더가 표시됩니다. 사진은 영역에 맞춰 자동으로 잘라 표시됩니다.

## GitHub Pages 배포
저장소 최상위(root)에 `index.html`, `README.md`, `img` 폴더가 함께 있어야 합니다. Settings → Pages에서 `main` 브랜치의 `/ (root)`를 배포 대상으로 선택합니다.

## 참고
숙소 금액과 일정은 검토용이며 예약 확정 금액이 아닙니다. Google Sheets 댓글 기능은 기존 Apps Script 웹 앱 주소를 사용합니다. 댓글 등록을 위해 Apps Script의 `doPost`에서 `e.parameter.payload`를 읽도록 수정·재배포되어 있어야 합니다.
