
# Blendshape / Morph mesh

В Gothic такая анимация собирается из `.ASC` (Blender export: `Kerrax ASCII Model`) + `.MMS` описания.

## Maya

В Maya делается через Deform > Blend Shape на наборе копий меша. Каждый меш представляет одну из вариаций shape. Далее можно настраивать параметры в Windows > Animation Editors > Shape Editor и устанавливать keyframes. 

Из maya можно экспортировать как FBX. Параметры:
- **Bake Animation**
- **Resample All**
- Deformed Models
- Skins
- Blend Shapes
- **ver. 2014/2015 binary** - blender 2.7 такую поддерживает

## Blender

В Blender импортируется fbx. В структуре нужно соблюсти нэйминги и иерархию:
- zm_Morph
- zm_Morph
- Key
- Animation
- zm_MorphAction

![[zm_Morph_hier.png|400]]

Далее анимация экспортируется в 2 этапа:
- Model (с базовым именем `.ASC`)
- Animation (с базовым именем `.ASC` + постфикс анимации)

## MMS Script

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

## Spacer

В готике анимация компилируется при указании `.MMS` файла в visual к `zCVobAnimate`.
Почему-то после экспорта оси корёжит и они на 90 градусов повернуты, вот заклинание поворота для trafoOSToWSRot: `99fd693f949acebee0e1293d304233bdf4dc683b98c07f3fc27acebef33a6abf9e1e6cbc`