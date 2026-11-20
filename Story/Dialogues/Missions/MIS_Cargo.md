
Диалоги для квеста [[Артефакт на цепи]]

# ship

## harpies_defeated

| Кто | Реплика                                                    | VO  |
| --- | ---------------------------------------------------------- | --- |
| Ба! | Reszta paskud postanowiła się nie wychylać. Tym lepiej dla nich. | |
| Ба! | Idziemy. Musimy dostać się na rufę. | |
| Ка? | Na rufę? A ładunek nie jest w ładowni? | |
| Ба! | Zaraz sami zobaczycie. | |

## door_use_comment

| Кто | Реплика       | VO  |
| --- | ------------- | --- |
| Я   | Ani drgnie. | |
## door_blocked

| Кто | Реплика                                    | VO  |
| --- | ------------------------------------------ | --- |
| Ба! | Musimy wydostać się na pokład! | |
| Я!  | Drzwi się zacięły. | |
| Ка  | Spróbuję się przecisnąć przez wyłom w suficie. | |
| Ка! | Zaczekajcie tu. Zaraz wracam. | |
## door_wait
Диалог после того как Канат убегает искать обходной путь чтобы открыть дверь с другой стороны, с палубы

| Кто | Реплика                                                       | VO  |
| --- | ------------------------------------------------------------- | --- |
| Ба  | Jeśli mu się nie uda, wyważymy drzwi. | |
| Ба  | Zaszliśmy aż tutaj. Został drobiazg. | |
| Ба? | Tam mogą się przydać twoje umiejętności. Poradzisz sobie z wciągarką? | |
| Я   | Poradzę sobie. | |


## door_unblocked

| Кто | Реплика           | VO  |
| --- | ----------------- | --- |
| Ка  | Belka je przygniotła. | |
| Ба! | Naprzód, na rufę! | |

## status_b

| Кто | Реплика                                     | VO  |
| --- | ------------------------------------------- | --- |
| Ба! | Musimy wybić harpie i dostać się na statek. | |
| Ба! | Musimy wydostać się na pokład! | |
| Ба! | Na rufę! | |
## status_r

| Кто | Реплика                                      | VO  |
| --- | -------------------------------------------- | --- |
| Ка  | Nie uśmiecha mi się pchać do tych harpii. Ale trzeba. | |
| Ка  | Żyję. Już coś. Właźmy dalej. | |
| Ка  | Wygląda na to, że Baron wie dokładnie, gdzie jest ten ładunek. | |

# chain

## status_b

| Кто | Реплика          | VO  |
| --- | ---------------- | --- |
| Ба! | Sprawdź wciągarkę. | |

## status_r

| Кто | Реплика          | VO  |
| --- | ---------------- | --- |
| Ка  | Zakręć wciągarką. | |

## first_look


| Кто | Реплика                                      | VO  |
| --- | -------------------------------------------- | --- |
| Ба! | Bosmanie! Sprawdź wciągarkę. To twoja działka. | |
| Ба? | Łańcuch się przesuwa? Ładunek jest do niego przymocowany? | |
| Я   | Sprawdzę, czy da się ruszyć. | |


## stuck_report

Игрок пробует крутануть лебедку.

| Кто | Реплика                                        | VO  |
| --- | ---------------------------------------------- | --- |
| Я   | Zacięła się. | |
| Ка  | Zakręćmy mocniej! Może łańcuch przeskoczy. | |
| Ба! | Nie! Nie ruszać wciągarki! | |

## better_go_down

Если игрок игнорирует приказ проверки лебедки и решает сам, что правильнее идти сразу вниз к грузу.

| Кто | Реплика                        | VO  |
| --- | ------------------------------ | --- |
| Я   | Lepiej sprawdzę, co jest na dole! | |

## order_ignored

| Кто | Реплика                                   | VO  |
| --- | ----------------------------------------- | --- |
| Ба? | Postanowiłeś zignorować mój rozkaz? | |
| Я   | Podnoszenie ładunku na ślepo jest niebezpieczne. | |
| Ба; | W sumie rzeczywiście się pospieszyłem. | |
| Ба  | Chyba przyznam ci rację. | |

## what_is_cargo

| Кто | Реплика                                                        | VO  |
| --- | -------------------------------------------------------------- | --- |
| Ка? | No więc co jest na tym łańcuchu? | |
| Ба! | Tam jest ładunek, po który tu przyszliśmy. | |
|     | *продолжение либо what_is_cargo_greed либо what_is_cargo_fear* |     |
|     | *и в конце - need_descent секция*                              |     |


## what_is_cargo_greed

| Кто | Реплика                                                                  | VO  |
| --- | ------------------------------------------------------------------------ | --- |
| Ка? | Ładunek na łańcuchu? Co to za ładunek? Złota kotwica? | |
| Ба; | Nawet nie wiem, co ci na to odpowiedzieć. | |

## cargo_now_below
| Кто | Реплика                                                                  | VO  |
| --- | ------------------------------------------------------------------------ | --- |
| Ка; | Jeśli coś było na łańcuchu, to teraz dynda pod statkiem. | |
| Ка  | O ile w ogóle nie wpadło do morza. | |

## what_is_cargo_fear
Если у Каната уже есть теория про скованную морскую бестию.

| Кто | Реплика                                                           | VO  |
| --- | ----------------------------------------------------------------- | --- |
| Ка? | Ładunek na łańcuchu? Co to za ładunek? Morska bestia? | |
| Ба  | Nawet nie wiem, skąd ci to przyszło do głowy. | |
| Ка  | Jak widzisz statek nabity na skałę, jeszcze dziwniejsze rzeczy przychodzą ci do głowy. | |


## need_descent
| Кто | Реплика                                                                           | VO  |
| --- | --------------------------------------------------------------------------------- | --- |
| Ба  | Nie ma co liczyć na szczęście. | |
|     | *если игрок попробовал крутануть лебедку*                                         |     |
| Я   | Jeśli wciągarka się zacięła, a my użyjemy siły, łańcuch może się zerwać. | |
|     | *если игрок решил сразу бежать вниз*                                              |     |
| Я   | Nie widzimy, którędy biegnie łańcuch. Jeśli zaczniemy ciągnąć na ślepo, ładunek może spaść. | |
|     | *далее в любой из веток*                                                          |     |
| Я   | Potrzebuję więcej czasu, żeby się w tym rozeznać. | |
| Ка  | Ty się na tym znasz. | |
| Ба  | Musimy zejść pod statek i sprawdzić stan łańcucha. | |
| Ка; | Chyba tylko tak się dowiemy, co tam właściwie jest. | |
| Ба  | Dość gadania! Czas ucieka. Do roboty. | |


# ship_descent

## status_start

| Кто | Реплика                                        | VO  |
| --- | ---------------------------------------------- | --- |
| Ка; | Trzeba wymyślić, jak zejść pod statek. | |
| Ба! | Szukamy drogi na dół, do łańcucha! | |
## status_ropes

| Кто | Реплика                                          | VO  |
| --- | ------------------------------------------------ | --- |
| Ка  | Ja zajmę się linami, a ty spróbuj przejść przez jaskinię. | |
| Ба! | Póki on się uwija z linami, sprawdź tę jaskinię! | |


## cave_plan

| Кто | Реплика                                                                      | VO  |     |
| --- | ---------------------------------------------------------------------------- | --- | --- |
| Ка; | Wygląda na to, że jaskinia prowadzi w dół... | |     |
| Ба  | Ciągnie stamtąd chłodem. Jest przewiew, więc gdzieś musi być drugie wyjście. | |     |
| Ка  | Za nic nie pójdę pierwszy przez tę jaskinię! | |     |
| Ба  | To szykuj liny. Da się tędy zejść po skale? | |     |
| Ка  | Da się. Ale potrzeba czasu. | |     |
| Ба! | Czas, czas... Mamy go mało. Słońce zaraz zajdzie. | |     |
| Ка? | Co ty na to? Sprawdzisz w tym czasie, czy da się przejść jaskinią? | |     |
| Я   | Mnie jaskinie nie przerażają. | |     |
| Ба! | Sprawdź więc, czy da się tamtędy zejść. Może tak będzie prościej. | |     |

## rigger_plan

| Кто | Реплика                                                                                     | VO  |
| --- | ------------------------------------------------------------------------------------------- | --- |
| Ка  | To ja wezmę wanty ze statku. Chyba da się z nich zrobić drabinę. | |
| Ка  | Skoczę na statek i zaraz wrócę. | |
| Ба! | Pospiesz się! Na Innosa, jeśli będziesz się tam szwendał, żeby coś sobie przywłaszczyć... | |
| Ка! | Dobra, rozumiem! Nawet mi to przez myśl nie przeszło. | |

## cave_slope

| Кто | Реплика                             | VO  |
| --- | ----------------------------------- | --- |
| Я   | Ciężko będzie się tędy wdrapać z powrotem. | |
