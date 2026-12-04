# agent-orchestrator: JaCoCo 도입 + 커버리지 100% (긴급)

## Context

agent-orchestrator는 Java라서 claude-code-agile-hooks의 `pre_push_coverage_check`가 `coverageCommand`를 요구한다. 그런데 빌드에 커버리지 도구가 없어 Claude 세션에서 어떤 브랜치도 push할 수 없다(로컬 main 6커밋 · `backlog/2026-10-31` 대기). 유저(2026-10-31): 긴급, JaCoCo + 100%, draft 검토 없이 바로 승격 · 진행.

게이트가 보는 것: `coverageCommand` 종료 코드 0, 이번 실행이 `build/reports/jacoco/` 아래 리포트를 씀. 100%는 JaCoCo 검증 규칙으로 건다(hooks README 'Java (JaCoCo, Gradle)': LINE · BRANCH `COVEREDRATIO` `minimum = 1.0`, `./gradlew test jacocoTestReport jacocoTestCoverageVerification`).

코드: 동작 5개(Main · BacklogClient · SessionRegistry · AgentSpawner · WorktreeManager), 스텁 4개(TaskCardSource · BacklogCardSource · AgentRunner · ModelPolicy, `pending: DRAFT-n`, pending 태그 테스트 17개는 `tasks.test`에서 제외). Gradle 9.4.1 · Java 25.

유저 결정: 메서드가 전부 pending 스텁인 클래스 파일만 측정에서 뺀다. 스텁 파일 안의 실제 코드(중첩 레코드의 검증 등)는 테스트로 덮는다.

## 카드 (agent-orchestrator, draft → 즉시 승격, 브랜치 `task/AO-32`를 로컬 main 위에)

- AC1 `build.gradle.kts`: `jacoco` 플러그인, `toolVersion`은 Java 25를 지원하는 버전으로 명시, `jacocoTestReport`(XML + HTML, `test` 뒤), `jacocoTestCoverageVerification` LINE · BRANCH `COVEREDRATIO` 1.0, `check`가 검증에 의존.
- AC2 제외 목록: 클래스 파일 단위(`**/TaskCardSource.class` 같은 바깥 클래스 · 메서드가 전부 스텁인 것만), 항목마다 구현 draft ID 주석. 비즈니스 규칙 B1: 스텁을 구현하는 카드는 그 제외 항목을 지운다.
- AC3 테스트: 측정 대상 전부 LINE · BRANCH 100%. 테스트 이름 · 주석에 `AO-32#3` 표식, 테스트 파일 구조 규약(요약 → AC/DoD → Coverage).
- AC4 `.claude-code-agile-hooks.json`에 `coverageCommand: "./gradlew test jacocoTestReport jacocoTestCoverageVerification"` — config_guard 대상이라 **유저가 넣는다**.
- DoD: `./gradlew test jacocoTestReport jacocoTestCoverageVerification` 통과 로그와 커버리지 수치를 final summary에, push 게이트 통과.

## 진행 순서

1. draft 작성(SOAP + AC + 규칙 + DoD) → 커밋 → 즉시 승격 → 작업 순서 재계산 커밋.
2. **유저**: `Plan-Approved: AO-32` 서명 커밋, `coverageCommand` 추가.
3. `task/AO-32` 생성 · In Progress → 서브에이전트가 AC1 → 측정 → AC2 → AC3 순으로 테스트 먼저 · 파일별 커밋(커밋 메시지 형식 `[type][subsystem] …`, 50자).
4. 메인 세션이 리포트 재확인 → AC/DoD 체크 → Done → `task/AO-32` push(게이트 통과 확인) → PR(`backlog/2026-10-31` 내용 포함, merge commit).

## 검증

- `./gradlew test jacocoTestReport jacocoTestCoverageVerification` exit 0, `build/reports/jacoco/test/jacocoTestReport.xml`의 LINE · BRANCH missed 0.
- 제외 목록이 스텁 바깥 클래스만 가리키는지(각 파일의 `pending:` 예외와 대조).
- `git push`가 `pre_push_coverage_check`를 통과하고 `coverage-log.jsonl`에 passed 기록.
