# Restful Booker QA

Автотесты [спецификации](restful-booker-test-cases.md) проверяют Restful Booker Platform через её внешние интерфейсы.

| Набор | Тесты | Инструменты |
| --- | --- | --- |
| API | 50 ID в `tests/python/api` | pytest, httpx |
| Интеграция | 15 ID в `tests/python/integration` | pytest, httpx, pytest-playwright |
| E2E | 7 ID в `tests/python/e2e` | pytest, httpx, pytest-playwright |
| UI | 28 ID в `tests/ui` | JavaScript, @playwright/test |

В именах Python-функций дефисы ID заменены подчёркиваниями, например `test_API_BK_01`. Имена вариантов видны в параметрах pytest и в названиях тестов Playwright.

## Установка

Требуются Python 3.11+, Node.js 22+ и npm. Команды ниже используют Bash. В Windows PowerShell задавайте переменные через `$env:TEST_PROFILE = 'public-smoke'` и запускайте Python из `.venv\Scripts\python.exe`.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-test.txt
python -m playwright install chromium
npm ci
npx playwright install chromium
```

В Linux CI для обоих установщиков Chromium добавлен `--with-deps`.

## Публичный smoke

Профиль по умолчанию использует публичный стенд и UTC. Он проверяет каталог, карточку номера, сводку, занятость, анонимный запрет чтения, форму входа и гостевую отмену до отправки.

```bash
export TEST_PROFILE=public-smoke TEST_TIMEZONE=UTC
python -m pytest tests/python --junitxml=artifacts/python-smoke.xml
UI_JUNIT=artifacts/ui-smoke.xml npm test
python scripts/junit_summary.py --fail-on-blocked artifacts/python-smoke.xml artifacts/ui-smoke.xml
```

Публичную проверку `Q` для отсутствующего номера можно повторить отдельно.

```bash
python -m pytest --q-only -k API_RM_03 --junitxml=artifacts/python-public-q.xml
```

Для одного явного сценария с записью передайте учебные `ADMIN_USERNAME` и `ADMIN_PASSWORD` через окружение. Допустимые ID — `E2E-01`, `INT-02`, `INT-05`. Выбирайте ровно один ID.

```bash
TEST_PROFILE=public-booking python -m pytest -k E2E_01 --junitxml=artifacts/python-public-booking.xml
```

## Изолированная регрессия

Для собственной копии нужны JDK 26, Maven 3.9+, Docker с Compose и Git. Скрипт собирает закреплённую версию upstream, указанную в спецификации, и запускает сервисы с синтетическими данными. На хосте публикуется только порт UI, через который также доступны API.

```bash
bash scripts/start-stand.sh
export TEST_PROFILE=isolated-regression BASE_URL=http://127.0.0.1:38083 TEST_TIMEZONE=UTC
export ADMIN_USERNAME=admin ADMIN_PASSWORD=password
python -m pytest tests/python --junitxml=artifacts/python-regression.xml
UI_JUNIT=artifacts/ui-regression.xml UI_HTML=artifacts/ui-regression-html npm test
```

Можно использовать уже запущенную отдельную копию, задав её `BASE_URL` и учебные данные. `RBP_SOURCE` переопределяет путь к исходникам, а `RBP_PORT` — порт при запуске через Compose. Python-фабрика создаёт отдельные номера для API и сценариев вне гостевого поиска. Для гостевого поиска выбирается свободный номер из первых трёх карточек витрины.

Для исследовательских проверок `Q` используйте отдельные запуски. `INT-14` требует управляемый сервис Message и две команды. Для стенда из этого репозитория настройки следующие.

```bash
export MESSAGE_STOP_COMMAND='docker compose -p rbp-qa -f stand.compose.yml stop rbp-message'
export MESSAGE_START_COMMAND='docker compose -p rbp-qa -f stand.compose.yml start rbp-message'
PY_BROWSER_DIR=artifacts/python-q-browser python -m pytest --q-only --junitxml=artifacts/python-q.xml
TEST_Q=1 UI_JUNIT=artifacts/ui-q.xml UI_HTML=artifacts/ui-q-html UI_OUTPUT_DIR=artifacts/ui-q-browser npm test
docker compose -p rbp-qa -f stand.compose.yml down
```

`Q` проверяет точное согласованное ожидание, когда оно задано спецификацией. Расхождения остаются падениями. Для открытых правил JUnit сохраняет наблюдение и статус `BLOCKED Q`. Текущие ожидания основной регрессии и `Q` можно сравнить по отдельным XML.

## CI и артефакты

GitHub Actions запускает `python-tests` и `javascript-ui` при push в `main` или `master` и на pull request. Оба задания используют профиль `public-smoke` без секретов. Для ручного прогона откройте **Actions → Restful Booker QA → Run workflow** и выберите профиль.

- `public-smoke` — проверка публичного стенда без записи. Для зелёного прогона должны пройти обе задачи.
- `isolated-regression` — полная проверка в отдельной копии на раннере. `q_only` запускает исследовательские кейсы отдельно. В [отчёте](QA-RESULTS.md) перечислены воспроизведённые дефекты, из-за которых эти прогоны могут завершиться с ошибкой.
- `public-booking` — один сценарий с записью. Добавьте опубликованные владельцем учебные `ADMIN_USERNAME` и `ADMIN_PASSWORD` в **Settings → Secrets and variables → Actions → Repository secrets**.

- Python сохраняет JUnit XML и маскированные скриншоты ошибок.
- Playwright Test сохраняет JUnit XML, HTML-отчёт и скриншоты ошибок. Публичный read-only smoke дополнительно сохраняет трассировку при падении. Для сценариев с авторизацией и отправкой контактов используются маскированные скриншоты.
- `scripts/junit_summary.py` показывает `passed`, `failed`, `blocked` и `skipped`. Опция `--fail-on-blocked` делает блокировки ошибкой запуска. Исключённые профилем тесты видны в выводе сбора тестов и выборе тегов.
- Результаты запуска и ручной чек-лист находятся в [отчёте](QA-RESULTS.md).
