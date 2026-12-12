# 퍼펙트정보통신 홈페이지 (GitHub Pages용)

## 파일
- `index.html` 첫 페이지 · `privacy.html` 개인정보처리방침(초안) · `404.html` · `assets/logo.png`
- `form-worker/worker.js` 상담 신청 접수 서버 (Cloudflare Workers) — 이 폴더는 홈페이지에 올리지 않아도 됩니다

## 오픈 순서
1. GitHub에 저장소를 만들고(예: `pfpc-homepage`) 위 파일을 올립니다.
2. 저장소 Settings → Pages → Branch: `main` / `/(root)` → Save. 1~2분 뒤 `https://<계정>.github.io/pfpc-homepage/` 로 열립니다.
3. 상담 접수 연결
   - 디스코드 알림 채널에서 웹훅을 만듭니다(채널 설정 → 연동 → 웹후크).
   - Cloudflare Workers에 `worker.js`를 붙여 넣고, Secret으로 `DISCORD_WEBHOOK`, `ALLOWED_ORIGIN`을 넣습니다.
   - 만들어진 Worker 주소를 `index.html`의 `const FORM_ENDPOINT = "";` 안에 넣습니다.
   - 웹훅 주소는 홈페이지 파일에 절대 넣지 마세요(누구나 볼 수 있어 스팸 통로가 됩니다).
4. 도메인을 사면 저장소에 `CNAME` 파일(도메인 한 줄)을 넣고, 도메인 DNS에 GitHub Pages 주소를 연결합니다. Settings → Pages에서 "Enforce HTTPS"를 켭니다.

## 오픈 전 채울 곳
- 가격 3곳 `[가격 문의]` (그대로 둬도 됨) · 대표 이메일 · 특허·인증 현황
- `privacy.html`의 [ ] 항목(보관 기간, 보호책임자, 위탁 업체, 시행일) — 게시 전 검토 권장
- 폼 동의 문구의 [보관 기간]
