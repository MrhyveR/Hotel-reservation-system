# Промпт: Аудит, фідбек і промпт перегенерації

## 1. Аудит проти `Lab5/spec.md`
1. **Проти `A2` (немає межі системи та акторів):** відсутній контейнер `Межа системи: Hotel-reservation-system` та вкладений `Сервісний шар`, через що внутрішні сервіси й зовнішній `Email Service` не розділені візуально; пропущено вхідний вузол акторів.
2. **Проти `A3` (немає `Data Access` та інтерфейсів):** `BookingService` і `CatalogService` зверталися напряму до `Database`, `BookingService` викликав зовнішній `Email Service` без проміжного `NotificationService`, а стрілки не мали назв provided/required-інтерфейсів.
3. **Проти `A4` (відсутнє трасування всередині блоків):** у вузлах вказані лише назви без сутностей ER Lab 1, кодів `UC-01..UC-12`, правил `REQ-01..29`, посилання на `sc-16..sc-18 (registerCheckIn)` та обмежень `UNIQUE`/`FK` у `Database`.

## 2. Зміна входу (оновлення `Lab5/spec.md`)
Уточнені критерії `A2`, `A3`, `A4` у `Lab5/spec.md` застосовано обов'язкову рамку `Межа системи`, виділення `NotificationService` + `Data Access`, імена інтерфейсів на стрілках та формат inline-трасування всередині кожного компонента.

## 3. Промпт перегенерації (дослівно)
> Онови діаграму строго за уточненими критеріями `A2..A4` у `Lab5/spec.md`:
> 1. Додай акторів `Guest, Receptionist, Administrator (Staff)`, рамку `Межа системи: Hotel-reservation-system` і внутрішній блок `Сервісний шар` (`#F8FAFC`); `Email Service` винеси праворуч за межу системи.
> 2. Додай `NotificationService` (між `BookingService` та `Email Service`) і `Data Access` (єдиний компонент, що працює з `Database`).
> 3. Підпиши всі стрілки іменами provided/required-інтерфейсів (`IRestAPI`, `IBookingService`, `ICatalogService`, `IRoomCatalog`, `INotificationPort`, `IEmailAPI`, `IRepository`, `SQL-запити`).
> 4. Всередині кожного компонента додай коротке трасування до сутностей Lab 1, `UC-01..UC-12`, `REQ-01..29`, `sc-16..sc-18 (registerCheckIn)` та обмежень `UNIQUE`/`FK` у `Database`.