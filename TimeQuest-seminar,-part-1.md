## TimeQuest семинар, часть 1

### Основные понятия

* Характеристики логики (`tSU`, `tH`, `tPD`, `tCO`)
* Setup/Hold Relationships
* Setup Analysis
```
   Data Arrival Time  = Launch Edge + Longest tCLK + tCO + Longest tD
   Clock Arrival Time = Latch Edge + Shortest tCLK
   Data Required Time = Clock Arrival Time – tSU – Clock Setup Uncertainty
   Clock Setup Slack  = Data Required Time – Data Arrival Time
```
* Hold Analysis
```
   Data Arrival Time  = Launch Edge + Shortest tCLK + min tCO + Shortest tD
   Clock Arrival Time = Latch Edge + Longest tCLK 
   Data Required Time = Clock Arrival Time + tH + Clock Hold Uncertainty
   Clock Hold Slack   = Data Arrival Time – Data Required Time
```

* Default relationships
* Команды, меняющие default relationships

### TimeQuest

#### Clocks

* create_clock/create_generated_clock
* derive_pll_clocks
* derive_clock_uncertainty

#### I/O

* set_output_delay
* set_input_delay
* чем больше разница между min и max, тем труднее удовлетворить временным требованиям

#### Интерактивная и итеративная работа

##### Цикл итерации

1. Open TimeQuest
1. Double-click "Report All Summaries"
1. Analyze results
1. Make changes to .sdc file and save
1. Double-click "Reset Design"
1. Double-click “Report All Summaries”
1. Analyze results
1. Repeat steps 4-7 as necessary.

##### Замечания

* Прогон итерации применяет изменённые констрейны к прежней базе, поэтому иногда времянки могут не сойтись не потому, что задача нереализуема, а потому, что проект надо просто пересинтезировать - синтезатор будет принимать во внимание новые констрейны и соберёт иначе.

* Для анализа времянок служит пункт `Report Timing...` в меню (контекстном), который вызывает диалог, где можно задать опции анализа.

* Для удобства прогона можно создать простой tcl файл, который будет выполнять всю нужную последовательность действий. Запускать из меню Script, 

##### Мультициклы

* Число в команде мультицикла указывает, на сколько надо сдвинуть фронт клока от дефолтного значения:
  * для setup - в сторону увеличения времени от latch edge;
  * для hold - в сторону уменьшения времени от latch edge;

* разница между setup и hold relationship называется "окном"

##### set_max_delay/set_min_delay

* с. 58
* опасности от использования этих низкоуровневых команд:
  * при использовании путей rise->fall или наоборот;
  * при сдвиге фаз клоков.

##### Hardware

* PVT (c. 123)
* ODV (c. 127)
* Common clock pessimism (c. 128)


### Примеры