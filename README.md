# claude-skill-custom

> **Anthropic Claude Code Skill 묶음** — `ai-agents-srp-hub` 독립 저장소

## 개요

Claude Code 표준 규격에 맞추어 사용자 맞춤형 Skill(SKILL.md) 및 Rule(.md) 파일을 분석·자동 생성하는 메타 스킬 세트입니다.

## 포함 스킬

- `.agents/skills/cc-custom-create-skill-rule/SKILL.md`

## 설치 및 연결

```bash
git clone git@github.com:ai-agents-srp-hub/claude-skill-custom.git
```

- 저장소 주소: `https://github.com/ai-agents-srp-hub/claude-skill-custom`

## 검증

PR 및 `main` 브랜치 푸시 시 `.github/workflows/validate-srp.yml` 워크플로우가 매니페스트 JSON 문법 및 스킬 디렉토리/프론트매터 이름 정합성을 자동 검증합니다.

## 라이선스

Apache License 2.0 ([LICENSE](./LICENSE))
