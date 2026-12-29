# korean-words
한국어로 글을 쓰거나 고칠 때마다 사용할 수 있는 카피, 캡션, 카드뉴스, 매거진, 소개 글, 메일, 공지 등 모든 글에서 단어 어휘집을 읽어 낱말을 뜻, 뉘앙스, 주의에 맞게 쓴다.
조금 더 글의 감도를 높이고 싶을 때 사용한다.

## 구성

- `words/`: 종류마다 CSV 파일 하나, 단어마다 한 줄.
  - `new-words.csv`(신조어), `refined-words.csv`(고급단어), `emotion-words.csv`(감성단어), `texture-words.csv`(감촉단어), `author-words.csv`(작가단어)
  - `pure-korean-words.csv`(순우리말), `color-light-words.csv`(색빛단어), `sound-words.csv`(소리단어), `food-words.csv`(음식단어), `space-season-words.csv`(공간계절단어), `loanwords.csv`(외래어)
- `groups/similar-words.csv`: 비슷한 말 묶음. 뜻이 가까운 낱말 99개를 21묶음으로 모아 갈리는 기준, 붙는 대상, 짝이 되는 말, 어긋나는 경우를 견준다. `words/` 의 낱말이 바탕이고, 기준이 되는 고요, 적막, 여운만 더했다.
- `plugins/korean-words/`: Claude가 글을 쓸 때 이 어휘집을 읽게 하는 스킬을 담은 플러그인.
- `.claude-plugin/marketplace.json`: 이 저장소를 Claude Code 플러그인 마켓플레이스로 등록하는 파일.

열: 단어, 종류, 뉘앙스·깊은의미, 사용패턴, 유래, 주의, 유행단계, 브랜드사용, 감도, 출처, 출처URL, 수집일.

출처가 표준국어대사전인 낱말은 국립국어원이 공개한 2019년 자료에서 뜻을 확인하고 다시 풀어 썼다. 비슷한 말과의 차이, 주의, 사용패턴의 "맞는 글"은 수집한 사람의 판단이다.

## Claude 스킬로 쓰기

Claude Code에서는 마켓플레이스로 설치한다. 세션 안에서 한 줄이면 된다.

```
/plugin install korean-words --marketplace gsuu/korean-words
```

두 단계로 나눠도 된다.

```
/plugin marketplace add gsuu/korean-words
/plugin install korean-words@korean-words
```

- 스킬 설명이 바뀌었을 때 새로 받으려면 `/plugin marketplace update korean-words` 를 실행한다. `/plugin` 의 Marketplaces 에서 자동 업데이트를 켜 두면 알아서 받는다.
- 단어는 업데이트할 필요가 없다. 스킬이 글을 쓸 때마다 이 저장소의 `words/` 파일을 읽는다.
- Claude 앱에서는 `plugins/korean-words/skills/korean-words/SKILL.md` 를 스킬로 올린다.

설치하면 한국어 글을 쓸 때마다 Claude가 이 저장소의 `words/` 파일을 읽고 낱말을 정한다. 스킬 없이 CSV만 가져다 써도 된다.

## 알아둘 것

- 뉘앙스, 주의, 브랜드사용, 감도는 수집한 사람의 판단이다. 사전 뜻은 출처URL에서 확인할 수 있다.
- 비슷한 말 묶음의 뜻은 국립국어원 표준국어대사전에서 확인하고 다시 풀어 썼다. 낱말마다 사전URL이 있다. 갈리는 기준과 어긋나는 경우는 사전 뜻과 용례를 바탕으로 한 판단이다.
- 신조어는 수명이 짧다. 수집일과 유행단계를 보고 쓴다.
