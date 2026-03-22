
Для реализации разных вариантов спуска - диалог из-под `onStateFunc`.
Выборы в диалоге запускают одно из:
- `Wld_SendTrigger("LOWER")`
- `Wld_SendTrigger("DROP")`

Каждый из триггеров - TriggerController с Fixed keyframe поведением, первый keyframe на уровне воды, второй keyframe под водой.