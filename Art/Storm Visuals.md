
![[storm_ref.jpg]]
ref: https://www.youtube.com/watch?v=-i8IMw5WeXc

![[Pasted image 20260405221818.jpg]]

![[Pasted image 20260406000117.png]]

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
- Сама поверхность воды эффективнее будет смотреться более тёмной, текстура грозового неба из оригинала идеальна. Надо ее материал превратить в воду. 
- Нужны красивые ассеты мокрых острых рифов. 

## Blendshape Waves

Также можно попробовать собрать blendshape анимацию morph mesh. В Maya делается через Deform > Blend Shape на наборе копий меша. Каждый меш представляет одну из вариаций shape. Далее можно настраивать параметры в Windows > Animation Editors > Shape Editor и устанавливать keyframes. 

Пример `.MMS` скрипта который работает и зацикливает анимацию лука:
```
morphMesh ("Itrw_Bow_War_04_LOOP")
{
	morphRef ("ITRW_BOW_WAR_04_LOOP.ASC")
	morphAni ("S_NORMAL" 1 0.1 -1 0.1 L "ITRW_BOW_WAR_04_LOOP_SHOOT.ASC" 1 40 SPD:25)
}
```

Синтаксис:
`morphAni ("ANIM_NAME" Layer BlendIn Hold BlendOut Flags "FILE.ASC" FRAME_START FRAME_END FPS)`

В готике анимация компилируется при указании `.MMS` файла в visual к zCVobAnimate.