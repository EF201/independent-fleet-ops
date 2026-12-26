# Player manual

Everything the mod does, in detail. For what it is and how to install it, see the [README](../README.md).

## Forming a fleet

Open **Fleet Command** and choose the **New fleet** tab. Everything is on one screen, in five numbered sections,
and a new player only has to pick ships. The strip at the top says what is done and what is missing, and the first
thing missing is written beside **Create**.

1. **Ships.** Click a ship to pick it, and again to unpick it. A grey ship says why in its tooltip: your flagship
   and the ship you fly stay with you, the captain can only command so many, and your fleet can't be left without
   ships. 60 ships are shown, then **Show more**. A formed fleet has no fleet point limit.
2. **Captain.** Every fleet needs one; the first who is waiting is chosen for you. **Hire a captain** and
   **Promote an officer** work right there.
3. **Officers** (optional). Choose who flies each picked ship; officers already aboard come along.
4. **Supplies and fuel,** taken from your cargo. Drag the bars or use the buttons; the number beside a bar is how
   many units are taken. Fuel can be none, a share by tank size, full tanks, or any amount.
5. **Name and home.** Home is your fleet, or a market where you have storage access. If a home market's storage can
   no longer be used, your fleet becomes the home. A fleet on order already holds its name: no new or renamed fleet
   can take it. A suggested name moves on to a free one; a name you typed stays, with the reason it can't be used.

The summary shows the upkeep per month, the officers' part of it, how many officers the captain will hire and the
crew that moves. **Create** forms the fleet and shows it on the Fleets tab. The ships, officers and crew leave your
fleet, and the new fleet appears next to you. The captain then hires officers for ships without one. Your choices
stay while the screen is open, also if you look at another tab.

At a market with storage, you can also form a fleet from stored ships: choose **Independent fleets...**, the
**New fleet** tab and then **Storage here** above the ships. Crew, supplies and fuel then come from your fleet.

## Captains

The captain commands the whole fleet. The captain does not fly a ship, and every captain skill works on
the whole fleet.

- **Hire** a captain while docked at a market of size 3 or larger that is not hostile. Each market offers 3
  candidates, renewed every 30 days. You pay a hiring fee of one month's salary. Candidates are level 1 to
  3 (higher at larger markets) and may already have up to two skills.
- **Promote** one of your officers. They leave your officer roster for good.
- Captains without a fleet wait in the **captain pool**. You can dismiss them on the **Captains** tab.
- **Salary:** 1,000 credits a month plus 400 per level. A waiting captain costs half.
- **XP and levels:** captains earn XP from completed orders, battles won, salvage, survey and exploration
  finds, and trade profit. Escort pays XP by the day. The level cap is 15. Each level gives one skill point.
- **Focus:** choose an aptitude and the captain spends points in it automatically, lowest tier first.
- **Respec** costs one story point, refunds all skill points and clears the focus.
- **Relieve captain** sends the captain to the pool. An acting captain with no skills takes over, drops all
  orders and brings the fleet home. An acting captain only takes orders to come back.
- **Replace captain** gives the fleet a captain from the pool.

The **Captains** tab of the operations screen lists every captain at the left: the idle ones first, then those in
command, those waiting for a fleet being built, and those away. A card shows the status, or the skill points to
spend. Below the list are what those without a fleet cost per month, **Hire** and **Promote**, and the officer
reserve with a **Dismiss** for each. At the right is the chosen captain: portrait, level, XP, status, salary, the
focus, the points to spend and the skill tree. Click a highlighted skill to learn it; hover over any skill to read
it. **Respec** and **Dismiss** (idle captains only) ask first. Setting a focus asks first if there are points to
spend.

### Skill tree

There are three aptitudes with five tiers of two skills. A tier opens after 2, 4, 6 and 8 points in that
aptitude. A captain can take only one capstone (tier 5).

| Tier | Logistics | Combat | Fleet |
|---|---|---|---|
| 1 | Quartermaster, Navigator | Drillmaster, Ambusher | Mentor, Escape Protocols |
| 2 | Frugal, Prospector | Coordinator, Boarding Parties | Officer Training, Wing Commander |
| 3 | Trader, Long Range | Crew Trainer, Hunter | Officer Management, Fighter Uplink |
| 4 | Supply Network, Pathfinder | Electronic Warfare, Shock Troops | Wolfpack, Veteran Crews |
| 5 | Independent Command, Self-Sufficient | Warlord, Raider Supreme | Fleet Admiral, Best of the Best |

The captain screen says what each skill does. The values are in `data/config/ifo_captain_skills.csv`.

### What skills do in battle

It depends on whether you take part.

**Battles you join** are fought ship by ship.

- The captain's admiral skills work on the ships of their own fleet: Drillmaster, Crew Trainer, Wing Commander,
  Fighter Uplink, Wolfpack and Warlord.
- With Coordinator and Electronic Warfare their ships add to the speed and ECM of your whole side, so yours gain too.
- Coordinator's speed bonus comes only from ships with an officer, most from frigates and destroyers. Wolfpack works
  only on frigates and destroyers with an officer.
- Drillmaster, Crew Trainer and Warlord work in full up to 240 deployment points of combat ships in the fleet, and
  less above that.
- An officer's own skills work on the ship they fly. Their personality decides how that ship behaves.

**Battles without you** are decided by the strength of the ships.

- An officer makes their ship stronger by 20% for each level above 1: +80% at level 5. Which skills they have makes
  almost no difference. A ship without an officer counts as level 1.
- Fleet points, hull damage, built-in and damaged hullmods and unused ordnance points count too. Combat readiness
  matters only below 40%.
- The captain's skills make the ships of their fleet stronger:

| Skill | Strength | Ships |
|---|---|---|
| Drillmaster | +3% | all combat ships |
| Crew Trainer | +5% | all combat ships |
| Electronic Warfare | +4% | all combat ships |
| Warlord | +6% | all combat ships |
| Veteran Crews | +3% | all combat ships |
| Coordinator | +3% | those with an officer |
| Best of the Best | +4% | those with an officer |
| Wing Commander, Fighter Uplink | +5% each | those with fighter bays |
| Wolfpack | +8% | frigates and destroyers with an officer |

- They add up, to at most +25% for a ship (before the setting below). The bonus for all combat ships gets smaller above 240 deployment points
  in the fleet, the one for fighter bays above 8 bays.
- That is worth more than it looks: by our estimate, +10% wins an even battle about 85% of the time and +20% nearly
  always.
- The captain also helps by hiring more and better officers (their level, and Officer Training).
- The setting **Captain skills in battles without you** changes the bonus or turns it off.

A fleet counts its strength without the captain's bonus when it decides whether to ask before it engages.

### When a fleet is lost

If any ship survives a battle, the captain and all officers survive. If the whole fleet is destroyed, the
officers the captain hired are gone for good. For the captain and your officers:

- If your fleet fought in the same battle and your side won, they are rescued from escape pods. The captain
  returns to the pool and the officers return to you.
- Otherwise, with **Escape Protocols** there is a 50% chance that they get away. They are back after 30 days.
- Otherwise they die.

## Officers

### Your officers

- Put officers on ships when you form a fleet, or later with the fleet's **Officers** button. It lists each ship
  with its pilot; pick who flies it from the list beside it, including nobody. Below are the officers without a
  ship and the reserve, and the buttons to add an officer without a ship, hire one, and switch the captain's hiring.
- Add officers from your roster or the officer reserve, or hire them at a market of size 3 or larger (you
  or the fleet must be docked there).
- Your officers in your fleets count against your officer limit. A setting and some skills change this.
- They earn XP from their fleet's battles. **Level up** or **Train** on the Officers form chooses their new
  skills. An elite skill costs a story point.
- While a fleet is next to yours, you can return its officers to your fleet.
- If your roster is full, returning officers wait in the reserve at reduced pay. You can dismiss them on the
  **Captains** tab or the fleet's Officers form.

### The captain's officers

A captain hires officers of their own for ships that have none.

- A higher level captain and more combat ships mean more officers, of higher level. The largest ships get
  them first. Civilian and automated ships get none.
- They are hired when a fleet is formed or delivered, when ships join, after a refit, and when the fleet
  resupplies or unloads at home. An acting captain hires nobody.
- You pay the normal officer salary (the captain's wage skills apply), and no hiring fee. They do not count
  against your officer limit.
- They keep their level and earn no XP.
- Your officers come first. Put one on a ship of a captain's officer and that officer is dismissed if left
  without a ship. If your officer already flies a ship in the fleet, the two swap instead.
- They never join you. They leave when the fleet is disbanded or destroyed.
- The **Officers** form lets you dismiss one, or switch hiring off for that fleet. With it off, they leave at
  the next stop.

## Supplies, fuel, upkeep and limits

- Fleets use up supplies and fuel. When they run low, a fleet takes them from home storage or buys them
  at a friendly market with your credits.
- Upkeep (captain, officers, crew and marines) is charged monthly and shown in the monthly report under
  **Independent Fleets**. So are captains in the pool, officers in the reserve, and the captains and officers
  waiting for a fleet on order.
- **Fleet limit:** 2 fleets. One more with the Officer Management skill (yours). One more for each colony
  of size 6 or larger with a military base or high command. A fleet whose captain has Independent Command
  does not count.
- **Ship limit:** 30 ships per fleet, 40 with Fleet Admiral.

## Retreat and decisions

A fleet carrying out an order goes home on its own when its combat readiness falls below 30%, or its
strength falls below half of what it started with. It drops its other orders.

A fleet stops and asks you before:

- it does something that costs reputation with a faction that is not already hostile;
- it attacks a target that looks too strong (by default, more than 75% of its own strength).

You get a notification. Answer on the fleet's intel entry or in Fleet Command: **Proceed**, **Skip** or
**Recall the fleet**. After **Proceed** the fleet acts as soon as time runs again.

## The order queue

A fleet carries out one order at a time. **Give** in the order form replaces all orders. **Queue** adds one
behind them (up to 10 waiting). With **Repeat** on (**Toggle repeat queue** on the intel entry), completed orders
go to the back of the queue.
Return home and Disband do not repeat. **Recall** drops all orders and sends the fleet home.
Every order that ends gets one notice, even one that fails the moment it starts (its target is gone) just
before you cancel, replace or recall.

## Orders

| Order | What the fleet does |
|---|---|
| **Escort** | Follows your fleet and joins your battles. Never ends. |
| **Rendezvous** | Comes to you and hands over the cargo it doesn't need itself. If you lack room, it asks you. |
| **Return home** | Travels to its home and unloads the cargo it doesn't need itself. |
| **Disband** | Gives ships and cargo to your fleet if you are with it and it has room for the ships, else to home storage. Without a home market it comes to you, and your fleet needs room. Your officers return to you. |
| **Salvage** | Salvages one target, or everything in a system. |
| **Survey** | Surveys one planet, or every unsurveyed planet of a system. |
| **Explore** | Visits unexplored systems and reports notable finds. |
| **Trade** | Buys and sells goods. |
| **Patrol** | Patrols a system or an area and engages hostile fleets. |
| **Guard** | Orbits a place and engages hostile fleets near it. |
| **Raid** | Raids a market with the fleet's marines. |
| **Hunt** | Destroys a fleet or a hostile base, or sweeps a system. |
| **Invade** | Captures a market. Needs Nexerelin. |
| **Refit at home** | Repairs at the home market and can replace lost ships. |

### Salvage, Survey and Explore

- Targets are probes, survey ships, motherships, derelict ships, debris fields and caches.
- Loot and survey data go into the fleet's cargo. Loot that does not fit is lost.
- A fleet asks before fighting defenders that look too strong.
- Story and mission objects are never salvaged.
- A derelict ship that can be recovered is reported and left for you. So are finds only you can use, such as
  survey data, computer records, sleeper pods and blueprints.
- A survey needs the same crew, heavy machinery and supplies as your own.
- Explore looks within 10 light-years, or in a constellation. It plans up to 20 systems at a time and looks
  again when they are done. It can also survey and salvage as it goes. It does not go to hidden, abyssal or
  cut-off systems, or systems without jump points, and skips dangerous systems if the fleet is too weak.

### Trade

- **Auto-trader:** each trip it makes one purchase and one sale, in a radius (15 light-years) or in a
  constellation, within your budget (50,000 credits).
- **Route:** up to 8 legs that you define (goods, where to buy, where to sell, how many, lowest price).
- Money is paid from and into your credits. Trades change market stock and prices.
- One order is one trip. Repeat makes more trips. When you replace orders, the order form's **Keep trading**
  switch sets it.
- Hostile markets are skipped. The fleet's transponder setting limits where it can trade.
- Illegal goods are traded only if you allow smuggling in the settings.

### Patrol, Guard and Hunt

- Patrol, Guard and a sweep only engage fleets that are already hostile. Hunt can also target a neutral
  fleet that you can see; the fleet asks before it attacks.
- Patrol and Guard run until you give another order.
- Hunt can target a fleet, a hostile base that you have found, or sweep a system for 30 days.
- You pick the target from what is in your current system.

### Raid and Invade

- Targets are markets that aren't yours, in the fleet's system or in yours, and the market whose dialog you opened
  the screen from, wherever the fleet is. A market in a system fleets can't reach is never a target.
- A raid takes valuables or disrupts one industry. It follows the game's rules for marine losses, unrest
  and reputation. Raids count for missions and events.
- The fleet's log names the loot that was left behind for lack of room.
- An invasion lands marines and heavy armaments in a Nexerelin ground battle. Nexerelin's invasion rules
  apply.
- The fleet checks first that it is strong enough.

### Refit at home

Give the order and choose **Repair only** or **Repair and order replacements**. It needs a home market,
not your fleet. The fleet travels there, unloads and repairs. Repairs cost supplies.

Replacement ships are built like a fleet on order: same price, same time. The home market must be your colony
with working heavy industry. No captain is needed. The fleet waits for them. If the fleet has left, or has
no room, they go into storage.

## Transferring ships

When a fleet is next to yours and out of battle, **Transfer ships** moves ships in both directions. In the panel,
choose **To the fleet** or **To you**, click the ships (several at once), then **Move**.
Ships take their minimum crew along. Your flagship and the ship you fly stay with you (the panel shows them
greyed out), and each side keeps at least one ship.

## Ordering a fleet

At your colony with working heavy industry, choose **Independent fleets...** and then the **Build** tab.

- Pick hulls your faction knows, or set a **doctrine** (weights for warships, carriers and phase ships, a
  size preference and a target in fleet points) and let it choose.
- Choose a name, a captain, officers and up to 5 **orders on delivery**, which can repeat.
- The limit is 200 fleet points and the captain's ship limit. An order also takes a place under the fleet
  limit.
- You pay when you order: hull and fittings, times 1.25.
- Building takes 30 days plus one day per 5 fleet points. Stronger production is faster. A colony builds
  one order at a time. Without working heavy industry the order pauses.
- On delivery the fleet buys its starting supplies and fuel.
- With Nexerelin, you can spend fleet request points (the **Request points** slider on the Build tab) to save up to half the price.
- **Cancelling** an order yourself, on the **Build** tab or from its intel entry, returns 75% of the price and points.
- If the game cancels the order (for example, you lose the colony), you get 100% back.
- Ships whose mod was removed are not built. You get their price back in full.

The **Build** tab is shown only when the screen is opened from the menu of such a colony, or from anywhere (the ability
or the Command screen) while you are docked at one.

On the tab, the steps at the top show what is still missing. At the left are the hulls you know, with a name filter and
sorting by name, price, size or fleet points; add them with **+** and **+5**. **x** beside a chosen ship takes
all of that hull off. At most 60 are shown, so use the filter
to find others. In the middle are the chosen ships, the doctrine with **Pick ships for me**, and the orders being built
here, each with its days left, ships, fleet points, the price you paid and **Cancel** (it asks first and says what you
get back). At the right are the captain, the officers, the
orders on delivery and, with Nexerelin, a slider for fleet request points. The price, build time, officers to be hired
and supply bill stay in view. **Place the order** says why it can't be used, and asks with the price first.

## Where to find things

### Fleet Command ability

Put **Fleet Command** on your ability bar. It works anywhere, including hyperspace. It opens the fleet
operations screen, which pauses the game. Its top line is described under "Fleets tab". Below it are the tabs **Fleets**, **New fleet** and **Captains**. Close or Esc leaves the screen.

The **Fleets** tab is described below, **New fleet** under "Forming a fleet", **Captains** under "Captains" and
**Build** under "Ordering a fleet".

If the screen can't be opened, a message says so.

### Fleets tab

The top line of the screen is the same on every tab. At the right it shows your credits, how many fleets you have
and may have, and **Upkeep**: all you pay per month for your fleets, for captains and officers waiting without one,
and for those waiting for a fleet being built. **Close** is at the top right. Messages, such as why an order was
refused, appear on the lowest line. A text too long for its place ends in "..."; hover over it to read all of it.

On the left is a card for each fleet: its name and status, then its order, where it is, and its ships and fleet
points. The card's tooltip adds the captain, upkeep per month and home. Fleets waiting for a decision come first.
Click a card to select the fleet. Fleets on order are listed under the cards with their colony, days left, ships, fleet
points and the price you paid; hover for the ships and who goes along. **New fleet** below them leads to
the New fleet tab; it is greyed out when you have as many fleets as you can command. With no fleets, the tab says
how to start and has the same button.

On the right is the selected fleet:

- Its name, status, location and home.
- A waiting decision with **Proceed**, **Skip** and **Recall the fleet**.
- Its ships as icons, and its officers and the ship each flies; the captain's own officers are marked "(captain's)".
- The captain, with a button to the Captains tab and the switch for the captain hiring officers.
- Supplies and fuel as bars with the days they last, crew and cargo as bars against what the ships hold, the
  largest kinds of other cargo (hover for the rest) and the upkeep.
- The order queue: the active order, the waiting ones with **Up**, **Down** and **Remove**, and **Repeat**.
- The recent log, newest first.

On a narrow or low screen these are under each other in one scrolling box.

The actions are in a bar at the bottom. One that can't be used is greyed out, and its tooltip says why.

- **Orders:** **Give order** and **Queue order**, which open the order form (below), and **Recall**.
- **Fleet:** **Refit at home** (repair only, or repair and order replacements after confirming the price),
  **Change home**, **Rename**, **Transfer ships** (when the fleet is next to yours) and **Officers**.
- **Captain:** **Replace**, which opens the Captains tab for this fleet: choose, hire or promote a captain there and
  press **Command**. **Relieve** asks first.
- **Disband**, which stands apart and asks first. When the screen is opened at a market where you have storage access,
  **Into storage** stands beside it: the ships and cargo go into that market's storage and your officers return to
  you, at once if the fleet is there or with you, otherwise after it has come there.

Recall and Refit at home do what **Give** does in the order form for Return home and Refit at home. To send the
fleet to you, give it **Rendezvous** there.

The order form takes the place of the list and the fleet, with **Back** at the top right:

- When the screen was opened from a market or from an object's or planet's dialog, a **Fleet** list at the top
  changes which fleet the order is for. The order, its target and its options stay as far as that fleet can have them;
  if it can't take the order, the form says why. From an object or planet the form opens at once, with that target
  chosen and the first fleet that can go. **Give** then asks before it replaces the orders of a busy fleet.
- At the left the orders in groups (Gather, Trade, Protect, Attack, Fleet), one line each with a short
  description. One the fleet can't take is greyed out and says why instead. An order is always chosen at the
  start: the likely one for the dialog you came from, else the fleet's current order, else the first it can take.
- In the middle the targets. For **Salvage** and **Survey**, known targets in your system, everything in the
  fleet's system and, when the fleet is elsewhere and there is something to do, everything in yours (a row with its
  name). For **Patrol**, **Guard** and **Hunt**, what your system offers. For **Raid** and **Invade**, markets in
  the fleet's system and in yours, and the market whose dialog you came from, wherever the fleet is, with the
  raid's goal under the list. Each target shows its kind and its distance from the fleet; one in another system
  shows that system's name instead. An empty list says why, and an order without targets says so.
- At the right, what the order does, needs and when it ends, and its options. **Explore** has the survey and
  salvage switches and, when you are in a star system, the choice to explore around the fleet (the default) or
  around your system (its constellation; a system without one is explored within a radius). **Trade** has automatic
  trading (around home or in the constellation) with a budget slider or a typed amount, or a route you build leg by
  leg, and **Keep trading** (for Give only). **Refit at home** has repair only or
  replacements, with the price.
- **Give** replaces the fleet's orders and **Queue** adds the order behind them. The one you opened the form with
  is lit. Both are greyed out until the order is complete, and the reason for the lit one is written above them.
- In a narrow window (the Command tab can be one) the targets stand above the description.

### Market dialogs

A market's menu has one option of the mod, **Independent fleets...**. It shows when there is something to offer
there. It opens the fleet operations screen over the market's dialog, on the **Fleets** tab, with what this market allows: ships from its
storage on the **New fleet** tab (where you have storage access), hiring captains, and the **Build** tab (your colony with
working heavy industry). Close or Esc leads back to the market's menu. If the screen can't be opened, the dialog says so.

Orders from a market, under **Give order** there:

- **Trade** starts on **Automatic, around** this market, if it isn't hostile, hidden or an uninhabited planet. The
  constellation choice is then this market's constellation.
- **Raid** and **Invade** list this market for a fleet anywhere, unless it is yours or in a system fleets can't reach.
  A hostile market is picked from the start.

### Salvage and survey dialogs

The dialog of a salvageable object, and of an unsurveyed planet, offers **Assign an independent fleet...** It opens the
fleet operations screen over the dialog, on the order form with that place as the target and the first fleet that
can take the order (with no fleets, on the **Fleets** tab). Close or Esc leads back to the dialog, where you can still
explore or survey the place yourself. If a fleet can no longer do anything there, or the screen can't be opened, the
dialog says so.

### Intel

Intel entries are tagged **Independent Fleets**.

- One entry per fleet, with its map position, ships, cargo, orders and log. Its buttons: Proceed, Skip and
  Recall the fleet (when a decision is waiting), Set order, Queue order, Toggle repeat queue, Rendezvous,
  Recall, Replace captain, Rename, Disband. Set order, Queue order, Replace captain and Rename open the fleet
  operations screen at that part, for this fleet. Replace captain can always be used, as you can hire or promote a
  captain there. If the screen can't be opened, the entry says where else to go.
- One entry per order being built, with **Cancel the order**.

### Command screen tab

An **Independent Fleets** tab shows the same screen as the Fleet Command ability. You can turn the tab off in the
settings.

### LunaLib menu

The settings are in LunaLib's mod settings menu. The next section lists them.

## Errors

If running a fleet's order hits an error, the fleet stops. It drops its orders, holds its position and
shows **Needs new orders (error)**. You get a message. A new order, Return home or Disband sets it going
again. If it hits a second error within a day, the mod stops running that fleet until you give it a
command. Details are in `starsector.log`.

A save with an Invade order loads without Nexerelin. When that order runs, the fleet needs new orders.

## Settings

A limit or price that is fixed when an order is given or placed does not change for that order later.

### General

| Name | Default | Range | What it does |
|---|---|---|---|
| Base fleet cap | 2 | 0–20 | Fleets allowed before bonuses. 0: only bonuses and captains with Independent Command allow fleets. |
| Skills that raise the fleet cap | officer_management | - | Having any of these player skills allows one more fleet (one in total). `none` turns this off. |
| Colony size for a fleet bonus | 6 | 0–10 | Each colony this large with a military base or high command allows one more fleet. 0: size doesn't matter. |
| Max ships per fleet | 30 | 1–100 | Ship limit of a fleet. Fleet Admiral adds 10. Lowering it takes no ship away. |
| Tab on the Command screen | true | - | Adds the tab. Takes effect when a save is loaded. |

### Captains

| Name | Default | Range | What it does |
|---|---|---|---|
| Captain base salary | 1000 | 0–20000 | Credits per month for each captain. Also part of the hiring fee (one month's salary). 0: no base pay. |
| Captain salary per level | 400 | 0–5000 | Extra credits per month per level. Also part of the hiring fee. 0: all levels cost the same. |
| Idle salary multiplier | 0.5 | 0–2 | Share of salary for captains without a fleet (also those held for a fleet on order) and reserve officers. 0: no pay. |
| Captain level cap | 15 | 1–50 | Captains earn no XP at or above this level. A captain already higher keeps the level. The closer to the cap, the more and better officers a captain hires. 1: captains never level up, and all hire officers as the weakest captain does. |
| Captain skills in battles without you | 1 | 0–4 | Multiplies the strength that captain skills add to their fleet in battles without you. 0 turns it off. |
| Smallest market for hiring | 3 | 0–10 | Smallest market size for hiring captains and officers. 0 allows any market that is not hostile. |
| Candidates per market | 3 | 1–10 | Captains, and officers, offered at a market. |
| Candidate refresh time (days) | 30 | 1–365 | Days until new candidates. Changing it changes the candidates right away. |
| Fleet officers use the officer limit | true | - | Whether your officers in fleets count against your limit. Officers hired by captains never do. Checked only when an officer is assigned or hired. |
| Experience of fleet officers | 1 | 0–10 | Multiplier for the XP your officers in fleets earn from battles. 0 turns it off. |
| Officers hired by captains | 1 | 0–5 | Multiplies how many officers a captain hires for the fleet. 0 hires none. Never more than the game allows such a captain's fleet, or than there are combat ships without an officer. Officers already in a fleet stay. |
| Level of officers hired by captains | 0 | -5–5 | Added to the highest level of the officers a captain hires. The game's officer level limit still applies. Officers already hired don't change. |
| Captains hire officers | true | - | Whether captains hire officers in fleets whose own switch you haven't changed. |
| Experience from orders | 1 | 0–10 | Multiplier for captain XP from completed orders, escort days and captured markets. 0 turns it off. |
| Experience from battles | 1 | 0–10 | Multiplier for captain XP from battles won. 0 turns it off. |
| Experience from salvage | 1 | 0–10 | Multiplier for captain XP from salvage value. 0 turns it off. |
| Experience from finds | 1 | 0–10 | Multiplier for captain XP from survey and exploration finds. 0 turns it off. |
| Experience from trade | 1 | 0–10 | Multiplier for captain XP from trade profit. 0 turns it off. |
| Hunt experience per strength | 2 | 0–100 | Bonus captain XP per point of strength destroyed in a hunt (a sweep pays at its end), and per point of a market's ground defenders after a successful raid. 0 turns off both. The experience multipliers don't change it. |

### Behaviour

| Name | Default | Range | What it does |
|---|---|---|---|
| Retreat below combat readiness | 0.3 | 0–1 | A fleet on an order goes home below this average readiness (0.3 = 30%). 0: never for readiness. Not on Return, Disband, Rendezvous or Refit; a fleet you send out again while still below it is not recalled. |
| Retreat below strength | 0.5 | 0–1 | A fleet on an order goes home below this share of its starting strength. 0: never for losses; 1: after any loss. Same exceptions as for readiness. |
| Ask before engaging above | 0.75 | 0–5 | Enemy strength, as a share of the fleet's, above which it asks. Warlord doubles it. 0: asks about any armed enemy. |
| Resupply when below (days) | 15 | 0–120 | A fleet resupplies when supplies or fuel cover fewer days, or are under half of what it can hold if that is less. 0: never makes a trip. |
| Resupply up to (days) | 60 | 0–365 | Days of supplies and fuel a resupply takes on. Also the fuel kept at a cargo handover, and the supply room an auto-trader leaves. Never below the trigger. |
| Max distance to draw from home (LY) | 10 | 0–100 | Home storage is preferred over nearer markets within this distance. Farther off, home is like any other market. 0: only in the fleet's own system. |
| Starting supplies (days) | 60 | 0–365 | Days of supplies suggested when you form a fleet (also offered: none, half, double; fuel is chosen separately). Also the days of supplies and fuel a delivered fleet buys, and the supplies a fleet keeps at a cargo handover or repair. 0: none. |
| Never salvage | $ziggurat, $hamatsu, $onslaughtMkI, $gateScanDerelict, $limboMiningStation, $madeStationAShrine | - | Memory keys that mark objects never to salvage. Story and mission objects are left alone in any case. `none` empties the list. |
| Exploration radius (LY) | 10 | 1–100 | How far Explore looks from its starting system. Pathfinder increases it. Not used for a constellation. |
| Max systems per exploration | 20 | 1–100 | Systems an explore order plans ahead. It looks again when they are done, so it can visit more. |
| Skip dangerous systems below | 1 | 0–10 | A dangerous system is skipped if the fleet is weaker than this times the threat. 0: never. |
| Least threat in dangerous systems | 150 | 0–10000 | Smallest threat assumed in a dangerous system, in fleet strength. 0: only the hostile fleets there count. |
| Survey while exploring | false | - | Also survey. The order form's **Also survey** switch for Explore starts from it, and the order keeps your choice. An Explore order added on the **Build** tab takes the setting as it is when you add it. |
| Salvage while exploring | false | - | Also salvage. Applies in the same way as the survey setting above. |
| Trade radius (LY) | 15 | 1–100 | How far the auto-trader looks. Not used for a constellation or routes. |
| Max markets per trade search | 40 | 2–40 | Markets the auto-trader compares, nearest first. Not used for routes. |
| Max commodities per trade search | 20 | 1–20 | Goods the auto-trader compares. Not used for routes. |
| Least trade margin | 0.15 | 0–10 | Auto-trader: smallest profit after supplies and fuel, as a share of the cost of the goods (0.15 = 15%). 0: any profit. Routes use their own lowest price. |
| Default trade budget | 50000 | 0–10000000 | Preset auto-trader budget: credits spent on goods per trip. 0: buys nothing. Not used for routes. Fixed when the order is given. |
| Allow smuggling | false | - | Allows trading goods that are illegal at a market. |
| Engage range | 1500 | 100–20000 | Distance, in map units, at which hostile fleets are attacked on patrol, guard, sweep, raid and invasion orders. In an invasion they must also be this close to the target. |
| Guard radius | 1000 | 100–20000 | How far, in map units, a guard goes from its post. Fixed when the order is given. |
| Patrol radius | 4000 | 500–50000 | Size, in map units, of a patrol around a market or object (not a system patrol). Fixed when the order is given. |
| Days at each patrol point | 2 | 0–30 | Days a patrol waits at each point. 0: moves on at once. |
| Hunt sweep days | 30 | 1–365 | Length of a sweep. Fixed when the order is given. |
| Raid minimum advantage | 1 | 0–10 | Marine strength needed, times the defence. Disrupting also needs the game's own minimum. 0: no check. |
| Invade minimum advantage | 1.25 | 0–10 | Landing force strength (marines and heavy armaments) needed, times the garrison. 0: no check. The station check stays. |
| Raid marine reserve | 0 | 0–1 | Share of marines kept back in raids. 1 keeps all, so no raid can happen. |
| Largest fleet to order (FP) | 200 | 10–200 | Fleet point limit of an order, and of one order of replacements. |
| Build price multiplier | 1.25 | 0.1–10 | Multiplies the price of built ships, replacements too. Placed orders keep their price. |
| Refund on cancelling | 0.75 | 0–1 | Share of price and fleet request points returned when you cancel, as set at that moment. 0: nothing. An order the game cancels is refunded in full. |
| Base build time (days) | 30 | 0–365 | Days every build takes before fleet size. Ship production changes the total. Placed orders keep their time. |
| Fleet points built per day | 5 | 1–200 | Building speed at normal ship production. Placed orders keep their time. |
| Fleet request discount | 0.5 | 0–0.9 | Price saved when Nexerelin fleet request points cover the whole order; part cover saves that part. Replacement ships use no points. |

### Performance

| Name | Default | Range | What it does |
|---|---|---|---|
| Fleet log length | 10 | 1–10 | Events each fleet keeps; its intel entry shows the newest 10 at most. Applies to new fleets at once, to others after a load. |
| Update interval on orders (days) | 0.25 | 0.05–2 | In-game days between updates of a fleet carrying out an order. Lower reacts faster but costs more performance. |
| Update interval when idle (days) | 1 | 0.1–10 | In-game days between updates of other fleets (travelling or idle). Lower reacts faster but costs more performance. |

## Compatibility

- **Nexerelin:** adds Invade and fleet request points. It does not replace Nexerelin's Special Task Groups
  or Fleet Request. Without Nexerelin everything else works.
- **AoTD Seats of Power:** patrols and military bases are not changed. Our fleets have their own fleet type.
- **AoTD Vaults of Knowledge** and **Terraforming & Station Construction:** ordering a fleet uses this
  mod's own queue, not custom production. Any industry that counts as heavy industry works.
- **AoTD Theory of Toolbox:** trade uses the markets' own prices and stock, so its changes apply.
- **Industrial Evolution:** only ships that are really in your fleet or in storage are offered, so
  detachments are left alone.
- **Random Assortment of Things:** fleets are not routed into abyssal systems.
- **Faction and ship packs:** ships and factions are looked up in the game, so their ships can be used
  and ordered.

## Known limits

- The mod has not been played through in the game yet. Automatic tests in the real game cover part of it.
- Vanilla listeners that need an open dialog can't be told about a raid. Some are handled another way (a
  disrupt-industry mission, Kanta's protection). Security codes do not lower the fleet's marine losses.
- Raid goals that belong to missions or other mods are left to you.
- Remote salvage does not include breaking up ships near a probe for parts, debris accidents, player XP or
  AI cores from beaten defenders.
- A fleet's visit does not count as your visit for missions and events that look for unvisited systems.
- A replacement for a lost ship variant that you can't build is the base hull. A fleet remembers at most
  60 lost ships.
- The fuel days shown assume about 1 light-year a day.
- Delivered ships get no S-mods.
