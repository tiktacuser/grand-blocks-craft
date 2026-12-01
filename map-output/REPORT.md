# Отчёт: карта Майами для Grand Blocks Craft

Дата: 2026-12-01. Готовые файлы: `map-output/world.zip`, `map-output/plugin-data/`, этот отчёт.

## 1. Параметры

| Параметр | Значение |
|---|---|
| bbox (min_lat,min_lon,max_lat,max_lon) | `25.755,-80.215,25.790,-80.180` |
| Масштаб | `1` блок = 1 м |
| Проекция | `local` |
| Уровень земли | `-62` (`--ground-level -62`) |
| Размер мира | 3504 × 3891 блоков |
| Arnis | v3.5.0 (commit `568919c`, релиз 2026-11-19) |
| Paper | 26.3 build 272 (официальный `fill.papermc.io`, sha256 сверен) |
| Java / Maven | Temurin 25.0.5 / 3.9.9 |

## 2. Точные команды

### Мир (Arnis)

```
/tmp/opencode/arnis-bin/arnis-linux \
  --bbox 25.755,-80.215,25.790,-80.180 \
  --output-dir work/world \
  --scale 1 --projection local --mode geo-only --ground-level -62 \
  --osm-pbf geofabrik --save-json-file work/arnis-osm.json \
  --map-preview --no-update-check --no-cache-sweep \
  --threads 6 --progress json
```

Тайл-архив Arnis и его Overpass-фолбэк не ответили по таймауту, поэтому использован штатный флаг
`--osm-pbf geofabrik` (PBF Флориды, 662 МБ) — тот же Arnis, без Overpass. Результат:
`work/world/Arnis World 1/` — 53 680 чанков, 56 файлов `.mca` (221 МБ), `level.dat`, превью карты;
`{"type":"done","chunks":53680,"peak_rss_mb":3306,"wall_s":417}`.

### Данные плагина (`tools/osm_city.py`)

Данные взяты из **того же** прогона Arnis, чтобы OSM-снимок совпадал с миром блок в блок:

```
cp work/arnis-osm.json work/raw.json
python3 tools/osm_city.py \
  --bbox 25.755,-80.215,25.790,-80.180 \
  --scale 1 --projection local \
  --out work/gbc-data --input work/raw.json
```

### Проверка совмещения

```
work/venv/bin/python work/check_alignment.py \
  --world "work/world/Arnis World 1" \
  --data work/gbc-data \
  --report work/alignment.json
```

### Пробный сервер (этап 6)

Плагин: `mvn -q package` → `target/GrandBlocksCraft-0.1.0.jar` (355 КБ).
Paper 26.3-272 запускался с `-Xms2G -Xmx4G -XX:+UseG1GC`, `--nogui`, мир скопирован как `world`,
данные — в `plugins/GrandBlocksCraft/`. Скрипт: `work/run_server.sh`, лог: `work/server.log`.

## 3. Проекция: правка не потребовалась

В Arnis v3.5.0 (`work/arnis-src/`):

- `src/coordinate_system/transformation.rs:44` — `let scale_factor_z: f64 = scale_factor_z.floor() * scale;`
  (аналогично `scale_factor_x` строкой выше): размеры мира — `floor(метры) * scale`;
- `src/coordinate_system/transformation.rs:140-145` — локальная проекция:
  `rel_x = (lon - min_lon) / len_lon`, `rel_z = 1 - (lat - min_lat) / len_lat`,
  затем `x = (rel_x * scale_factor_x) as i32`, `z = (rel_z * scale_factor_z) as i32`
  (усечение к нулю, а не округление);
- `src/projection/web_mercator.rs:53-61` — Web Mercator (`x_for_lon`, `z_for_lat`), нужен только
  для режима `web_mercator`.

`tools/osm_city.py:61-71` считает ровно так же: северо-западный угол bbox — начало координат,
X растёт на восток, Z на юг, тот же `floor(...) * scale`. Численная сверка 100 000 точек:
максимальное расхождение 1 блок (у Arnis усечение `i32`, у скрипта — округление до 0,01);
это и подтвердил этап 4 (лучший сдвиг 0,0). **Проекцию в `osm_city.py` не менял.**

## 4. Что изменено в `tools/osm_city.py`

Все правки точечные, проекция и формат данных не тронуты.

1. **`--overpass-url` и повторные запросы** (строки ~234, 246-275).
   *Было:* один запрос к жёстко заданному `overpass-api.de`, любая ошибка — падение.
   *Стало:* URL можно переопределить, при 429/500/502/503/504 и сетевых ошибках — до 4 попыток
   с паузой 30/60/90 с. В финальном прогоне не понадобилось (данные из Arnis), но команда из ТЗ
   теперь устойчива к перегрузке Overpass.

2. **`center`/`bounds` по узлам way** (строки ~373-383).
   *Было:* для way брались только `center`/`bounds` из ответа Overpass, иначе объект пропускался.
   *Стало:* если их нет, рамка и центр считаются по узлам линии.
   *Почему:* `arnis --save-json-file` при `--osm-pbf` пишет way **без** `center`/`bounds`
   (проверено: 21 040 way, `center` — 0, `bounds` — 0). Без правки все заведения-здания
   (банки, магазины, кафе) были бы потеряны.

3. **Отбрасывание рёбер за пределами мира** (строки ~284-290, 326-327, 347-350).
   *Было:* в граф попадали все way из JSON целиком.
   *Стало:* ребро отбрасывается, если оба его конца дальше 2 блоков от прямоугольника мира;
   в `roads.json` остаются только узлы, использованные рёбрами.
   *Почему:* JSON Arnis содержит целые линии через весь штат (South Dixie Highway и т.п.) —
   8 192 узла и ~12,5 тыс. рёбер были далеко за bbox, и 105 из 300 пробных точек проверки
   оказывались вне мира. После правки вне мира осталось 2 точки из 300 (допуск на краевые узлы),
   а число рёбер уменьшилось с 55 282 до 42 779. Дороги внутри города не затронуты.

Для проверки использованы материалы блоков Arnis: `src/element_processing/highways.rs:349`
(`DEFAULT_ROAD_MIX = [GRAY_CONCRETE_POWDER, CYAN_TERRACOTTA]`) и
`src/element_processing/surfaces.rs:12` (`CYCLEWAY_MIX = [RED_TERRACOTTA, RED_TERRACOTTA, RED_CONCRETE]`).

## 5. Статистика данных

| Файл | Содержимое |
|---|---|
| `roads.json` | **36 634 узла, 42 779 рёбер** (4,1 МБ) |
| `regions/osm.yml` | **145 зон**: bank 18, store 27, food 40, clothes 15, police 12, garage 10, fuel 8, gym 8, hospital 5, cars 2 |
| `regions/spawns.yml` | **826 точек** |
| `regions/races.yml` | **6 гонок** |
| `heists.yml` | **3 ограбления**, у каждого 4 точки `scout` |

## 6. Совмещение (этап 4)

Методика: 300 случайных точек на рёбрах `roads.json` (интерполяция между узлами), верхний твёрдый
блок колонки читается прямо из `.mca` (`anvil-parser2`, DataVersion 4189); дорожными считаются
блоки из `DEFAULT_ROAD_MIX`, тротуары, покрытия `surface=*` и велодорожки Arnis. Перебор сдвигов
dx/dz от −16 до +16. Заведения и спавны: в радиусе 3 блоков должна быть твёрдая поверхность
около уровня земли (−62 ± 3), не вода и не крыша. Критерии не ослаблялись.

| Проверка | Результат | Критерий |
|---|---|---|
| Дороги без сдвига | **91,9 %** (274/298 точек внутри мира) | ≥ 85 % ✅ |
| Лучший сдвиг | **(0, 0)**, 91,9 % | (0,0) или ±1 ✅ |
| Соседние сдвиги | (−1,0) 90,9 %, (0,±1) 90,3 %, (1,0) 89,9 % | — |
| Только автомобильные рёбра | 91,9 % | — |
| Заведения, выборка 50 | **96,0 %** (48/50) | ≥ 90 % ✅ |
| Заведения, все 145 | **97,2 %** (141/145) | ≥ 90 % ✅ |
| Точки появления | **97,1 %** (802/826) | ≥ 90 % ✅ |
| Точки разведки ограблений | **100 %** (12/12) | на улице ✅ |

По типам заведений: bank 18/18, store 27/27, clothes 15/15, fuel 8/8, garage 10/10, gym 8/8,
cars 2/2, food 39/40, police 10/12, hospital 4/5.

Промахи дорог (24 из 298) — почти все это кроны деревьев и навесы **над** дорогой, то есть дорога
под ними есть: `oak_leaves` 6, `mangrove_leaves` 3, `jungle_leaves` 3, `iron_bars` 2,
`birch_leaves`/`cherry_leaves` и единичные плиты/кирпич. Примеры:
`(647.3, 581.8) mangrove_leaves y=-57`, `(2802.7, 1197.1) stone_brick_slab y=-57`,
`(2258.1, 2807.8) iron_bars y=-55`, `(799.2, 3769.1) birch_leaves y=-53`.

Все 4 промахнувшихся заведения (точку входа стоит поправить в игре командой `/gbc pos`):

| Зона | Название | point | Верхний блок |
|---|---|---|---|
| `food_n14190528506` | Кафе «Пальмира» №4 | (1890, 1118) | smooth_stone, y=−36 (крыша) |
| `hospital_w435541446` | Больница «Св. Марии» | (429, 1464) | calcite, y=−21 (крыша) |
| `police_n367824529` | Участок «Центральный» | (2665, 60) | gravel, y=−56 (выше земли) |
| `police_n367824535` | Участок «Береговой» №3 | (1481, 112) | cyan_terracotta, y=−54 (эстакада) |

Промахи спавнов (24 из 826, 2,9 %) — точки в кронах или на крышах: например
`(304, 3694) cherry_leaves`, `(2822, 489) smooth_stone`, `(2575, 2803) daylight_detector`,
`(2647, 1640) gravel`, `(468, 904) birch_leaves`. Плагин сам ставит высоту по земле, но если
колонка занята кроной, игрок может оказаться на листве — такие точки лучше проверить в игре.

**Вывод: все критерии этапа 4 выполнены.** Постоянного сдвига нет, генератор и мир совпадают.

## 7. Пробный запуск сервера (этап 6)

Выдержка из `work/server.log` (чистый запуск):

```
[11:59:22 INFO]: [GrandBlocksCraft] Enabling GrandBlocksCraft v0.1.0
[11:59:24 INFO]: [GrandBlocksCraft] Регионов загружено: 145
[11:59:25 INFO]: [GrandBlocksCraft] Дорожный граф: 36634 узлов
[11:59:25 INFO]: [GrandBlocksCraft] Точек появления: 826
[11:59:25 INFO]: [GrandBlocksCraft] Моделей машин: 3
[11:59:25 INFO]: [GrandBlocksCraft] Скины: [citizen=0, police=0]
[11:59:25 INFO]: [GrandBlocksCraft] Гонок: 6
[11:59:25 INFO]: [GrandBlocksCraft] Крупных ограблений: 3
[11:59:26 INFO]: [GrandBlocksCraft] Grand Blocks Craft запущен, модулей: 11
[11:59:27 INFO]: Done (22.056s)! For help, type "help"
[11:59:32 INFO]: Stopping server
[11:59:32 INFO]: [GrandBlocksCraft] Disabling GrandBlocksCraft v0.1.0
```

WARN/ERROR от GrandBlocksCraft нет. Paper при первом запуске мигрировал мир Arnis
(DataVersion 4189 → 5023) в новую раскладку `world/dimensions/minecraft/overworld/region/`
(65 файлов `.mca`); именно этот сохранённый мир и упакован в `world.zip`.

## 8. Известные проблемы и ручные действия

- **4 точки заведений** из таблицы выше стоят на крыше/эстакаде — поправить `/gbc pos` в игре.
- **24 точки спавна** (2,9 %) попали в кроны/на крыши — выборочно проверить и поправить
  `regions/spawns.yml` или удалить лишние.
- **24 промаха дорог** — навесы и листья над дорогой; сама дорога на месте, трафик не страдает.
  Если нужен «чистый» процент, можно убрать кроны над дорогами, но это меняет внешний вид мира.
- `roads.json` содержит 2 краевых узла в пределах ±2 блоков от мира — допуск на узлы,
  обрезанные по bbox; на трафик не влияет.
- Из 18 банков OSM в `heists.yml` автоматически выбраны 3; точки `scout` проверены (12/12 на земле),
  но входы в банки стоит один раз проверить в игре.
- Данные плагина и мир получены из одного снимка OSM (PBF Geofabrik через Arnis), поэтому
  рассинхрона из-за разных датасетов нет. При повторной генерации через Overpass возможны
  небольшие отличия версии данных.

## 9. Состав `map-output/`

```
map-output/
├── world.zip                 # 81 МБ, 739 файлов; распаковать в корень сервера как world/
│   └── world/level.dat, world/dimensions/..., world/data/...
├── plugin-data/              # содержимое plugins/GrandBlocksCraft/
│   ├── roads.json            # 4,1 МБ, 36 634 узла / 42 779 рёбер
│   ├── heists.yml            # 3 ограбления
│   └── regions/
│       ├── osm.yml           # 145 зон
│       ├── spawns.yml        # 826 точек
│       └── races.yml         # 6 гонок
└── REPORT.md
```
