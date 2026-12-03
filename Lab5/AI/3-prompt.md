# Промпт: перегенерація діаграми

## 1. Після рев'ю, треба виправити наступні помилки (мої вимоги до AI)
- Контракти на межі системи (`IRestAPI`, `IEmailAPI`) мають бути lollipop із портами, а не підписом на суцільній стрілці.
- Залежність сервіс → `Data Access` - пунктир без контракту; `IRepository` не показувати.
- Залежності йдуть від споживача до постачальника: `NotificationService` залежить від `IEmailAPI`.
- `Email Service` позначь `<<external>>`; прибери перетини стрілок.
- `REQ-28` належить `BookingService` (`UC-09`), а не `CatalogService`.

## 2. Промпт перегенерації
> Онови `component-diagram.puml` за `Lab5/spec.md` (`A2..A6`)
> 1. Залиш `componentStyle rectangle`, `Межу системи`, `Сервісний шар`, `Data Access`, `Database`; контракти на межі - lollipop із портами `HTTP_in` (`IRestAPI`) та `email_out` (`IEmailAPI`), решта інтерфейсів - підписи на пунктирах, сервіси → `Data Access` - пунктир без контракту.
> 2. `Email Service` - `<<external>>`, а `IEmailAPI` винеси за межу системи праворуч від рамки.
> 3. Трасування в блоках: `BookingService` - `REQ-01..19, 28`, `sc-16..sc-18`, `Activity checkin-process (UC-07)`; `CatalogService` - `REQ-23..27, 29`; `NotificationService` - `Booking, Guest.email, Room.room_number`, `UC-05`, `REQ-20..22`.
> 4. Діаграма має лишитись компактною (≤ 15 елементів); якщо PlantUML з портами не дає читабельного лейауту - запропонуй мінімальну зміну лейауту.