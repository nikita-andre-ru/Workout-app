# Моя тренировка

PWA для домашних тренировок: таймер, счётчик повторений, база упражнений с YouTube-видео и напоминания.

Собирается в Android APK автоматически через GitHub Actions — ровно по той же схеме, что и `finance-app`.

## Структура

```
.
├── index.html                 # Приложение (PWA)
├── sw.js                      # Service worker (офлайн-кэш)
├── manifest.json              # PWA манифест
├── icon-192.png / icon-512.png
├── capacitor.config.json      # Настройки Capacitor (appId, appName)
├── package.json               # Зависимости Capacitor
└── .github/workflows/build-apk.yml   # Автосборка APK
```

Папки `www/`, `android/`, `node_modules/` создаются в CI и в репо не хранятся (см. `.gitignore`).

## Как выкатывается

1. Пушишь в ветку `main` → срабатывает workflow `Build Android APK`.
2. GitHub Actions по шагам:
   - ставит Node 22 и JDK 21, выполняет `npm ci`;
   - копирует `index.html`, `sw.js`, `manifest.json` и иконки в `www/`;
   - через Capacitor добавляет Android-платформу (`cap add android`) и синхронизирует (`cap sync`);
   - собирает релизный APK (`gradlew assembleRelease`);
   - подписывает ключом из GitHub Secrets;
   - публикует `workout-app.apk` как workflow-артефакт (хранится 30 дней);
   - создаёт релиз с тегом `build-ГГГГММДД-ЧЧММ` и помечает как `latest`.

Можно также запустить вручную во вкладке **Actions** → **Build Android APK** → **Run workflow**.

## Секреты GitHub (Settings → Secrets and variables → Actions)

Те же, что в `finance-app` — можешь переиспользовать keystore:

| Secret | Описание |
|---|---|
| `KEYSTORE_BASE64` | Содержимое `.keystore` в base64: `base64 -w0 release.keystore` |
| `KEYSTORE_PASSWORD` | Пароль к хранилищу |
| `KEY_ALIAS` | Alias ключа |
| `KEY_PASSWORD` | Пароль к ключу |

Если секретов нет, APK соберётся неподписанным (годится для теста через `adb install`, но обновление по OTA работать не будет).

## Где брать APK

На странице **Releases** репозитория — последний релиз помечен как `latest`. Также APK лежит 30 дней как артефакт у соответствующего workflow run во вкладке **Actions**.

## Версия

Версия приложения в `index.html` хранится в теге `<meta name="app-version" content="1.0.0">`, а тег релиза вида `build-ГГГГММДД-ЧЧММ` формируется из даты сборки — как в finance-app они живут отдельно.

Если хочешь связать их (чтобы тег релиза брал версию из приложения) — скажу, как подкрутить workflow: там нужно вычитать `app-version` из `index.html` и подставить в `tag_name`.

## Локальная разработка

Приложение — это просто `index.html`. Для проверки:

```bash
# любой статический сервер
python3 -m http.server 8080
# или
npx serve .
```

Открой `http://localhost:8080` в Chrome, DevTools → Application → Service Workers → Update on reload.

## Данные

Все данные (таймеры, напоминания, кастомные упражнения, история) хранятся в `localStorage` браузера/приложения. Новая сборка APK их не затрагивает. Бэкенда нет — всё локально.
