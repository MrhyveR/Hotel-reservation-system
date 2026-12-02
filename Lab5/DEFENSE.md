# DEFENSE - Завдання 5: Архітектура (Component Diagram)

**1. Що згенерував АІ.** Після опису наміру AI поставив 3 уточнювальні питання (межі зовнішніх сервісів за Lab 2, поділ сервісного шару, компактний стиль PlantUML `componentStyle rectangle`), згенерував діаграму, а після мого аудиту й уточнення критеріїв `A2..A4` у `spec.md` перегенерував компактну діаграму. Промпти та відповіді: `Lab5/AI/1-prompt.md`, `Lab5/AI/2-prompt.md`.

**2. Топ-3 розбіжності, які я знайшов і виправив (spec.md ↔ вихід AI):**

| # | Що було не так (проти якого пункту `spec.md`) | Мій слід (промпт / фідбек / дод. spec) | Виправлення (коміт) |
|---|---|---|---|
| 1 | Відсутня `Межа системи` і `Сервісний шар`, вхідний вузол акторів (`A2`) | `Lab5/AI/2-prompt.md` · уточнено `A2` у `Lab5/spec.md` | `c6da0fc` |
| 2 | Прямі звернення до `Database` і зовнішнього `Email Service` без `Data Access`, `NotificationService` та імен інтерфейсів (`A3`) | `Lab5/AI/2-prompt.md` · уточнено `A3` у `Lab5/spec.md` | `c6da0fc` |
| 3 | У блоках відсутнє трасування до ER Lab 1, `UC-01..12`, `REQ-01..29`, `sc-16..sc-18` та `UNIQUE`/`FK` у БД (`A4`) | `Lab5/AI/2-prompt.md` · уточнено `A4` у `Lab5/spec.md` | `c6da0fc` |

**3. Ключові рішення:**
- **Шаруватий модульний моноліт із 3 сервісами** (`BookingService`, `CatalogService`, `NotificationService`) та єдиним `Data Access` - забезпечує атомарність `REQ-08` і пряму відповідність до `BookingService` із Lab 3 (`Lab5/adr/0001-modular-monolith-and-service-split.md`).
- **Свідоме виключення `Payment Gateway` та `OAuth2`** - відповідає межам системи, зафіксованим у `Lab2/spec.md`, без вигадування нетрасованих модулів (`Lab5/adr/0002-scope-exclusions-payment-and-auth.md`).
- **Компактний PlantUML (`componentStyle rectangle`) + ізоляція `Email Service` через `NotificationService`** - діаграма компактна, має стек із Lab 3-Lab 4 та ізолює best-effort логіку `REQ-22` (`Lab5/adr/0003-plantuml-compact-layout-and-email-port.md`).

**4. Перевірка та інтеграція ланцюга моделей (Lab 1–Lab 5):**
- **Узгодженість моделей (`Lab5/audit.md`):** сутності Lab 1 (`Guest`, `RoomType`, `Room`, `Facility`, `Booking`) і правила унікальності (`UNIQUE (Guest.email)`, `UNIQUE (Room.room_number)`) реалізовані в `Database` через `Data Access`; сценарії `UC-01`…`UC-12` і `REQ-01`…`REQ-29` розподілені між `BookingService`, `CatalogService` та `NotificationService`; контракт Lab 3 (`sc-16`…`sc-18`, `registerCheckIn`) зафіксований у `BookingService`.
- **Відтворюваність рендеру:** `plantuml Lab5/diagrams/component-diagram.puml` -> читабельний `Lab5/diagrams/diagram.png`.