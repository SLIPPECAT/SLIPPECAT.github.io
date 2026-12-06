# 류준영 — 개발자 랜딩페이지

[slippecat.github.io](https://slippecat.github.io) 소스 레포. Jekyll로 빌드하는 개인 포트폴리오 사이트입니다.

## 스택

Jekyll · Pretendard Variable · 순수 CSS (프레임워크 없음)

## 로컬 실행

macOS 기본 Ruby(2.6)로는 `Gemfile.lock`이 요구하는 bundler 4.x를 쓸 수 없어서, Homebrew Ruby를 씁니다.

1. Homebrew Ruby가 없으면, 설치합니다.

   ```bash
   brew install ruby
   ```

2. 지금 터미널에서 Homebrew Ruby를 먼저 쓰도록 PATH를 바꿉니다. 새 터미널을 열 때마다 다시 해야 합니다. 계속 쓰려면 이 줄을 `~/.zshrc`에 넣습니다.

   ```bash
   export PATH="/opt/homebrew/opt/ruby/bin:$PATH"
   ```

3. 의존성을 설치합니다.

   ```bash
   bundle install
   ```

4. 로컬 서버를 띄웁니다.

   ```bash
   bundle exec jekyll serve
   ```

5. 브라우저에서 `http://127.0.0.1:4000`을 엽니다.

주의: `Could not find 'bundler' (4.0.16)` 오류가 나면 2단계를 빠뜨린 것입니다. `which ruby`가 `/opt/homebrew/opt/ruby/bin/ruby`를 가리키는지 확인합니다.

## 구조

- `index.html` — 메인 페이지
- `_layouts/default.html` — 레이아웃 (라이트/다크 토글 포함)
- `_data/` — 경력·학력·프로젝트 콘텐츠 (career.yml, education.yml, other_projects.yml)
- `assets/style.css` — 스타일
- `DESIGN.md` — 디자인 시스템 스펙 (Wanted Montage 기반)
