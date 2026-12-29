[← Profile](https://github.com/Ashraf0ev) · [Русский](https://github.com/Ashraf0ev/Ashraf0ev/blob/main/PROJECTS.ru.md)

# Development notes · Ashraf Muxtorjonov

[Echelon](#echelon) · [NUMA](#numa) · [BELF Proctor](#belf-proctor) · [ITXABAR](#itxabar) · [Agentlik](#agentlik) · [Steak House](#steak-house) · [Digital Cinema](#digital-cinema) · [Furniture Warehouse](#furniture-warehouse) · [Weather Dashboard](#weather-dashboard) · [Brick Breaker](#brick-breaker)

## Echelon

`TypeScript` `Astro` `Three.js` `React` `Capacitor`

I optimized the interactive 3D server rack for phones and updated the mobile app’s navigation and collapsible chat history.

I combined parts of the 3D model, added adaptive resolution on phones and suspended rendering when the viewer moved offscreen. Users can still take the rack apart and remove drives.

## NUMA

`Python` `React` `TypeScript` `Vite` `Recharts`

I built daily reporting views for Nutrition and Kids, added department breakdowns and adapted wide tables for smaller screens.

I separated live totals from saved snapshots. Evening updates appear in the closing figures without changing the morning report.

[NUMA Nutrition](https://numa.uz/ru) · [NUMA Kids](https://kids.numa.uz/)

## BELF Proctor

**Product stack** · `C#` `.NET` `Node.js` `Express` `Prisma` `PostgreSQL` `React`

I contribute to BELF’s online exam proctoring system, focusing on integrations and exam session analytics.

The product combines a desktop client, a server API and an admin dashboard. The analytics work connects events from an exam session to the report that an exam organizer reviews.

## ITXABAR

`JavaScript` `Node.js` `Sanity` `GitHub Actions` `Vitest`

I wrote a Telegram importer for the newsroom’s Sanity CMS and scheduled it with GitHub Actions.

The same article can appear in multiple channels. I added duplicate checks and tests for repeated imports so previously processed stories stay out of the queue and editorial changes survive.

## Agentlik

`TypeScript` `Next.js` `React` `Ollama` `Telegram Bot API`

I integrated a local model through Ollama for content planning and added duplicate posting protection to the Telegram bot.

I handled repeated clicks and app restarts, both of which could cause a post to go live twice. I also added alerts for failed posts.

## Steak House

**Product stack** · `React` `JavaScript` `Vite` `ASP.NET Core` `EF Core` `SQLite`

I connected the storefront to the team’s API and added lazy loading for customer accounts, the admin panel and fulfillment options.

I used `React.lazy` and `Suspense` so opening the menu doesn’t download every screen. Each deferred section has a loading state. The app runs locally.

## Digital Cinema

`React` `TypeScript` `Zustand` `Vite`

I built the seat picker, cart and ticket pricing. I put booking state in Zustand so the seating chart and cart share one list of selected seats. Switching screenings clears the previous selection.

## Furniture Warehouse

`Java` `Maven` `CSV` `JUnit 5`

I separated CSV storage from inventory search. Each filter represents a single criterion, such as a price range or a minimum seat count. I wrote JUnit tests for price, material, weight and seating capacity.

## Weather Dashboard

`TypeScript` `DOM` `Open-Meteo` `Vitest`

I built the UI with native browser APIs. City search resolves a name to coordinates before fetching the forecast. Favorites and alert rules persist in `localStorage`. I used Vitest to check which temperature thresholds and weather conditions trigger a match.

## Brick Breaker

`Python` `Pygame`

I separated the game loop from the behavior of the ball, paddle and bricks. A paddle collision reverses the ball only when it’s moving downward. That prevents a second bounce while the two objects still overlap.
