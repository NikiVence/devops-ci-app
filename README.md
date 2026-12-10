# devops-ci-app

Алиев Никита Денисович, ЭФБО-01-24.
Практическая работа №10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

Публикация образа выполняется только из main.
В Pull Request выполняются проверки без публикации.

- Health endpoint: /health.
- Образ: ghcr.io/nikivence/devops-ci-app.
- Workflow: .github/workflows/ci.yml.
