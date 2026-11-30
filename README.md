# Lemma by Lemma

[https://suvinn.github.io](https://suvinn.github.io) — [Jekyll Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) 테마 기반 기술블로그

## 글 쓰는 법

1. `templates/`에서 맞는 템플릿을 복사해 `_posts/YYYY-MM-DD-영문-슬러그.md`로 저장
   - `devlog.md` — 프로젝트 개발 일지 (태그 `devlog`)
   - `retro.md` — 마일스톤 회고: 문제 → 시도 → 해결 (태그 `회고`)
   - `cert-note.md` — 자격증 공부 노트 (카테고리 `자격증 > 시험명`)
2. 파일명은 영어·숫자·하이픈만 사용 (파일명이 곧 URL)
3. `date`는 현재 시각보다 이전이어야 게시됨 (`+0900` 유지)
4. 이미지는 `assets/img/posts/`에 넣고 `![설명](/assets/img/posts/파일.png)`로 삽입
5. `master`에 push하면 GitHub Actions가 자동으로 빌드·배포 (1~2분)

## 카테고리 규칙

| 1단계 | 2단계 |
| --- | --- |
| 프로젝트 | 프로젝트명 |
| 자격증 | 토익 / AICE / 투자자산운용사 … |
| 블로그 | (공지) |

카테고리는 최대 2단계, 태그는 소문자 영어 또는 한글 한 단어로 통일합니다.
