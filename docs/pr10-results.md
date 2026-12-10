# Практическая работа №10
Алиев Никита Денисович, ЭФБО-01-24.

## Конвейер
lint → test → image.
В image: Docker build → smoke-test → публикация в GHCR.
Обязательные проверки main: lint, test, image, включая администратора.
В PR выполняются проверки, но Tag/Login/Push пропускаются.

## Инциденты
| Дефект | Последний успешный этап | Первый отказ | Исправление |
|---|---|---|---|
| Нет packages: write | Smoke-test | Push image | Право добавлено только заданию image |
| /health возвращает unhealthy | Pylint | pytest, test_health | Восстановлен status=ok |
| CMD app:app | pytest и Docker build | Smoke-test | Восстановлен app.app:app |

1. GHCR: запуск 48441060691, push отклонён.
   После добавления права запуск 48441360187 сначала получил denied,
   хотя Packages: write подтверждено и пакет связан с репозиторием.
   Повтор задания без изменения кода прошёл. Точная причина временного отказа не установлена.

2. PR №1: запуск 48443076631 — 1 failed, 1 passed, код 1.
   Ожидалось {"status":"ok"}, получено {"status":"unhealthy"}.
   image пропущен, merge заблокирован.
   После исправления запуск 48443361791 успешен.
   Tag/Login/Push в PR пропущены; пакет не изменился.
   После merge запуск 48443770428 опубликовал новый SHA.

3. PR №2: запуск 48444087977 — lint и test успешны,
   сборка успешна, smoke-test упал.
   Gunicorn: Application object must be callable; App failed to load.
   /health did not respond after 15 attempts, код 1.
   После исправления запуск 48444516609 успешен.
   После merge запуск 48444807870 успешен, включая публикацию.

## Итоговый образ
Пакет публичный и связан с NikiVence/devops-ci-app.
Имя: ghcr.io/nikivence/devops-ci-app.
SHA: 000d08e01843737fb559aae9962e44a34b1cd2ea
Digest: sha256:3cd0c510c289b4aef268f4afc9438dae60d0ed8469b528fe882b8a70325d0d30
Теги SHA и latest указывают на одну версию.

## Проверка на VM
Образ скачан и запущен по latest и полному SHA.
Оба запуска: {"status":"ok"}, uid=999(app), не root.
При старте первый запрос получил сброс соединения;
повтор после готовности Gunicorn успешен.
В журнале также отмечена ошибка control server /home/app,
не препятствовавшая HTTP-проверке.
Тестовые контейнеры ci-app и ci-app-sha удалены.
Образы сохранены для ПР №11.

SHA воспроизводимее latest: latest меняется после публикации нового main.
Для деплоя нужно сохранить имя образа, полный SHA и digest.
