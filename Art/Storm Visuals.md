
![[storm_ref.jpg]]
ref: https://www.youtube.com/watch?v=-i8IMw5WeXc

В `zCParticleFX` есть готовые пресеты для вставки, в частности `GROUNDFOG` подойдёт для рендера тумана вблизи бухты. А `HUMAN_WASHSELF2` и `WATERSPLASH` похожи на всплески воды о скалы. 

GPT утверждает что можно и кастомные эффекты писать: https://chatgpt.com/g/g-p-69afd8e439ec81919687b9867968aa37-gothic-the-reef/c/69b72333-e600-8329-b657-dc5e3be80832
#❓  Поможет ли тул https://wiki.worldofgothic.de/doku.php?id=effects_editor_for_gothic_2 ? 

По задумке игрок будет видеть волны в основном с высоты, а не вблизи. Поэтому важно показать общую картину реалистично. Нужны:
- барашки на гребнях волн идущие к берегу
- всплески пены от ударов о скалы

#✅  А как это в Risen сделано? Можно ли взять оттуда?
- конвертер: http://www.bendlins.de/nico/risen/ - **risendds**

![[risen_foam_bursts.jpg]]

- Прибой из пены в Risen движением текстуры туда-сюда, в Gothic аналогично можно ту же текстуру двигать через zcMover
- Для удара волны о камни анимации нет — это эффект с частицами. Эффекты можно добавлять, делается по аналогии с PFX.d, и далее в Spacer на вкладке special vobs (иконка ноги). Близкие по вижуалу — `SOAPFOAM`, `PFX_WATERSPLASH`.


Новый VFX брызг: `WAVE_FOAM_IMPACT_2`
Новая текстура моря: `RfOdSeaStormy`
Эффект прибоя: `zCMover` + 2 keyframes + `RF_SEASHORE_FOAM_2.3DS`+ move speed 0.1, curve, `SEG_SLOW_START_END`