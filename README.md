# QUEST 웹 부록

『QUEST 문제해결법 — AX 시대 전문가의 질문력』의 웹 부록이다. 각 장 끝 버전 노트의 내용(도구별 절차, 프롬프트 예시, 양식, 참고 링크)을 담는다.

- 사이트: https://seokhee5hs.github.io/QUEST/
- 기준 시점: 2026-12-19
- 구성: `index.html`(흐름도), `ch/01~19.html`(장별 노트), `forms/`(양식, 인쇄·.md 내려받기. `skills.html`은 부록 G), `assets/skills/`(스킬 파일), `assets/qr/`(장별 QR 코드)

## 갱신 원칙(부록 E)

- 연 2회 정기 갱신, 절차가 작동하지 않으면 수시 갱신
- 이전 판은 지우지 않는다(커밋 이력)
- 실행해 확인하지 않은 절차는 '미확인'으로 표시
- 둘 이상의 도구로 같은 실습을 보인다

## 저작권

© 2026 한신대학교 AI∙SW대학 오석희 교수, seokhee5@hs.ac.kr. All rights reserved.

## 제보

이슈에 날짜·도구·달라진 점을 적어 주십시오.

## 다시 만들기

`site/`는 `build.py`로 생성한다(`content.py`, `forms.py`가 데이터). 흐름도는 `map.py`가 `assets/map.svg`로 만든다.
