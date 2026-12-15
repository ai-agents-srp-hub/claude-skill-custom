# Claude Code Rule 생성 규칙 (`CLAUDE.md` / `.claude/rules/`)

> 대상: Anthropic Claude Code의 프로젝트·사용자 규칙. 기준일: 2026-11-02.

## 1. 개념

Claude Code의 저장소 지침은 기본적으로 **`CLAUDE.md`**와 **`.claude/rules/*.md`**로 관리한다. `CLAUDE.md`는 프로젝트 개요, 공통 불변 규칙, 중요 문서와 작업 명령을 담는다. 개별 Rule은 언어·모듈·파일 경로에 따라 보다 세밀한 규칙을 분리한다. 이것은 작업별 절차를 담는 Skill과 다르다.

## 2. 파일 구조

```text
repository/
├── CLAUDE.md                 # 프로젝트 공통 지침
├── backend/
│   └── CLAUDE.md             # 백엔드 하위 지침(필요 시)
└── .claude/
    ├── rules/
    │   ├── java.md
    │   ├── security.md
    │   └── react.md
    └── skills/
        └── code-review/
            └── SKILL.md
```

- 프로젝트 루트: `./CLAUDE.md`.
- 프로젝트별 분리 Rule: `./.claude/rules/*.md` (하위 폴더로 구성 가능).
- 사용자 수준: `~/.claude/CLAUDE.md`, `~/.claude/rules/`.
- 모노레포 또는 하위 디렉터리에서 사용되는 `CLAUDE.md`의 로딩 조건은 탐색 경로와 현재 작업 대상에 영향을 받는다.
- 조직 단위 관리 설정이 제공되는 환경은 사용자·프로젝트 설정과 다르게 관리될 수 있다.

## 3. CLAUDE.md 기본 형식

```markdown
# Project Instructions

## Repository
- Backend: Java / Spring Boot
- Frontend: React
- Database: MariaDB or Aurora MySQL depending on the environment
- Confirm actual versions in build files before making changes.

## Architecture
- Controllers orchestrate requests; services own business logic.
- Do not introduce breaking API changes without explicit scope.

## Security
- Do not output real secrets or tokens.
- Authentication/session/MFA changes require regression tests.

## Validation
- Run relevant tests and distinguish executed from suggested checks.

## Completion report
- Report changed files, commands run, observed results, and risks.
```

`CLAUDE.md`의 본문은 Markdown이다. 일반적인 상시 지침에 YAML frontmatter는 필수가 아니다.

## 4. `.claude/rules/`의 두 가지 적용 방식

### 4.1 항상 참고할 주제별 규칙

`.claude/rules/security.md`:

```markdown
# Security Rules

- Never log credentials, OTP secrets, access tokens, or session cookies.
- Validate authorization at server-side entry points.
- Security changes require both positive and negative test cases.
```

경로 제한이 없으면 프로젝트 규칙으로 로딩될 수 있으므로 지나치게 상세한 언어별 규칙을 무조건 전역 규칙으로 만들지 않는다.

### 4.2 경로 조건부 규칙

`.claude/rules/java.md`:

```markdown
---
paths:
  - "backend/**/*.java"
---

# Backend Java Rules

- Use constructor injection in Spring-managed components.
- Keep database transaction boundaries explicit in services.
- When changing authentication logic, test session persistence and denial paths.
```

`paths`는 이 규칙이 적용되는 파일 경로 패턴을 지정하는 Claude Code의 Rule frontmatter다. 예제의 `backend/**/*.java`는 팀 구조에 맞춰 수정한다.

### 4.3 복수 경로 패턴 예제

```markdown
---
paths:
  - "frontend/src/**/*.{js,jsx,ts,tsx}"
  - "frontend/tests/**/*.{js,jsx,ts,tsx}"
---

# Frontend Rules

- Reuse existing HTTP API clients and authentication/session handling.
- Add regression coverage for changed navigation and loading states.
```

Glob 패턴의 세부 문법, brace 지원, 경로 매칭 기준은 설치 버전의 공식 설명과 실제 테스트로 확인한다.

## 5. 공통 규칙과 개별 규칙 분리

| 위치 | 적합한 내용 |
|---|---|
| `CLAUDE.md` | 프로젝트 설명, 보안 불변조건, 공통 빌드 정책 |
| `.claude/rules/java.md` | Java 소스의 계층·예외·테스트 규칙 |
| `.claude/rules/react.md` | React 소스 규칙 |
| `.claude/rules/database.md` | SQL/마이그레이션 정책 |
| `.claude/skills/db-migration/SKILL.md` | 실제 DB 이관 계획·실행·검증 단계별 절차 |

상시 적용 규칙에는 “~해야 한다/해서는 안 된다”를 담고, Skill에는 “언제 어떤 자료를 읽고 어떤 순서로 무엇을 실행한다”를 담는다.

## 6. 모듈별 예시

### Spring Security / MFA

```markdown
---
paths:
  - "backend/src/main/java/**/*Security*.java"
  - "backend/src/main/java/**/*Authentication*.java"
---

# Authentication Rules

- Model partial and final authentication states distinctly.
- Do not treat password verification alone as completed MFA.
- Do not expose TOTP secrets in logs or API responses.
- Cover login, enrollment, failure, retry, logout, and session expiration.
```

파일명만으로 인증 범위를 완전히 포착할 수 없으므로 실제 패키지 구조를 확인하고 패턴 범위를 조절한다.

### Bash / 운영 스크립트

```markdown
---
paths:
  - "scripts/**/*.sh"
---

# Shell Script Rules

- Validate required arguments and environment variables.
- Quote expanded variables and handle paths with whitespace.
- Return nonzero exit codes when required commands fail.
- Make destructive commands explicit and document rollback steps.
- Provide Bash completion only when requested or existing conventions require it.
```

## 7. 참조 지침 가져오기

Claude Code의 `CLAUDE.md`는 `@path/to/file` 형태의 파일 import를 지원한다. 여러 도구가 공유할 진실의 원본이 있을 때 사용할 수 있다.

```markdown
# Project Instructions

@docs/engineering-standards.md
@docs/security-policy.md
```

파일 참조는 **Claude Code가 지원하는 기능**이며 일반 Markdown 명세가 아니다. Codex에서 같은 `@...` 표기가 자동으로 동작한다고 가정하지 않는다. import 대상 파일을 무조건 많이 연결하면 컨텍스트 증가와 충돌을 초래할 수 있다.

## 8. 로딩 우선순위와 경계

- `CLAUDE.md`와 `.claude/rules/`는 적용 위치와 파일 매칭에 따라 읽힌다.
- 중첩 디렉터리의 구체적 지침이 상위 지침을 보완할 수 있다.
- 적용 순서에 전적으로 기대는 충돌 설계를 피한다. 공통 파일에서는 보편 원칙, 개별 Rule에서는 파일 범위의 구체화만 제공한다.
- 사용자의 명시적 업무 요청과 시스템·정책상 상위 지침을 Rule이 무시하게 만들 수 없다.
- Claude Code 자동 메모리와 개발자가 작성한 `CLAUDE.md`는 별개다. 자동 저장된 내용을 팀의 규칙 파일로 착각하지 않는다.

## 9. 효과적인 Rule 작성 기준

1. 실제로 자주 반복되는 판단과 금지 조건을 기록한다.
2. 파일·모듈 범위를 가능한 작고 명확하게 지정한다.
3. 불변조건, 그 이유, 안전한 대안을 적는다.
4. 중복되는 요구는 한 곳에만 둔다.
5. 검사 가능한 문장으로 작성한다.
6. 프레임워크·버전 정보는 실제 빌드 설정을 정본으로 삼는다.
7. 민감정보나 실서버 암호를 파일에 넣지 않는다.
8. 예외를 허용할 조건과 승인 범위를 분명히 한다.

## 10. 테스트와 유지보수

### 정적 점검

```bash
find .claude/rules -type f -name '*.md' -print
find . -name CLAUDE.md -print
git diff --check
```

### 동작 점검

- Java 파일 리뷰에서는 Java 규칙이 적용되는지.
- React 파일 변경에서는 Java 전용 규칙이 과도하게 적용되지 않는지.
- DB 스키마 변경 시 승인·롤백 기준이 적용되는지.
- 주석 또는 문서만 변경하는 요청에 테스트를 무조건 강제하지 않는지.
- 새 규칙 추가 전후 동일 요청에서 더 정확한 결과가 나오는지.

### 관리 주기

프로젝트 리팩터링으로 경로가 바뀌면 `paths` 패턴을 즉시 갱신한다. 분기별 또는 주요 구조 변경 때 규칙을 검토한다. 폐기된 스택 설명과 중복 조건을 삭제한다.

## 11. 흔한 오류

- `AGENTS.md`만 작성하고 Claude Code가 항상 이를 자동으로 읽는다고 단정.
- `.claude/rules/*.md`에 Codex 또는 Antigravity 전용 `trigger:`를 사용.
- 모든 Rule에 `paths` 없이 대량의 상세 규칙을 넣음.
- 범위가 너무 좁아 실제 코드 변경에 규칙이 적용되지 않음.
- `CLAUDE.md`를 Skill의 단계별 실행 절차로 과도하게 채움.
- 규칙 존재만으로 실제 권한이나 운영 배포의 안전이 확보된다고 생각.


## 공통 설계 원칙 및 명세 관리

공통 설계 원칙과 명세 관리 주의사항은 [claude-공통-설계원칙.md](claude-공통-설계원칙.md)를 따른다.

## 공식 참고 문서

- [Claude Code Memory and rules](https://code.claude.com/docs/en/memory)
- [Claude Code Skills](https://code.claude.com/docs/en/skills)
