# Специфікація - Завдання 5: Архітектура (Component Diagram)

## Намір і межі системи

Описати компактну компонентну архітектуру системи (`Web UI` → `Backend API` → `Сервісний шар` → `Data Access` → `Database`) із чіткою межею системи, контрактами лише на межі та ізольованою зовнішньою інтеграцією `Email Service`.

- In Scope: Актори `Guest`, `Receptionist`, `Administrator` (`Staff`) поза межею; `Web UI` (`UC-01..12`) і `Backend API` (`IRestAPI`, порт `HTTP_in`).
- Сервіси: `BookingService` (`Booking`, `Guest`, `UC-01..04, 06..09`, `REQ-01..19, 28`, `sc-16..18`), `CatalogService` (`RoomType`, `Room`, `Facility`, `UC-10..12`, `REQ-23..27, 29`), `NotificationService` (`Booking`, `Guest.email`, `Room.room_number`, `UC-05`, `REQ-20..22`, порт `email_out`).
- `Data Access` - єдиний доступ до `Database` (`UNIQUE`, `FK`); залежність без окремого контракту.
- Зовнішня система: `Email Service` (`<<external>>`, `IEmailAPI`, `REQ-20..22`).
- Out of Scope (за `Lab2/spec.md`): `Payment Gateway`, `OAuth2 / Identity Provider`.

Нотація: PlantUML `componentStyle rectangle`, `Lab5/diagrams/component-diagram.puml` + `diagram.png`.

## Критерії прийняття

- **A1.** Є всі шари (`Web UI`, `Backend API`, `Сервісний шар`, `Data Access`, `Database`) і зовнішній `Email Service`.
- **A2.** `Межа системи` і вкладений `Сервісвний шар` відокремлюють внутрішні модулі від акторів і `Email Service` (`<<external>>`); оплати й автентифікації немає.
- **A3.** Lollipop лише для контрактів на межі: `IRestAPI` (порт `HTTP_in`), `IEmailAPI` (порт `email_out`). `IBookingService`, `ICatalogService`, `IRoomCatalog`, `INotificationPort` - підписи на пунктирних стрілках від споживача до постачальника; сервіси → `Data Access` - пунктир без контракту. До `Database` - лише через `Data Access`, до `Email Service` - лише через `NotificationService`; стрілки не перетинаються.
- **A4.** Кожен компонент містить inline-трасування: сутності ER Lab 1, `UC-01..12`, `REQ-01..29` (кожен `REQ` - рівно в одному сервісі), `sc-16..18 (registerCheckIn)` Lab 3, `checkin-process (UC-07)` Lab 4, `UNIQUE`/`FK` у `Database`.
- **A5.** Діаграма компактна: 1 екран, ≤ 15 елементів.
- **A6.** Сумісність із Lab 4 (`UC-07`): `registerCheckIn(bookingId)` і `checkedIn` / `rejected` проходять через `IRestAPI` → `IBookingService`.
