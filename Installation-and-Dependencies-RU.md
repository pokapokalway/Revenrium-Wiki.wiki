> 🌐 **Language:** **Русский** | [English](Installation-and-Dependencies-EN) · [← Главная](Home)

# Установка, зависимости и управление

Все моды линейки **Revenrium** созданы для **Minecraft `1.21.1`** на загрузчике **NeoForge `21.1.256+`** (Java 21).

---

## Матрица зависимостей по каждому моду

| Мод | Mod ID | Версия | Обязательные зависимости | Опциональные интеграции |
| :--- | :--- | :---: | :--- | :--- |
| **Revenrium Core** | `revenrium_core` | `2.0.2` | Minecraft `1.21.1`, NeoForge `21.1.256+` | — |
| **Revenrium: The Regular Guys** | `revenrium_regulars` | `1.1.0` | `revenrium_core >= 2.0.2`, **Curios API** `>= 9.5.1+1.21.1`, **Pehkui** `>= 3.8.0` | **HBM's NTM** (`hbm`, техно-рецепты и HE-энергия), **NuclearCraft** (`nuclearcraft`), **JEI**, **Jade** |
| **Revenrium: Scandinavia** | `revenrium_scandinavia` | `1.0.0` | `revenrium_core >= 2.0.2` *(обязательно `2.0.2+` из-за API звука ветра)* | **JEI**, **Jade** |

---

## Что нужно скачать из сторонних модов

### Обязательно
1. **NeoForge `21.1.256+`** для Minecraft `1.21.1`
2. **Curios API `9.5.1+1.21.1`** — слоты для Реакторов (торс), Веб-шутеров (руки) и Ожерелья Пантеры.
3. **Pehkui `3.8.0+`** — изменение размеров Человека-муравья, Осы, дисков Пима и Халка.

### Рекомендуемые (опциональные)
- **HBM's Nuclear Tech Mod (NTM: Decentralized Edition)** — переключает техно-линию Железного человека и Чёрной Пантеры на сложные промышленные рецепты и питание HE (`5 HE = 1 FE`).
- **JEI** и **Jade** — отображают рецепты крафта и прогресс работы машин.

---

## Основные клавиши управления

| Клавиша | Мод | Действие |
| :---: | :--- | :--- |
| **`G`** | `revenrium_core` | Открыть/закрыть окно суперсил и дерева прокачки *(привязка клавиш к способностям — ЛКМ по слоту, сброс — `Backspace`)* |
| **`H`** | `revenrium_core` | Настройки внешнего вида HUD (позиции, масштаб, прозрачность полосок и панели способностей) |
| *не назначена* | `revenrium_core` | Тихая блокировка активации способностей |
| **`K`** | `revenrium_regulars` | Картриджи Веб-шутеров |
| **`V`** | `revenrium_regulars` | Человек-паук: переключение **Органика ↔ Гаджеты** *(после ритуала «Второй укус»)* |
| **`Left Alt` (2 с)** | `revenrium_regulars` | Колесо режимов паутины (Веб-шутеры) |
| **`G` / `B`** | `revenrium_regulars` | Соколиный Глаз: Колесо стрел / Следующая стрела |

---

## Сводка административных команд

- **Ядро (`revenrium_core`)**: `/revenrium addpower`, `/revenrium removepower`, `/revenrium ability unlock|lock`, `/cd reset`, `/revenrium time global|stop|resume|zone|entity|immune|info`
- **The Regular Guys (`revenrium_regulars`)**: `/revenrium spiderman unique|web|organic <grant|revoke|toggle|ritual>`, `/ironman hydrogen|reactor`, `/blackpanther kinetic`
- **Scandinavia (`revenrium_scandinavia`)**: `/mjolnir [axe]`, `/thorquest`, `/lokiquest`, `/nidavellir`
