# SC2002 Restaurant Rush Assignment

## 1. Build and Run Instructions

Run all commands from the project root directory:

### Compile All Stages
```bash
javac stage1/*.java stage2/*.java stage3/*.java
```

### Play Interactively (Standard CLI)
```bash
java stage1.Main
java stage2.Main
java stage3.Main
```

### Run from bat file
```
Stage 1 -> Click on runstage1.bat
Stage 2 -> Click on runstage2.bat
Stage 3 -> Click on runstage3.bat
```


### Reproducible Victory & Defeat Runs (18 Turns)
| Stage | Reproducible Victory Command | Verified Victory Result | Reproducible Defeat Command | Verified Defeat Result |
| :---: | :--- | :--- | :--- | :--- |
| **Stage 1** | `java stage1.Main --demo-victory` | `VICTORY` (5 paid, `$75.00`, `74.40` avg satisfaction) | `java stage1.Main --demo-defeat` | `DEFEAT` (0 paid, `$0.00`, `N/A` avg, 3 unhappy) |
| **Stage 2** | `java stage2.Main --demo-victory` | `VICTORY` (4 paid, `$67.50`, `70.25` avg satisfaction) | `java stage2.Main --demo-defeat` | `DEFEAT` (0 paid, `$0.00`, `N/A` avg, 4 unhappy) |
| **Stage 3** | `java stage3.Main --demo-victory` | `VICTORY` (5 paid, `$86.10`, `84.00` avg satisfaction) | `java stage3.Main --demo-defeat` | `DEFEAT` (0 paid, `$0.00`, `N/A` avg, 4 unhappy) |




---

## 2. Stage Tags & Transition Evidence

### Stage Snapshots (Git Tags)
- **`stage-1` Tag:** `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/releases/tag/stage-1`
- **`stage-2` Tag:** `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/releases/tag/stage-2`
- **`stage-3` Tag:** `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/releases/tag/stage-3`

---


### Transition 1: Stage 1 → Stage 2
- **Commit Link:** `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/commit/cbfbb7c666d1c3f436bdaa36bf566829ec55e5a9`
---
#### A. What We Added (`2` New Classes)
| New File | Responsibility |
| :--- | :--- |
| `VIPCustomer.java` | Subclass of `Customer` with slower waiting decay (`DECAY_RATE = 5` vs. `8`) and polymorphic `10%` discount via `applyCustomerDiscount(int baseCents)`. |
| `CriticCustomer.java` | Subclass of `Customer` with faster waiting decay (`DECAY_RATE = 12`) and overridden `chooseFood(...)` that always selects the highest-preparation dish (`Pasta`, `$18.00`, 2 prep units). |

#### B. What We Modified (`7` Existing Classes) & Why
| Modified File | Reason for Modification |
| :--- | :--- |
| `Customer.java` | Added `public int applyCustomerDiscount(int baseCents)` hook (returning `baseCents` by default) so customer discounts are dispatched polymorphically without `instanceof` checks in `GameMgr` or `Waiter`. |
| `Order.java` | Renamed `priceCents` to `lockedPriceCents` (`getLockedPriceCents()`) and updated `Order(Customer, MenuItem, int lockedPriceCents)` so the customer's discounted price is locked when the order is taken. |
| `Waiter.java` | Updated `takeOrder(Customer, MenuItem)` to compute `int priceCents = customer.applyCustomerDiscount(item.getPriceCents())` and pass it into `new Order(...)`. |
| `ArrivalSchedule.java` | Updated scheduled arrivals so Arrival 2 (Turn 4) is a `VIPCustomer` and Arrival 3 (Turn 7) is a `CriticCustomer` while keeping the 6 deterministic arrival turns (`1, 4, 7, 10, 13, 16`). |
| `GameMgr.java` | Updated payment message to read `getLockedPriceCents()`. |
| `RestaurantUI.java` | Updated order bill display to read `getLockedPriceCents()`. |
| `Main.java` | Updated documentation header with Stage 2 verified demo output metrics. |

#### C. What Still Works (`12` Unchanged Classes)
- `Restaurant.java`, `Table.java`, `Staff.java`, `Chef.java`, `Cashier.java`, `MenuItem.java`, `SingleMenuItem.java`, `IOrderChoiceStrategy.java`, `DeterministicOrderChoiceStrategy.java`, `RegularCustomer.java`, `CustomerState.java`, and `OrderStatus.java` required **zero changes**, confirming that the Stage 1 core loop, table management, kitchen preparation, and payment logic remained intact.

---

### Transition 2: Stage 2 → Stage 3
- **Commit Link:** `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/commit/14013c90097c04b98b5950b0bb4e333a833c9c67`

#### A. What We Added (`3` New Classes)
| New File | Responsibility |
| :--- | :--- |
| `Host.java` | Subclass of `Staff` that seats at most one queued customer per turn at a free table before the `Waiter` acts. |
| `ComboMeal.java` | Subclass of `MenuItem` composed of `MenuItem[2] components`; sums component preparation units and prices the combo at `90%` of combined component prices rounded to the nearest cent. |
| `HappyHourPolicy.java` | Controller encapsulating once-per-game activation (`activatedOnce`), 2-turn active duration (`remainingTurns`), turn-start `+15` satisfaction recovery for unserved customers (`applyTurnStartRecovery`), and `20%` price discount (`calculateDiscountedPrice`). |

#### B. What We Modified (`8` Existing Classes) & Why
| Modified File | Reason for Modification |
| :--- | :--- |
| `Customer.java` | Added `recoverSatisfaction(int points)` to restore satisfaction (capped at `100`) for waiting or unserved customers during Happy Hour. |
| `Restaurant.java` | Added `Host` staff member (`getHost()`), expanded the menu from 3 to 6 items by registering 3 `ComboMeal` instances (`Salad + Pasta`, `Burger + Salad`, `Burger + Pasta`), and reset `Host` availability at turn start. |
| `Waiter.java` | Updated `takeOrder(Customer, MenuItem, HappyHourPolicy)` to apply the VIP discount first (`customer.applyCustomerDiscount(...)`) and then stack `happyHour.calculateDiscountedPrice(...)` if `happyHour.isActive()` is `true`, locking the resulting price into `Order`. |
| `DeterministicOrderChoiceStrategy.java` | Updated menu selection so every 4th non-Critic customer orders a `ComboMeal` while preserving the `Pasta → Burger → Salad` cycle for other arrivals. |
| `GameMgr.java` | Integrated `HappyHourPolicy` activation/recovery at the start of `executeTurn(int)` and added `processHostAction()` before `processManagerAndStaffActions(int)`. |
| `RestaurantUI.java` | Added `promptHappyHourActivation()` and `promptHostTask(Restaurant)` and displayed remaining Happy Hour duration in `displayStartOfTurn(...)`. |
| `DemoUI.java` | Added automated `Host` seating and Turn 4 Happy Hour activation for the reproducible `--demo-victory` run. |
| `Main.java` | Updated documentation header with Stage 3 verified demo output metrics. |

#### C. What Still Works (`13` Unchanged Classes)
- `Table.java`, `Staff.java`, `Chef.java`, `Cashier.java`, `Order.java`, `MenuItem.java`, `SingleMenuItem.java`, `IOrderChoiceStrategy.java`, `RegularCustomer.java`, `VIPCustomer.java`, `CriticCustomer.java`, `CustomerState.java`, and `OrderStatus.java` required **zero changes**. `Order.java` and `Cashier.java` worked seamlessly with `ComboMeal` and `HappyHourPolicy` because `ComboMeal` extends `MenuItem` polymorphically and `Order` already locked prices at order creation in Stage 2.

---

## 3. Team Members & AI Conversation History Links

| Team Member | Personal Branch | AI History Folder Link |
| :--- | :--- | :--- |
| `Mok Joon Keat Audric` | `Waaveee` | `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/tree/Waaveee/ai-history/` |
| `Ng Shi Hao` | `ShiHao_branch` | `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/tree/ShiHao_branch/ai-history` |
| `Shetty Vivaan Shashidhara` | `Vivaan_Branch` | `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/tree/Vivaan_Branch/ai-history` |
| `Thang Jing Min` | `Jm_Branch` | `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/tree/Jm_Branch/ai-history` |
| `Timothy Quek Jun Yu` | `Timothy` | `https://github.com/Waaveee/SC2002-Turn-based-Restaurant-Assignment/blob/Timothy/ai-history` |
---

## 4. Recorded Video Presentation Timestamps
| # |  Content | Timestamp | Presenter |
| :-: | :--- | :---: | :--- |
| 1 | Project Launch & Three-Stage Overview | `00:00` | `Ng Shi Hao` |
| 2 | Meaningful Manager Choices Under Staff Constraints | `00:50` | `Ng Shi Hao` |
| 3 | Dish Lifecycle — READY → SERVED → PAID | `01:31` | `Ng Shi Hao` |
| 4 | VIP and Critic Behaviour | `03:50` | `Thang Jing Min` |
| 5 | Stage 3 Features (Host, ComboMeal & Happy Hour) | `05:40` | `Thang Jing Min` |
| 6 | Reproducible Victory and Defeat Runs | `07:14` | `Thang Jing Min` |
| 7 | Stage 1 Class Diagram  | `07:38` | `Timothy Quek Jun Yu` |
| 8 | Stage 2 Class Diagram  | `08:43` | `Timothy Quek Jun Yu` |
| 9 | Stage 3 Class Diagram | `09:38` | `Shetty Vivaan Shashidhara` |
| 10 | Use Case Specification  | `12:53` | `Mok Joon Keat Audric` |
| 11 | Object Interactions, Fragments & Turn Delays  | `13:23` | `Mok Joon Keat Audric` |
