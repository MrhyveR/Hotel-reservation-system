# DEFENSE - Завдання 4: Реєстрація заселення (Activity Diagram, UC-07)

**1. Що згенерував AI:** AI допоміг перевірити специфікацію уточнювальними питаннями та згенерував PlantUML Activity-діаграму процесу `UC-07` в три кроки: за початковою спекою, після уточнення критеріїв і після рев'ю.

**2. Топ-3 розбіжності, які я знайшов і виправив** (spec.md ↔ вихід AI):

| # | Що було не так (проти якого пункту `spec.md`) | Мій слід (промпт / фідбек / дод. spec) | Виправлення (коміт) |
|---|---|---|---|
| 1 | `getPeriod()` і `currentDate()` виконано послідовно - відсутня паралельна гілка (проти `AC-3`) | `Lab4/AI/2-prompt.md` · уточнено `AC-3` у `Lab4/spec.md` | `2a01e1a` |
| 2 | Повідомлення без UML-сигналів (`output`/`input`), немає поведінки при таймауті (проти `AC-4`) | `Lab4/AI/2-prompt.md` · уточнено `AC-4` у `Lab4/spec.md` | `2a01e1a` |
| 3 | Перефразовані назви замість контракту Lab 3 `registerCheckIn`/`checkedIn`/`rejected` і без `REQ-17`/`REQ-18` (проти `AC-5`) | `Lab4/AI/2-prompt.md` · уточнено `AC-5` у `Lab4/spec.md` | `2a01e1a` |

**Виправлено після рев'ю:**

| # | Що було не так | Мій слід | Виправлення (коміт) |
|---|---|---|---|
| 4 | Ромб таймауту стояв до приймання запиту сервісом; очікування відповіді не було показано (проти `AC-4`) | `Lab4/AI/3-prompt.md` · переглянуто `AC-4` у `Lab4/spec.md` | `800eaa3` |
| 5 | Дії рівня коду (`getStatus()`, `getPeriod()`, `currentDate()`, `changeStatus()`) і доріжка `Booking` (сутність ER) замість рівня процесу (проти `AC-5`) | `Lab4/AI/3-prompt.md` · переглянуто `AC-5`, `Lab4/adr/0004-process-level-actions-and-time-event.md` | `800eaa3`, `84e3e91` |
| 6 | Штучний `fork` для `getPeriod()`, `currentDate()` (в `sc-16`/`sc-18` вони послідовні) (проти `AC-3`) | `Lab4/AI/3-prompt.md` · переглянуто `AC-3` | `800eaa3` |

**3. Ключові рішення, структура кроків і спірні місця:**
* **Форма (`Lab4/adr/0001-activity-diagram-over-bpmn-and-fsm.md`):** обрано PlantUML Activity замість BPMN (надлишковий XML) і FSM (немає swimlanes і `fork/join`).
* **Обсяг (`Lab4/adr/0002-scope-uc07-and-sequence-alignment.md`):** процес обмежено `UC-07`, щоб досягти відповідності повідомленням `sc-16…sc-18` із Завдання 3; інші UC винесено в `Out of Scope`.
* **Спірні місця, (`Lab4/adr/0003-parallel-read-and-timeout-handling.md`):** порядок перевірок зберіг швидку відмову за `REQ-17` до читання періоду (`SC-17`); `fork/join` застосовано до `getPeriod()` і `currentDate()`; гілка `ні / таймаут` стояла одразу після `registerCheckIn(bookingId)`.
* **Спірні місця, (`Lab4/adr/0004-process-level-actions-and-time-event.md`):** діаграма переведена на рівень процесу з двома доріжками (`Receptionist`, `BookingService`); після `registerCheckIn(bookingId)` - `fork`: обробка в `BookingService`, очікування в `Receptionist` із подією часу (таймаут). Штучний `fork` для читання періоду й дати прибрано. Повтор після таймауту безпечний завдяки `REQ-17`, а `checkedIn`/`rejected` завершують процес на боці `BookingService` без очікування ack. Таймаут і `fork` є розширенням Lab 4 (Lab 3 без змін, `audit.md`, D1).

**4. Перевірка:**
* Звірка `Lab4/spec.md` ↔ `Lab4/diagrams/checkin-process.puml` ↔ `sc-16…sc-18` (Завдання 3): повідомлення `registerCheckIn`, `checkedIn`, `rejected` і 3 сценарії збігаються, недосяжних станів немає; розбіжності рівня деталізації й розширення Lab 4 записано як D1-D3.
* Відтворення рендеру: `plantuml Lab4/diagrams/checkin-process.puml` → оновлений читабельний `Lab4/diagrams/diagram.png` без помилок парсингу.
