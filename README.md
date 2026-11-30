# 피클 대시보드

오늘 챙길 것만 한 화면에 모은 개인용 대시보드입니다.
아이폰 사파리에서 열어 **홈 화면에 추가**하면 앱처럼 쓸 수 있습니다.
빌드 도구 없이 정적 파일만으로 동작합니다.

## 구성

| 파일 | 역할 |
| --- | --- |
| `index.html` | 화면·스타일·동작 전체 (픽셀 도트 아이소메트릭 방 SVG 포함) |
| `data.js` | **데이터 전용.** 이 파일만 고치면 화면이 바뀝니다 |
| `manifest.json` | 웹앱(PWA) 설정 |
| `icon.svg`, `apple-touch-icon.png` | 앱 아이콘 (픽셀 도트 'ㅍ') |
| `robots.txt` | 검색엔진 수집 차단 (`noindex` 도 함께 설정) |

## 매일 갱신하는 방법

1. `data.js` 의 `meta.updatedAt` 을 현재 시각으로 바꿉니다.
2. 바뀐 항목의 `status` / `sub` / `rows` / `bullets` 를 고칩니다.
   - `status`: `active`(진행 중) · `wait`(대기 중) · `need`(도움 필요) · `done`(완료)
3. 새 항목이 필요하면 `items` 배열에 같은 모양으로 하나 추가합니다.
   `progress`(오늘 응모 게이지)를 넣으면 요약 카드 아래에 픽셀 게이지가 표시됩니다.
   `progress: { label, done, total, mineIndex, note }` — `mineIndex` 는 '직접 완료' 칸.

```js
{
  id: "my-item",          // 고유값
  cat: "life",            // side | event | delivery | life
  status: "wait",         // active | wait | need | done
  title: "항목 이름",
  sub: "한 줄 요약",
  chips: ["12/1", "5건"], // 선택
  rows: [["라벨", "값"]],  // 선택
  bullets: ["설명 문장"],   // 선택
  link: { label: "열기", href: "https://..." } // 선택
}
```

4. 커밋하고 푸시하면 1분 안에 사이트에 반영됩니다.

```bash
git add data.js && git commit -m "chore: update $(date +%F)" && git push
```

## 홈 화면에 추가 (아이폰)

1. 사파리에서 사이트 주소를 엽니다.
2. 하단 **공유** 버튼 → **홈 화면에 추가**.
3. 홈 화면 아이콘으로 실행하면 주소창 없이 전체 화면으로 열립니다.

## 배포

GitHub Pages — `main` 브랜치 루트를 그대로 게시합니다. 빌드 과정이 없습니다.

## 주의

공개 저장소입니다. 전화번호·이메일·차량번호·집 주소·아이 학교/유치원 이름 등
개인을 식별할 수 있는 정보는 `data.js` 에 넣지 마세요. 화면에도 `noindex` 를 걸어 두었습니다.
