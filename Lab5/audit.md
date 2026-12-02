# Аудит узгодженості та трасування

## 1. Матриця трасування компонентів до Lab 1–Lab 3

| Компонент (Lab 5) | Lab 1 (ER-модель) | Lab 2 (Вимоги / UC) | Lab 3 (Sequence) |
|---|---|---|---|
| `Web UI` (`IRestAPI`) | - | Актори `Guest`, `Receptionist`, `Administrator` (`Staff`); `UC-01`…`UC-12` | Ініціатор `registerCheckIn(bookingId)` (`sc-16`…`sc-18`) |
| `Backend API` (`IRestAPI`) | - | Маршрутизація запитів усіх `UC-01`…`UC-12` | Вхідна точка сценаріїв |
| `BookingService` (`IBookingService`) | `Booking`, `Guest` | `UC-01..04, 06..09`; `REQ-01..19` (пошук, бронювання, скасування, заселення, виселення, перелік) | Учасник `BookingService`: `registerCheckIn(bookingId)`, `currentDate()` (`sc-16`…`sc-18`) |
| `CatalogService` (`ICatalogService`, `IRoomCatalog`) | `RoomType`, `Room`, `Facility` | `UC-10..12`; `REQ-23..27, REQ-29` (типи номерів, номери, зручності, заборона видалення з історією) | Дані `Room`/`RoomType` для пошуку та вартості |
| `NotificationService` (`INotificationPort`) | `Booking`, `Guest.email` | `UC-05`; `REQ-20..22` (листи підтвердження/скасування, best-effort при збої) | Пост-обробка після підтвердження/скасування |
| `Email Service` (`IEmailAPI`, зовнішній) | - | Зовнішній актор `Email Service` (`UC-05`, `REQ-20..22`) | Зовнішня система поза межею |
| `Data Access` (`IRepository`) | Усі 5 сутностей ER | Атомарність бронювання (`REQ-08`), пошук за `email` (`REQ-06`) і `Facility` (`REQ-02`) | Читання `getStatus()`, `getPeriod()` та запис `changeStatus()` |
| `Database` | Таблиці `Guest`, `RoomType`, `Room`, `Facility`, `Booking` | `UNIQUE (Guest.email)` (`REQ-06`), `UNIQUE (Room.room_number)` (`REQ-25`), захист `FK` (`REQ-27`) | Персистентний стан `Booking.status` (`confirmed`, `checked_in`, `checked_out`, `cancelled`) |

## 2. Перевірка меж і контрактів
- **Межа системи  Hotel-reservation-system:** чітко відокремлює внутрішні модулі й `Database` від акторів (`Guest`, `Receptionist`, `Administrator`) та зовнішньої системи `Email Service`.
- **Позаскоупні інтеграції:** `Payment Gateway` та `OAuth2` відсутні згідно з розділом поза межами в `Lab2/spec.md` (`ADR-0002`).
- **Provided / Required інтерфейси:** усі міжшарові та міжсервісні зв'язки мають явні інтерфейси (`IRestAPI`, `IBookingService`, `ICatalogService`, `IRoomCatalog`, `INotificationPort`, `IEmailAPI`, `IRepository`).

## 3. Топ-3 розбіжності (spec.md)
1. Відсутня рамка `Межа системи`, `Сервісний шар` і вхідний вузол акторів (`A2`) → уточнено `A2` у `Lab5/spec.md`.
2. Прямі виклики `BookingService -> Database` (в обхід `Data Access`) та `BookingService -> Email Service` (в обхід `NotificationService`), відсутні назви інтерфейсів (`A3`) → уточнено `A3`.
3. Відсутнє inline-трасування до сутностей ER Lab 1, `UC-01..12`, `REQ-01..29`, `sc-16..sc-18` та обмежень `UNIQUE`/`FK` у `Database` (`A4`) → уточнено `A4`.