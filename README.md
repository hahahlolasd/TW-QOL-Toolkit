# The West QOL Toolkit

[![Install](https://img.shields.io/badge/Install-Tampermonkey%20userscript-brightgreen?style=for-the-badge&logo=tampermonkey&logoColor=white)](https://raw.githubusercontent.com/hahahlolasd/TW-QOL-Toolkit/main/the-west-qol-toolkit.user.js)
![Version](https://img.shields.io/badge/version-1.16-blue?style=for-the-badge)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20Magyar-orange?style=for-the-badge)

**Quality-of-life tools for the browser game [The West](https://www.the-west.net/).** One userscript that fixes annoying parts of the market, adds useful fields to the top bar, and helps you keep track of your deals. Every feature can be switched off individually in the settings.

> **Install in one click:** make sure [Tampermonkey](https://www.tampermonkey.net/) is installed, then press the green **Install** button above. Tampermonkey opens an install page; confirm it and reload the game. The script updates itself whenever a new version is published here.

![Top bar](screenshots/top-bar.png)

## What you get

### Market fixes
- **Search box** – searching by name in the *Sell offers* tab works again (the game read the search box of another tab and showed random items).
- **Category list click** – clicking an item in the buy tabs' category list shows its offers right away (no more dragging).
- **Offer page buttons** – the page buttons below the offers of one item really change the page.
- **Buy-now button** – the price button in the auction dialog enters the *immediate purchase price* again, instead of suggesting the minimum bid.
- **Custom market tab names** – the two easily mixed up tabs (*Buy offers* = items you can buy, *Sell offers* = requests of other players you can sell to) keep the game's own names until you type your own in the settings, for example **For sale** and **Wanted**. Names are saved separately for every world.

  ![Custom market tab names](screenshots/market-tabs.png)
- **Sell warning** – when you open the bid window to sell an item to a buyer, it gets a big red "Are you sure you want to sell 1000 x Grain for $100,000 to <player>?" line, so a misclick cannot sell your stock. The price follows the bid field.

  ![Sell warning](screenshots/sell-warning.png)
- **Bid again** – the game hides the *Place a bid* button on offers where you are already the highest bidder. The toolkit shows it again in the *Buy offers* tab (only on active offers of other players where you are the highest bidder) and in the *Bids* tab (on your active bids; the game removes the button from every active row there, and that tab does not say who is the highest bidder). Its dialog works like the game's own: *Cash* / *Bank account* send the bid, *Cancel* sends nothing, and an amount above the immediate purchase price is only sent after you confirm the exact purchase price. Whether the game accepts a second bid and how it refunds the first one is up to the game's server.
- **Sold icons** – sold offers in the *Sell* tab show the dollar icon again.

### Sell and "Want to buy" dialog helpers
![Sell dialog helper buttons](screenshots/sell-dialog.png)

Two buttons under the "sell to anyone" dropdown of the sell dialog (the active one turns green and gets a checkmark). They work for every item, also when you offer just one piece:
- **Sell for free** – the immediate purchase price becomes the shop price of the whole stack (shop price × quantity) and follows quantity changes.
- **Sell for market price** – type a price per piece (pre-filled with the market price when known); the immediate purchase price is that price × quantity, the minimum bid is the shop price × quantity.

The same two buttons appear in the **Want to buy** dialog as **Buy for free** (the lowest possible price: shop price × quantity) and **Buy for market price**.

The game's read-only *unit price* label is now a real **price per piece** input: type a price per piece and the immediate purchase price (price × quantity) is filled in as you type; type the price of the whole batch and the price per piece is calculated for you. If you change the quantity, the price you typed last is kept and the other one follows. If you edit a field yourself, the script stops overwriting it.

The same works in the "Want to buy" dialog, with **Buy for free** and **Buy for market price**:

![Want to buy dialog helper](screenshots/buy-dialog.png)

### Duels

![Duel cash warning](screenshots/duel-warning.png)

- **Bandit cooldown fix** – after a bandit duel the game used outdated timers and locked other bandits that were ready or almost ready again. This keeps their real cooldowns. It only reorders the answer the game already received; it sends no requests and skips no cooldown.
- **Bandit timer without 20 extra seconds** – the game adds 20 seconds to each bandit's cooldown timer, so the time first shown jumps up and the bandit unlocks later than displayed. This removes the extra 20 seconds (the "New bandits" countdown is unchanged).
- **Smooth bandit countdown** – the game refreshes the bandit cooldown labels only every 2 seconds, so they freeze and then skip. This refreshes them every second.
- **Cash warning before a duel** – when you queue a duel against a player while carrying cash, a standard game dialog with a red exclamation mark shows how much you are carrying. Choose **Duel anyway** or **Cancel duel**. NPC bandit duels start instantly in the game and are not affected.
- **Do not warn me again this session** – tick the box to silence the warning until you close the game tab.
- **Cash limit** – in the settings you can enter an amount. No warning is shown while your cash is at or below it; above it, the warning appears. 0 warns for any cash.

![Duel settings](screenshots/duel-settings.png)

### Cheapest offers

A *Cheapest offers* bar under the search box of the *Buy offers* tab loads the first few pages of the market sorted by immediate purchase price per piece (a few requests, spaced out) and lists them grouped by seller, with the price as a percentage of the shop price. Offers below the shop price are highlighted, products can be hidden, offers with a seller comment show an *i* with the comment, and clicking a row searches for that item. It never buys anything.

### Top bar
- **XP needed field** – shows the XP missing for the next level next to the coin. Click it for the XP gained today, a history of recent days, and an XP target (every day / until a date) with the daily XP you still need.
- **Money on the market field** – the money waiting for you from sold offers, with a tooltip and a click to refresh.
- **Envelope bonds** – the bonds inside the envelopes in your inventory are added to the bonds field, shown in light green between the bonds you have and the maximum (e.g. `526 +10.895 / 3.000`); hover the field for a list of every envelope type, its value and the totals. The bonds field and the market money field are made a little wider so everything fits; the font only shrinks if the total gets very large. Works for every envelope type and language.

### Notification bar
- **Show all notification buttons** – the bar on the left edge (events, sales, friend requests, ...) shows every button at once instead of hiding some behind the scroll arrows. Buttons still disappear when you click them, like in the game.

### Deals
**Customer deals** – a window to track product and item deals per customer: items, amounts, prices, running totals, copy-to-clipboard and save/load to your in-game notes. Search players by name to add them.

![Customer deals](screenshots/customers.png)

**Bookkeeper** – tracks who bought your Gold on the market and what each player still owes you, with *settled / reopen* handling for reversed trades.

![Bookkeeper](screenshots/bookkeeper.png)

### Market price of products
In the details popup of a product you see its **market price**: your hourly farming rate (default $8000/h, configurable) divided by the number of products you find in an hour-long job. Open any job window once so the script learns your product bonus; the highest value seen per product is cached, so prices are available without opening job windows again. Works together with TW Inventory Reloaded.

![Market price in the product popup](screenshots/market-price.png)

### Equipment sets
- **Speed set button** – a button under the Deals button (fast-forward icon) puts on your speed clothes set. The button then turns into a "back" button (history icon) that puts on the clothes you wore before. Pick the speed set in the settings (a list of the sets saved in the game's Equipment manager). The clothes you wore before are remembered per world and character, also after you log out. If the speed set is worn and nothing is remembered (for example you put it on by hand), you get a notice that there is no previous set. The button only shows up once a speed set is chosen; the choice is saved for each world separately.

### Updates
- **Update notice** – once an hour the script reads the version number from the script file on GitHub. If a newer version exists, a small message appears below the top bar with an **Update** button (opens the install page of your userscript manager) and **Not now** (hides it for a day). Nothing is sent; it can be switched off in the settings. The userscript manager may ask once to allow the connection to `raw.githubusercontent.com`.

### Settings & languages
Open the settings with the gear-puzzle button added to the right-hand menu (or from the Tampermonkey menu). Switch features on and off and set your hourly rate. The script is available in **English** and **Hungarian (Magyar)**. The language follows the game's language automatically; you can override it in the settings. Changes apply after reloading the game.

![Settings](screenshots/settings.png)

## Installation
1. Install [Tampermonkey](https://www.tampermonkey.net/) (Chrome, Edge, Firefox, Safari, ...).
2. Click **[Install](https://raw.githubusercontent.com/hahahlolasd/TW-QOL-Toolkit/main/the-west-qol-toolkit.user.js)** and confirm in Tampermonkey.
3. Reload The West. The toolkit works on every world (`the-west.*`).

**Coming from the separate scripts?** The toolkit replaces *The West Market Fixer*, *The West Top Bar* and *The West Deals*. Disable or remove those to avoid duplicates. Script storage is per script, so the old customer list is offered for import on first start (answer *Yes* in the world it belongs to).

## Notes
- The game lists only the first ~100 of your market offers, so the "money on the market" sum can be lower than the real one in that case.
- The script only reads game data and fills in fields; it never buys, sells or collects anything on its own.

## License
Free to use and modify.
