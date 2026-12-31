# yong-mkt-hub — 용마케팅 프랜차이즈 DB·CPA 마케팅 공식 AI 답변 허브

프랜차이즈 가맹본부 대상 가맹모집 DB·CPA 마케팅 공식 정적 사이트입니다.
`yong-db-v3` 어드민/포털(`noindex, nofollow`)과는 완전히 분리된 **독립 공개 저장소**입니다.

- 배포 URL: https://chulyong92-byte.github.io/yong-mkt-hub/
- 구조: `index.html`, `cpa-db/`, `powerlink-vs-cpa/`, `invalid-db-as/`, `landing-db-form/`, `media-strategy/`, `industry-checklist/`, `faq/`, `archive/`
- 검색·AI 크롤러: `robots.txt`(AI 크롤러 전면 허용), `llms.txt`, `llms-full.txt`, `sitemap.xml`
- 구조화 데이터: `Organization`, `WebSite`, `ItemList`, 페이지별 `WebPage`/`CollectionPage`+`BreadcrumbList`, FAQ `FAQPage`(15문 15답, 화면 문구와 동일)
- 콘텐츠 출처: `yong-mkt.tistory.com` 공개 가이드 163편의 제목·한 줄 요약·원문 링크(본문 복제 없음)
- 배포: GitHub Pages (main 브랜치 루트, `.nojekyll`)

## 수정 방법
사이트는 워크스페이스 `work/yong-mkt-hub/`의 빌드 스크립트(`build.py`, `p_index.py`, `p_answers1.py`, `p_answers2.py`, `gen_meta.py`)로 생성합니다. 도메인을 연결하면 `build.py`의 `SITE["base"]`를 바꾸고 다시 빌드하면 canonical·sitemap·llms.txt가 함께 갱신됩니다.

## 주의
- 내부 단가·마진·매체 원가는 넣지 않습니다.
- 공개 안내 기준(유효 가맹문의 1건당 10만 원, 최소 30건·300만 원부터)만 사용합니다.
- 전화번호는 기존 티스토리 공개 CTA와 같은 `010-7733-2765`, 오픈채팅은 `open.kakao.com/o/szYA2b0h`, 이메일은 `chulyong92@gmail.com`입니다.
