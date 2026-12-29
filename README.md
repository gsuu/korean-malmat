# korean-words
한국어로 글을 쓰거나 고칠 때마다 사용할 수 있는 카피, 캡션, 카드뉴스, 매거진, 소개 글, 메일, 공지 등 모든 글에서 단어 어휘집을 읽어 낱말을 뜻, 뉘앙스, 주의에 맞게 쓴다.
조금 더 글의 감도를 높이고 싶을 때 사용한다.

## 구성

- `words/`: 종류마다 CSV 파일 하나, 단어마다 한 줄.
  - `new-words.csv`(신조어), `refined-words.csv`(고급단어), `emotion-words.csv`(감성단어), `texture-words.csv`(감촉단어), `author-words.csv`(작가단어)
  - `pure-korean-words.csv`(순우리말), `color-light-words.csv`(색빛단어), `sound-words.csv`(소리단어), `food-words.csv`(음식단어), `space-season-words.csv`(공간계절단어), `loanwords.csv`(외래어)
- `skills/korean-words/SKILL.md`: Claude가 글을 쓸 때 이 어휘집을 읽게 하는 스킬.

열: 단어, 종류, 뉘앙스·깊은의미, 사용패턴, 유래, 주의, 유행단계, 브랜드사용, 감도, 출처, 출처URL, 수집일.

## Claude 스킬로 쓰기

- Claude Code: `skills/korean-words` 폴더를 `~/.claude/skills/` 아래에 복사한다.
- Claude 앱: `skills/korean-words/SKILL.md` 를 스킬로 올린다.

설치하면 한국어 글을 쓸 때마다 Claude가 이 저장소의 `words/` 파일을 읽고 낱말을 정한다. 스킬 없이 CSV만 가져다 써도 된다.

## 알아둘 것

- 뉘앙스, 주의, 브랜드사용, 감도는 수집한 사람의 판단이다. 사전 뜻은 출처URL에서 확인할 수 있다.
- 신조어는 수명이 짧다. 수집일과 유행단계를 보고 쓴다.
