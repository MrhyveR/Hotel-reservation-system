# Специфікація - Завдання 5: Архітектура (Component Diagram)

## Намір і межі системи

Описати компактну компонентну архітектуру системи (`Web UI` → `Backend API` → `Сервісний шар` → `Data Access` → `Database`) із чіткою візуальною межею системи, іменованими provided/required-інтерфейсами та ізольованою зовнішньою інтеграцією `Email Service`.

- In Scope: Актори `Guest`, `Receptionist`, `Administrator` (`Staff`) як вхідний вузол поза межею системи. `Web UI` (`UC-01`…`UC-12`) та `Backend API` - єдина точка входу (`IRestAPI`).
- Сервісний шар: `BookingService` (`Booking`, `Guest`, `UC-01..04, 06..09`, `REQ-01..19`, `sc-16..sc-18`), `CatalogService` (`RoomType`, `Room`, `Facility`, `UC-10..12`, `REQ-23..29`), `NotificationService` (`Booking`, `Guest.email`, `UC-05`, `REQ-20..22`).
- Data Access - єдиний шар доступу до даних (`IRepository`) + `Database` з обмеженнями `UNIQUE` та `FK`.
- Зовнішня система: `Email Service` (`IEmailAPI` - листи підтвердження та скасування, `REQ-20`…`REQ-22`).
- Out of Scope (успадковано з `Lab2/spec.md`): `Payment Gateway` та `OAuth2 / Identity Provider`.

## Нотація та рендер

PlantUML Component Diagram (`skinparam componentStyle rectangle`) у `Lab5/diagrams/component-diagram.puml` + рендер `Lab5/diagrams/diagram.png`.

## Критерії прийняття

- **A1.** Присутні всі внутрішні шари (`Web UI`, `Backend API`, `Сервісний шар`, `Data Access`, `Database`) та зовнішній `Email Service`.
- **A2.** Контейнер `Межа системи: Hotel-reservation-system` і вкладений блок `Сервісний шар` чітко відокремлюють внутрішні модулі від акторів і зовнішнього `Email Service`; позаскоупні сервіси оплати й автентифікації відсутні.
- **A3.** Усі зв'язки підписані іменами provided/required-інтерфейсів (`IRestAPI`, `IBookingService`, `ICatalogService`, `IRoomCatalog`, `INotificationPort`, `IEmailAPI`, `IRepository`); звернення до `Database` іде виключно через `Data Access`, а до `Email Service` - виключно через `NotificationService`.
- **A4.** Кожен компонент містить inline-трасування до сутностей ER Lab 1, кодів `UC-01`…`UC-12`, правил `REQ-01`…`REQ-29`, сценаріїв `sc-16`…`sc-18 (registerCheckIn)` Lab 3 та обмежень `UNIQUE`/`FK` у `Database`.
- **A5.** Діаграма компактна.
