# 인공관절 산재 원페이지 — 배포 방법

- 예상 URL: `https://guide-note-kr.github.io/knee-sanjae-guide/`
- 저장소: `guide-note-kr/knee-sanjae-guide` (Public)
- 구성: `index.html` · `robots.txt` · `sitemap.xml` (외부 이미지·스크립트 0개, 단일 HTML)

## 1. 저장소만들기 (사용자)
GitHub에서 `guide-note-kr` 계정으로 **빈 Public 저장소** `knee-sanjae-guide` 1개만 만들면 됩니다. (README·.gitignore 추가 체크 해제)
그리고 Pickle GitHub 앱이 새 저장소에 접근할 수 있도록 `https://github.com/apps/pickle/installations/new` 에서 `All repositories` 로 저장소 접근 범위를 넓혀 주세요.

## 2. 푸시 (이 폴더에서)
```
cd downloads/knee-sanjae-guide
git push -u origin main
```
(이미 `main` 브랜치로 초기 커밋과 origin 원격이 설정되어 있습니다. `qa/` 폴더는 `.gitignore`로 제외됩니다.)

## 3. GitHub Pages 활성화
저장소 → Settings → Pages → Build and deployment
- Source: `Deploy from a branch`
- Branch: `main` / `/ (root)` → Save

## 4. 확인
- `https://guide-note-kr.github.io/knee-sanjae-guide/` HTTP 200
- `https://guide-note-kr.github.io/knee-sanjae-guide/robots.txt`, `.../sitemap.xml` HTTP 200
- Google Search Console에 `sitemap.xml` 제출
  (사이트 `<head>`에 기존 소유권 확인 메타태그 `gSHnHqK6jWGvQcONw7uMDqpjlYT5AGxXFYy00ISs0lw` 포함됨 → 같은 계정의 URL 접두어 속성으로 바로 등록 가능)

## 규정 체크
- CTA 전부: `https://replyalba.com/pt/FZ3hxQAlhv` · `target="_blank"` · `rel="nofollow sponsored noopener"`
- 금지 표현(김포·운양동·나승배·100% 승인·무조건 보상·다른 질환·가격 숫자·타사명·사기·부작용) 0건
- 상담은 "시간·장소 예약 후 실제 방문 상담"으로만 안내
