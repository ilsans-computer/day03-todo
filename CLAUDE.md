# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 현재 상태

개인용 할 일 관리 웹 앱이다. 진행 단계는 STEPS.md의 체크 표시로 확인한다.

- [PRD.md](PRD.md): 요구사항과 완료 기준. 4장 "세부 동작 (제안)"은 사용자가 요청한 것이 아니라 임시로 정한 값이므로, 사용자가 바꾸면 PRD를 함께 고친다. 6장 "범위 밖" 기능은 만들지 않는다.
- [STEPS.md](STEPS.md): 뼈대 → 기능 → 디자인 → 점검 순서의 작업 목록. 한 단계의 "확인"이 통과해야 다음 단계로 간다.

문서와 화면 글자는 한국어로 쓴다.

## 실행과 점검

빌드, 린트, 자동 테스트가 없다. 브라우저에서 파일을 열어 확인한다 (PowerShell).

```powershell
start index.html
```

점검은 STEPS.md 4단계와 PRD.md 7장의 항목을 브라우저에서 직접 해 보는 방식이다.

## 구조

- HTML·CSS·JS를 모두 `index.html` 한 파일에 넣는다. 파일을 나누거나 빌드 도구를 쓰지 않는다.
- 서버 없이 `localStorage`에만 저장한다. 할 일은 `{ id, text, category, priority, done }` 배열이며, `category`는 `업무` / `개인` / `공부`, `priority`는 `높음` / `보통` / `낮음` 중 하나다.
- 데이터 배열이 기준이다. 추가·삭제·체크·수정은 배열을 바꾼 뒤 저장하고 화면(목록, 진행률)을 다시 그린다.
- 보기 필터는 목록에만 적용한다. 전체 진행률은 항상 모든 할 일을 기준으로 계산한다.

## 놓치기 쉬운 동작

- 한글 입력 중 Enter는 글자 조합이 끝난 뒤 한 번만 처리한다 (추가와 수정 모두).
- 사용자가 입력한 글은 HTML로 해석되지 않고 글자 그대로 보여야 한다.
- 저장된 값이 없거나 읽을 수 없으면 빈 목록으로 시작한다.
- 휴대폰 폭(약 375px)에서 가로 스크롤이 없어야 한다.
