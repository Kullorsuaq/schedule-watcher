# schedule-watcher

프로젝트 계획서와 git 기록을 읽고 마감까지 일정 보고서를 써 주는 Claude Code 에이전트입니다.

## 설치

    /plugin marketplace add Kullorsuaq/schedule-watcher
    /plugin install schedule-watcher@schedule-watcher

## 사용

    @agent-schedule-watcher 계획서.md 일정 봐줘

계획서는 표, 글머리표, 문단, 체크박스 어느 형식이든 읽습니다.

## 보고 내용

- 마감까지 D-day, 진행률, 🟢 여유 / 🟡 빠듯 / 🔴 위험 신호등
- 밀린 것, 최근 작업(마지막 커밋), 안 올린 변경
- 오늘 할 것 3개, 비현실적인 일정 지적

## 주의

git 기록을 읽으려고 `Bash` 도구를 씁니다. `git log`, `git status` 같은 읽기 명령만 쓰도록 지시했지만, 도구 수준에서 막은 것은 아닙니다.
