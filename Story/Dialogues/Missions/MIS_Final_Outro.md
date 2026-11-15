
# observe_weather

## comment

| Кто | Реплика                                               | VO  |
| --- | ----------------------------------------------------- | --- |
| Я!  | Morze się uspokoiło. Trudno uwierzyć, że to zadziałało. | |
| Я?  | Przypadek? | |
## baron_plan
Если цепь опущена по плану.

| Кто | Реплика                                                | VO  |
| --- | ------------------------------------------------------ | --- |
| Я   | Dobra, pogadam z resztą na dole. Tutaj skończyłem. | |

## baron_rage
Если цепь сброшена.

| Кто | Реплика                                        | VO  |
| --- | ---------------------------------------------- | --- |
| Я!  | No, wściekł się! | |
| Я   | Teraz już go nie przegadam. Trzeba będzie walczyć. | |



# outro_rigger_dead

Авто диалоги с Бароном после загрузки в outro, если цепь опущена и Канат мертв.
Если цепь сброшена, см. dropped_rigger_alive / dropped_rigger_dead

## fear

Канат мертв. Он был против перевозки артефакта. Игрок все же спустил цепь, подчиняясь Барону.


| Кто | Реплика                                                             | VO  |
| --- | ------------------------------------------------------------------- | --- |
| Ба! | Spadł na skały. Próbował sam odczepić artefakt od łańcucha. | |
| Ба  | Nie wiem, co mu strzeliło do głowy. Próbowałem go powstrzymać. | |
| Ба! | Chyba oszalał ze strachu. Krzyczał, że trzeba spłacić dług wobec morza. | |
| Ба  | Źle chwycił się występu skalnego i spadł. | |
|     |                                                                     |     |

## greed

Канат мертв. Он пытался переиграть все ради владения артефактом, но потерпел поражение. В это время игрок спустил артефакт для перевозки.


| Кто | Реплика                                                                                     | VO  |
| --- | ------------------------------------------------------------------------------------------- | --- |
| Ба! | Spadł na skały. Wspinał się po skale prosto do artefaktu. | |
| Ба! | Próbował nam przeszkodzić i zagarnąć artefakt dla siebie! | |
| Ба! | Chciwość odebrała mu rozum. | |
| Ба! | Próbowałem go powstrzymać, ale mnie ogłuszył! | |
|     | *в этой развилке у Барона действительно неполная шкала здоровья - будто его правда ударили* |     |

## no_questions 

Пустая секция. Выбор героя с title = "(промолчать)", просто у героя должна быть опция - не спрашивать подробностей о смерти каната.
При выборе проигрывается секция change_theme.


## question

Опциональный вопрос о смерти каната после комментария Барона о мотиве fear/greed

| Кто | Реплика                                                                                                 | VO  |
| --- | ------------------------------------------------------------------------------------------------------- | --- |
| Я!  | Węzeł nie żyje? | |
| Ба! | Nie żyje. Źle chwycił się występu skalnego i spadł. | |
| Ба! | Tak czy inaczej, zrobił swoje i możemy wrócić po linach. | |
|     | *далее герой выбирает opinion: guilty or accident и после этого выбирает was a friend / was a teammate* |     |

## opinion_guilty

| Кто | Реплика                                   | VO  |
| --- | ----------------------------------------- | --- |
| Я!  | Zrobił swoje i przestał być potrzebny? | |
| Ба! | Oskarżasz mnie? | |
| Ба? | Myślisz, że zepchnąłem go na skały? | |
| Ба! | Słyszałeś w ogóle, co wygadywał? Oszalał! | |
## opinion_accident

| Кто | Реплика                                                           | VO  |
| --- | ----------------------------------------------------------------- | --- |
| Я   | Nieszczęśliwy wypadek. | |
| Ба  | Uczcimy jego pamięć. Ale teraz musimy się spieszyć. | |

## was_a_friend

Выбор из 2х отношений к Канату.

| Кто | Реплика                          | VO  |
| --- | -------------------------------- | --- |
| Я   | Przede wszystkim był moim przyjacielem. | |
| Ба  | Naprawdę mi przykro. | |

## was_a_teammate

Выбор из 2х отношений к Канату.

| Кто | Реплика                                   | VO  |
| --- | ----------------------------------------- | --- |
| Я   | Przede wszystkim był najemnikiem na służbie. | |
| Я   | Podjął ryzyko, tak jak ja. | |
| Ба  | To prawda. Miał mniej szczęścia. | |


## change_theme

Фраза Барона, переводящая разговор со смерти Каната к артефакту (либо из no_questions либо после was a friend / was a teammate).

| Кто | Реплика                 | VO  |
| --- | ----------------------- | --- |
| Ба  | Tak czy inaczej... | |
|     | *переход в outro_chain* |     |

# outro_chain_lowered


## intro

| Кто | Реплика                                                            | VO  |
| --- | ------------------------------------------------------------------ | --- |
| Ба  | Świetna robota. Artefakt jest na wysokości lustra wody. | |
| Я   | Morze naprawdę się uspokoiło. | |
| Ба  | Teraz zostało niewiele. Podprowadź tu łódź, przepniemy artefakt. | |
|     | *если Канат жив, то здесь вставка его реплик из rigger_alive*.     |     |

## rigger_alive

Барон с Канатом ждут внизу, конфликт не перешел черту. Игрок спускает яйцо аккуратно, по плану. Теперь надо грузить его на лодку.


| Кто | Реплика                                         | VO  |
| --- | ----------------------------------------------- | --- |
| Ка! | I co teraz? Po prostu odstawimy go z powrotem? | |
| Ба  | Tak. A potem każdy pójdzie w swoją stronę. | |
| Ка! | Świetnie. No, Bosmanie, teraz przyda nam się łódź! | |


# outro_chain_dropped 

Outro-диалоги стартуют отсюда и скипают outro_rigger_dead, если герой сбросил цепь.

## rigger_alive

#❓ помогает ли Канат герою отбиться от Барона? Какова его мотивация?

| Кто | Реплика                 | VO  |
| --- | ----------------------- | --- |
| Ба! | Ty idioto! | |
| Ба! | Artefakt jest teraz na dnie! | |
| Ба! | Już po tobie. | |
|     | *начало боя*            |     |


## rigger_dead

| Кто | Реплика                                     | VO  |
| --- | ------------------------------------------- | --- |
| Ба! | Obaj jesteście idiotami! | |
| Ба! | Artefakt jest teraz na dnie! | |
| Я!  | Gdzie jest Węzeł? | |
| Ба! | Karmi ryby! Zaraz do niego dołączysz! | |
|     | *начало боя*                                |     |



# outro_hero_decision

## revenge

Герой решает отомстить за смерть Каната.


| Кто | Реплика                                           | VO  |
| --- | ------------------------------------------------- | --- |
| Я!  | Odpowiesz za śmierć Węzła! | |
|     | *вытаскивают оружие*                              |     |
| Ба! | Idioto! Jak śmiesz podnosić na mnie broń?! | |
|     | *бой*                                             |     |

## self_interest

Герой решает разделаться с Бароном, но не из мести за Каната, а из каких-то личных интересов. Опция недоступна, если Канат жив.

#❓ нужна ли эта ветка вообще? она отличается только посылом - герой не мстит за Каната. Можно сделать позднее.

| Кто | Реплика | VO  |
| --- | ------- | --- |
|     |         |     |
|     |         |     |


## obey

Герой следует указаниям Барона - море успокоилось, надо подгонять лодку и вывозить артефакт.

| Кто | Реплика                                           | VO  |
| --- | ------------------------------------------------- | --- |
| Я   | Idę po łódź. | |
| Я   | Na spokojnej wodzie bez trudu ją tu sprowadzę. | |

*outro cinematic selection*


# outro_baron_defeated

При убийстве Барона.

| Кто | Реплика                                               | VO  |
| --- | ----------------------------------------------------- | --- |
| Я   | I po wszystkim. | |
|     | *outro cinematic selection* наступает спустя 5 секунд |     |
 