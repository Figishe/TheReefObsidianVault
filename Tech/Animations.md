
# Blendshape / Morph mesh

В Maya делается через Deform > Blend Shape на наборе копий меша. Каждый меш представляет одну из вариаций shape. Далее можно настраивать параметры в Windows > Animation Editors > Shape Editor и устанавливать keyframes. 

Из maya можно экспортировать как FBX (ver. 2014/2015 binary - blender 2.7 такую поддерживает).

В Gothic такая анимация собирается из `.ASC` (Blender export: `Kerrax ASCII Model`) + `.MMS` описания.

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

В готике анимация компилируется при указании `.MMS` файла в visual к `zCVobAnimate`.