# Специфікація - Завдання 5: Архітектура (Component Diagram)

## Намір і межі системи

Описати компактну компонентну архітектуру системи: користувацький інтерфейс (`Web UI`), точку входу (`Backend API`), сервісний шар (`BookingService`, `CatalogService`), базу даних (`Database`) та зовнішній поштовий сервіс (`Email Service`).

- **In Scope:** `Web UI`, `Backend API`, `BookingService`, `CatalogService`, `Database`, зовнішня інтеграція `Email Service` (`UC-05`).
- **Out of Scope (з `Lab2/spec.md`):** `Payment Gateway` та `OAuth2 / Identity Provider` виключені.

## Нотація та рендер

PlantUML Component Diagram (`skinparam componentStyle rectangle`) + рендер.

## Критерії прийняття

- **A1.** Присутні основні компоненти: `Web UI`, `Backend API`, сервіси, `Database` та `Email Service`.
- **A2.** Відокремлено зовнішній `Email Service`; позаскоупні модулі оплати й автентифікації відсутні.
- **A3.** Зв'язки між модулями логічні та відображають основний потік викликів.
- **A4.** Компоненти узгоджені з артефактами Lab 1–Lab 3.
- **A5.** Діаграма компактна.
