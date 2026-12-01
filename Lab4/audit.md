# Аудит діаграми активності

## 1. Структурна перевірка моделі
* **Повнота переходів і досяжність:** 1 точка входу (`start`), 4 кінцеві вузли (`stop`: таймаут, відмова `SC-17`, відмова `SC-18`, успіх `SC-16`). Усі дії досяжні зі `start`, тупиків і висячих переходів немає.
* **Коректність умов (`if/else`):**
  * `BookingService відповів у таймаут?` - взаємовиключні `ні / таймаут` і `так`.
  * `status == "confirmed"? [REQ-17]` - взаємовиключні `ні` (`SC-17`) і `так`.
  * `check_in ≤ currentDate < check_out? [REQ-18]` - точно відповідає напівінтервалу $[check\_in, check\_out)$ із `sc-16`/`sc-18`; взаємовиключні `ні` (`SC-18`) і `так` (`SC-16`).
* **Паралельна гілка (`fork/join`):** обидві гілки (`Booking: getPeriod()` і `BookingService: currentDate()`) не мають взаємних залежностей і сходяться в єдиному `end fork` перед перевіркою `REQ-18`.

## 2. Аудит повідомлень (хто надсилає, хто приймає, що без відповіді)

| Повідомлення | Відправник | Отримувач | Що робить процес без відповіді |
|---|---|---|---|
| `registerCheckIn(bookingId)` | `Receptionist` | `BookingService` | Перехід у гілку `ні / таймаут`: `Receptionist` бачить помилку таймауту, перевіряє фактичний статус `Booking` і повторює запит (якщо стан уже `"checked_in"`, повтор безпечно відхилиться за `REQ-17`). |
| `rejected` (`SC-17` / `SC-18`) | `BookingService` | `Receptionist` | `BookingService` завершує обробку без очікування ack (продовження без очікування); статус `Booking` не змінювався. |
| `checkedIn` (`SC-16`) | `BookingService` | `Receptionist` | `BookingService` завершує обробку без очікування ack; зміна `Booking.status = "checked_in"` уже зафіксована. |

## 3. Звірка з UC (Завдання 2) і Sequence (Завдання 3)

| Елемент Lab 2 / Lab 3 | Відповідність у `checkin-process.puml` (v2) | Статус |
|---|---|---|
| Учасники `Receptionist`, `BookingService`, `Booking` | 3 swimlanes із тими самими назвами й кольорами (`#FAE8FF`, `#E6FFFA`, `#FFF1E6`) | Збігається |
| `SC-16` (успішне заселення, `REQ-17` + `REQ-18` → `checkedIn`) | Гілка `так → так → changeStatus("checked_in") → checkedIn` | Збігається |
| `SC-17` (статус `"cancelled"` → `rejected`, `REQ-17`) | Гілка `status == "confirmed"? → ні → rejected` | Збігається |
| `SC-18` (заселення раніше `check_in` → `rejected`, `REQ-18`) | Гілка `check_in ≤ currentDate < check_out? → ні → rejected` | Збігається |
| Повідомлення `registerCheckIn(bookingId)`, `getStatus()`, `getPeriod()`, `currentDate()`, `changeStatus("checked_in")`, `checkedIn`, `rejected` | Усі 7 імен перенесені дослівно | Збігається |