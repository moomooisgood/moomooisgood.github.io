# 전재혁 포트폴리오

클라우드 엔지니어 전재혁의 포트폴리오 사이트입니다. HTML·CSS·JavaScript로만 만든 정적 사이트이고, 빌드 과정 없이 GitHub Pages에 그대로 올리면 됩니다.

## 먼저 채워야 할 것 (TODO)

- **연락처**: 이메일과 GitHub 주소는 받은 자료에 없어서 넣지 않았습니다. `index.html`의 히어로(`TODO` 주석)와 각 페이지 푸터의 `TODO` 주석 자리에 추가하세요.
- **이력서 PDF**: 버튼은 만들지 않았습니다. 필요하면 `resume.pdf`를 루트에 두고 링크를 추가하세요.
- **학력·자격증**: 자료에 없어 `이력` 섹션에 넣지 않았습니다. 있으면 `index.html`의 `#about`에 `<div><dt>학력</dt><dd>…</dd></div>` 줄을 추가하세요.
- **공개 가능 여부 확인**: 대구센터 클라우드 운영 사례(`projects/daegu-cloud-operations/`)에는 기관명과 운영 중 장애 분석 내용이 들어 있습니다. 공개해도 되는지 확인하고, 필요하면 기관명이나 문장을 고치세요.

## 폴더 구조

```
index.html                                  홈 화면
404.html                                    없는 주소 화면
projects/daegu-cloud-operations/            국가정보자원관리원 대구센터 클라우드 운영 (OpenStack, Ansible)
projects/sdn-openstack-b2b-cloud/           SDN 기반 OpenStack 클라우드·보안 모니터링 (발표 자료 16장)
projects/network-separation/                업무망/인터넷망 분리 사업 (제안서 13장)
assets/covers/                              사례 카드 표지 이미지
assets/deck/<프로젝트>/p001.webp …          슬라이드 뷰어 이미지
assets/og/home.png                          링크 미리보기(1200×630)
site.css, portfolio.css                     디자인
site.js, portfolio-ui.js, theme.js, deck.js 동작(메뉴, 다크 모드, 슬라이드 뷰어 등)
tools/check-site.py                         링크·id·태그 점검
```

## 어디를 고치나

| 바꿀 내용 | 위치 |
| --- | --- |
| 한 줄 소개 | `index.html`의 `.hero` (`.lead`) |
| 프로필 요약 | `index.html`의 `<aside class="brief">` |
| 한눈에 보는 핵심 경험 | index.html 의 .kpis (카드마다 제목 .k-t, 설명 .k-d, 구분 표시 .k-s) |
| 대표 사례 카드 | `index.html`의 `#work` |
| 사례 상세 | `projects/*/index.html` (`#summary`, `.blk` 블록, `#limits`, `.toc`) |
| 핵심 역량 | `index.html`의 `#strengths` |
| 트러블슈팅 | `index.html`의 `#incidents` (`<details class="ts incident">` 하나가 사례 하나) |
| 기술 표 | `index.html`의 `#focus` |
| 경력·교육·학습 내용 | `index.html`의 `#about` |
| 슬라이드 설명 | 각 상세 페이지의 `<script id="deck-data">` JSON (`slides` 배열의 `t` 제목, `d` 설명) |
| 링크 미리보기 이미지 | `assets/og/home.png` |

슬라이드 이미지를 바꾸려면 `assets/deck/<프로젝트>/`의 `p001.webp`부터 같은 이름으로 교체하고, 장수가 바뀌면 `deck-data`의 `slides`도 맞추세요.

## 내 컴퓨터에서 미리 보기

```bash
cd portfolio-jeonjaehyuk
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

배포 전 링크 점검: `python3 tools/check-site.py`

## GitHub Pages로 배포하기 (커스텀 도메인 없이)

1. 저장소 이름을 **`<GitHub아이디>.github.io`** 로 만듭니다.
2. 이 폴더의 파일을 저장소 **루트**에 올립니다. (`index.html`이 맨 위에 있어야 합니다.)

   ```bash
   git init -b main
   git add .
   git commit -m "포트폴리오 첫 배포"
   git remote add origin https://github.com/<GitHub아이디>/<GitHub아이디>.github.io.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 저장합니다.
4. 1~2분 뒤 `https://<GitHub아이디>.github.io` 에서 열립니다.

`404.html`은 루트(`/`) 기준 경로를 쓰므로 `<아이디>.github.io` 형태에서만 올바르게 보입니다.

## 자료 출처와 개인정보

- 사례 1: 직무 역량 포트폴리오 자료(pptx)와 전달받은 프로젝트 설명
- 사례 2: 프로젝트 발표 자료(PDF)와 전달받은 프로젝트 설명 (팀원 이름과 팀원 개인 역할은 싣지 않았습니다)
- 사례 3: 사업 제안서(PDF)와 전달받은 프로젝트 설명 (제안 업체 소개와 회사 정보는 싣지 않았습니다)
- 전화번호, 집 주소는 싣지 않았습니다.
- 글꼴: Pretendard (SIL OFL 1.1) — `assets/fonts/Pretendard-LICENSE.txt`
