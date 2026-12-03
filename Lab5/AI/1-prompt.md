# Промпт: Component Diagram, намір, уточнення вимог і генерація

## Промпт 1. 
> Треба зробити Завдання 5 - компактну діаграму в PlantUML для `Hotel-reservation-system` (UI, Backend API, сервісний шар, Data Access, БД та зовнішні інтеграції) так, щоб вона інтегрувала ER із Lab 1, вимоги та UC із Lab 2 і sequence-діаграми `sc-16..sc-18` із Lab 3. Постав уточнювальні питання перед генерацією.

## 2. Уточнювальні питання AI та відповіді
1. **AI:** У завданні згадані приклади зовнішніх інтеграцій (Payment, SMS/Email, OAuth). Чи додавати платіжний шлюз та OAuth2?
   **Я:** Ні. У Lab 2 (`spec.md`) оплата й автентифікація прямо винесені за межі системи (Поза межами). Єдиний зовнішній актор у нашій системі - `Email Service` (`UC-05`, `REQ-20..22`).
2. **AI:** Чи розбивати сервісний шар на окремий сервіс для кожного UC?
   **Я:** Ні, тримаємо компактну структуру на 1 екран: 3 логічні сервіси - `BookingService` (як у Lab 3 `sc-16..sc-18`), `CatalogService` (довідники номерів і зручностей) та `NotificationService` (ізоляція зовнішнього `Email Service`).
3. **AI:** Використовуємо громіздкі UML2 lollipop-інтерфейси чи компактний `skinparam componentStyle rectangle` у PlantUML?
   **Я:** Компактний `skinparam componentStyle rectangle` у `.puml` + `.png`, як у референсі - щоб діаграма була компактною на 1 екран і зберігала єдиний стек PlantUML із Lab 3 та Lab 4.

## 3. Промпт  (дослівно)
> На основі `spec.md` згенеруй компактну компонентну діаграму в PlantUML зі стилем `componentStyle rectangle` для `Hotel-reservation-system`: Web UI, Backend API, BookingService, CatalogService, Database та зовнішній Email Service.

## 4. Підсумок
Згенеровано базову діаграму.