# Контрольная работа № 3 — автоматический деплой

GitHub Actions + Ansible: после merge в `main` конвейер проверяет код, публикует
образ в GHCR и разворачивает его на `devops-vm` через self-hosted runner.

## Состав

- `app/`, `tests/`, `Dockerfile` — Flask-приложение и тесты (версия 1.0.0).
- `.github/workflows/ci.yml` — задания `lint → test → image → deploy`.
- `deploy` выполняется только на `push` в `main` на runner с метками
  `self-hosted`, `devops-vm`; SHA в `app_tag` передаётся через `-e`.
- `ansible/` — проект из практической работы № 11 (роли `base`, `ssh`, `nginx`, `app`).

## Проверки

- `deploy` не запускается в Pull Request и не входит в обязательные проверки
  `protect-main`;
- `concurrency: deploy-devops-vm` с `cancel-in-progress: false` не допускает
  одновременных деплоев и не прерывает начавшийся;
- токену в `deploy` выдано только `contents: read`.
