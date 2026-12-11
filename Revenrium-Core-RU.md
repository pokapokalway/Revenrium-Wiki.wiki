> 🌐 **Language:** **Русский** | [English](Revenrium-Core-EN) · [← Главная](Home)

# Revenrium Core (`revenrium_core` `2.0.2`)

Базовое ядро всей вселенной **Revenrium**. Реализует систему суперсил и деревьев прокачки, настраиваемый HUD, движок лучей/молний/полётов/магии, глобальное управление временем, систему сывороток, вибраниум, сталь, Суперсолдата (Капитана Америку) и тренировочных манекенов.

---

## Основные системы ядра

1. **Деревья суперсил (`G`)**: привязка клавиш к каждой способности (ЛКМ по способности, сброс — `Backspace`), покупка уровней за опыт и/или предметы (в Креативе бесплатно), сохранение прогресса при временном снятии силы (например, Камней Бесконечности).
2. **Настраиваемый HUD (`H`)**: перетаскивание полосок (`hulk_rage`, `spider_hud`, `panther_kinetic`, `ironman_reactor`, `thor_charge`, `strange_cast` и др.), масштаб `0.1x–2.0x`, прозрачность `0–100%`, тихая блокировка способностей.
3. **Управление временем (`/revenrium time`)**: замедление, ускорение (`0.0–10.0x`) и полная остановка времени глобально, в зонах или для отдельных существ; урон по замороженным целям накапливается и проходит серией при возобновлении времени.
4. **Система сывороток и зелий**:
   - **Зелье утраты (`revenrium_core:loss`, 3:00)**: варится из *Неловкого зелья* + *Зачарованная книга (Проклятие утраты)* (по 1 бутылочке за раз). Полностью **блокирует любое лечение**.
   - **Зелье сопротивления лазерам (`revenrium_core:laser_resistance`, 3:00)**: *Зелье огнестойкости* + *Сгусток магмы*. Полная защита от лазерных лучей модов Revenrium.
   - **Зелье сопротивления молниям (`revenrium_core:lightning_resistance`, 3:00)**: *Зелье сопротивления лазерам* + *Звезда Незера*. Полная защита от молний и лучей молний.

---

## Блоки и предметы (`revenrium_core`)

### Руды, металлы и механизмы

| Иконка | Название / ID | Рецепт / Получение | Назначение и характеристики |
| :---: | :--- | :--- | :--- |
| <img src="images/icons/revenrium_core/vibranium_ore.png" width="28" height="28"> | **Вибраниумовая руда**<br>`revenrium_core:vibranium_ore` | Генерация **только в саваннах** (`Y -32..32`, 1 жила/чанк, размер 6). Алмазная кирка+. | Дропает `raw_vibranium` (работает Удача). |
| <img src="images/icons/revenrium_core/deepslate_vibranium_ore.png" width="28" height="28"> | **Глубинная вибраниумовая руда**<br>`revenrium_core:deepslate_vibranium_ore` | Генерация в глубинном сланце саванн (`Y -32..32`). Алмазная кирка+. | Дропает `raw_vibranium` (работает Удача). |
| <img src="images/icons/revenrium_core/raw_vibranium.png" width="28" height="28"> | **Необработанный вибраниум**<br>`revenrium_core:raw_vibranium` | Добыча из вибраниумовой руды. | Переплавляется в `vibranium_ingot`. |
| <img src="images/icons/revenrium_core/vibranium_ingot.png" width="28" height="28"> | **Слиток вибраниума**<br>`revenrium_core:vibranium_ingot` | Печь (`200t`, `1.0 XP`) или Плавильня (`100t`) из `raw_vibranium` или руды. | Основной металл для щита, костюма Капитана Америки, Чёрной Пантеры, Синтезатора сывороток и т.д. |
| <img src="images/icons/revenrium_core/steel_ingot.png" width="28" height="28"> | **Стальной слиток**<br>`revenrium_core:steel_ingot` | Бесформенный: `1× Железный слиток` + `1× Уголь/Древесный уголь` → `1` (или из `steel_block` → `9`). | Материал для стальной брони, механизмов и техно-ветки. |
| <img src="images/icons/revenrium_core/steel_block.png" width="28" height="28"> | **Стальной блок**<br>`revenrium_core:steel_block` | Верстак `3×3` из `9× steel_ingot` → `1`. | Хранение стали, крафты. |
| <img src="images/icons/revenrium_core/serum_synthesizer.png" width="28" height="28"> | **Синтезатор сывороток**<br>`revenrium_core:serum_synthesizer` | `SVS / VBV / SVS` (`S`=сталь, `V`=вибраниум, `B`=бочка). | Ставится **прямо на горящую печь/плавильню/коптильню**. ПКМ заложить **2× Зачарованное золотое яблоко** + **1× Зелье утраты** → через **30 с (600t)** собрать пустой бутылочкой `super_soldier_serum`. |

### Сыворотка, шприцы и ткани

| Иконка | Название / ID | Рецепт / Получение | Назначение |
| :---: | :--- | :--- | :--- |
| <img src="images/icons/revenrium_core/needle.png" width="28" height="28"> | **Игла**<br>`revenrium_core:needle` | `N / N` (`2× Железный самородок`) → `2`. | Компонент шприца. |
| <img src="images/icons/revenrium_core/syringe.png" width="28" height="28"> | **Шприц**<br>`revenrium_core:syringe` | Пустой: `N / G / I` (`needle`, `Стекло`, `Железный слиток`).<br>Заправленный: бесформенный `syringe` + `super_soldier_serum` (или яд паука из `Regulars`). | ПКМ вводит сыворотку, выдаёт силу (Суперсолдат / Человек-паук) и возвращает пустой шприц. |
| <img src="images/icons/revenrium_core/super_soldier_serum.png" width="28" height="28"> | **Сыворотка суперсолдата**<br>`revenrium_core:super_soldier_serum` | Синтезируется в `serum_synthesizer` (`2× Зач. золотое яблоко` + `1× Зелье утраты`, 30 с). | Заправляется в пустой шприц для получения силы **Суперсолдата**. |
| <img src="images/icons/revenrium_core/red_fabric.png" width="28" height="28"> <img src="images/icons/revenrium_core/blue_fabric.png" width="28" height="28"> <img src="images/icons/revenrium_core/white_fabric.png" width="28" height="28"> <img src="images/icons/revenrium_core/black_fabric.png" width="28" height="28"> | **Цветные ткани (16 цветов)**<br>`revenrium_core:<color>_fabric` | `SW / WS` (`2× Нить` + `2× Шерсть цвета`) → **8 шт.**; либо перекраска `white_fabric` + краситель (`1→1` или `8→8`), отбеливание белым красителем. | Все 16 цветов (`white`, `light_gray`, `gray`, `black`, `brown`, `red`, `orange`, `yellow`, `lime`, `green`, `cyan`, `light_blue`, `blue`, `purple`, `magenta`, `pink`). Используются для костюмов героев. |

### Оружие и броня

| Иконка | Название / ID | Рецепт | Характеристики и особенности |
| :---: | :--- | :--- | :--- |
| <img src="images/icons/revenrium_core/vibranium_shield.png" width="28" height="28"> | **Вибраниумовый щит**<br>`revenrium_core:vibranium_shield` | `IVI / VSV / IVI` (`I`=железо, `V`=вибраниум, `S`=сталь). | Прочность `1024` (починка вибраниумом). Работает одновременно как **Щит** и **Алмазный меч** (`7` урона, скорость `1.6`, размашистая атака). Блок отражает снаряды назад (`-1.2x`), **отражает лазеры** по взгляду и вызывает ударную волну `15` блоков при ударе Мьёльниром/Громсекирой. |
| <img src="images/icons/revenrium_core/steel_helmet.png" width="28" height="28"> <img src="images/icons/revenrium_core/steel_chestplate.png" width="28" height="28"> <img src="images/icons/revenrium_core/steel_leggings.png" width="28" height="28"> <img src="images/icons/revenrium_core/steel_boots.png" width="28" height="28"> | **Стальная броня**<br>`steel_{helmet,chestplate,leggings,boots}` | Классические рецепты брони из `steel_ingot`. | Защита `3 / 7 / 5 / 3` (итого `18`), твёрдость `1.0`, прочность `264 / 384 / 360 / 312`. База для сборки Марк 1 в `Regulars`. |
| <img src="images/icons/revenrium_core/captain_america_chestplate.png" width="28" height="28"> <img src="images/icons/revenrium_core/captain_america_leggings.png" width="28" height="28"> <img src="images/icons/revenrium_core/captain_america_boots.png" width="28" height="28"> | **Костюм Капитана Америки (3 части, без шлема)**<br>`captain_america_{chestplate,leggings,boots}` | Грудь: `BVB / RWR / BSB`<br>Штаны: `BSB / B B / V V`<br>Ботинки: `RVR / S S`<br>(`B/R/W`=ткани, `V`=вибраниум, `S`=сталь) | Защита `8 / 6 / 3`, твёрдость `3.0`, сопротивление отбрасыванию `0.05`, прочность `592 / 555 / 481`, починка вибраниумом. 3D-модель. |

### Манекены (Креатив / `/give`)

| Иконка | Предметы | Описание |
| :---: | :--- | :--- |
| <img src="images/icons/revenrium_core/dummy_remover.png" width="28" height="28"> | **Удалитель манекенов** (`dummy_remover`) | ПКМ мгновенно удаляет любого манекена. |
| <img src="images/icons/revenrium_core/dummy_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_shield_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_attacker_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_blocker_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_laser_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_bow_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_chain_spawn_egg.png" width="28" height="28"> <img src="images/icons/revenrium_core/dummy_lightning_spawn_egg.png" width="28" height="28"> | **8 яиц призыва манекенов** (`dummy_*_spawn_egg`) | Обычный, со щитом, атакующий (`4` урона), блокирующий (отражает снаряды/лазеры), лазерный (`6` урона, 32м), лучник (`3` урона), цепная молния (`6` урона, 5 прыжков), молния (`6` урона). Показывают всплывающий урон (`200 HP`, мгновенный отхил, ПКМ пустой рукой — поворот на 90°). |

---

## Силы и персонажи (`revenrium_core`)

### 1. Суперсолдат (`revenrium_core:super_soldier`)
- **Получение:** ввести себе `syringe` с `super_soldier_serum`.
- **Врождённые пассивки:** Сопротивление II, Сила I, Скорость I, Прыгучесть I, **полный иммунитет к урону от падения**.

| Ветка | Способность (`ID`) | Тип | Цена (уровни XP) | КД | Эффект и точные цифры |
| :--- | :--- | :---: | :---: | :---: | :--- |
| Защита | **Несокрушимая стойкость** (`resistance_3`) | Пасс. | `15` | — | Повышает Сопротивление до **III**. |
| Защита | **Рывок** (`dash`) | Акт. | `17` | `15 с` | Рывок вперёд (`2.4`), сбрасывает падение. **Приземление супергероя:** приземление с зажатым `Shift` и поднятым `vibranium_shield` подбрасывает до 40 блоков вокруг и наносит **6.0 урона** + отбрасывание в радиусе `4` блоков. |
| Защита | **Быстрые руки** (`haste_1`) | Пасс. | `19` | — | Спешка **I**. |
| Защита | **Рикошет щита** (`shield_barrage`) | Акт. | `21` | `15 с` | Требует `vibranium_shield` в руке. Бросок щита (`30м`), рикошет до **5 целей** (**8.0 урона** + отбрасывание каждой), также бьёт врагов на обратном пути. `Shift+ПКМ` — досрочный возврат. |
| Атака | **Возврат щита** (`shield_return`) | Акт. | `15` | `10 с` | Требует `vibranium_shield`. Бросок по 1 цели с **до 5 отскоков от стен** (`30м`, **8.0 урона**). |
| Атака | **Сила II** (`strength_3`) | Пасс. | `17` | — | Повышает Силу до **II**. |
| Атака | **Восстановление I / II** (`regeneration_1` / `_2`) | Пасс. | `19` / `21` | — | Регенерация **I** → **II**. |
| Ловкость | **Быстрее ветра** (`speed_2`) | Пасс. | `15` | — | Повышает Скорость до **II**. |
| Ловкость | **Прыжок без границ** (`jump_boost_2`) | Пасс. | `17` | — | Повышает Прыгучесть до **II**. |
| Ловкость | **Жизненная сила I / II** (`extra_hearts_1` / `_2`) | Пасс. | `19` / `21` | — | `+6 HP` (+3 сердца) за каждый уровень (итого `+6` сердец). |
| Финал | **Достоен.** (`worthy`) | Пасс. | `35` *(треб. 3 финала веток)* | — | Позволяет поднимать **Мьёльнир** и открывает 3 способности молота в аддоне [Scandinavia](Revenrium-Scandinavia-RU) (`Подозвать молот`, `Раскрутить и бросить`, `Молния из молота`). |

### 2. Speed Force (`revenrium_core:speed_force`)
- **Получение:** только командой `/revenrium addpower revenrium_core:speed_force`.
- **Способность `speed_force` (Перекл., 20 уровней):** колёсико мыши меняет скорость от ур. 1 (`+50%` скорости) до ур. 20 (`+1000%` / `11×` скорости). Высота шага растёт до `5.0` блоков; Спешка I/II/III на ур. `2 / 5 / 10`; с **ур. 5+** — бег по воде и лаве, иммунитет к падению и тушение огня.
