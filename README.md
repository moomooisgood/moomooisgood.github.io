# 포트폴리오 템플릿 (예시: 홍길동)

HTML·CSS·JavaScript로만 만든 정적 포트폴리오 사이트입니다. 프레임워크나 빌드 과정이 없고, GitHub Pages에 그대로 올리면 됩니다.

> 이 안의 이름(홍길동), 이메일(example@example.com), 경력, 프로젝트, 수치는 모두 **가상의 예시**입니다. 본문에 `[예시]`가 붙은 문장과 `(예시)`가 붙은 수치는 반드시 본인 내용으로 바꿔 주세요.

## 폴더 구조

```
index.html                      홈 화면(소개·프로필·대표 사례·역량·트러블슈팅·기술·이력)
404.html                        없는 주소로 들어왔을 때 보이는 화면
projects/<폴더>/index.html      프로젝트(사례) 상세 페이지. 폴더 하나가 페이지 하나
  onprem-to-cloud/              예시 1: 온프레미스 → 클라우드 서버 이관 (발표 자료 뷰어 포함)
  zabbix-grafana-monitoring/    예시 2: Zabbix·Grafana 통합 모니터링
  terraform-iac/                예시 3: Terraform IaC 자동화
assets/covers/                  사례 카드 표지 그림(SVG 예시)
assets/deck/migration/          발표 자료 슬라이드(SVG 예시 4장)
assets/og/home.png              링크 미리보기(카카오톡·슬랙 등)에 뜨는 1200×630 이미지
assets/fonts/                   Pretendard 일부 글자만 담은 글꼴(라이선스 파일 포함)
site.css, portfolio.css         디자인(색·간격·카드 등)
site.js, portfolio-ui.js        메뉴 표시, 다크 모드 이후 동작, 스크롤 효과, 이메일 복사, 접기/펼치기
theme.js                        라이트/다크 모드 전환
deck.js                         발표 자료(슬라이드) 뷰어
project-tabs.js                 탭 목록 동작(현재 예시 페이지에서는 쓰지 않지만 그대로 두어도 무방)
tools/check-site.py             링크·id·태그 짝 점검 스크립트
scripts/build-font-subset.py    글꼴 일부만 남기는 도구(글자 범위를 바꿀 때만 필요)
_config.yml, robots.txt         GitHub Pages 설정, 검색 로봇 안내
```

## 어디를 고치나

| 바꿀 내용 | 파일 · 위치 |
| --- | --- |
| 이름(상단 로고) | `index.html`, `404.html`, `projects/*/index.html`의 `<a class="wm">`, 푸터 `<footer class="site-foot">` (전체 바꾸기로 "홍길동" → 본인 이름) |
| 한 줄 소개, 상태 표시줄 | `index.html`의 `.hero` (`status-pill`, `h1`, `.lead`) |
| 프로필 요약(직무·학력·자격) | `index.html`의 `<aside class="brief">` |
| 숫자로 보는 경험 | `index.html`의 `.kpis` |
| 대표 사례 카드 | `index.html`의 `#work` 안 `<article class="card case-card">` |
| 사례 상세 페이지 | `projects/<폴더>/index.html` (30초 요약 `#summary`, 본문 `.blk` 블록, 한계 `#limits`, 배운 점 `#learned`, 목차 `.toc`) |
| 핵심 역량 3가지 | `index.html`의 `#strengths` |
| 트러블슈팅 기록 | `index.html`의 `#incidents` (`<details class="ts incident">` 하나가 사례 하나) |
| 기술 표, 자격 | `index.html`의 `#focus` (`<table class="kw">`) |
| 경력·학력·교육·자격 | `index.html`의 `#about` (`<dl class="edu">`) |
| 이메일·GitHub 주소 | `index.html`, `projects/*/index.html`에서 `example@example.com`, `your-username` 검색 후 바꾸기 |
| 표지·슬라이드 그림 | `assets/covers/*.svg`, `assets/deck/migration/p001.svg…` (PNG/WebP로 바꾸려면 HTML의 경로와 `deck.js`의 `.svg`도 맞춰 주세요) |
| 링크 미리보기 이미지 | `assets/og/home.png` (1200×630) |
| 색상·글자 크기 | `site.css` 맨 위 `:root` 변수 |

프로젝트를 늘리려면 `projects/` 안의 폴더 하나를 통째로 복사해 이름을 바꾸고, `index.html`의 사례 카드 하나를 복사해서 링크(`projects/새폴더/`)를 맞추면 됩니다. 발표 자료 뷰어가 필요 없는 페이지에서는 `<section class="deck">` 전체와 `deck.js` 줄을 지우세요.

## 이력서 PDF 버튼

예시에는 이력서 PDF 버튼이 없습니다. 쓰려면 `resume.pdf`를 루트에 두고 `index.html` 헤더의 `hdr-actions`나 히어로 `.cta`에 `<a class="btn btn-primary" href="resume.pdf" target="_blank" rel="noopener">이력서</a>`를 추가하세요.

## 내 컴퓨터에서 미리 보기

```bash
cd portfolio-template
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

파일을 더블클릭해서 열어도 대부분 보이지만, 404 화면은 서버로 열어야 확인됩니다.

배포 전 링크 점검:

```bash
python3 tools/check-site.py
```

## GitHub Pages로 배포하기 (커스텀 도메인 없이)

1. GitHub에서 저장소를 만듭니다. 이름은 **`<GitHub아이디>.github.io`** 여야 합니다. 예: 아이디가 `gildong`이면 `gildong.github.io`
2. 이 폴더의 파일을 저장소 루트에 올립니다. (`index.html`이 루트에 있어야 합니다.)

   ```bash
   cd portfolio-template
   git init -b main
   git add .
   git commit -m "포트폴리오 첫 배포"
   git remote add origin https://github.com/<GitHub아이디>/<GitHub아이디>.github.io.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 저장합니다.
4. 1~2분 뒤 `https://<GitHub아이디>.github.io` 에서 열립니다.

CNAME 파일이 없으므로 도메인 설정은 필요 없습니다. 나중에 도메인을 연결하고 싶다면 저장소 루트에 도메인 한 줄이 든 `CNAME` 파일을 추가하세요.

참고: 페이지 경로를 상대 경로로 써서 `<아이디>.github.io`뿐 아니라 `<아이디>.github.io/저장소이름/` 형태의 프로젝트 사이트에서도 대부분 동작합니다. 다만 `404.html`은 루트(`/`) 기준 경로를 쓰므로 `<아이디>.github.io` 형태에서만 올바르게 보입니다.

## 라이선스·출처

- 글꼴: Pretendard (SIL OFL 1.1) — `assets/fonts/Pretendard-LICENSE.txt`
- 디자인과 구조는 정적 HTML 포트폴리오 형태를 바탕으로 했고, 내용·그림은 모두 새로 만든 예시입니다.
