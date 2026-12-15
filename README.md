# sazeguro.github.io

sazeguro가 만드는 앱의 소개, 공지사항, 개인정보처리방침을 올리는 블로그입니다. Jekyll로 만들고, `main`에 푸시하면 GitHub Actions가 GitHub Pages에 배포합니다.

## 공지사항 쓰기

`_posts/년-월-일-영문-제목.md` 파일을 만듭니다.

```markdown
---
title: 1.1.0 업데이트 안내
app: dailylifelog   # 특정 앱 공지면 적고, 전체 공지면 이 줄을 지웁니다
---
본문을 마크다운으로 씁니다.
```

`app`을 적으면 그 앱 페이지의 공지사항 목록에도 나옵니다.

## 앱 추가하기

1. `_apps/앱이름.md`를 만듭니다. 주소는 `/앱이름/`이 됩니다. `_apps/dailylifelog.md`를 복사해 고치면 됩니다.
2. 아이콘은 `assets/apps/앱이름/`에 넣고 `icon`에 경로를 적습니다.
3. 개인정보처리방침은 `앱이름/privacy.md`에 쓰고, 앱 파일의 `privacy_url`에 `/앱이름/privacy/`를 적습니다. 본문이 이미 `# 제목`으로 시작하면 머리말에 `show_title: false`를 넣어 제목이 두 번 나오지 않게 합니다.
   - DailyLifeLog 방침(`dailylifelog/privacy.md`)은 앱 저장소의 `tool/publish_privacy.sh`가 만듭니다. 이 파일은 직접 고치지 말고, 앱의 방침 본문을 고친 뒤 스크립트를 다시 실행합니다.

## 루트에 두는 파일

- `app-ads.txt`: AdMob 광고 판매자 확인 파일. 한 AdMob 계정의 모든 앱이 이 파일 하나를 같이 씁니다.

## 이 컴퓨터에서 미리 보기

Ruby 3.3 이상이 필요합니다. 이 Mac에서는 Homebrew에 들어 있는 Ruby를 씁니다(맥 기본 Ruby 2.6은 너무 오래됐습니다).

```bash
export PATH=/usr/local/Homebrew/Library/Homebrew/vendor/portable-ruby/current/bin:$PATH
export BUNDLE_PATH=vendor/bundle
bundle install
bundle exec jekyll serve
```

브라우저에서 http://127.0.0.1:4000 을 엽니다.
