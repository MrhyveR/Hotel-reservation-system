# Специфікація - Завдання 4: Реєстрація заселення (UC-07)

## 1. Намір і межі
* **Система:** `Hotel-reservation-system`
* **Процес:** Реєстрація заселення гостя (`UC-07` із Завдання 2), узгоджений зі сценаріями Sequence `sc-16`, `sc-17`, `sc-18` (Завдання 3).
* **In Scope:** прийом `registerCheckIn(bookingId)`, перевірка статусу `"confirmed"` (`REQ-17`), паралельне отримання періоду проживання (`getPeriod()`) та системної дати (`currentDate()`), перевірка інтервалу заїзду (`REQ-18`), виклик `changeStatus("checked_in")`, повернення `checkedIn` або `rejected`, а також обробка таймауту відповіді сервісу.
* **Out of Scope:** створення й скасування бронювання (`UC-02…UC-06`), виселення (`UC-08`), оплата та зовнішній email-сервіс (не входять до `sc-16…sc-18`; детальніше — `adr/0002`).

## 2. Обрана форма та обґрунтування
Обрано **UML Activity Diagram (PlantUML)** як єдину декларативну форму (детально в `adr/0001`):
* процес поєднує 3 ролі (`swimlanes`), два бізнес-розгалуження (`if/else`), паралельне отримання незалежних даних (`fork/join`) та явний обмін сигналами;
* машина станів не показує розподіл дій між ролями й `fork/join`, а BPMN 2.0 XML є надлишковим для одного внутрішнього сервісного сценарію.

## 3. Учасники (Swimlanes) і контракт повідомлень (з Lab 3 `sc-16…sc-18`)
1. **Receptionist (`#FAE8FF`)** - надсилає `registerCheckIn(bookingId)`, очікує `checkedIn` або `rejected` (при таймауті завершує спробу з попередженням).
2. **BookingService (`#E6FFFA`)** - приймає `registerCheckIn(bookingId)`, координує `getStatus()`, `getPeriod()`, `currentDate()`, `changeStatus("checked_in")`, надсилає `checkedIn` або `rejected` без очікування ack.
3. **Booking (`#FFF1E6`)** - повертає `status`, `check_in`/`check_out` і змінює статус на `"checked_in"`.

## 4. Критерії прийняття (Acceptance Criteria)
* **AC-1 (Повнота переходів):** один `start`, кожна гілка завершується `stop`, відсутні недосяжні дії та «діри» в переходах.
* **AC-2 (Розгалуження):** реалізовано перевірки `REQ-17` (`status == "confirmed"`) і `REQ-18` (`check_in ≤ currentDate < check_out`) із точним покриттям `sc-16`, `sc-17`, `sc-18`.
* **AC-3 (Паралельність - уточнено після рев'ю):** отримання `getPeriod()` у `Booking` та `currentDate()` у `BookingService` виконувати паралельно в блоці `fork / fork again / end fork` перед перевіркою `REQ-18`.
* **AC-4 (Повідомлення і відсутність відповіді - уточнено після рев'ю):** міждоріжкові повідомлення `registerCheckIn(bookingId)`, `checkedIn`, `rejected` оформлювати UML-сигналами PlantUML (`;<<output>>` і `;<<input>>`); явно показати гілку `ні / таймаут` на боці `Receptionist`, якщо `BookingService` не відповідає.
* **AC-5 (Контракт назв і синтаксис - уточнено після рев'ю):** зберігати точні англійські назви повідомлень із `sc-16…sc-18` (`registerCheckIn(bookingId)`, `getStatus()`, `getPeriod()`, `currentDate()`, `changeStatus("checked_in")`, `checkedIn`, `rejected`) із прив'язкою до `REQ-17`, `REQ-18`, `SC-16…SC-18`; уникати вкладених дужок `)` усередині `if (...)` для чистої компіляції в PlantUML 1.2026.