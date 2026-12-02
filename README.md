# SoC style PDA statistic window

A mod for **S.T.A.L.K.E.R. Anomaly** and **G.A.M.M.A.** by Expand.

**[Download the latest version](https://github.com/expand0501/soc-style-pda/releases/latest)** · [Русский](#русский)

Brings Shadow of Chernobyl's PDA features back: a death counter that survives save loading, detailed lists behind
every statistic and read marks in the encyclopedia. An optional immersive mode shows only what your stalker could
really know.

## Features

- **Death counter** in the Statistics tab. A death still counts after you load a save.
- **Detailed lists behind every statistic** (arrow next to it, opens in the left panel, the stalker rankings stay
  visible):
  - mutants killed by kind, people killed by faction and rank, kills by weapon;
  - tasks by faction of the giver, arrivals and time per location, time slept;
  - PDAs delivered, boxes smashed, stashes, artefacts, field dressings, helicopters, wounded helped, surrenders;
  - emissions and psi-storms per location;
  - money: trade, task rewards, money found on bodies, in stashes and boxes.
- **Encyclopedia read marks**: unread articles white, read ones gray; categories with unread articles white.
- **Immersive mode** (off by default): kills count only when you saw them or searched the body, a stalker's rank
  shows after you search the body, a mutant kind only once its encyclopedia article is unlocked, hover hints tell
  where the PDA got each value. Achievements can stay or be hidden.
- **Revival System** (optional, 1.1.0+): in immersive mode "Times brought back" replaces the death counter, with a
  list of how, why you went down, who helped and where you were carried.
- Everything is set in MCM; works without MCM with the defaults.

## Installation (Mod Organizer 2)

1. Install the zip from [Releases](https://github.com/expand0501/soc-style-pda/releases) as a new mod, anywhere in
   the load order.
2. In game: MCM > SoC style PDA statistic window.

Safe to add to or remove from a running game. Kills counted before the install show as "Before this mod was
installed". Needs the modded exes (G.A.M.M.A. ships them). Replaces no game or GAMMA files.

The full manual and version history are in [`src/README_EN.txt`](src/README_EN.txt) (also inside the zip).
Changes per version: [`CHANGELOG.md`](CHANGELOG.md).

## Bug reports

Open an [issue](https://github.com/expand0501/soc-style-pda/issues) with `Anomaly\appdata\logs\xray_*.log` (with
MCM "Debug log" on if you can) and describe what you saw.

## License

[CC BY-NC-SA 4.0](LICENSE): you may share and change this mod, including in modpacks, if you credit Expand, do not
use it commercially and keep the same license.

---

## Русский

Мод для **S.T.A.L.K.E.R. Anomaly** и **G.A.M.M.A.**, автор Expand.

**[Скачать последнюю версию](https://github.com/expand0501/soc-style-pda/releases/latest)**

Возвращает возможности ПДА из «Тени Чернобыля»: счётчик смертей, который не сбрасывается при загрузке сохранения,
подробные списки у каждого показателя статистики и отметки о прочтении в справочнике. Дополнительный режим погружения
показывает только то, что ваш сталкер мог узнать на самом деле.

### Возможности

- **Счётчик смертей** на вкладке «Статистика». Смерть засчитывается и после загрузки сохранения.
- **Подробные списки у каждого показателя** (стрелка рядом, открываются в левой панели, рейтинг сталкеров остаётся на
  месте):
  - убитые мутанты по видам, люди по фракциям и рангам, убийства по оружию;
  - задания по фракциям заказчиков, посещения и время по локациям, время сна;
  - сданные КПК, разбитые ящики, тайники, артефакты, трофеи, вертолёты, раненые, сдавшиеся;
  - выбросы и пси-штормы по локациям;
  - деньги: торговля, награды за задания, деньги, найденные на телах, в тайниках и ящиках.
- **Отметки в справочнике**: непрочитанные статьи белые, прочитанные серые; разделы с непрочитанными белые.
- **Режим погружения** (по умолчанию выкл.): убийства засчитываются, только если вы их видели или обыскали тело, ранг
  сталкера виден после обыска, вид мутанта - только когда открыта его статья, подсказки говорят, откуда ПДА взял
  каждое значение. Достижения можно оставить или скрыть.
- **Revival System** (необязательно, 1.1.0+): в режиме погружения вместо счётчика смертей - «Возвращений к жизни»,
  со списком: как вас спасали, почему вы упали, кто помог и куда вас отнесли.
- Всё настраивается в MCM; без MCM работает с настройками по умолчанию.

### Установка (Mod Organizer 2)

1. Установите zip из [Releases](https://github.com/expand0501/soc-style-pda/releases) как новый мод, в любое место
   порядка загрузки.
2. В игре: MCM > Окно статистики ПДА в стиле ТЧ.

Можно ставить и удалять посреди прохождения. Убийства до установки показываются как «До установки мода». Нужны
модифицированные exe (входят в G.A.M.M.A.). Не заменяет файлы игры и GAMMA.

Полное описание и история версий - в [`src/README_RU.txt`](src/README_RU.txt) (есть и в архиве).

### Сообщения об ошибках

Откройте [issue](https://github.com/expand0501/soc-style-pda/issues) с `Anomaly\appdata\logs\xray_*.log` (по
возможности с включённым в MCM «Отладочным логом») и опишите, что произошло.

### Лицензия

[CC BY-NC-SA 4.0](LICENSE): мод можно распространять и изменять, в том числе в сборках, если указан автор (Expand),
без коммерческого использования и с той же лицензией.
