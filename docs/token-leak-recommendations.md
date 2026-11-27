# Рекомендации по устранению утечек токенов Grok Bot

**Дата:** 27 ноября 2026

## Практические меры (подтверждены community и частично командой)

1. **STATUS.md / единый источник правды**  
   Короткий файл (≤60 строк) с текущим состоянием и standing decisions. Бот читает его в начале, а не историю чата.

2. **Handover / свежий чат**  
   При ~80–90k токенов делать summary и начинать новую сессию. Снижает 14-дневный cost примерно в 3 раза.  
   **Подробное объяснение:** [docs/handover-variant-1.md](handover-variant-1.md)  
   **Техническая реализация гибрида:** [docs/handover-hybrid-implementation.md](handover-hybrid-implementation.md)  
   **Временный агент (обход ограничения нового чата):** [docs/handover-temp-agent.md](handover-temp-agent.md)  
   **Протокол теста (до/после/дельта):** [docs/handover-test-protocol.md](handover-test-protocol.md)

3. **Минимизировать bot-to-bot**  
   Правило: «Only message other bots when you need something from them. Batch updates into one message. No thanks or ack replies.»  
   Для пайплайна клипов: одна передача готовых материалов вместо переписки.

4. **Реже будить**  
   Убрать таймеры, которые чаще всего ничего не находят. С 30 мин → 2 часа часто экономит 40–60% у конкретного бота.

5. **Коннекторы и скрипты вместо computer-use**  
   Порядок: connector → script → browser+script → computer-use.

6. **Один бот = одна узкая задача**  
   Избегать relay-ботов, которые только пересылают сообщения.

7. **Ограничить loops**  
   «If you hit the same error twice, stop and tell me what's blocking you.»

8. **Следить за usage**  
   Экспортировать CSV с dashboard (cached vs completion). Использовать Mizzle для регулярных срезов.

## Для нашего пайплайна (оркестратор)

- Одна передача готовых панелей/артефактов вместо многошаговой переписки.
- Не будить Suno_AG_WEB для скачивания (есть suno-dl.sh).
- Shared STATUS.md на файловой системе хоста.
- One-shot скрипты вместо multi-turn subagent loops.
- Строгий контроль частоты wake-ups в Orchestrator.
- **Handover после каждого крупного прогона клипа** — гибридная схема: [handover-hybrid-implementation.md](handover-hybrid-implementation.md).
- **Временный агент для сброса контекста:** [handover-temp-agent.md](handover-temp-agent.md).
- **Тест эффекта:** [handover-test-protocol.md](handover-test-protocol.md).

## Дополнительно

- Держать контекст <200k, чтобы не попадать на удвоенную ставку.
- Использовать prompt_cache_key там, где это возможно.
- Регулярные срезы через Mizzle перед/после тяжёлых прогонов.
