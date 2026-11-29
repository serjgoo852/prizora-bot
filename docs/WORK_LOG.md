# PRIZORA — Work Log

## 2026-11-30 — checkpoint 0073: возобновление PRIZORA и проверка Dada Cloud

### User decision
- Ivan Windows / Ivan AI temporarily paused. Pause recorded in its `docs/PROJECT_NOTEBOOK.md` and `docs/WORK_LOG.md` at checkpoint 0072 (commits `d01613f6` and `ad72d854`).
- PRIZORA is the active project.
- Product direction: remove Pro/Premium and tariff/upgrade gating from user interface and core experience; core contest creation/participation is free. Keep optional paid advertising placement only. Preserve historical finance/admin data pending audit.
- User explicitly wants durable journals to prevent repeated work.

### Read-only state inspection
- GitHub repo `serjgoo852/prizora-bot`, default branch `main`, HEAD `486682c008e9afe7177ab5cee360e2562ec0acdd`.
- Dada Cloud project resolved as `serjgoo852-gmail-com` (not a project named `prizora`), environment `prod`, namespace `serjgoo852-gmail-com-prod`.
- Dada lists three apps, all phase `Ready`:
  - `prizora-bot` — `https://prizora-bot-56941e.apps.dada-tuda.ru`, image digest `d1b2ec3c075d1b1bbbdb11bbaf722f0efc4744e720b10e282aaed4106557e335`.
  - `prizora-mini` — `https://prizora-mini-960242.apps.dada-tuda.ru`, image digest `da8835d8c3d4b9015b464e428277d414d653a295c707ebb054ff3be032a66dee`.
  - `prizora-cabinet-demo` — `https://prizora-cabinet-demo-4b3ed8.apps.dada-tuda.ru`.
- Bot Dada app has managed env keys BOT_TOKEN, PRIZORA_ADMIN_TELEGRAM_ID, PRIZORA_SITE_ORIGIN, PRIZORA_WEB_API_ENABLED, PRIZORA_WEB_API_PORT; cluster-observed keys include BOT_TOKEN and PRIZORA_ADMIN_TELEGRAM_ID. Secret values not inspected.
- Dada aggregated logs for `prizora-bot`, last 24h, returned 0 entries. This result is inconclusive; it does not establish a healthy Telegram poller or a failure.
- Dada app phase Ready is not the same as a successful end-to-end user test. No production build was triggered in this checkpoint.

### Telegram banner above wheel
- Open PR #34: https://github.com/serjgoo852/prizora-bot/pull/34
- Branch `feature/telegram-static-banner-above-wheel-2026-11-28`, head `bf00f843f38d33a49d0217ba67e381191bfb6731`.
- PR adds `assets/prizora-presentation-banner.jpg`; `main.py` opens it and sends via `message.reply_photo` immediately before existing animation; existing caption and inline buttons remain on the animation. Tests assert photo and animation both sent.
- PR #34 remains OPEN, mergeable, and NOT deployed. Do not say banner is live.
- Branch CI: run `46114075507` (PRIZORA Ads safety checks) SUCCESS; jobs `secret-scan` and `compile-and-smoke-test` both SUCCESS. Run `46114075467` (shared SQLite web API checks) SUCCESS.
- Earlier runs at `be1b2b677798eaeddf2b46a2c9271ed16159dba4` failed; subsequent commits added explicit banner send failure and tests, then latest runs passed.
- Next: inspect actual JPG bytes visually and inspect PR diff, then decide safe merge/deploy. No deployment until the artifact is checked.

### Authentication and website branches
- PR #29 Telegram-confirmed browser login backend merged to main; PR #31 shared API startup/shutdown fix merged; PR #33 account-block enforcement merged.
- PR #30 browser login UI and PR #32 cabinet API integration were merged/closed against `miniapp-prototype`, not `main`; verify whether these changes are included in deployed Mini before assuming site login is functional.
- The current deployed Mini's Dada record shows no app env vars. Bot has site origin and web API keys in managed configuration.
- Google/external OAuth was not verified. Audit `web_api.py`, Mini frontend branches and provider configuration before promising Google sign-in.
- No end-to-end sign-in test was run in this checkpoint.

### Build / deployment conclusion
- Dada Cloud API is responding and currently reports all PRIZORA apps Ready. This is a positive platform status, but we have not yet confirmed a fresh Dada build from the latest GitHub commit. No triggerBuild was called because the linked production branch is not yet confirmed to contain PR #34 and the banner PR is still open.
- Most recent GitHub workflow activity on 2026-11-28: Pages deployment run `46122535716` SUCCESS on `prizora-preview-pages` at `7529b30c`. This is a preview Pages workflow, not proof of Dada production build.
- The default main tree currently has no `docs/PROJECT_NOTEBOOK.md` or `docs/WORK_LOG.md`; these files are being created in this checkpoint.

### Next work order
1. Inspect PR #34 JPG asset (dimensions, content, visual integrity), PR diff, and branch checks.
2. Inspect Dada app metadata/source linkage/build history and determine a safe way to build the banner branch without overwriting production main. If Dada cannot build a branch preview safely, do not point production at an unmerged branch.
3. Audit pricing/tariff references in `main.py`, `admin.py`, `ads.py`, `web_api.py`, `cabinet-demo/index.html`, and active Mini branches. Produce a complete inventory before removing gates.
4. Define free core feature policy and paid ads-only policy; preserve admin accounting/history.
5. Inspect current auth implementation and branch ancestry; integrate Telegram login to deployed Mini, then decide Google/external provider after confirming required secrets/redirect setup.
6. Only after a stable product change, build the new Mini interface package and deploy.
7. Test Telegram bot live: /start, language selection, banner above wheel, main menu, create contest, publish/share, participant registration, draw/winner, user cabinet.
8. Test website on desktop/mobile and auth flows; record evidence and update both journals.

### Explicit exclusions
- No edits to production code in this checkpoint.
- No Dada build trigger or deployment.
- No tariff removal code change yet.
- No secrets read or exposed.


## 2026-11-30 — checkpoint 0074: баннер Telegram объединён, сборка Dada выполняется
- PR #34 успешно объединён в `main` методом squash: commit `174954ad927b571cc06850d6aada8f4f0fec301d`.
- Изображение `assets/prizora-presentation-banner.jpg` открыто и визуально проверено; в коде отправляется отдельным фото перед существующей анимацией колеса.
- Последние CI workflow на PR head: `46114075507` и `46114075467` — оба SUCCESS.
- Запущена ручная сборка Dada Cloud для `prizora-bot`, ветка `main`, целевой HEAD `174954ad927b571cc06850d6aada8f4f0fec301d`. Build ID: `5a81d416-33a6-4132-9105-14fbc9fd970e`.
- Последний опрос Dada показывает `building`. Успешная сборка и раскатка пока НЕ подтверждены. Приложение пока показывает прежний image digest `39679c06ef6c2d4626f9ce278f4c72fbe1712caecd8989f2c5917129fdc97af4` и фазу `Ready`.
- В логах до сборки видны HTTP 200 от Telegram Bot API и кэширование презентационного GIF на RU/EN/DE. Это подтверждает работу прежнего процесса, но не установку нового баннера.
- Следующий шаг: продолжить проверку build ID `5a81d416-33a6-4132-9105-14fbc9fd970e`; после SUCCESS сверить новый image digest и Ready, затем проверить `/start`/презентацию в Telegram. При ошибке или зависании изучить результат сборки до любой повторной попытки. Не запускать дубликат сборки.


## 2026-11-30 — checkpoint 0075: пользователь подтвердил баннер в Telegram
- Получен скриншот реального чата `@Prizora_GlobalBot` после `/start`.
- На скриншоте новый презентационный баннер отправлен отдельным фото над GIF с вращающимся барабаном; порядок соответствует реализации PR #34. Фактическая доставка баннера пользователю подтверждена.
- Сборка Dada для commit `174954ad927b571cc06850d6aada8f4f0fec301d` ранее имела статус SUCCESS; новый pod запускался, Telegram Bot API отвечал HTTP 200. Скриншот дополняет логи подтверждением пользовательского результата.
- Текст подписи всё ещё содержит «премиальная платформа». Это расходится с новым решением: основная функциональность PRIZORA должна быть бесплатной. Исправить вместе с аудитом локализаций и тарифных ограничений, не точечной заменой без проверки всех языков.
- На скриншоте мелкие детали баннера выглядят смягчёнными из-за размера/сжатия Telegram; оценку исходного качества изображения по этому скриншоту не фиксируем.
- Осталось отдельно сверить расхождение digest Dada build result и image digest, показанного в app status; не запускать повторную сборку без причины.
