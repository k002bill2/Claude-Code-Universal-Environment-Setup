---
name: ship
description: 작업 마무리 파이프라인 — 검증(테스트·Codex) → 커밋 → 푸시 → PR 을 한 번에. 여러 git worktree 에서 병렬로 한 작업을 각각 PR 로 올릴 때(`/ship all`) 특히 유용
argument-hint: "[all]"
disable-model-invocation: true
---

# /ship — 검증 → 커밋 → 푸시 → PR

- `/ship` — **현재 worktree** 하나를 올린다.
- `/ship all` — `git worktree list` 의 worktree 중 **올릴 것이 있는 것마다** 같은 절차를 돌려 worktree 당 PR 하나를 만든다.

머지·worktree 삭제는 하지 않는다(머지는 사용자, 정리는 머지 확인 뒤 `git-cleanup` 스킬).

## 0. 대상 고르기

```bash
git worktree list --porcelain        # path / HEAD / branch
git -C <wt> status --porcelain       # 미커밋 변경
git -C <wt> log --oneline @{u}..HEAD 2>/dev/null   # 미푸시 커밋(업스트림 없으면 기본 브랜치 대비)
```

- `/ship` 은 현재 worktree 만. `all` 은 변경 또는 미푸시 커밋이 있는 worktree 만(메인 worktree 가 기본 브랜치 위에 있으면 제외하고 목록에 "건너뜀" 으로 남긴다).
- **git 이 아닌 대상은 올리지 않는다.** 파일이 SVN 작업 사본 소속(`svn info` 성공)이면 커밋하지 않고 `svn status`/`svn diff` 요약만 보고한다(커밋은 사용자). 판정은 `~/.claude/CLAUDE.md` 의 VCS 규칙(가장 가까운 버전관리 조상)을 따른다.
- 시작 전에 대상 표를 보여 준다: worktree 경로 · 브랜치 · 변경 파일 수 · 미푸시 커밋 수.

## 1. 범위 확정 (worktree 마다)

- 브랜치가 기본 브랜치(`main` 등)이거나 **detached HEAD**(`git -C <wt> symbolic-ref -q HEAD` 실패)면 작업 내용으로 `feat/|fix/|refactor/|docs/|chore/` 브랜치를 새로 딴다(`git -C <wt> switch -c <브랜치>`). 브랜치 이름을 정할 근거가 없으면 그 worktree 는 건너뛰고 이유를 보고한다.
- **먼저 이미 스테이징된 것을 본다** — `git -C <wt> diff --cached --name-only` 의 **모든 파일**을 이 worktree 작업 소속인지 판정한다. 소속이 아니거나 아래 "빼는 것" 에 해당하면 `git -C <wt> restore --staged <파일>` 로 내린다. 판단이 안 서는 파일이 스테이징돼 있으면 그 worktree 는 멈추고 묻는다(뒤의 `git commit` 은 인덱스 전체를 커밋한다).
- 변경 파일을 나열하고 **이 worktree 작업에 속한 파일만** `git add <파일>` 로 명시 스테이징한다. `git add .`·`-A` 금지.
- 빼는 것: 시크릿 의심(`.env*`, `credentials*`, `*.pem`, `settings.local.json`), 출처를 모르는 untracked 파일, 프로젝트 규칙의 등록 제외 파일. 뺀 파일은 보고서에 이유와 함께 남긴다.
- 스테이징 결과를 `git diff --cached --stat` 로 확인한다.

## 2. 로컬 커밋 (스테이징된 것이 있을 때만)

`git -C <wt> diff --cached --quiet` 가 0 이면(스테이징 없음 = 미푸시 커밋만 있는 worktree) 이 단계를 건너뛴다.
검증보다 먼저 커밋해 두는 이유: 3번이 **푸시될 바로 그 스냅샷(HEAD)** 을 검증하게 하려고. 아직 푸시 전이라 고쳐도 새 커밋으로 덧붙이면 된다.

```bash
git -C <wt> commit -F <메시지파일>          # Conventional Commits: feat|fix|refactor|docs|test|chore|perf|ci
git -C <wt> log -1 --format=%B             # co-author 푸터 확인 — 없으면 (푸시 전이니) --amend 로 추가
```

## 3. 프로젝트 검증 (worktree 마다, fresh 실행만 증거)

프로젝트 `CLAUDE.md`·`package.json`·`pom.xml` 등이 정한 테스트/린트/타입체크를 실행한다. 실패하면 그 worktree 는 **중단**(푸시 안 함)하고 실패 출력 첫 줄을 보고한다.

- **작업 트리가 HEAD 와 같으면**(`git -C <wt> status --porcelain` 이 비었으면) 그 worktree 에서 바로: `cd <wt> && <검증 명령>`.
- **1번에서 뺀 변경이 남아 있으면** 그 작업 트리에서 검증하지 않는다 — 커밋에 없는 파일 덕분에 통과할 수 있다. HEAD 를 임시 worktree 로 꺼내 거기서 검증한다. 사용자의 변경도 stash 스택도 건드리지 않는다(stash 는 모든 worktree 가 공유해 병렬 세션과 경합한다).

```bash
tmp="$(mktemp -d)/ship-verify"
git -C <wt> worktree add --detach "$tmp" HEAD
(cd "$tmp" && <의존성 설치> && <검증 명령>); rc=$?    # 의존성(node_modules 등)은 임시 worktree 에 없다 — 프로젝트 방식대로 설치
git -C <wt> worktree remove --force "$tmp"
[ "$rc" -eq 0 ]
```

  의존성 설치가 너무 무겁거나 방법을 모르면 임시 검증을 하지 말고 그 worktree 를 멈춰 묻는다.

## 4. Codex 리뷰 — 푸시 전, PR 에 들어갈 **브랜치 전체**를 한 번에

커밋을 먼저 해 두면 "이미 커밋된 것 + 방금 커밋한 것" 이 모두 `origin/<기본 브랜치>..HEAD` 에 들어가므로 한 범위로 빠짐없이 본다.
코드 변경이 있으면 생략하지 않는다(문서·주석만 바뀐 경우만 생략 가능, 생략 사실을 PR 본문에 적는다).

```bash
cd <wt> && git fetch -q origin && node "$(ls -d ~/.claude/plugins/cache/openai-codex/codex/*/scripts/codex-companion.mjs | tail -1)" review --wait --scope branch --base origin/<기본 브랜치>
```

(현재 worktree 에서는 같은 범위로 `/codex:review` 를 써도 된다.)

- P0/P1 지적 → 반영 → **1번(범위 확정·스테이징)부터 다시** — 반영한 파일을 `git add` 해야 2번이 새 커밋을 만들고, 3번이 그 커밋을 검증하고, 이 4번이 그 커밋까지 본다. 같은 지적으로 2회 실패하면 그 worktree 는 푸시하지 않고 멈춰 보고한다.
- Codex 한도 소진 → `/code-review high` 로 대신하고, 보고·PR 본문에 **"Codex 아님 — /code-review high"** 로 적는다.

## 5. 푸시 · PR

```bash
git -C <wt> push -u origin HEAD
pr=$(cd <wt> && gh pr list --head "$(git branch --show-current)" --base <기본 브랜치> --state open --json url -q '.[0].url')
if [ -n "$pr" ]; then
  cd <wt> && gh pr edit "$pr" --body-file <본문파일>       # 이미 열린 PR(리뷰 반영 재실행 등) → 새로 만들지 않고 본문의 검증 내용만 갱신
else
  cd <wt> && gh pr create --base <기본 브랜치> --title "<커밋 제목>" --body-file <본문파일>
fi
```

PR 본문:

```markdown
## Summary
- 무엇을 왜 (1-3줄)

## Changes
- 파일/모듈별 변경

## Verification
- 실행한 검증 명령과 결과(통과 수/실패 0) — 실제 출력 기준
- Codex 판정(또는 "Codex 아님 — /code-review high" / "문서만 변경이라 생략")

---
🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## 6. 보고

worktree 마다 한 줄 표로 끝낸다.

| worktree | 브랜치 | 검증 | 리뷰 | 결과 |
|---|---|---|---|---|
| `../wt-auth` | `feat/magic-link` | 42 pass | Codex APPROVE | PR #12 |
| `../wt-docs` | `docs/readme` | — | 생략(문서만) | PR #13 |
| `../wt-api`  | `fix/timeout` | 1 fail | — | 중단: `api.spec.ts:42` |

그 아래에 빼 둔 파일·SVN 대상(커밋 안 함)·건너뛴 worktree 를 나열한다. 머지 뒤 확인은 `gh pr view <번호> --json state,mergedAt`(squash 머지에 `git cherry` 금지).
