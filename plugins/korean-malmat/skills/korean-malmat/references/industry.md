# 산업별로 읽을 낱말과 조심할 표현

어느 브랜드의 글이든 먼저 그 산업의 낱말을 읽고, 광고에 쓰면 안 되는 표현이 있는지 확인한다. 아래 규정은 2026년 12월 30일에 확인한 것이고 요약이다. 법은 바뀌므로 실제 광고 문구는 출처의 원문과 담당 기관의 안내로 다시 확인한다. 여기에 없는 산업과 표현은 괜찮다는 뜻이 아니다.

## 산업별로 읽을 파일

| 산업 | 먼저 읽을 파일 | 함께 읽을 파일 |
| --- | --- | --- |
| 뷰티, 화장품, 미용실 | `beauty-words.csv` | `texture-words.csv`, `color-light-words.csv`, `body-words.csv` |
| 패션, 잡화 | `clothing-words.csv` | `texture-words.csv`, `color-light-words.csv` |
| 식당, 카페, 식품 | `food-words.csv` | `texture-words.csv`, `sound-words.csv` |
| 숙박, 여행 | `leisure-words.csv`, `place-words.csv` | `space-season-words.csv`, `nature-words.csv` |
| 가구, 리빙, 인테리어 | `object-words.csv` | `daily-life-words.csv`, `state-words.csv`, `texture-words.csv` |
| 육아, 어린이 | `childcare-words.csv` | `people-words.csv`, `gesture-words.csv` |
| 반려동물 | `pet-words.csv` | `gesture-words.csv`, `sound-words.csv` |
| 운동, 건강, 병원 | `body-words.csv` | `verb-words.csv` |
| 교육, 강의 | `work-study-words.csv` | `thought-words.csv`, `character-words.csv` |
| 금융, 보험 | `finance-words.csv` | `notice-words.csv` |
| 결혼, 선물, 꽃 | `wedding-words.csv`, `praise-words.csv` | `emotion-words.csv`, `time-words.csv` |
| 공연, 전시, 책 | `leisure-words.csv` | `refined-words.csv`, `sound-words.csv` |
| 앱, 온라인 서비스 | `app-words.csv` | `notice-words.csv`, `linking-phrases.csv` |
| 사진, 영상, 촬영 스튜디오 | `photo-words.csv` | `color-light-words.csv`, `gesture-words.csv`, `notice-words.csv` |
| 가게, 쇼핑, 제작 | `work-study-words.csv` | `notice-words.csv`, `object-words.csv` |
| 집, 자동차, 이동 | `place-words.csv` | `state-words.csv`, `verb-words.csv` |

축하, 칭찬, 응원, 감사가 들어가는 글은 산업과 상관없이 `praise-words.csv` 를 함께 읽는다.

## 어느 산업에나 해당하는 것

- 최고, 최초, 유일, 1위처럼 견주는 말은 객관적인 근거를 댈 수 있을 때만 쓴다. 근거가 없으면 그 말을 빼고 사실 하나(만든 해, 재료, 걸린 시간)를 적는다.
- 친환경, 환경을 생각하는 같은 넓은 말은 구체적인 근거가 있을 때만 쓰고, 근거가 있는 범위로 좁혀 쓴다. 공정거래위원회 「환경 관련 표시·광고에 관한 심사지침」(2023년 9월 1일 시행 개정)의 자가 점검표에 "포괄적 환경적 효능에 관해 구체적인 근거가 있는가"라는 물음이 있다.
- 다른 회사나 제품을 깎아내리는 문장은 쓰지 않는다.

## 화장품

화장품법 제13조와 시행규칙 별표 5(화장품 표시·광고 시 준수사항).

- 의약품으로 잘못 알 수 있는 표현을 쓰지 않는다. 치료, 재생, 예방처럼 병을 고치는 말이 여기에 든다.
- 기능성화장품이나 유기농화장품이 아닌데 그렇게 보이게 쓰지 않는다.
- 의사, 약사 같은 전문가가 추천하거나 쓴다는 표현을 쓰지 않는다.
- 견줄 때는 대상과 기준을 밝히고 확인할 수 있는 것만 쓴다. "배타성을 띤 최고 또는 최상 등의 절대적 표현"은 쓰지 않는다.
- 사실이어도 다른 제품을 헐뜯거나 헐뜯는다고 의심될 표현은 쓰지 않는다.

## 식품, 건강기능식품

식품 등의 표시·광고에 관한 법률 제8조.

- 병을 예방하거나 고치는 효능이 있다고 알 수 있는 표현을 쓰지 않는다.
- 식품을 의약품으로, 일반 식품을 건강기능식품으로 알 수 있는 표현을 쓰지 않는다.
- 거짓이거나 부풀린 표현, 다른 업체를 헐뜯는 표현, 객관적인 근거 없이 다른 제품과 견주는 표현을 쓰지 않는다.

## 병원, 의원

의료법 제56조 제2항.

- 치료 경험담처럼 효과를 잘못 알게 할 수 있는 내용, 거짓된 내용, 객관적 사실을 부풀린 내용을 쓰지 않는다.
- 다른 의료인과 견주거나 헐뜯는 내용을 쓰지 않는다.
- 부작용 같은 중요한 정보를 빠뜨리지 않는다.
- 의료 광고는 심의 대상일 수 있으니 문구를 쓰기 전에 사용자에게 심의 여부를 묻는다.

## 금융, 보험

금융소비자 보호에 관한 법률 제22조와 금융위원회 「금융광고규제 가이드라인」.

- 법이 정한 필수 내용을 광고에서 빼지 않는다.
- 혜택과 불이익이 균형 있게 전달되도록 쓴다. 글자 크기와 색도 여기에 든다.
- 광고하기 전에 회사 안의 심의(준법감시인)를 거치는 것이 원칙이고, 업권에 따라 협회의 사전 심의가 필요하다.
- 원금, 수익, 이자를 말하는 문장은 조건과 위험을 함께 적는다. 구체적인 금지 표현은 가이드라인 원문에서 확인한다(이 문서에는 옮기지 않았다).

## 출처

- 대한화장품협회 광고자문, 관련 법규(화장품법 제13조, 시행규칙 별표 5): https://kcia.or.kr/ad/about/law.php
- 찾기 쉬운 생활법령정보, 건강기능식품의 부당한 표시 또는 광고 행위의 금지: https://www.easylaw.go.kr/CSA/template/hwp/csm/1006/3-1-3-8/parsed/content.view.html
- 국가법령정보센터, 의료법 제56조: https://www.law.go.kr/lsLawLinkInfo.do?lsJoLnkSeq=1000916672&chrClsCd=010202
- 금융위원회, 금융광고규제 가이드라인 안내: https://www.fsc.go.kr/no010101/76045
- 공정거래위원회 보도자료(2023년 8월 31일), 환경 관련 표시·광고에 관한 심사지침 개정: https://m.korea.kr/briefing/pressReleaseView.do?newsId=156587761
- 법무법인 세종 뉴스레터, 위 심사지침의 자가 점검표 설명: https://www.shinkim.com/kor/media/newsletter/2130
