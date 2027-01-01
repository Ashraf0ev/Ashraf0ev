[← Профиль](https://github.com/Ashraf0ev) · [English](https://github.com/Ashraf0ev/Ashraf0ev/blob/main/PROJECTS.md)

# Проекты и стек

[Echelon](#echelon) · [NUMA](#numa) · [BELF Proctor](#belf-proctor) · [ITXABAR](#itxabar)  
[Digital Cinema](#digital-cinema) · [Furniture Warehouse](#furniture-warehouse) · [Weather Dashboard](#weather-dashboard) · [Brick Breaker](#brick-breaker) · [Steak House](#steak-house)

<a name="echelon"></a>

<a href="https://echelon-ai.space/"><img src="cards/echelon.svg?v=6" width="100%" alt="Echelon"></a>

<img src="stack/typescript.svg" height="28" alt="TypeScript"> <img src="stack/astro.svg" height="28" alt="Astro"> <img src="stack/threedotjs.svg" height="28" alt="Three.js"> <img src="stack/react.svg" height="28" alt="React"> <img src="stack/capacitor.svg" height="28" alt="Capacitor">

Оптимизировал интерактивную 3D-модель серверной стойки для телефонов. В мобильном приложении доработал меню и сворачиваемую историю чатов.

Объединил детали 3D-модели, добавил адаптивное разрешение на телефонах и остановил отрисовку за пределами экрана. При этом сохранил возможность разбирать модель стойки и извлекать диски.

---

<a name="numa"></a>

<img src="cards/numa.svg?v=6" width="100%" alt="NUMA">

<img src="stack/python.svg" height="28" alt="Python"> <img src="stack/react.svg" height="28" alt="React"> <img src="stack/typescript.svg" height="28" alt="TypeScript"> <img src="stack/vite.svg" height="28" alt="Vite"> <img src="stack/recharts.svg" height="28" alt="Recharts">

Разработал интерфейс ежедневных отчётов для Nutrition и Kids. Добавил разбивку показателей по отделам и адаптировал таблицы для узких экранов.

Разделил текущие показатели и сохранённые сводки. Вечерние изменения попадают в итог дня, а утренний отчёт сохраняет значения на момент его формирования.

[NUMA Nutrition](https://numa.uz/ru) · [NUMA Kids](https://kids.numa.uz/)

---

<a name="belf-proctor"></a>

<a href="https://belf.uz/ru/"><img src="cards/belf-proctor.svg?v=6" width="100%" alt="BELF Proctor"></a>

<img src="stack/csharp.svg?v=2" height="28" alt="C#"> <img src="stack/dotnet.svg?v=2" height="28" alt=".NET"> <img src="stack/react.svg" height="28" alt="React"> <img src="stack/prisma.svg" height="28" alt="Prisma"> <img src="stack/nodedotjs.svg" height="28" alt="Node.js"> <img src="stack/express.svg" height="28" alt="Express"> <img src="stack/postgresql.svg" height="28" alt="PostgreSQL">

В BELF я работаю над интеграциями и аналитикой экзаменационных сессий. Команда разрабатывает клиент на C#, API на Node.js и панель администратора на React.

В системе есть клиентское приложение, серверный API и панель администратора. Для аналитики важна связь между событиями одной сессии и итоговым отчётом, который просматривает организатор экзамена.

---

<a name="itxabar"></a>

<a href="https://itxabar.uz/"><img src="cards/itxabar.svg?v=6" width="100%" alt="ITXABAR"></a>

<img src="stack/javascript.svg" height="28" alt="JavaScript"> <img src="stack/nodedotjs.svg" height="28" alt="Node.js"> <img src="stack/sanity.svg" height="28" alt="Sanity"> <img src="stack/githubactions.svg" height="28" alt="GitHub Actions"> <img src="stack/vitest.svg" height="28" alt="Vitest">

Написал импорт публикаций из Telegram в редакционную очередь Sanity. Настроил запуск по расписанию через GitHub Actions.

Один текст может появиться в нескольких каналах. Добавил проверку дубликатов и тесты на повторный запуск импорта, чтобы уже обработанные материалы не попадали в очередь снова, а правки редакторов сохранялись.

---

<a name="digital-cinema"></a>

<img src="cards/digital-cinema.svg?v=6" width="100%" alt="Digital Cinema">

<img src="stack/react.svg" height="28" alt="React"> <img src="stack/typescript.svg" height="28" alt="TypeScript">  
<img src="stack/zustand.svg" height="28" alt="Zustand"> <img src="stack/vite.svg" height="28" alt="Vite">

**IT Park University** · Собрал экран выбора мест, корзину и расчёт стоимости билетов. Состояние бронирования вынес в Zustand. Схема зала и корзина используют один список выбранных мест, а при смене сеанса предыдущий выбор сбрасывается.

---

<a name="furniture-warehouse"></a>

<img src="cards/furniture-warehouse.svg?v=6" width="100%" alt="Furniture Warehouse">

<img src="stack/openjdk.svg" height="28" alt="Java"> <img src="stack/apachemaven.svg" height="28" alt="Maven">  
<img src="stack/csv.svg" height="28" alt="CSV"> <img src="stack/junit5.svg" height="28" alt="JUnit 5">

**IT Park University** · Отделил чтение CSV от правил поиска мебели. Каждый фильтр задаёт отдельное условие, например диапазон цен или минимальное число мест. В JUnit проверил выборки по цене, материалу, весу и вместимости.

---

<a name="weather-dashboard"></a>

<img src="cards/weather-dashboard.svg?v=6" width="100%" alt="Weather Dashboard">

<img src="stack/typescript.svg" height="28" alt="TypeScript"> <img src="stack/dom.svg" height="28" alt="DOM">  
<img src="stack/openmeteo.svg" height="28" alt="Open-Meteo"> <img src="stack/vitest.svg" height="28" alt="Vitest">

Написал интерфейс на нативных API браузера. Поиск сначала преобразует название города в координаты, затем запрашивает прогноз. Избранное и правила уведомлений сохраняются в `localStorage`. Для проверки порогов температуры и погодных условий написал тесты на Vitest.

---

<a name="brick-breaker"></a>

<img src="cards/brick-breaker.svg?v=6" width="100%" alt="Brick Breaker">

<img src="stack/python.svg" height="28" alt="Python"> <img src="stack/pygame.svg" height="28" alt="Pygame">

**Стажировка в EPAM** · Разделил игровой цикл и поведение мяча, платформы и блоков. При столкновении с платформой меняю направление мяча, только если он движется вниз. Это исключает повторный отскок, пока объекты ещё пересекаются.

---

<a name="steak-house"></a>

<img src="cards/steak-house.svg?v=6" width="100%" alt="Steak House">

<img src="stack/aspnet.svg" height="28" alt="ASP.NET Core"> <img src="stack/sqlite.svg" height="28" alt="SQLite"> <img src="stack/react.svg" height="28" alt="React"> <img src="stack/javascript.svg" height="28" alt="JavaScript"> <img src="stack/efcore.svg" height="28" alt="EF Core"> <img src="stack/vite.svg" height="28" alt="Vite">

**Локальный проект** · Подключил интерфейс ресторана на React к API команды на ASP.NET Core. Вынес личный кабинет, панель администратора и выбор способа получения заказа в отдельные модули.

Использовал `React.lazy` и `Suspense`, чтобы при открытии меню браузер загружал только нужные компоненты. Остальные экраны загружаются при переходе к ним.

[↑ К началу](#проекты-и-стек)
