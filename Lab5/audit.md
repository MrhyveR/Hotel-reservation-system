# Аудит узгодженості та трасування

## 1. Матриця трасування компонентів до Lab 1-Lab 4

| Компонент (Lab 5) | Lab 1 (ER) | Lab 2 (Вимоги / UC) | Lab 3 (Sequence) | Lab 4 (Activity, UC-07) |
|---|---|---|---|---|
| `Web UI` | - | Актори `Guest`, `Receptionist`, `Administrator` (`Staff`); `UC-01`…`UC-12` | Ініціатор `registerCheckIn(bookingId)` | Доріжка `Receptionist`; очікування відповіді з подією часу (таймаут) |
| `Backend API` (`IRestAPI`, порт `HTTP_in`) | - | Маршрутизація `UC-01`…`UC-12` | Вхідна точка сценаріїв | `registerCheckIn(bookingId)` на вході; `checkedIn` / `rejected` у відповіді |
| `BookingService` | `Booking`, `Guest` | `UC-01..04, 06..09`; `REQ-01..19`, `REQ-28` | `registerCheckIn(bookingId)`, `currentDate()` (`sc-16`…`sc-18`) | Доріжка `BookingService`: перевірки `REQ-17`, `REQ-18`; `checkedIn` / `rejected` |
| `CatalogService` | `RoomType`, `Room`, `Facility` | `UC-10..12`; `REQ-23..27`, `REQ-29` | Дані `Room`/`RoomType` | - (поза `UC-07`) |
| `NotificationService` | `Booking`, `Guest.email`, `Room.room_number` | `UC-05`; `REQ-20..22` | Пост-обробка після підтвердження/скасування | - (поза `UC-07`) |
| `Email Service` (`IEmailAPI`, `<<external>>`) | - | Зовнішній актор (`UC-05`, `REQ-20..22`) | Зовнішня система поза межею | - |
| `Data Access` | Усі 5 сутностей ER | `REQ-08`, `REQ-06`, `REQ-02` | Читання `getStatus()`, `getPeriod()`, запис `changeStatus()` | Читання статусу й періоду `Booking`, фіксація заселення |
| `Database` | `Guest`, `RoomType`, `Room`, `Facility`, `Booking` | `UNIQUE (Guest.email)` (`REQ-06`), `UNIQUE (Room.room_number)` (`REQ-25`), `FK` (`REQ-27`) | Персистентний `Booking.status` | `Booking.status`: `confirmed` → `checked_in` |

Lab 4 → Lab 5: `registerCheckIn(bookingId)` → `IRestAPI` → `IBookingService`; `checkedIn` / `rejected` - у зворотному напрямку тими самими контрактами.
Покриття вимог: `REQ-01…29` розподілено між `BookingService` (`01..19`, `28`), `NotificationService` (`20..22`), `CatalogService` (`23..27`, `29`); нетрасованих немає.

## 2. Provided / required інтерфейси та їх трасування

| Інтерфейс | Provided (надає) | Required (споживає) | Нотація | Трасування |
|---|---|---|---|---|
| `IRestAPI` | `Backend API` (порт `HTTP_in`) | `Web UI` | lollipop (межа) | `UC-01…12`; Lab 4: `registerCheckIn` на вході |
| `IBookingService` | `BookingService` | `Backend API` | пунктир із підписом | `UC-01..04, 06..09`; `sc-16..18`, Lab 4 `checkin-process` |
| `ICatalogService` | `CatalogService` | `Backend API` | пунктир із підписом | `UC-10..12`; `REQ-23..27, 29` |
| `IRoomCatalog` | `CatalogService` | `BookingService` | пунктир із підписом | `UC-01`, `UC-03`, `UC-04` (номери й ціни); `Room`, `RoomType` |
| `INotificationPort` | `NotificationService` | `BookingService` | пунктир із підписом | `UC-05` (`<<extend>>` для `UC-03`, `UC-06`); `REQ-20..22` |
| `IEmailAPI` | `Email Service` (`<<external>>`) | `NotificationService` (порт `email_out`) | lollipop (межа) | `UC-05`; `REQ-22` (best-effort) |

`Data Access`: окремого контракту немає (`ADR-0004`); залежність `BookingService`, `CatalogService` → `Data Access` → `Database` трасується до `REQ-08` (атомарність), `REQ-06`, `REQ-02`, `REQ-25`, `REQ-27`; `BookingService` і `CatalogService` залежать від нього пунктиром, `Database` - лише через `Data Access` (залежність `Data Access` → `Database`: SQL). Залежності йдуть від споживача до постачальника.

## 3. Межі системи
- `Межа системи` відокремлюють внутрішні модулі й `Database` від акторів та `Email Service`.
- `Payment Gateway` і `OAuth2` відсутні (розділ поза межами `Lab2/spec.md`, `ADR-0002`).

## 4. Топ-3 розбіжності spec ↔ вихід AI

| # | Розбіжність (пункт spec) | Походження | Слід | Виправлення (коміт) |
|---|---|---|---|---|
| 1 | Немає межі системи, `Сервісний шар`, вузла акторів (`A2`) | Прогалина першої `spec` | `AI/2-prompt.md` · `A2` у `spec.md` | `c6da0fc` |
| 2 | Виклики в обхід `Data Access` / `NotificationService`; нотація інтерфейсів (`A3`) | Прогалина `spec` і промпта; нотацію виправив після рев'ю | `AI/2-prompt.md` · `AI/3-prompt.md` · `adr/0004` | `c6da0fc` · `634eeb8` · `75639a4` |
| 3 | Немає трасування в блоках; `REQ-28` приписано не тому сервісу (`A4`) | Прогалина `spec`; помилка трасування | `AI/2-prompt.md` · `AI/3-prompt.md` | `c6da0fc` · `634eeb8` |
