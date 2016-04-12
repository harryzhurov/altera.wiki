## TimeQuest семинар, часть 1

### Основные понятия

* Характеристики логики (tSU, tH, tPD, tCO)
* Setup/Hold Relationships
* Setup Analysis
```
   Data Arrival Time  = Launch Edge + Longest t CLK + tCO + Longest tD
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

### TimeQuest

#### Clocks

* create_clock/create_generated_clock
* derive_pll_clocks
* derive_clock_uncertainty

#### I/O





### Примеры