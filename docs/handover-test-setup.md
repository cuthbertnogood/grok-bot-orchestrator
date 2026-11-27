# Handover Test Setup

**Дата:** 27 ноября 2026  
**Статус:** файлы созданы, бот выбран, тексты настроек готовы

## Выбранный бот
**AG_Clip_maker** (`8e7759b8-5c79-412e-ac8b-521930cd8bd7`)

Причины:
- Уже настроен на экономию токенов
- Умеет работать с файлами
- Idle, не критичен для текущего пайплайна

## Файлы на хосте (созданы 27.11 22:32 MSK)
- `/workspace/test-handover/input.md` (786 байт)
- `/workspace/handovers/README.md`
- `/workspace/pipeline-usage/` (уже существовала)

## Текст для description AG_Clip_maker (добавить)

```
ТЕСТ HANDOVER (временно):
- При получении задачи test-handover выполняй ровно 8 последовательных шагов.
- На каждом шаге: прочитай /workspace/test-handover/input.md, сделай короткое summary (3-4 предложения), запиши в /workspace/test-handover/step-N.md
- После 5-го шага (или если контекст большой) напиши handover-summary в /workspace/handovers/AG_Clip_maker_<timestamp>.md и отправь Orchestrator одну строку: HANDOVER_READY agent=AG_Clip_maker file=...
- После сигнала не продолжай в текущем чате.
- В новом чате начинай с чтения последнего handover. Историю старше summary не читай.
```

## Текст для description Orchestrator (добавить)

```
ТЕСТ HANDOVER:
При получении HANDOVER_READY от AG_Clip_maker:
1. Прочитай указанный файл.
2. Открой новый чат с AG_Clip_maker.
3. Первым сообщением передай: «Продолжай тест Handover с шага N+1. Summary: <содержимое или путь>. Не повторяй уже сделанные шаги.»
4. Старый чат больше не буди.
```

## Следующие шаги
1. Вручную добавить тексты в description ботов (или через интерфейс).
2. Baseline-прогон (без handover) + срезы Mizzle.
3. Прогон с handover + срезы.
4. Считать дельту.

## Связанные
- [handover-test-protocol.md](handover-test-protocol.md)
- [handover-hybrid-implementation.md](handover-hybrid-implementation.md)
