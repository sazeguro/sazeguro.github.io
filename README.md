# sazeguro.github.io

sazeguro가 만드는 앱의 소개, 공지사항, 개인정보처리방침을 올리는 블로그입니다. Jekyll로 만들고, `main`에 푸시하면 GitHub Actions가 GitHub Pages에 배포합니다.

앱마다 블로그를 따로 만들지 않고 모든 앱을 여기에 추가합니다. **고치기 전에 [AGENTS.md](AGENTS.md)의 작업 규칙을 먼저 읽어 주세요.** AI 도구와 사람 모두에게 해당합니다(`CLAUDE.md`는 같은 규칙을 불러옵니다).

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

1. `_apps/앱이름.md`를 만듭니다. 주소는 `/앱이름/`이 됩니다. `_apps/dailylifelog.md`를 복사해 고치면 됩니다. 항목은 아래 표에 있습니다.
2. 아이콘은 `assets/apps/앱이름/`에 넣고 `icon`에 경로를 적습니다.
3. 개인정보처리방침은 `앱이름/privacy.md`에 쓰고, 앱 파일의 `privacy_url`에 `/앱이름/privacy/`를 적습니다. 본문이 이미 `# 제목`으로 시작하면 머리말에 `show_title: false`를 넣어 제목이 두 번 나오지 않게 합니다.
   - DailyLifeLog 방침(`dailylifelog/privacy.md`)은 앱 저장소의 `tool/publish_privacy.sh`가 만듭니다. 이 파일은 직접 고치지 말고, 앱의 방침 본문을 고친 뒤 스크립트를 다시 실행합니다.

### 앱 소개 파일의 항목

| 항목 | 내용 |
|---|---|
| `order` | 첫 화면 앱 목록에서의 순서. 작을수록 앞 |
| `name`, `title` | 앱 이름(화면에 보이는 이름, 브라우저 탭 제목) |
| `tagline` | 한 줄 소개 |
| `icon` | 아이콘 경로 |
| `platforms` | `Android`처럼 지원하는 기기 |
| `status` | `준비 중`처럼 지금 상태. 출시하면 비웁니다 |
| `store_url` | 스토어 주소. 출시하면 채웁니다. 비어 있으면 링크가 나오지 않습니다 |
| `privacy_url` | `/앱이름/privacy/` |
| `contact` | 문의 메일 |

머리말 아래에는 앱 소개를 마크다운으로 씁니다.

## 루트에 두는 파일

- `app-ads.txt`: AdMob 광고 판매자 확인 파일. 한 AdMob 계정의 모든 앱이 이 파일 하나를 같이 씁니다.

## 컴퓨터에서 미리 보기

Ruby 3.3 이상이 필요합니다.

```bash
export BUNDLE_PATH=vendor/bundle
bundle install
bundle exec jekyll serve
```

브라우저에서 http://127.0.0.1:4000 을 엽니다. Windows에서는 첫 줄 대신 `bundle config set --local path vendor/bundle`을 씁니다.

### 맥에서 Ruby가 2.6으로 나올 때

macOS에 든 Ruby 2.6은 너무 오래됐고, 시스템 파일이라 업그레이드할 수 없습니다. Homebrew를 쓰는 Intel 맥이면 Homebrew가 자체로 쓰는 Ruby를 미리 보기 때만 잠깐 빌려 씁니다. 위 명령보다 먼저 실행합니다.

```bash
export PATH=/usr/local/Homebrew/Library/Homebrew/vendor/portable-ruby/current/bin:$PATH
```

이 설정은 그 터미널 창에서만 적용됩니다. Homebrew를 업데이트하면 버전이 바뀔 수 있으므로 `~/.zshrc`에 넣어 기본 Ruby로 지정하지 않습니다. Apple Silicon 맥에서는 `brew install ruby`로 따로 설치해 쓰는 것이 낫습니다.

실제 사이트는 GitHub Actions가 Ruby 3.3으로 만들므로, 컴퓨터의 Ruby 버전은 미리 보기에만 영향을 줍니다.
