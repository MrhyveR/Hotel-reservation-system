# Промпт 3: виправлення після рев'ю

> Оновлено `Lab4/spec.md` (`AC-3…AC-5`). Перегенеруй `checkin-process.puml`: 1) після `registerCheckIn(bookingId)` показати очікування: приймання `checkedIn`/`rejected` або подія часу з гілкою таймауту (`fork`); 2) дві доріжки (`Receptionist`, `BookingService`), дії - дієсловами рівня процесу, без `getStatus()`/`getPeriod()`/`currentDate()`/`changeStatus()`; 3) без штучного `fork` для читання періоду й дати; 4) зберегти `registerCheckIn`, `checkedIn`, `rejected`, `REQ-17`, `REQ-18`, `SC-16…SC-18`.
