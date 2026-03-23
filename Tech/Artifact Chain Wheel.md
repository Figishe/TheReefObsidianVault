
Для реализации разных вариантов спуска - диалог из-под `onStateFunc`.
Выборы в диалоге запускают одно из:
- `Wld_SendTrigger("LOWER")`
- `Wld_SendTrigger("DROP")`

Каждый из триггеров - TriggerController с Fixed keyframe поведением, первый keyframe на уровне воды, второй keyframe под водой.

#✅ У `onStateFunc` — составное имя, она не называется 1 в 1 как в spacer. Но какое должно быть?
- Постфикс `_S1` для прокрута вперёд