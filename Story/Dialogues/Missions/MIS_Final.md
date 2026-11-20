Диалоги финального грота для квеста [[Артефакт на цепи]].

До заката остаётся мало времени: пора опускать цепь и готовить артефакт к перевозке.


#✅  В случае напуганного Каната странно сочетаются диалоги про "подняться легче вон там" и "мы все умрем давайте не надо"
#☑️  вопрос "почему его перевозили под водой" возможно опирается на знание которого у игрока нет, надо проверить
# egg

> **Критерии:** обязательная секция; первое появление Боцмана в финальном гроте


## intro_foliant_greed

> **Критерии:** состояние Каната — алчность; ранее состоялся `foliant/interpret_treasure_chest` из [[MIS_Ascent]].

| Кто | Реплика                                                                        | VO  |
| --- | ------------------------------------------------------------------------------ | --- |
| Ка? | Pamiętasz, jak ci mówiłem o zatopionym statku handlowym? | |
| Ка  | Wygląda na to, że magowie wyciągnęli z dna to coś zamiast skrzyń. | |
| Я?  | Wielkie kamienne jajo? | |
| Ка  | A kto powiedział, że jest z kamienia? Może w środku jest perła wielka jak ludzka głowa. | |
| Ба  | W środku nie ma żadnych skarbów. | |

## intro_foliant_fear

> **Критерии:** состояние Каната — страх; ранее состоялся `foliant/interpret_chained_beast` из [[MIS_Ascent]].

| Кто | Реплика                                                             | VO  |
| --- | ------------------------------------------------------------------- | --- |
| Ка! | A nie mówiłem? Magowie wyciągnęli z morza młode jakiejś bestii. | |
| Ка  | W księdze było o morzu i łańcuchach. I co tu mamy? Jajo! | |
| Ба  | W księdze były zapiski maga. Bajki o potworach sam sobie dopowiadasz. | |
| Ка; | I tylko mag przeżył katastrofę. Jakby wiedział, przed czym uciekać! | |

## intro_no_theory
Если Канат не может выбрать ни intro_foliant_greed ни intro_foliant_fear

| Кто | Реплика         | VO  |
| --- | --------------- | --- |
| Ка  | Co to, do cholery, jest? | |
| Я   | Wygląda jak jajo. | |
## intro_baron_answer

| Кто | Реплика                                  | VO  |
| --- | ---------------------------------------- | --- |
| Ба! | To artefakt, który mamy odzyskać. | |
| Ка? | I tyle? „Artefakt”? | |
| Ба? | A czego się spodziewałeś? | |



--- 

## reaction_greed

> **Критерии:** состояние Каната — алчность; выполнена [[Мотивация Каната (алчность)]].

| Кто | Реплика                                                        | VO  |
| --- | -------------------------------------------------------------- | --- |
| Ка  | Opletli to łańcuchami, podwiesili pod statkiem i przewozili po kryjomu! | |
| Ка  | Więc to broń albo skarb. Albo jedno i drugie. | |
| Ба  | To tajemnica wojskowa. | |
| Я?  | Zaszliśmy już chyba dość daleko, żeby się dowiedzieć? | |
| Ба  | Powiedziałem wam tyle, ile trzeba do wykonania zadania. Ani słowa więcej. | |
| Ка; | No jasne. Mamy wziąć swoje grosze i siedzieć cicho. | |

## reaction_fear

> **Критерии:** состояние Каната — страх; выполнена [[Мотивация Каната (слова Отшельника)]].

| Кто | Реплика                                                              | VO  |
| --- | -------------------------------------------------------------------- | --- |
| Ка? | Kto w ogóle wpadł na pomysł, żeby ciągnąć to na łańcuchu? | |
| Ба  | Królewscy magowie. | |
| Ка? | A czyje to jajo? Jakiejś morskiej bestii? | |
| Ба  | To nie jest żywe stworzenie. | |
| Ка? | A skąd wiedzą? Znaleźli drugie i czekali, aż się wykluje? | |
| Ба! | Nie pieprz głupot. | |
| Ка! | Te głupoty wiszą teraz nad wodą! A statek, który je wiózł, nadział się na rafę! | |
| Ка? | A jeśli morska bestia wzburzyła morze, bo ukradli jej jajo? | |
| Ба  | Nie ma żadnej bestii. | |
| Ка; | No jasne. Statek sam wlazł na skałę. | |

## reaction_neutral

> **Критерии:** состояние Каната — нейтральное; выполнена [[Мотивация Каната (слова Барона)]] либо не зафиксированы состояния страха и алчности.

| Кто | Реплика                                      | VO  |
| --- | -------------------------------------------- | --- |
| Ка? | To co to za artefakt? | |
| Ба  | Źródło magicznej mocy z dna morza. | |
| Ка? | Kamień? Kryształ? Żywe stworzenie? | |
| Ба  | Mag nie zdołał ustalić jego pochodzenia. | |
| Ка  | Czyli prawie nic o nim nie wiadomo. | |
| Ба  | Wiemy dość, żeby go przewieźć. | |

--- 
## callback_valuables_greed

> **Критерии:** состояние Каната — алчность; Канату ранее показывали найденный перстень или ожерелье из `MIS_RiggersGreed.md`.

| Кто | Реплика                                                                 | VO  |
| --- | ----------------------------------------------------------------------- | --- |
| Ка  | We wraku były też kosztowności. | |
| Ка; | Tylko jakoś nikogo nie obchodziły. | |
| Ка; | Teraz już wiem dlaczego. Prawdziwy skarb cały czas wisiał tutaj. | |
| Ба  | Porównujesz błyskotki z artefaktem o znaczeniu państwowym. | |
| Ка  | Porównuję ceny. I widzę, jak mało nam obiecano. | |


--- 
## question_transport

> **Критерии:** опциональный вопрос + Read_CaptainChainLog

| Кто | Реплика                                        | VO  |
| --- | ---------------------------------------------- | --- |
| Я?  | Dlaczego przewożono go za burtą? | |
| Ба  | Żeby trzymać go pod wodą. Tylko tam artefakt zachowuje się stabilnie. | |
| Ка; | Świetnie. A my stoimy tu i gadamy, kiedy wisi nad wodą! | |
| Ба  | Dlatego musimy działać szybko. | |

## question_break

> **Критерии:** опциональный вопрос

| Кто | Реплика                              | VO  |
| --- | ------------------------------------ | --- |
| Я?  | Co się stanie, jeśli pęknie skorupa? | |
| Ба  | Nie wiem. Obyśmy się nie dowiedzieli. | |
| Ба  | Będziemy działać bardzo ostrożnie. | |
|     | *если Канат в страхе*                |     |
| Ка; | To może w ogóle go nie ruszać? | |
| Ба! | Za późno, żeby się wycofać. | |
|     | *если Канат не в страхе*             |     |
| Ка  | Bosmanie, cała nadzieja w tobie! | |

## question_storm_cause

> **Критерии:** опциональный вопрос

| Кто | Реплика                                                                    | VO  |
| --- | -------------------------------------------------------------------------- | --- |
| Я?  | Czy to artefakt wywołał sztorm? | |
| Ба  | Mag twierdził, że jest do tego zdolny. Ale ja nie mam pewności. | |
| Ба  | Szczerze mówiąc, on sam co chwila zmieniał zdanie. | |
|     | * если канат в страхе*                                                     |     |
| Ка? | I teraz my mamy to za niego sprawdzić? | |
| Ба! | Mamy go opuścić z powrotem do wody. To jedyne rozsądne wyjście. | |



## lets_use_winch

> **Критерии:** игрок выбрал «Пора действовать» либо Барон завершил вопросы через `enough_questions`; обязательный план действий при любом состоянии Каната.

| Кто | Реплика                                                                        | VO  |
| --- | ------------------------------------------------------------------------------ | --- |
| Я?  | Dobrze. Co trzeba zrobić? | |
| Ба  | Trzeba powoli opuścić jajo do wody okrętową wciągarką. | |
| Ба  | Ostrożnie, bez szarpania. Musi całe znaleźć się pod wodą. | |
| Я?  | I wtedy morze się uspokoi? | |
| Ба  | Powinno. | |
| Ка? | A jeśli się nie uspokoi? | |
| Ба  | Wtedy zobaczymy, co robić. | |
| Я?  | A jeśli się uda, to co dalej? | |
| Ба  | Podprowadzimy tu łódź. Owiążemy go linami i zdejmiemy z łańcucha. | |
| Ба  | Przymocujemy liny do obu burt. Artefakt popłynie za łodzią, cały czas pod wodą. | |
| Я   | Czyli wracam na górę. | |


## ladder_hint
| Кто | Реплика                                                                       | VO  |
| --- | ----------------------------------------------------------------------------- | --- |
| Я?  | Jak mam się dostać na statek? | |
| Ка  | Jeśli nie chcesz wracać przez jaskinię, wejdź po wantach. | |
| Ка  | Jak wyjdziesz z groty, zobaczysz drabinkę. Trzyma się mocno, spokojnie! | |

## you_two

> **Критерии:** обязательное продолжение после `ladder_hint`.

| Кто | Реплика                                    | VO  |
| --- | ------------------------------------------ | --- |
| Я?  | A wy dwaj? | |
| Ба  | Zostaniemy tutaj i będziemy pilnować łańcucha. | |
| Ба  | Jeśli się zaklinuje, krzykniemy, żebyś przestał. | |

## status

| Кто | Реплика                             | VO  |
| --- | ----------------------------------- | --- |
| Ба! | Bosmanie, do wciągarki! Czas leci. | |

## finish_greed

> **Критерии:** продолжение `you_two`; состояние Каната — алчность.

| Кто | Реплика                                                          | VO  |
| --- | ---------------------------------------------------------------- | --- |
| Ка! | Chwileczkę. Wciąż nie ustaliliśmy, ile teraz jest warta nasza robota. | |
| Ба  | Ustalimy to, kiedy wrócimy z ładunkiem w całości. | |
| Ка  | Najpierw ustalimy udziały. Potem Bosman pójdzie do wciągarki. | |
| Ба  | Nie będzie żadnych udziałów. | |
|     | *добавляются опции: finish_greed_hero_support и "*(промолчать)"* |     |

## finish_greed_hero_support
Добавляется как опция в finish_greed

| Кто | Реплика                                                                                                  | VO  |
| --- | -------------------------------------------------------------------------------------------------------- | --- |
| Я   | To naprawdę trudna robota. Na coś takiego się nie umawialiśmy. | |
| Ба; | Nie będę się powtarzał! O nagrodzie porozmawiamy później. | |
|     | *добавляются опции: переход к тем же фразам что и в assassination_say_password, или просто "промолчать"* |     |



## finish_fear

> **Критерии:** продолжение `you_two`; состояние Каната — страх.

| Кто | Реплика                                                                                        | VO  |
| --- | ---------------------------------------------------------------------------------------------- | --- |
| Ка? | Chwileczkę! Może się wycofamy, póki jeszcze można? | |
| Ка! | Jeśli pod wodą się uspokaja, zrzućmy łańcuch na dno i zapomnijmy o tym koszmarze. | |
| Ба  | Twoje obawy to żaden powód, żeby zniszczyć królewski artefakt. | |
| Ка? | A jeśli morze się uspokoi dopiero wtedy, gdy damy mu spokój i stąd pójdziemy? | |
| Ба  | Spokojnie. Zajmiemy się wciągarką, a potem zostanie już tylko drobiazg. | |

## finish_neutral

> **Критерии:** продолжение `you_two`; состояние Каната — нейтральное.

| Кто | Реплика                                    | VO  |
| --- | ------------------------------------------ | --- |
| Ка  | Dobra. Dopilnuję, żeby łańcuch się nie zaklinował. | |
| Ка  | Tylko opuszczaj powoli. | |
| Я;  | Postaram się was nie zmiażdżyć. | |
| Ба! | Koniec gadania. Do roboty. | |

# final_smalltalk

## fear

| Кто | Реплика                 | VO  |
| --- | ----------------------- | --- |
| Ка  | Nie jestem pewien...    |     |
| Ба  | Spokojnie.              |     |
| Ка? | Może lepiej tego nie robić? |     |
| Ба  | Musimy je opuścić.      |     |
| Ка? | A jeśli się nie uda?    |     |
| Ба  | Wszystko idzie zgodnie z planem. |     |
| Ка  | Ja bym tego nie robił... |     |
| Ба  | Tak trzeba.             |     |
| Ка  | Mam od tego ciarki.     |     |
| Ба  | Nie przesadzaj.         |     |
| Ка  | Cholerna magia.         |     |
| Ба  | Po prostu mnie posłuchaj. |     |

## greed

| Кто | Реплика                   | VO  |
| --- | ------------------------- | --- |
| Ка! | Nie tak się umawialiśmy!  |     |
| Ба! | Uspokój się!              |     |
| Ка  | Obiecałeś mi nagrodę.     |     |
| Ба  | Dostaniesz swoje.         |     |
| Ка  | To zupełnie co innego!    |     |
| Ба  | Nie przeginaj.            |     |
| Ка? | I co wtedy?               |     |
| Ба  | Najpierw robota.          |     |
| Ка  | Nie zgadzam się.          |     |
| Ба! | Oszalałeś!                |     |
| Ка; | Jeszcze zobaczymy.        |     |
| Ба  | Zamilcz.                  |     |

# assassination

## say_password
Условия: игрок знает пароль (был диалог из [[MIS_RiggersGreed]]), Канат не нейтрален, персонажи дошли до артефакта.

| Кто | Реплика                    | VO  |
| --- | -------------------------- | --- |
| Я   | Mewy się drą. | |
| Ка  | A drą się. | |
|     | *Канат нападает на Барона* |     |
## baron_dead


| Кто | Реплика                                                            | VO  |
| --- | ------------------------------------------------------------------ | --- |
| Ка  | I po wszystkim. | |
| Я?  | I co teraz? | |
| Ка! | Zrzucimy ciało do wody. Niech ryby mają ucztę. | |
|     | *продолжение success_greed либо success_fear либо success_neutral* |     |
## reward_gone

| Кто | Реплика                                                                                | VO  |
| --- | -------------------------------------------------------------------------------------- | --- |
| Ка? | Czyli nie uwierzyłeś, że Baron oczyści cię z zarzutów? | |
| Я   | Po prostu nas wykorzystał. Tylko mi nie mów, że uwierzyłeś w te góry złota. | |
| Ка  | No tak, od początku coś tu śmierdziało. Z każdą chwilą grzęźliśmy w tym bagnie coraz głębiej. | |

## success_neutral

| Кто | Реплика                                                      | VO  |
| --- | ------------------------------------------------------------ | --- |
| Ка? | To co teraz zrobimy z tym jajem? | |
| Ка  | Wiesz co, ty zdecyduj. Sam już nie wiem. | |
| Ка  | To coś musi być sporo warte, ale nawet cały statek sobie z tym nie poradził. | |
|     | *success_neutral_drop or success_neutral_lower*              |     |

## success_neutral_drop

| Кто | Реплика                                                                                | VO  |
| --- | -------------------------------------------------------------------------------------- | --- |
| Я!  | Zrzućmy to na dno i po sprawie. | |
| Я;  | Zobaczymy, czy to coś naprawdę uspokoi morze. Nie mam ochoty czekać tu kolejnych trzech dni na pogodę. | |
| Ка  | Jak chcesz. | |
|     | *катсцена аналогичная использованию лебедки на сброс*                                  |     |

## success_neutral_lower

| Кто | Реплика                                                                               | VO  |
| --- | ------------------------------------------------------------------------------------- | --- |
| Я   | Opuścimy je do wody, tak jak chciał Baron. | |
| Я;  | Zobaczymy, czy to coś naprawdę uspokoi morze. I czy da się je przyczepić do łodzi. | |
| Ка  | Jak chcesz. | |
|     | *катсцена аналогичная использованию лебедки на спуск*                                 |     |


## success_greed
Канат исходя из своей жадности решает, что артефакт надо спускать для перевозки (не дает выбор игроку)

| Кто | Реплика                                               | VO  |
| --- | ----------------------------------------------------- | --- |
| Ка  | A to cholerstwo przyczepimy do łodzi, tak jak chciał Baron. | |
| Ка! | Tylko ostrożnie! | |
| Я?  | I dokąd je zabierzemy? | |
| Ка  | Szczerze? Jeszcze nie wiem. | |
| Я;  | Zabić człowieka byłeś gotów, a co z tym zrobić, to już nie wiesz. | |
| Ка; | Kupiec się znajdzie, o to się nie martw! | |
|     | *success_crime*                                       |     |

## success_fear
Канат исходя из своего страха решает, что артефакт надо сбросить (не дает выбор игроку)

| Кто | Реплика                                                   | VO  |
| --- | --------------------------------------------------------- | --- |
| Ка! | A to cholerstwo zrzucimy na dno! | |
| Ка  | Nic dobrego nam nie przyniesie. | |
| Ка  | Wyciągnęli je z morza i tam jego miejsce. Czymkolwiek jest. | |
|     | *success_crime*                                           |     |

## success_crime
Завершающие реплики

| Кто | Реплика                                                              | VO  |
| --- | -------------------------------------------------------------------- | --- |
| Я   | Aleśmy narobili. | |
| Ка  | Barona nie znajdą. Świadków nie ma. O misji nikt nie wie. | |
| Я;  | A mnie znowu złapią w porcie za to, co tam wcześniej zrobiłem. | |
| Ка  | To do tego portu nie popłyniemy. | |
| Ка! | Zresztą to, co zrobiłeś, to drobiazg! | |
| Ка? | Myślisz, że będą cię szukać po całym królestwie? A komu na tobie zależy? | |
| Ка! | Nie poślą cię do Górniczej Doliny, głowa do góry! | |
|     | *старт катсцены (MIS_Final_StartCutscene)*                           |     |
|     |                                                                      |     |

## comment_egg_dropped

| Кто | Реплика                                | VO  |
| --- | -------------------------------------- | --- |
| Я   | Artefakt jest teraz na dnie. | |
| Ка! | A niech go diabli! Jeden kłopot mniej. | |


## comment_egg_lowered
| Кто | Реплика                                      | VO  |
| --- | -------------------------------------------- | --- |
| Я   | Teraz można podprowadzić łódź do artefaktu. | |
| Ка; | Zdjęcie go z łańcucha to będzie niezła mordęga! | |
| Я;  | Obyśmy tylko nie zatopili łodzi... | |



# winch

## needs_repair

| Кто | Реплика                        | VO  |
| --- | ------------------------------ | --- |
| Я   | Zacięła się. Przyda się smar. | |

## lowered_reaction
Если Барон жив, то он координирует спуск.

| Кто | Реплика             | VO  |
| --- | ------------------- | --- |
| Ба! | Świetnie! Schodź! | |
| Ба! | Jeszcze! | |
| Ба! | Jeszcze niżej! | |
| Ба! | Opuszczaj! | |
| Ба! | Stop! | |

## dropped_reaction
| Кто | Реплика                | VO  |
| --- | ---------------------- | --- |
| Ба! | Coś ty narobił? Idioto! | |


## lowered_reaction_r
Если Канат жив а Барон мертв, то в сцене спуска координирует он.

| Кто | Реплика         | VO  |
| --- | --------------- | --- |
| Ка! | Jeszcze! | |
| Ка! | Jeszcze niżej! | |
| Ка! | Opuszczaj! | |
| Ка! | Stop! | |
| Ка! | Świetnie! | |
