# GitHub 변경 운영 기준 v1.0

작성일: 2026-08-09
분류: 결정사항 기록 (GitHub 자동배포 구조 개선)

## 1. 변경 배경

2026.8.8, PR #2("refactor: split CLAUDE.md into focused docs")가 **사람 승인 없이** main에 자동 병합되는 사고가 발생했다. 조사 결과 원인은 `auto-publish.yml`이 `claude/**` 브랜치 push만 감지하면 회귀테스트 통과 후 **즉시 main에 강제 병합·배포**하도록 설계되어 있었고, `main` 브랜치에는 branch protection이 전혀 걸려 있지 않아 이 경로를 막을 장치가 없었기 때문이다. 이에 따라 "PR 생성 → 대표님 검토 → 수동 Merge" 구조로 전환하는 작업을 진행했다.

## 2. 기존 auto-publish 자동 main merge 문제

기존 `auto-publish.yml`("Auto merge to main")의 동작:

```
claude/** push
  → 회귀테스트(scripts/site/test-site.sh)
  → git merge --ff-only(실패 시 --no-edit) origin/<브랜치>
  → git push origin main   (GitHub PR API 미경유, 사람 검토 없음)
  → deploy-pages.yml workflow_dispatch 호출 → 즉시 배포
```

- 트리거가 `push`일 뿐 `pull_request` 이벤트가 아니어서 애초에 리뷰·승인 개념이 워크플로에 없었다.
- `permissions: contents: write, actions: write`로 main 직접 쓰기 권한을 보유.
- `main`에 branch protection이 없어 세션이 로컬에서 미리 병합해 push하는 것도 그대로 통과됐다(PR #2 사고의 직접 경로).

## 3. 변경 파일

### 3-1. `.github/workflows/auto-publish.yml`
- 워크플로 이름을 "Auto merge to main" → **"Open PR for review"**로 변경.
- main 강제 병합 스텝(`git merge` → `git push origin main`)과 배포 dispatch 스텝을 **완전히 제거**.
- 대신 회귀테스트 통과 후 `gh pr create`로 **main으로의 PR만 자동 생성**(이미 열려 있으면 건너뜀).
- `permissions`을 `contents: write, actions: write` → **`contents: read, pull-requests: write`**로 최소화.
- `concurrency` 그룹을 전역 락(`auto-merge-main`)에서 **브랜치별 락**(`auto-pr-${{ github.ref_name }}`)으로 변경.
- 후속 수정: `workflow_dispatch`는 어느 브랜치에서든 수동 실행 가능하므로, **`GITHUB_REF_NAME == main`이면 PR 생성 시도 없이 `exit 0`으로 안전 종료**하는 가드 추가(main에서 실행 시 자기 자신 대상 PR 생성 시도로 실패하는 것을 방지).

### 3-2. `CLAUDE.md`
- "자동 공개" 문구를 **"배포 절차 (2026.8.8 승인 구조 전환)"**으로 갱신: PR 자동 생성 + 대표님 수동 Merge 후에만 main 반영·배포됨을 명시.
- **"세션·자동화 모두 main에 직접 push하지 않는다"** 규칙 신설 — PR #2 사고 재발 방지 문구 포함.
- **"긴급 우회"** 절차 명문화 — 대표님 명시 승인 + 사후 기록 필수.
- 파일 끝에 **"## 🔀 GitHub 변경 운영 원칙"** 섹션 신설 — 변경 흐름(브랜치 생성→commit→push→Actions 검증→PR→대표님 검토→merge), 금지 목록(main 직접 push·workflow_dispatch 자동반영·무승인 자동 merge), GitHub Ruleset 권장안을 기록. 기존 내용은 삭제 없이 순수 추가만 함.

## 4. PR #5 기록

- **PR #5**: `claude/annyeong-rrt6ro → main`, 변경 1개 파일(`CLAUDE.md`, +21줄) — "GitHub 변경 운영 원칙" 섹션 추가분.
- 생성: `auto-publish.yml`(신버전)이 commit `7e7eb7a` push 직후 자동 생성.
- 병합: **대표님이 GitHub 화면에서 직접 Merge** — `merged: true`, `merged_by: jarvisai2507`, 병합 시각 2026-08-09T06:04:05Z(UTC).
- 새 승인 절차가 실제로 정상 동작한 사례 중 하나(이 전 PR #3·#4도 동일하게 대표님이 직접 Merge).

## 5. commit hash

- **`7e7eb7a`** — "docs: GitHub 변경 운영 원칙 섹션 CLAUDE.md에 추가" (`claude/annyeong-rrt6ro` 브랜치, 1 file changed, 21 insertions).
- 관련 선행 커밋: `21d086a`(auto-publish.yml 1차 전환) → `f39f584`(PR #3 충돌 해결 병합) → `cc6b00f`(main-스킵 가드 추가) → `7e7eb7a`(CLAUDE.md 운영 원칙 추가).

## 6. GitHub Actions 검증 결과

| run # | 트리거 | 결과 | 비고 |
|---|---|---|---|
| 77 | push (1차 전환 커밋) | ❌ failure | `gh pr create` 실패 — 저장소 설정 "Allow GitHub Actions to create and approve pull requests"가 꺼져 있었음(원인 규명 완료) |
| 78 | workflow_dispatch(설정 활성화 후 재시도) | ✅ success | PR #3 정상 생성 |
| 79 | push (PR #3 충돌 해결 병합 커밋) | ✅ success | 이미 열린 PR 감지, 재생성 없음 |
| 81 | push (main-스킵 가드 커밋) | ✅ success | PR #3 병합 이후라 PR #4 신규 생성 |
| 82 | push (CLAUDE.md 운영 원칙 커밋) | ✅ success | PR #4 병합 이후라 **PR #5** 신규 생성 |

회귀테스트(`scripts/site/test-site.sh`)는 모든 run에서 통과. main에서의 자동 병합 시도는 전환 이후 단 한 번도 발생하지 않음(설계대로 PR 생성까지만 수행).

## 7. Ruleset — Protect main branch 적용 내용

GitHub API로 직접 재확인(`list_branches`): **`main` → `protected: true`**. 대표님이 GitHub 화면에서 직접 branch protection rule을 저장·적용하신 것으로 확인됨.

세부 토글 항목(PR 필수·상태체크 필수·force push 차단·삭제 차단 등)은 GitHub 화면에서 대표님이 직접 설정하신 값이며, 이 문서에는 사전 논의된 권장안만 기록한다:
- Pull Request 필수
- 승인 요구는 저장소 협업자 구조(현재 1인 운영)에 따라 설정 — 무리하게 "1인 이상 승인"을 걸면 본인 PR을 본인이 승인할 수 없어 영구 병목이 될 수 있음을 사전에 공유함.
- Force push 차단
- 삭제 차단

## 8. 최종 GitHub 변경 운영 절차

```
작업 브랜치(claude/**) 생성
  → commit
  → push
  → GitHub Actions 검증 (회귀테스트)
  → Pull Request 자동 생성
  → 대표님 검토
  → 대표님이 직접 Merge
  → main 반영
  → Pages 자동 배포
```

금지:
- main 직접 push (세션·자동화 모두)
- workflow_dispatch로 main 자동 반영
- PR 승인 없는 자동 merge

`auto-publish.yml`은 테스트 실행 → PR 생성까지만 담당하며, main 반영은 대표님의 수동 Merge를 통해서만 이루어진다.
