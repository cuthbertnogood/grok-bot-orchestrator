# Grok Bot Orchestrator

Ready-made package for a master orchestrator on [x.ai/bot](https://x.ai/bot).

Grok Bot does **not** let you pick a context window or run a manual compact. Every agent turn re-reads chat history and burns weekly usage. This repo trains the orchestrator to keep context small: narrow role, files on the VM as source of truth, one channel per task, specialists for heavy work.

## What's inside

| File | Where it goes |
| --- | --- |
| [`bot/DESCRIPTION.md`](bot/DESCRIPTION.md) | Edit Profile → Description |
| [`bot/FIRST-MESSAGE.md`](bot/FIRST-MESSAGE.md) | First message after creating the bot |
| [`workspace/`](workspace/) | Copy onto the bot's cloud computer |

## Quick start

1. Create a bot at https://x.ai/bot (e.g. name `Orchestrator`).
2. Paste `bot/DESCRIPTION.md` into Description in full.
3. Send `bot/FIRST-MESSAGE.md` as the first message.
4. Ask it to lay out `workspace/` on its machine and confirm paths.
5. Talk only to the orchestrator. It creates specialists only after your OK.

## Why this saves weekly usage

- Description = durable rules. Chat = current task only.
- Long work lives in a separate channel and gets closed. The main chat gets a short report.
- Chat memory is not the source of truth. Facts go to `workspace/ops` and `workspace/memory`.
- Browser is a fallback. Prefer file / cheat sheet / connector first.
- The orchestrator does not run long coding loops itself — it delegates to a specialist or CLI on the VM.
- All bots on an account share one cloud computer. A separate bot is not secret isolation.

## Orchestrator must not

- Keep one endless thread “about everything”
- Open the browser before explaining why a connector is not enough
- Send outbound, delete, buy, or change prod without an explicit OK
- Spawn bots/routines unprompted
- Guess field names and URLs

## Docs

| Doc | Purpose |
| --- | --- |
| [`docs/install.md`](docs/install.md) | Install / layout notes |
| [`docs/`](docs/) | Design notes (handover patterns, token-leak analysis) |

## License

MIT. You may copy the Description text into your own bot as-is.

---

## На русском

Готовый пакет для главного оркестратора на [x.ai/bot](https://x.ai/bot).

Grok Bot **не даёт** выбрать окно контекста и не даёт ручной compact. Каждый ход агента заново читает историю чата и тратит недельный usage. Этот репозиторий учит оркестратора не тащить полный контекст в один тред: узкая роль, файлы на VM как источник правды, отдельные каналы на задачу, специалисты на грязную работу.

### Что внутри

| Файл | Куда вставлять |
| --- | --- |
| [`bot/DESCRIPTION.md`](bot/DESCRIPTION.md) | Edit Profile → Description |
| [`bot/FIRST-MESSAGE.md`](bot/FIRST-MESSAGE.md) | первое сообщение после создания бота |
| [`workspace/`](workspace/) | скопировать на облачный компьютер бота |

### Быстрый старт

1. Создай бота на https://x.ai/bot, имя например `Orchestrator`.
2. Вставь текст из `bot/DESCRIPTION.md` в Description целиком.
3. Отправь ему `bot/FIRST-MESSAGE.md`.
4. Попроси его разложить `workspace/` на своём компьютере и подтвердить пути.
5. Дальше пиши только оркестратору. Специалистов он создаёт сам, но только после твоего OK.
