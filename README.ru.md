# Thermal Harvester

<p align="center"><img src="docs/images/logo.png" width="160" alt="Логотип Thermal Harvester"></p>

> ### *Посеял — и забыл.*
> Сбор, посадка, удобрение и полив: машина делает всё сама, пока вы строите базу.

**Неофициальный аддон для Thermal Expansion (Minecraft 1.12.2).** Не связан с Team CoFH и не одобрен ею.

[English version](README.md)

**Сборщик урожая** — машина в стиле Thermal Expansion. Собирает созревший урожай вокруг себя, сразу пересаживает
культуры, ускоряет их рост удобрением и поддерживает пашню влажной. Поддерживаются жёрдочки IC2.

![Сборщик урожая посреди поля](docs/images/cover.jpg)

* **Любые культуры, три слоя.** Собирает культуры из любых модов в трёх слоях вокруг машины, тыквы и арбузы тоже.
* **Растёт вместе с базой.** Пять уровней через наборы улучшения TE, зона от 3×3 до 11×11.
* **Удобрения и расширения.** Запас удобрения со смешиванием, четыре расширения, сон без расхода энергии, когда работы нет.
* **Дружит с другими модами.** Жёрдочки IC2, удобрения Forestry, JEI/HEI и Hwyla.
* **Настройки прямо в игре.** Они открываются из списка модов, изменения действуют сразу.

## Документация

Всё о машине, настройках и совместимости — в **[Wiki](https://github.com/DLAnton/ThermalHarvester/wiki/Главная)**:

* [Сборщик урожая](https://github.com/DLAnton/ThermalHarvester/wiki/Сборщик-урожая): как работает, уровни, удобрения, расширения, рецепты
* [Настройки](https://github.com/DLAnton/ThermalHarvester/wiki/Настройки): все параметры конфига
* [Совместимость](https://github.com/DLAnton/ThermalHarvester/wiki/Совместимость): обязательные и дополнительные моды, культуры из других модов, IC2

## Скачать

* [CurseForge](https://www.curseforge.com/minecraft/mc-mods/thermal-harvester)
* [Выпуски на GitHub](https://github.com/DLAnton/ThermalHarvester/releases)

## Требования

Нужны Forge 1.12.2, CoFH Core, Thermal Foundation, Thermal Expansion и CodeChickenLib (на Cleanroom подходит
CodeChicken Lib CRE). По желанию: IndustrialCraft 2, Forestry, JEI или HEI, Hwyla. Полный список — на странице [Совместимость](https://github.com/DLAnton/ThermalHarvester/wiki/Совместимость).

## Скриншоты

![Harvesting in progress: lamps and window active, crops replanted behind the scan](docs/images/harvesting.jpg)

![GUI: fertilizer tooltip and working-area highlight modes](docs/images/gui_tooltip.png)

![Four augments](docs/images/augments.png)

![Front panel states](docs/images/panel_states.png)

![Three working layers](docs/images/three_layers.png)

![IC2 crop sticks with rubber reed](docs/images/ic2_crop_sticks.jpg)

## Сборка

```
gradlew build
```

Нужен JDK 17+. Готовый мод: `build/libs/thermalharvest-1.1.0.jar`.

Для сборки нужны jar-файлы Thermal Expansion, Thermal Foundation, CoFH Core, CoFH World, Redstone Flux, IC2, Hwyla и HEI. Положите их в папку `libs/` или создайте файл `local.properties` с путём к папке mods вашей сборки:

```
mods_dir = C:/path/to/instance/mods
```

## Лицензия

Код аддона распространяется по [лицензии MIT](LICENSE). Все текстуры нарисованы с нуля.

Thermal Expansion, Thermal Foundation и CoFH Core созданы Team CoFH и в этот проект не входят.
