[← Profile](https://github.com/Ashraf0ev) · [Русский](https://github.com/Ashraf0ev/Ashraf0ev/blob/main/PROJECTS.ru.md)

# Projects and stack

[Echelon](#echelon) · [NUMA](#numa) · [BELF Proctor](#belf-proctor) · [ITXABAR](#itxabar)  
[Digital Cinema](#digital-cinema) · [Furniture Warehouse](#furniture-warehouse) · [Weather Dashboard](#weather-dashboard) · [Brick Breaker](#brick-breaker) · [Steak House](#steak-house)

<a name="echelon"></a>

<a href="https://echelon-ai.space/"><img src="cards/echelon.svg?v=6" width="100%" alt="Echelon"></a>

<img src="stack/typescript.svg" height="28" alt="TypeScript"> <img src="stack/astro.svg" height="28" alt="Astro"> <img src="stack/threedotjs.svg" height="28" alt="Three.js"> <img src="stack/react.svg" height="28" alt="React"> <img src="stack/capacitor.svg" height="28" alt="Capacitor">

I optimized the interactive 3D server rack for phones and updated the mobile app’s navigation and collapsible chat history.

I combined parts of the 3D model, added adaptive resolution on phones and suspended rendering when the viewer moved offscreen. Users can still take the rack apart and remove drives.

---

<a name="numa"></a>

<img src="cards/numa.svg?v=6" width="100%" alt="NUMA">

<img src="stack/python.svg" height="28" alt="Python"> <img src="stack/react.svg" height="28" alt="React"> <img src="stack/typescript.svg" height="28" alt="TypeScript"> <img src="stack/vite.svg" height="28" alt="Vite"> <img src="stack/recharts.svg" height="28" alt="Recharts">

I built daily reporting views for Nutrition and Kids, added department breakdowns and adapted wide tables for smaller screens.

I separated live totals from saved snapshots. Evening updates appear in the closing figures without changing the morning report.

[NUMA Nutrition](https://numa.uz/ru) · [NUMA Kids](https://kids.numa.uz/)

---

<a name="belf-proctor"></a>

<a href="https://belf.uz/ru/"><img src="cards/belf-proctor.svg?v=6" width="100%" alt="BELF Proctor"></a>

<img src="stack/csharp.svg?v=2" height="28" alt="C#"> <img src="stack/dotnet.svg?v=2" height="28" alt=".NET"> <img src="stack/react.svg" height="28" alt="React"> <img src="stack/prisma.svg" height="28" alt="Prisma"> <img src="stack/nodedotjs.svg" height="28" alt="Node.js"> <img src="stack/express.svg" height="28" alt="Express"> <img src="stack/postgresql.svg" height="28" alt="PostgreSQL">

I work on integrations and session analytics for BELF’s online exam platform. The team builds the client in C#, the API in Node.js and the dashboard in React.

The product combines a desktop client, a server API and an admin dashboard. The analytics work connects events from an exam session to the report that an exam organizer reviews.

---

<a name="itxabar"></a>

<a href="https://itxabar.uz/"><img src="cards/itxabar.svg?v=6" width="100%" alt="ITXABAR"></a>

<img src="stack/javascript.svg" height="28" alt="JavaScript"> <img src="stack/nodedotjs.svg" height="28" alt="Node.js"> <img src="stack/sanity.svg" height="28" alt="Sanity"> <img src="stack/githubactions.svg" height="28" alt="GitHub Actions"> <img src="stack/vitest.svg" height="28" alt="Vitest">

I wrote a Telegram importer for the newsroom’s Sanity CMS and scheduled it with GitHub Actions.

The same article can appear in multiple channels. I added duplicate checks and tests for repeated imports so previously processed stories stay out of the queue and editorial changes survive.

---

<a name="digital-cinema"></a>

<img src="cards/digital-cinema.svg?v=6" width="100%" alt="Digital Cinema">

<img src="stack/react.svg" height="28" alt="React"> <img src="stack/typescript.svg" height="28" alt="TypeScript">  
<img src="stack/zustand.svg" height="28" alt="Zustand"> <img src="stack/vite.svg" height="28" alt="Vite">

**IT Park University** · I built the seat picker, cart and ticket pricing. I put booking state in Zustand so the seating chart and cart share one list of selected seats. Switching screenings clears the previous selection.

---

<a name="furniture-warehouse"></a>

<img src="cards/furniture-warehouse.svg?v=6" width="100%" alt="Furniture Warehouse">

<img src="stack/openjdk.svg" height="28" alt="Java"> <img src="stack/apachemaven.svg" height="28" alt="Maven">  
<img src="stack/csv.svg" height="28" alt="CSV"> <img src="stack/junit5.svg" height="28" alt="JUnit 5">

**IT Park University** · I separated CSV storage from inventory search. Each filter represents a single criterion, such as a price range or a minimum seat count. I wrote JUnit tests for price, material, weight and seating capacity.

---

<a name="weather-dashboard"></a>

<img src="cards/weather-dashboard.svg?v=6" width="100%" alt="Weather Dashboard">

<img src="stack/typescript.svg" height="28" alt="TypeScript"> <img src="stack/dom.svg" height="28" alt="DOM">  
<img src="stack/openmeteo.svg" height="28" alt="Open-Meteo"> <img src="stack/vitest.svg" height="28" alt="Vitest">

I built the UI with native browser APIs. City search resolves a name to coordinates before fetching the forecast. Favorites and alert rules persist in `localStorage`. I used Vitest to check which temperature thresholds and weather conditions trigger a match.

---

<a name="brick-breaker"></a>

<img src="cards/brick-breaker.svg?v=6" width="100%" alt="Brick Breaker">

<img src="stack/python.svg" height="28" alt="Python"> <img src="stack/pygame.svg" height="28" alt="Pygame">

**EPAM internship** · I separated the game loop from the behavior of the ball, paddle and bricks. A paddle collision reverses the ball only when it’s moving downward. That prevents a second bounce while the two objects still overlap.

---

<a name="steak-house"></a>

<img src="cards/steak-house.svg?v=6" width="100%" alt="Steak House">

<img src="stack/aspnet.svg" height="28" alt="ASP.NET Core"> <img src="stack/sqlite.svg" height="28" alt="SQLite"> <img src="stack/react.svg" height="28" alt="React"> <img src="stack/javascript.svg" height="28" alt="JavaScript"> <img src="stack/efcore.svg" height="28" alt="EF Core"> <img src="stack/vite.svg" height="28" alt="Vite">

**Local project** · I connected the restaurant’s React storefront to the team’s ASP.NET Core API. I split the customer account, admin panel and fulfillment options into separate modules.

I used `React.lazy` and `Suspense` to keep those screens out of the initial menu bundle. The browser loads each one when the user opens it.

[↑ Back to top](#projects-and-stack)
