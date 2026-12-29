# 말맛 (korean-malmat)

> 조용한 골목과 고즈넉한 골목, 그 차이를 아는 글쓰기.

**말맛은 한국어 글쓰기를 위한 어휘 선택 스킬입니다.** 낱말마다 뜻과 어감, 유의어와의 차이, 쓰임과 유의점을 출처와 함께 정리했습니다. 글의 목적과 문맥을 먼저 살핀 뒤, 그에 가장 알맞은 어휘를 제안합니다.

A vocabulary skill for Korean writing. It weighs meaning, nuance, and near-synonyms to suggest the word that best fits the purpose and context of a text.

한국어로 글을 쓰거나 고칠 때마다 사용할 수 있는 카피, 캡션, 카드뉴스, 매거진, 소개 글, 메일, 공지 등 모든 글에서 단어 어휘집을 읽어 낱말을 뜻, 뉘앙스, 주의에 맞게 쓴다.
조금 더 글의 감도를 높이고 싶을 때 사용한다.

## 구성

- `words/`: 종류마다 CSV 파일 하나, 단어마다 한 줄.
  - `new-words.csv`(신조어), `refined-words.csv`(고급단어), `emotion-words.csv`(감성단어), `texture-words.csv`(감촉단어), `author-words.csv`(작가단어)
  - `pure-korean-words.csv`(순우리말), `color-light-words.csv`(색빛단어), `sound-words.csv`(소리단어), `food-words.csv`(음식단어), `space-season-words.csv`(공간계절단어), `loanwords.csv`(외래어)
- `plugins/korean-malmat/`: Claude가 글을 쓸 때 이 어휘집을 읽게 하는 스킬을 담은 플러그인.
- `.claude-plugin/marketplace.json`: 이 저장소를 Claude Code 플러그인 마켓플레이스로 등록하는 파일.

열: 단어, 종류, 뉘앙스·깊은의미, 사용패턴, 유래, 주의, 유행단계, 브랜드사용, 감도, 출처, 출처URL, 수집일.

## Claude 스킬로 쓰기

Claude Code에서는 마켓플레이스로 설치한다. 세션 안에서 한 줄이면 된다.

```
/plugin install korean-malmat --marketplace gsuu/korean-malmat
```

두 단계로 나눠도 된다.

```
/plugin marketplace add gsuu/korean-malmat
/plugin install korean-malmat@korean-malmat
```

- 스킬 설명이 바뀌었을 때 새로 받으려면 `/plugin marketplace update korean-malmat` 를 실행한다. `/plugin` 의 Marketplaces 에서 자동 업데이트를 켜 두면 알아서 받는다.
- 단어는 업데이트할 필요가 없다. 스킬이 글을 쓸 때마다 이 저장소의 `words/` 파일을 읽는다.
- Claude 앱에서는 `plugins/korean-malmat/skills/korean-malmat/SKILL.md` 를 스킬로 올린다.

설치하면 한국어 글을 쓸 때마다 Claude가 이 저장소의 `words/` 파일을 읽고 낱말을 정한다. 스킬 없이 CSV만 가져다 써도 된다.

## 예제

설치한 뒤에는 따로 부를 필요 없이 평소처럼 글을 부탁하면 된다. 아래는 Claude가 스킬을 쓰지 않았을 때와 썼을 때를 나란히 둔 것이다. 설명을 위해 만든 문장이다.

### 글을 부탁할 때

> 한옥 숙소 소개 글의 첫 문장을 써줘. 조용하다는 점을 말하고 싶어.

| 스킬 없이 | 스킬을 쓰면 |
| --- | --- |
| 조용하고 아름다운 한옥에서 특별한 하루를 보내세요. | 고즈넉한 골목 끝, 마루에 앉으면 저녁이 천천히 온다. |

`pure-korean-words.csv` 에서 **고즈넉하다**를 읽고 쓴다. 뉘앙스 열에 "소리가 잦아든 곳에 마음이 가라앉는" 말이라고 적혀 있어 조용함을 설명하는 대신 장면으로 보여 준다. 한 편에 이런 낱말은 하나, 많아도 둘만 쓴다.

### 비슷한 낱말 사이에서 정할 때

> 가족 여행 사진에 붙일 한 줄. 호젓하다를 써도 될까?

| 낱말 | 주의 열에 적힌 내용 | 결과 |
| --- | --- | --- |
| 호젓하다 | 쓸쓸함이 섞여 있어 밝은 맥락에는 맞지 않는다 | 쓰지 않는다 |
| 오붓하다 | 가까운 사람끼리만 남은 시간의 온기를 말한다 | 모처럼 식구끼리 오붓하게, 바닷가에서 하루. |

뜻이 비슷해 보여도 주의 열을 끝까지 읽고 정한다. 맞는 낱말이 없으면 억지로 넣지 않고 평범한 말로 쓴다.

### 낱말만 추천받을 때

> 웃는 얼굴을 칭찬하는 말을 추천해줘.

- **해사하다**: 표정이나 웃음이 맑고 깨끗하다. "해사하게 웃다"처럼 쓴다. 얼굴빛을 말하는 뜻도 있어 피부색 평가로 읽히지 않게 표정과 웃음에 붙인다.

추천할 때는 낱말, 뜻, 쓰는 법, 주의를 함께 알려 준다.

### 신조어

신조어는 부탁이 있을 때만 쓴다. `유행단계` 가 하락인 말은 부탁을 받아도 쓰지 않고, 수집한 지 석 달이 지난 말은 지금도 쓰이는지 다시 확인한다.

## 알아둘 것

- 뉘앙스, 주의, 브랜드사용, 감도는 수집한 사람의 판단이다. 사전 뜻은 출처URL에서 확인할 수 있다.
- 신조어는 수명이 짧다. 수집일과 유행단계를 보고 쓴다.
