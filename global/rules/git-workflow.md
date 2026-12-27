# Git Workflow

## Commit Message Format

```
<type>: <description>

<optional body>
```

Types: feat, fix, refactor, docs, test, chore, perf, ci

co-author 푸터(`Co-Authored-By`)는 환경에 따라 자동 주입되지 않는다.
푸터 없이 커밋한 뒤 `git log -1 --format=%B` 로 확인하고, 없으면 푸시 전에 `--amend` 로 추가한다.

## Feature Implementation Workflow

(범위가 불확실하면 계획 →) TDD(golden-principles.md) → 리뷰 → 완료 후 변경 유지 + 검증 결과 보고.
커밋 & 푸시는 사용자가 요청할 때 Conventional Commits 형식으로 (git 대상만).

리뷰 도구는 목적이 다르다:
- 구현 중 자기 점검: `/code-review`, `/security-review`.
- **완료 게이트: Codex** (`/codex:review`). `~/.claude/CLAUDE.md`「검증은 무조건」이 정본이다. 생략하지 않는다.
- `/review` 는 네이티브 커맨드가 아니라 로컬 스킬(`~/.claude/skills/review/`, user-invocable-only)이다.

## PR 작성

사용자가 PR 생성을 요청하면 `~/.claude/skills/commit-push-pr/SKILL.md` 를 읽고 따른다(모델은 Skill 도구로 호출할 수 없다). 새 브랜치는 `-u` 플래그로 push.
