# 류준영 — 개발자 랜딩페이지

[slippecat.github.io](https://slippecat.github.io) 소스 레포. Jekyll로 빌드하는 개인 포트폴리오 사이트입니다.

## 스택

Jekyll · Pretendard Variable · 순수 CSS (프레임워크 없음)

## 로컬 실행

```bash
bundle install
bundle exec jekyll serve
```

`http://127.0.0.1:4000`에서 확인.

## 구조

- `index.html` — 메인 페이지
- `_layouts/default.html` — 레이아웃 (라이트/다크 토글 포함)
- `_data/` — 경력·학력·프로젝트 콘텐츠 (career.yml, education.yml, other_projects.yml)
- `assets/style.css` — 스타일
- `DESIGN.md` — 디자인 시스템 스펙 (Wanted Montage 기반)
