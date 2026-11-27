# Тест эффекта Handover (до / после / дельта)

**Дата:** 27 ноября 2026  
**Цель:** измерить, насколько гибридный Handover снижает расход токенов на одном и том же типе задачи.

## Методика

### Общие правила
- Один и тот же тип задачи (желательно один и тот же клип или максимально похожий).
- Срезы делает **Mizzle** (или ручной экспорт usage).
- Фиксируем: общий weekly %, доля Grok Bot, разбивка по агентам, cached vs completion (если доступно).
- Учитываем сброс лимита (если он произойдёт между прогонами — сравниваем внутри одного окна или нормализуем).
- STOP-файл не мешает тестовым прогонам (временное исключение).

### 1. Прогон ДО оптимизации (Baseline)
1. Убедиться, что Handover ещё не внедрён (или временно отключить правила).
2. Mizzle делает стартовый снимок → `/workspace/pipeline-usage/test_handover_before_start.md`
3. Запускаем прогон (сборка клипа / типовая задача через Orchestrator).
4. После завершения Mizzle делает финальный снимок → `/workspace/pipeline-usage/test_handover_before_end.md`
5. Считаем дельту прогона:  
   `before_delta = end − start` (по Grok Bot % и по ключевым агентам: AG_Clip_maker, Suno2_Agent и т.д.)

### 2. Внедрение оптимизации
- Добавить правила Handover в description ботов и Orchestrator (по документу hybrid).
- Создать `/workspace/handovers/`.
- Убедиться, что боты знают про порог и формат `HANDOVER_READY`.

### 3. Прогон ПОСЛЕ оптимизации
1. Mizzle — стартовый снимок → `/workspace/pipeline-usage/test_handover_after_start.md`
2. Запускаем **тот же** тип прогона.
3. Во время прогона должен сработать Handover (бот пишет summary → Orchestrator открывает новый чат).
4. После завершения Mizzle — финальный снимок → `/workspace/pipeline-usage/test_handover_after_end.md`
5. Считаем `after_delta = end − start`

### 4. Расчёт дельты
```
economy_pct = (before_delta − after_delta) / before_delta × 100%
absolute_saving = before_delta − after_delta
```

Дополнительно смотрим:
- Количество bot-to-bot сообщений (должно упасть)
- Размер контекста в конце прогона
- Сколько раз сработал Handover

### Что фиксировать в каждом снимке Mizzle
- Дата/время
- Общий weekly %
- Доля Grok Bot %
- Топ агентов и их доли
- Примечание: «вся активность между снимками, не только тест»

### Критерии успеха
- `after_delta` заметно меньше `before_delta` (цель: −30% и более на прогоне)
- Handover реально произошёл (есть файл в `/workspace/handovers/`)
- Качество результата не ухудшилось

### Риски теста
- Между прогонами может быть другая активность → лучше делать в спокойное окно или вычитать фон.
- Сброс лимита → сравнивать только внутри одного цикла или фиксировать абсолютные приросты.
- Разный размер задачи → выбирать максимально похожие клипы.

## Связанные документы
- [handover-hybrid-implementation.md](handover-hybrid-implementation.md)
- [handover-variant-1.md](handover-variant-1.md)
- [token-leak-recommendations.md](token-leak-recommendations.md)
