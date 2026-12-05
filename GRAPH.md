# Граф: правила и сценарии

[README](README.md)

🟢 **Обычный** — допустимое действие или штатное поведение. 🩷 **Отрицательный** — попытка нарушить правило, неверный ввод или отказ/прерывание.

**Цвет не показывает успех или баг.** Результат указан отдельно. ПЛАН означает, что выполнение не подтверждено; АНАЛИЗ КОДА — статическую запись; ТЕСТ В КОДЕ — наличие assertions без заявления о свежем запуске.

**Normal (green) / negative (pink) describe scenario kind, not pass/fail.** Planned branches are not executed coverage. Original evidence and CI scope remain unchanged.

[PNG](docs/assets/boundary-matrix-graph.png) · [SVG](docs/assets/boundary-matrix-graph.svg) · [Obsidian Canvas](docs/assets/boundary-matrix-graph.canvas?raw=true) · [ZIP](docs/assets/boundary-matrix-graph.zip?raw=true)

## Obsidian

Скачай ZIP и распакуй. В Obsidian выбери **Open folder as vault / Открыть папку как хранилище**, затем открой `boundary-matrix-graph.canvas`. Ветки и карточки можно двигать. Изменение расположения не меняет результаты. В Canvas использованы обычные текстовые карточки и связи; плагины не требуются.

## Правила и сценарии

| Раздел / правило | 🟢 Обычный | 🩷 Отрицательный | Записанный результат правила |
| --- | --- | --- | --- |
| SCOPE / [target_commit](#target_commit) | Поле target_commit заполнено<br>**АНАЛИЗ** | Поле target_commit отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| SCOPE / [scope_source](#scope_source) | Поле scope_source заполнено<br>**АНАЛИЗ** | Поле scope_source отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| SCOPE / [configuration_evidence](#configuration_evidence) | Поле configuration_evidence заполнено<br>**АНАЛИЗ** | Поле configuration_evidence отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| REACHABILITY / [external_actor_reachability](#external_actor_reachability) | Поле external_actor_reachability заполнено<br>**АНАЛИЗ** | Поле external_actor_reachability отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| REPRODUCTION / [green_test](#green_test) | Поле green_test заполнено<br>**АНАЛИЗ** | Поле green_test отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| REPRODUCTION / [red_test](#red_test) | Поле red_test заполнено<br>**АНАЛИЗ** | Поле red_test отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| REPRODUCTION / [branch_reached](#branch_reached) | Поле branch_reached заполнено<br>**АНАЛИЗ** | Поле branch_reached отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| REPRODUCTION / [independent_oracle](#independent_oracle) | Поле independent_oracle заполнено<br>**АНАЛИЗ** | Поле independent_oracle отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| IMPACT / [production_equivalent](#production_equivalent) | Поле production_equivalent заполнено<br>**АНАЛИЗ** | Поле production_equivalent отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |
| IMPACT / [impact_evidence](#impact_evidence) | Поле impact_evidence заполнено<br>**АНАЛИЗ** | Поле impact_evidence отсутствует или пусто<br>**АНАЛИЗ** | Наличие проверки в исходном коде; не новый результат запуска. |

## target_commit

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле target_commit заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле target_commit отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## scope_source

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле scope_source заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле scope_source отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## configuration_evidence

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле configuration_evidence заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле configuration_evidence отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## external_actor_reachability

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле external_actor_reachability заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле external_actor_reachability отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## green_test

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле green_test заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле green_test отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## red_test

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле red_test заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле red_test отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## branch_reached

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле branch_reached заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле branch_reached отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## independent_oracle

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле independent_oracle заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле independent_oracle отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## production_equivalent

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле production_equivalent заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле production_equivalent отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## impact_evidence

**Правило:** Required nonempty field. Evidence validity still needs human review.

**Записанный результат / статус:** Наличие проверки в исходном коде; не новый результат запуска.

[Исходная строка](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

### 🟢 Обычный

Поле impact_evidence заполнено

**Ожидаем:** Поле проходит проверку наличия; смысл доказательства проверяет человек.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)
### 🩷 Отрицательный

Поле impact_evidence отсутствует или пусто

**Ожидаем:** Presence gate не допускает неполную запись к report_ready.

**Основание:** АНАЛИЗ

**Результат:** Проверка наличия поля следует из evidence_gate.py. Значение доказательства требует человеческой проверки; новый прогон этой ветки не заявлен.

- [Подтверждающая запись](https://github.com/Keedz1Off/solidity-audit-agent/blob/208bcda419c014bd05f89d2173aa418c65ffb171/evidence_gate.py)

**Ограничения:** See original scope and evidence; this is a presentation update.

## Обновление

Источником представления служит `docs/graph-scenarios.json`. Исходные матрицы и исторические измерения при перерисовке не меняются.

```sh
python scripts/render_boundary_graph.py
python scripts/render_boundary_graph.py --check
```
