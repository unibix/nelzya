# IG Reels autopost через GitHub Actions (unibix/nelzya)

Адаптация метода из `sambroso1993-bit/ig-autopost` под репозиторий `unibix/nelzya`.
Автопубликация Reels в Instagram с чистого IP GitHub (обходит гео-блок Meta по РФ-IP).
Токен хранится в GitHub Secrets (зашифрован, не в коде). Видео лежат в `reels/`, расписание — в `due.json`.

## Как работает

GitHub по расписанию (cron) запускает `publish.py`: для каждого ролика, у которого наступил слот и он не `done`,
заливает mp4 на litterbox → создаёт REELS-контейнер в Graph API → публикует → ставит `done` и коммитит обратно.
Ограничение: не более 3 публикаций за один запуск (меняется переменной `MAX_PER_RUN`).

Публичные URL видео/обложки — через jsDelivr CDN (`MEDIA_BASE_URL`, по умолчанию `https://cdn.jsdelivr.net/gh/unibix/nelzya@main`).

## Настройка (шаги 3–5, ~10 минут)

**0. Репозиторий уже есть** — `https://github.com/unibix/nelzya` (public, main). Пакет уже запушен.

**1. Убедись, что аккаунт Instagram Professional и привязан к Facebook Page.**
   - Instagram: Настройки → Тип аккаунта → Professional (Business/Creator).
   - Meta Business Suite → Настройки → Instagram → подключить аккаунт `unibix.ru`.

**2. Создай приложение в Meta for Developers** (developers.facebook.com → My Apps → Create App → Business/Instagram),
   добавь продукт **Instagram API**, получи `app_id` и `app_secret`.

**3. Получи ig_user_id и долгоиграющий токен** (делается в браузере, токен не сюда):
   - Graph API Explorer: `GET /me/accounts` → выбрать Page unibix.ru →
     `GET /{page-id}?fields=instagram_business_account` → `ig_user_id` (цифровой, вида 178414…).
   - Обмен на long-lived: `GET /oauth/access_token?grant_type=fb_exchange_token&client_id={app-id}&client_secret={app-secret}&fb_exchange_token={short-token}`.
   - Нужные права: `instagram_content_publish` (публикация), желательно `pages_manage_posts`, `business_management`.

**4. Добавь 2 секрета** в репозитории: Settings → Secrets and variables → **Actions** → New repository secret:
   - `IG_ACCESS_TOKEN` — значение `access_token` (долгоиграющий)
   - `IG_USER_ID` — значение `ig_user_id`

   Токен вставляй прямо в поле секрета на GitHub. Никому не пересылай, в код не клади.

**5. Запусти проверку:** вкладка **Actions** → включи workflows (кнопка «I understand… enable») →
   выбери «IG Reels autopost» → **Run workflow** (можно с `max_per_run=1` для первого раза).
   В логе job'а увидишь `ПУБЛИКУЮ … OK media_id …`. Дальше работает сам по расписанию.

## Расписание

`.github/workflows/publish.yml`, cron в UTC: `5 7,10,13,16,19 * * *` = МСК 10:05 / 13:05 / 16:05 / 19:05 / 22:05.
Бэклог (просроченные `when`) публикуется по 3 шт. за запуск, пока не разгребётся.
Первый слот `reel1_unibix` стоит в прошлом (2026-12-31 03:10 МСК) — заберётся ближайшим запуском.

## Добавить новые ролики

Положи mp4 + jpg-обложку в `reels/` (имена латиницей), добавь элемент в `due.json`:
`id`, `when` (МСК, `YYYY-MM-DD HH:MM`), `mp4`, `cover`, `caption`. `done` не ставь.
Затем `git add . && git commit -m "new reel" && git push`. GitHub подхватит.

## Если «API access blocked»

Значит Meta ограничила само приложение (не IP). Проверь: токен валиден (не отозван),
приложение/IG-аккаунт в порядке в Meta for Developers. IP GitHub-раннеров чистый — гео-блок РФ он снимает.

## Откуда метод

Оригинал: `sambroso1993-bit/ig-autopost` (README + publish.py + due.json + reels/).
Здесь: переименованы ролики в латиницу, `MEDIA_BASE_URL` указывает на `unibix/nelzya@main`,
первый слот — тестовый под аккаунт `unibix.ru`.