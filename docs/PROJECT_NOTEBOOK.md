# PRIZORA — Project Notebook

## Purpose
PRIZORA is a Telegram-first giveaway and contest service with a connected website/mini interface. This notebook is the durable project memory: architecture decisions, verified states, risks, and checkpoints. Read it before making changes.

## Product direction (2026-11-30)
- Pause Ivan Windows / Ivan AI temporarily; PRIZORA is the active priority.
- Make the core service free for all users: create contests, participate, use available contest formats, manage own contests, and receive automatic bot-drawn results.
- Remove Pro/Premium tiers, paid feature gates, upgrade prompts, tariff cards and balance/payment requirements from ordinary user-facing flows.
- Keep one optional paid product: advertising placement on the website. Do not remove admin financial records or historical payment data until dependencies and migration implications are audited.
- Authentication is a required product capability. Preserve Telegram-confirmed sign-in and the shared account/cabinet API. Google or another external identity provider is not yet verified as implemented; do not claim it works. Evaluate and add only after mapping the existing auth model.
- Keep admin functions and internal finance controls separate from ordinary user interface.

## Repositories and deployment
- GitHub repository: https://github.com/serjgoo852/prizora-bot
- Default branch: `main`
- Latest observed main SHA at checkpoint 0073: `486682c008e9afe7177ab5cee360e2562ec0acdd` (2026-11-27T22:43:06Z).
- Dada Cloud project: `serjgoo852-gmail-com`, environment `prod`, Kubernetes.
- Apps observed Ready:
  - Telegram bot `prizora-bot`: https://prizora-bot-56941e.apps.dada-tuda.ru
  - Mini site `prizora-mini`: https://prizora-mini-960242.apps.dada-tuda.ru
  - Cabinet demo `prizora-cabinet-demo`: https://prizora-cabinet-demo-4b3ed8.apps.dada-tuda.ru
- Dada app images observed at checkpoint: bot `sha256:d1b2ec3c075d1b1bbbdb11bbaf722f0efc4744e720b10e282aaed4106557e335`; mini `sha256:da8835d8c3d4b9015b464e428277d414d653a295c707ebb054ff3be032a66dee`.
- Dada reported bot phase Ready and mini phase Ready. This confirms platform-reported deployment phase only, not successful Telegram user flows. Dada aggregated bot logs query for 24h returned 0 entries; this is not proof the bot is idle or broken.

## Banner above Telegram presentation wheel
- Open PR #34: https://github.com/serjgoo852/prizora-bot/pull/34
- Branch: `feature/telegram-static-banner-above-wheel-2026-11-28`
- Head: `bf00f843f38d33a49d0217ba67e381191bfb6731`; 4 commits.
- It adds `assets/prizora-presentation-banner.jpg` and sends it as a photo immediately before the existing animated wheel in `send_prizora_presentation`; existing localized caption and website/language buttons remain attached to the animation.
- Tests updated in `tests/test_telegram_smoke.py`.
- PR status: open, mergeable, not merged, not deployed to Dada. Both PR workflow runs on the branch succeeded: Ads safety run `46114075507` (secret-scan and compile-and-smoke-test success); shared SQLite API run `46114075467` success. Earlier run at commit `be1b2b6` failed, later fixed by commits on the branch.
- Do not assume banner is live. Before merging/deploying, inspect the actual JPG asset and check PR diff; then use controlled deployment and verify in Telegram.

## Authentication and cabinet work
- PR #29 Telegram-confirmed browser login backend was merged to main (commit chain through `5b194dc9`).
- PR #30 browser login UI and PR #32 cabinet API integration were closed/merged into `miniapp-prototype`, not main. Do not assume they are part of deployed `prizora-mini`.
- PR #33 account block enforcement was merged to main. PR #31 web API startup/graceful shutdown fix was merged to main.
- Main includes shared web API startup and Telegram login backend work, but actual end-to-end website sign-in is not yet verified.
- Current deployed mini app has no observed env vars; bot app has BOT_TOKEN, PRIZORA_ADMIN_TELEGRAM_ID and PRIZORA_SITE_ORIGIN / PRIZORA_WEB_API_* keys managed, with BOT_TOKEN and admin id present in cluster. Never reveal secret values.
- Need audit whether website auth has Google/OAuth at all. The requested requirement is Telegram plus Google or another suitable provider; decide a safe implementation only after inspecting code and provider setup.

## Existing project layout at last inspection
Root main tree is compact: `main.py`, `admin.py`, `ads.py`, `security.py`, `web_api.py`, `tests/`, `.github/workflows/`, `cabinet-demo/`.
No existing project notebook or work log was present in the default-branch tree at checkpoint 0073; these files are being introduced now.

## Known product / technical history
- Bot formats include Wheel, Lottery, Lucky..., Random..., Quiz, Chest, Random number, Random choice.
- Earlier test flow created a wheel contest with prize 500, max participants 5, 2 winners, no subscription requirement; logo/banner and scheduled date steps were separate.
- Admin functions include users, ID/username search, balances/finances, blocks, contests, prizes/results, security, support, payments, stats.
- User-facing balances, payments, statistics, support and contest management should be in the user cabinet, not crowded onto landing screen.
- Telegram UI localization RU/EN/DE has had fixes, but full localization still needs an end-to-end audit.
- Website prototype and Telegram bot are separate deployment apps. Avoid assuming a website branch is deployed to the bot or vice versa.

## Safety / change discipline
- Do not force-push or overwrite existing branches.
- Do not merge unrelated drafts or old PRs just to clear the queue.
- Before a change: read this notebook and WORK_LOG, inspect current main and the target PR/branch.
- Make minimal changes with tests. Wait for CI. Deploy only the intended branch/commit and verify runtime behavior.
- Do not delete balances, payment history, user records, or contest data while removing tariff UI.
- Never expose BOT_TOKEN or any secret.
- Do not touch the user's hardware or install anything there.

## Checkpoints
- 0073 — 2026-11-30: resumed PRIZORA; see WORK_LOG for Dada readiness, PR #34 banner status and next actions.


## Checkpoint 0074 — Telegram banner merged; Dada build in progress (2026-11-30)
- PR #34 merged into `main` by squash commit `174954ad927b571cc06850d6aada8f4f0fec301d`.
- Banner asset `assets/prizora-presentation-banner.jpg` visually inspected and opened successfully; it shows PRIZORA presentation artwork. The Telegram send code posts it immediately before the existing animated wheel.
- PR head CI runs `46114075507` and `46114075467` both completed successfully.
- Dada bot manual build queued: build ID `5a81d416-33a6-4132-9105-14fbc9fd970e`, branch `main`, source `git`, target head `174954ad927b571cc06850d6aada8f4f0fec301d`.
- Latest `getBuild` poll still reports `building`; no successful build or rollout is confirmed yet. Dada app remains reported `Ready` on the previous image digest `39679c06ef6c2d4626f9ce278f4c72fbe1712caecd8989f2c5917129fdc97af4`.
- Runtime logs immediately before the build show Telegram Bot API requests returning HTTP 200 and presentation GIFs cached in RU/EN/DE. This verifies the pre-existing bot runtime was communicating, not that the new banner is deployed.
- Next action: continue polling build `5a81d416-33a6-4132-9105-14fbc9fd970e`; after success verify new image digest/Ready phase and ask user to check `/start` or presentation in Telegram. If failed or stuck, inspect Dada build outcome before retrying; do not trigger duplicate builds.


## Checkpoint 0075 — Telegram-проверка баннера пользователем (2026-11-30)
- Пользователь прислал скриншот реального чата `@Prizora_GlobalBot` после `/start`.
- Скриншот подтверждает, что презентационный JPG отправляется отдельным сообщением выше существующего GIF с барабаном; оба медиа отображаются в правильном порядке. Следовательно, новая версия баннера фактически дошла до Telegram-пользователя.
- Визуально баннер виден, но на скриншоте сжатие Telegram уменьшает читаемость мелких деталей; отдельный вывод о качестве исходного файла по скриншоту не делаем.
- В подписи всё ещё написано «PRIZORA — премиальная платформа конкурсов и розыгрышей». Это устаревшее позиционирование и должно быть исправлено в рамках согласованного перехода на полностью бесплатную основную платформу. Не менять текст отдельно без проверки локализаций/точки отправки.
- Dada build ранее завершился SUCCESS, новый pod стартовал, Telegram Bot API отвечал HTTP 200; пользовательский скриншот теперь подтверждает фактическую отправку баннера. При этом ранее замеченное несовпадение digest сборки и digest, показанного приложением, остаётся отдельным техническим вопросом для сверки.
