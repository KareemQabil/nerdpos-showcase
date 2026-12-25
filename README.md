<img src="images/hero.webp" alt="NerdPOS: the cashier screen in front of the floor map and the kitchen display" width="100%">

# NerdPOS

A point of sale for Egyptian restaurants. The waiter, the cashier, the kitchen and the owner work on the same order, each from their own screen.

[Full showcase](https://kareemqabil.github.io/nerdpos/) · [بالعربي](https://kareemqabil.github.io/ar/nerdpos/)

> The source code is private. The screens below come from the working prototype, filled with a made-up restaurant and one simulated day of sales.

## One evening in the restaurant

### The waiter sees the room

Each table shows who is seated, how long they have waited and what they owe so far. Table 6 has an order that has not gone to the kitchen yet. The amber tables are waiting for food.

<img src="images/floor.webp" alt="Floor map with six occupied tables, waiting times and running totals" width="100%">

### The kitchen sees what to cook

Orders arrive grouped by table and split by station. The column on the right adds up every open order, so the grill knows it needs three koftas now, not one per ticket. The header turns amber, then red, as an order gets late.

<img src="images/kitchen.webp" alt="Kitchen display with orders grouped by table and a running total of items to prepare" width="100%">

### The cashier sells without hunting

Allergens, sold-out items and the menu for the current hour are on the tiles. Every main action has a key.

<img src="images/counter.webp" alt="Cashier screen with the menu on the right and the open check on the left" width="100%">

Payment opens over the sale, with the likely cash amounts ready to press.

<img src="images/pay.webp" alt="Payment window with cash, card and wallet options" width="100%">

### The owner sees the day

Sales so far against yesterday at the same hour, average check, unpaid checks and best sellers. The page says the figures are provisional until the day is closed.

<img src="images/home.webp" alt="Owner's home page with sales, comparison chart and best-selling items" width="100%">

### And what each dish really costs

Recipes are tied to stock, so every dish has a cost. Here the system flags nine dishes whose ingredients cost more than 40% of the price.

<img src="images/recipes.webp" alt="Recipe costing table with the cost share of each dish" width="100%">

## Arabic first, English too

The interface was designed right to left. Switching to English mirrors the layout, not only the words.

<img src="images/home-en.webp" alt="The owner's home page in English, laid out left to right" width="100%">

## Rules the screens follow

- **Money is calculated in one place.** Screens show prices, tax and totals. They never work them out.
- **Pressing twice does not charge twice.** Each action carries its own ID, so a retry returns the first result.
- **Sensitive steps need a second person.** Voiding a line that has reached the kitchen needs a manager's approval, tied to that line.
- **The cashier counts before seeing the answer.** The expected cash stays hidden until the drawer is counted.

## Where it stands

| Part | State |
|---|---|
| Interactive prototype | Working, with made-up data and no server. It covers the floor, checks, kitchen, delivery, stock, reports and closing the day |
| Production system | In development with NestJS, Prisma and PostgreSQL |
| Use in a real restaurant | Not yet |

Designed and built by [Kareem Qabil](https://kareemqabil.com).
