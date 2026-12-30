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
  - `gesture-words.csv`(몸짓단어), `daily-life-words.csv`(생활단어)
  - `verb-words.csv`(움직임단어), `adverb-words.csv`(꾸밈단어), `notice-words.csv`(안내단어), `clothing-words.csv`(차림단어), `character-words.csv`(사람됨단어), `time-words.csv`(시간단어), `object-words.csv`(사물단어), `nature-words.csv`(자연단어)
  - `people-words.csv`(사람단어), `body-words.csv`(몸단어), `place-words.csv`(장소단어), `work-study-words.csv`(일배움단어), `thought-words.csv`(생각말단어), `state-words.csv`(상태단어), `leisure-words.csv`(여행놀이단어)
  - `praise-words.csv`(칭찬축하단어), `beauty-words.csv`(뷰티단어), `childcare-words.csv`(육아단어), `pet-words.csv`(반려동물단어), `finance-words.csv`(금융단어), `wedding-words.csv`(웨딩단어), `app-words.csv`(앱단어), `photo-words.csv`(촬영단어)
  - `linking-phrases.csv`(연결문구): 낱말이 아니라 문장과 문장을 잇고 말끝을 넘기는 표현. 다른 글에서 쓰임을 배우고 예문은 새로 썼다.
- `groups/similar-words.csv`: 비슷한 말 묶음. 뜻이 가까운 낱말을 묶음별로 모아 갈리는 기준, 붙는 대상, 짝이 되는 말, 어긋나는 경우를 견준다. 920묶음, 4,832줄이고 `words/` 의 낱말이 거의 모두 들어 있다. 어휘집파일 열이 "없음"인 줄은 견주려고 묶음에만 둔 낱말이다(데치다, 졸이다, 애처롭다).
- `plugins/korean-malmat/`: Claude가 글을 쓸 때 이 어휘집을 읽게 하는 스킬을 담은 플러그인.
- `plugins/korean-malmat/skills/korean-malmat/references/culture.md`: 높임, 부르는 말, 명절과 경조사 인사에 대해 출처를 확인한 참고 자료.
- `plugins/korean-malmat/skills/korean-malmat/references/industry.md`: 산업마다 먼저 읽을 파일과, 화장품·식품·병원·금융 광고에서 조심할 표현을 출처와 함께 적은 참고 자료. 패션, 식음료, 숙박, 리빙, 교육처럼 이미 있는 종류에 들어가는 산업의 낱말은 그 파일에 더했다.
- `.claude-plugin/marketplace.json`: 이 저장소를 Claude Code 플러그인 마켓플레이스로 등록하는 파일.

열: 단어, 종류, 뉘앙스·깊은의미, 사용패턴, 유래, 주의, 유행단계, 브랜드사용, 감도, 출처, 출처URL, 수집일, 세대감.

세대감 열은 낱말이 얼마나 오래된 말로 들리는지를 "예스러운 말", "두루 쓰는 말", "요즘 말"로 나눈 것이다. 읽는 사람과 브랜드의 나이에 맞춰 고른다.

출처가 표준국어대사전인 낱말은 국립국어원이 공개한 2019년 자료에서 뜻을 확인하고 다시 풀어 썼다. 출처가 "요즘 쓰임"인 낱말(셀카, 리뷰, 호캉스 등)은 그 사전에 없는 요즘 말이라 실제 쓰임에 따라 뜻을 적었다. 비슷한 말과의 차이, 주의, 사용패턴의 "맞는 글"은 수집한 사람의 판단이다.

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

설치하면 한국어 글을 쓸 때마다 Claude가 이 저장소의 `words/` 파일을 읽고 낱말을 정한다. 명령을 쓸 수 있는 환경에서는 짧은 목록을 먼저 보고 고른 낱말의 줄만 온전히 읽는다. 스킬 없이 CSV만 가져다 써도 된다.

## 예제

설치한 뒤에는 따로 부를 필요 없이 평소처럼 글을 요청하면 된다. 아래는 Claude가 스킬을 쓰지 않았을 때와 썼을 때를 나란히 둔 것이다. 설명을 위해 만든 문장이다.

### 글을 요청할 때

> 한옥 숙소 소개 글의 첫 문장을 써줘. 조용하다는 점을 말하고 싶어.

| 스킬 없이 | 스킬을 쓰면 |
| --- | --- |
| 조용하고 아름다운 한옥에서 특별한 하루를 보내세요. | 고즈넉한 골목 끝, 하룻밤 푹 쉬어 가기 좋은 한옥입니다. |

`pure-korean-words.csv` 에서 **고즈넉하다**를 읽고 쓴다. 뉘앙스 열에 "소리가 잦아든 곳에 마음이 가라앉는" 말이라고 적혀 있어, 조용하다와 아름답다를 이 한 낱말이 맡는다. 나머지는 쉬운 말로 무엇인지(한옥 숙소), 어디인지(골목 끝), 무엇이 좋은지(푹 쉬어 가기 좋다)를 알린다. 숙소를 찾는 사람이 이 문장에서 알고 싶은 것이 그것이기 때문이다. 스킬은 낱말을 고르기 전에 무엇을 바라는 글인지, 누가 읽는지(나이대, 성별, 상황), 어떤 때와 사이에 놓이는 글인지부터 읽고, 알기 어려우면 먼저 묻는다. 한 편에 이런 낱말은 하나, 많아도 둘만 쓴다.

### 비슷한 낱말 사이에서 정할 때

> 가족 여행 사진에 붙일 한 줄. 호젓하다를 써도 될까?

| 낱말 | 주의 열에 적힌 내용 | 결과 |
| --- | --- | --- |
| 호젓하다 | 쓸쓸함이 섞여 있어 밝은 맥락에는 맞지 않는다 | 쓰지 않는다 |
| 오붓하다 | 가까운 사람끼리만 남은 시간의 온기를 말한다 | 모처럼 식구끼리 오붓하게, 바닷가에서 하루. |

뜻이 비슷해 보여도 주의 열을 끝까지 읽고 정한다. 맞는 낱말이 없으면 억지로 넣지 않고 평범한 말로 쓴다.

### 낱말만 추천받을 때

> 웃는 얼굴을 칭찬하는 말을 추천해줘.

| 낱말 | 어떤 웃음인가 | 이렇게 쓴다 | 주의 |
| --- | --- | --- | --- |
| 환하다 | 얼굴 가득 퍼진 밝은 웃음 | 환하게 웃는 얼굴이 참 보기 좋아요. | 은근한 분위기의 글과는 부딪친다 |
| 활짝 | 끝까지 열린 큰 웃음 | 활짝 웃으니 사진이 살아나네요. | 참거나 수줍은 웃음에는 안 맞는다. 꽃과 한 문장에 겹치지 않는다 |
| 해사하다 | 맑고 깨끗한 웃음 | 해사하게 웃는 모습이 오래 남아요. | 얼굴빛을 말하는 뜻도 있어 표정과 웃음에만 붙인다. 낯선 말이라 배너나 제목에는 쓰지 않는다 |

후보를 두세 개 내고 서로 어디가 다른지 견준다. 여기서는 웃음이 얼마나 크게 열렸는지, 밝은지 맑은지로 갈린다. 누구에게 하는 말인지 알면 하나로 좁힌다. 예를 들어 처음 만난 손님에게 건네는 말이라면 쉬운 "환하다"를 권한다.

### 신조어

신조어는 사용자의 요청이 있을 때만 쓴다. `유행단계` 가 하락인 말은 요청을 받아도 쓰지 않고, 수집한 지 석 달이 지난 말은 지금도 쓰이는지 다시 확인한다.

## 알아둘 것

- 뉘앙스, 주의, 브랜드사용, 감도는 수집한 사람의 판단이다. 사전 뜻은 출처URL에서 확인할 수 있다.
- 비슷한 말 묶음의 뜻은 국립국어원 표준국어대사전에서 확인하고 다시 풀어 썼다. 낱말마다 사전URL이 있다. 갈리는 기준과 어긋나는 경우는 사전 뜻과 용례를 바탕으로 한 판단이다.
- 신조어는 수명이 짧다. 수집일과 유행단계를 보고 쓴다.
