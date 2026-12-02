# Low Level Design Interview Questions: Amazon and Uber's Most-Asked Problems, the 45-Minute Answer Framework, and the 4 Patterns That Matter Most (With a 15-Problem Practice Bank)

Low level design interview questions ask you to take a one-line brief like "design a parking lot" and turn it into classes, data structures, and working code, usually inside 45 minutes. Across the two most-discussed company lists right now, both compiled from candidates' recent interview experiences, one problem tops both: the parking lot. And if your round is with Uber, diagrams alone won't pass. As the compiled Uber list puts it: "Code is required, not only class diagrams. You will need to implement 2–3 most important functions."

This guide covers the ten questions asked most at Amazon and the ten at Uber, the five problems that show up on both lists, a minute-by-minute answering framework, a 15-problem practice bank with the key classes and patterns for each, and the mistakes that sink most candidates.

> **Quick take:** Most readers prepping for Amazon or Uber LLD rounds should drill the five intersection problems below against a 45-minute clock first. If you want structured course content, AlgoMonster's Pro plan now includes a dedicated Low-Level Design module alongside its coding-pattern curriculum, at roughly **$99/year** or **$189 lifetime** per the most recent third-party check (October 2026; confirm the live price before paying). 👉 [Check AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)

## What LLD rounds actually test (and who gets them)

LLD is the process of converting a high-level design into detailed, implementable components: the classes, their relationships, and how they behave at the code level. HLD decides how many servers you need and how they scale; LLD decides whether `ParkingFloor` holds a 2-D array of `ParkingSpot` objects and how `park()` finds a free one.

Three things worth knowing before you schedule interviews:

- **Amazon asks LLD even at SDE-1.** Candidate reports from late 2026 note that LLD is fair game for SDE-1, though the dedicated round is much more common for SDE-2 and above. SDET candidates get design questions too, often test frameworks, test-data generators, or reporting modules, and the same skills apply.
- **Uber's depth round demands code.** Uber runs a "depth in specialization" coding round in which LLD questions come up often, and the implementation bar is explicit: two to three core functions, written out.
- **The classics aren't going anywhere, but new flavors are appearing.** Prep lists updated for 2027 still lead with parking lots and ticket booking, and add AI-flavored prompts like a RAG-based QA agent or an AI travel planner. The same source notes that low-level rounds where you model classes and state machines are common for mid-level roles.

## Amazon LLD interview questions, ranked by frequency

This list is a Reddit compilation of recent Amazon candidate interview experiences, not anything official. It's ordered by how often each problem shows up.

1. **Pizza pricing system.** Build a pizza, add toppings, compute the total. Some interviewers expect the Decorator pattern; the list's author argues that forcing it "just complicates the solution without adding any benefit," and recommends a simple solution with a separate rules class. The follow-up business rules split into two kinds: **mutual exclusion rules** (cheese burst can't go on a small pizza, and never together with mushroom) and **price calculation rules** (30% off corn when you take more than two servings, 20% off onions on large pizzas).
2. **Unix file search.** Filter files by size, extension, or a substring of the name: "list all files under 2 MB," "list all .pdf files." Multiple interchangeable criteria point to Strategy. The classic follow-up, combined AND/OR queries ("over 2 MB AND extension .jpg"), points to the Specification pattern.
3. **Parking lot.** The list calls it "THE most common LLD interview question," full stop. Support park and unpark, search parked vehicles by number, and count free spots per floor for a given vehicle type. The entity split: a `ParkingLot` holds a list of `ParkingFloor` objects, and each `ParkingFloor` holds a 2-D array of `ParkingSpot` objects arranged in rows and columns. Multiple spot-allocation strategies map to the Strategy pattern.
4. **Warehouse locker allocation.** Add lockers of different sizes, assign incoming packages to them, and free them on pickup.
5. **Chess game.** Create pieces through a factory (king, queen, pawn), and implement each piece's movement as a strategy: straight for the rook, diagonal for the bishop, the 2-plus-1 L-shape for the knight.
6. **Splitwise-style expense sharing.** Record group expenses with who paid how much, split them evenly, then track how much each person owes or is owed.
7. **Restaurant ordering and ratings.** Zomato/Swiggy/DoorDash-style: search restaurants by dish, place orders, rate them. Views listing restaurants sorted by average rating must refresh whenever an order is rated, which the list flags as an ideal Observer use case.
8. **Stock broker platform.** Zerodha/Groww-style: buy and sell orders, account balance, holdings. When a stock price changes, the system closes matching open orders.
9. **Movie ticket booking.** Add cinemas and shows, book and cancel tickets, then list every cinema in a city showing a given movie and every show in a cinema showing it. Those two search views need updating whenever a new show is added. Observer again.
10. **Elevator system.** A lift sits in one of three states: Moving Up, Moving Down, Idle. Each state decides differently whether to stop at a floor or accept a new request. State pattern.

The same compilation warns about a third category: DSA-oriented design questions like autocomplete for a search engine, which can land in either the DSA round or the LLD round. Don't skip them.

## Uber LLD interview questions: code required

Same caveat, different company: this list is a Reddit compilation from recent Uber candidate experiences. Uber's version runs in the depth-in-specialization round, where the bar is working code.

1. **Hit counter.** Hundreds of users hit a site's pages simultaneously; record visit counts per page and return them on demand.
2. **Meeting room reservation.** A fixed list of rooms; book and cancel meetings while ensuring no two meetings overlap in the same room.
3. **In-memory file system.** Support mkdir, pwd, and cd, including wildcard path segments like `*`.
4. **Fantasy-sports leaderboard.** One team per user, built from one or more players. Players gain or lose points as a live match progresses, a user's score is the sum of their players' current scores, and you must support Top-K queries by user score.
5. **Train platform management.** Assign trains to platforms, one train per platform at any moment, with time-based queries and a clean, extensible object-oriented design.
6. **Movie ticket booking.** BookMyShow-style, across cities and screens, one or more seats at a time, plus the two movie-search queries.
7. **Parking lot.** Multi-floor, spots arranged in rows and columns, with 2-wheeler and 4-wheeler spot types for now.
8. **Restaurant food ordering and rating.** The same dish ("veg burger") sold by several restaurants; find the top-rated restaurant overall and the top-rated one for a specific dish.
9. **Text editor with undo and redo.** Line-based storage with insert and delete; lines are 0-indexed, the text contains no newlines, and each operation targets a single line.
10. **Car rental system.** Full-day bookings plus trip-cost calculation at the end.

Does Uber actually ask LLD? The comment thread on that list argues about it. One commenter had the parking lot question there a few years ago. Another counted multiple recent US new-grad experiences mentioning an LLD round and guessed it may simply depend on the interviewer. Two more said flatly that Uber in India definitely asks LLD. The safe assumption is to prepare for it regardless of region.

## The five must-do problems (from cross-checking both lists)

Neither list is official, but cross-referencing them gives a defensible priority order.

**Parking lot** is the only problem both lists flag at the top. Amazon's compilation calls it the most common LLD question anywhere, Uber candidates report getting it in the depth round, and a commenter on the Amazon list recalled their 2012 Amazon new-grad onsite asking exactly this, then failing after modeling the physical garage instead of the software problem. Model the system, not the building.

**Movie ticket booking** and **restaurant food ordering with ratings** appear on both lists, with the same Observer twist in both: views sorted or filtered by rating or showtime must refresh when the underlying data changes. **Splitwise-style expense sharing** and the **elevator system** round out the high-frequency set, and both also appear on a general most-frequent-15 list of LLD problems.

If you only have time for five problems before an interview, make it these: parking lot, movie ticket booking, restaurant ordering with ratings, expense sharing, and the elevator.

## AlgoMonster plans and pricing at a glance

At some point the question shifts from "which problems" to "where do I drill them." AlgoMonster's Pro subscription ran about **$99/year** (billed annually, shown as roughly $8.25 a month) and **$189** as a one-time lifetime payment against a $378 list price, according to a third-party review that checked the official subscribe page directly in October 2026. Reviews published at other points in the year quote higher figures, so treat every number here as a snapshot and confirm the live price before paying.

What Pro includes, per AlgoMonster's own subscribe page: Core Patterns, Company Question Banks, AI Coding Interviews, a dedicated Low-Level Design module, Foundation, LLM Fundamentals, and Agentic Workflows, plus unlimited Speedrun drills, interactive algorithm visualizers, and free updates to Pro content. Specialized courses built with external partners, such as Quant SWE Interview Prep, are sold separately. A free tier exists with limited access.

| Plan | What's included | Price | Billing | Subscribe |
| --- | --- | --- | --- | --- |
| Free | Some free content, limited AI assistant usage, community support | $0 | — | [ Start on the free tier](https://algo.monster/subscribe?fpr=li69) |
| Pro (annual) | Full Pro library including the Low-Level Design module, Core Patterns, company question banks, AI coding interviews; Speedrun drills, visualizers, free updates | ~$99/year (≈$8.25/mo, Oct 2026 check) | Annual | [ Check Pro annual pricing](https://algo.monster/subscribe?fpr=li69) |
| Pro (lifetime) | Same Pro content and free updates, one payment | ~$189 one-time (vs $378 list) | One-time | [ Check lifetime pricing](https://algo.monster/subscribe?fpr=li69) |

Who each fits: the free tier tells you whether AlgoMonster's teaching style works for you. Annual Pro covers a normal prep cycle. Lifetime only pays off if you expect to interview across multiple years or job switches.

## 15 classic LLD problems and how to solve them

Company lists rotate, but the underlying problem bank is stable. This table condenses the most-repeated fifteen, with the key classes and the data structure or pattern each one turns on.

| Problem | Key classes | Key data structure / pattern |
| --- | --- | --- |
| Parking lot | Vehicle, ParkingSpot, Ticket, ParkingLot | TreeSet of free spots per size; Strategy for fees |
| Vending machine | Item, VendingMachine, State | State pattern; bounded-knapsack change making |
| Elevator | Elevator, Request, Scheduler, Dispatcher | TreeMap of stops; LOOK scheduling as a Strategy |
| Library management | Book, Copy, Member, Loan, Hold | FIFO reservation deque per book |
| LRU cache | Cache, Node | HashMap + doubly linked list |
| Movie ticket booking | Theatre, Show, Seat, Booking | Seat locking with timeouts; concurrency |
| Expense sharing (Splitwise) | User, Expense, Split, BalanceSheet | Map of net balances; Strategy for split types |
| Snake and ladder | Board, Player, Dice, Game | Map of jumps; queue of players |
| Tic-tac-toe | Board, Player, Game | Row/column/diagonal counters for O(1) win checks |
| Rate limiter | RateLimiter, Bucket | Token bucket or sliding-window queue of timestamps |
| Logger | Logger, Appender, Level | Chain of handlers; Singleton or injected instance |
| ATM | Account, Card, ATM, Transaction | State pattern; cash dispensing like change making |
| Hotel booking | Room, Booking, Guest | Interval-overlap checks with a TreeMap per room |
| Food delivery | Restaurant, Order, DeliveryPartner | Order state machine; Strategy for assignment |
| Chess | Board, Piece, Move, Game | Polymorphic move validation per piece |

## How to structure a 45-minute LLD answer

Interviewers grade the order of your 45 minutes as much as the output. A minute-by-minute breakdown that recurs across prep material:

| Minutes | Do |
| --- | --- |
| 0–5 | Requirements: ask questions, list must-haves and explicitly out-of-scope items |
| 5–12 | Entities: nouns become classes, verbs become methods; sketch a class diagram with relationships |
| 12–15 | Variation points: where will the rules change? Put interfaces there and name the pattern |
| 15–35 | Code the core: enums, records, main classes, and the 2–3 key methods, choosing data structures deliberately |
| 35–40 | Walk through a scenario out loud, including one error case |
| 40–45 | Extensions: concurrency, scale, new features, and how the design absorbs them |

On data structures, pick by the dominant operation. HashMap for lookups by ID. TreeMap or TreeSet when you need "nearest" or ordered access. Deque for FIFO queues like library holds. PriorityQueue for "most urgent first" like an elevator dispatcher. Leaving the key operation at O(n) when a TreeMap gives O(log n) is a listed failure mode.

## Which design patterns come up most?

Four patterns dominate the classic problem bank. Match them by what the requirement sounds like:

| If the requirement sounds like... | Reach for | Seen in |
| --- | --- | --- |
| Several pricing, routing, or scheduling policies | Strategy | Parking fees, elevator scheduling, chess moves, split types |
| Behavior changes with internal state | State | Vending machine, elevator, ATM |
| Views or users must be notified on change | Observer | Rating-sorted restaurant lists, stock alerts, new-show search views |
| The input decides which class to create | Factory | Chess pieces, notification types |

Beyond those four: Decorator for freely combinable add-ons (coffee, pizza toppings), Adapter for third-party or legacy APIs, Builder for objects with many optional fields, Singleton for one shared config instance. One caution that appears in every mistakes list: patterns added for show rather than for a requirement read as a negative. On the pizza question specifically, experienced candidates recommend shipping the simple solution first and introducing Decorator only if the interviewer pushes on extensibility, explaining the trade-off when you do.

## Mistakes that fail LLD rounds

The recurring failure modes are concrete:

- Starting to code before aligning on requirements.
- One god class that does everything, or a pile of classes with no behavior.
- Deep inheritance hierarchies where composition plus an interface would do.
- Patterns added for show rather than for a requirement.
- Ignoring illegal operations: paying for an order twice, booking an already-occupied seat, returning a book that was never borrowed.
- Data structures that make the key operation O(n) when O(log n) or O(1) was available.

## How to practice LLD interview questions

Pick five classic problems to start: parking lot, elevator, library, expense sharing, and the rate limiter. For each one, spend a timed 45 minutes designing on paper, then code the core flow once, then review against a checklist of requirements, entities, variation points, and data-structure choices. After five problems the same building blocks start repeating, and new problems feel like variations rather than blanks.

Two additions make the practice stick. First, compare your finished design against a strong reference solution and note what you missed; that comparison step is where most of the learning happens. Second, do one classic system per week, designing it and then coding the core flow, rather than batch-drilling the night before.

On tools: AlgoMonster's fit here is as a structured curriculum, not a mock-interview service. Its core strength is the DSA pattern side, and Pro now adds the Low-Level Design module plus AI coding interview practice, so one subscription covers both halves of a typical onsite. If your gap is specifically live pressure with a human interviewer, a mentor for mocks serves that better. 👉 [Browse AlgoMonster's Low-Level Design module and full Pro course list](https://algo.monster/subscribe?fpr=li69)

## FAQ

**What's the difference between LLD and HLD interviews?** HLD covers architecture: servers, scaling, caching, failure modes. LLD covers what the code looks like: classes, relationships, methods, and the data structures behind them. LLD questions sound like "design a parking lot" and expect class diagrams plus working key methods.

**How many design patterns should I use?** Only as many as you have variation points for. Interfaces belong where rules will change, such as pricing, scheduling, or notifications, and one pattern per genuine requirement beats a design stuffed with all 23 GoF patterns.

**Should I write full code or just class diagrams?** Be ready for code. Uber's depth round explicitly requires implementing the 2–3 most important functions, and Amazon interviewers commonly ask for core methods rather than diagrams alone.

**How do I handle concurrency in an LLD answer?** Raise it yourself when multiple users share state: seat locking with timeouts in movie booking, synchronized balance updates in expense sharing. You don't need a full thread-safety implementation, but naming where races occur and how you'd prevent them scores points.

## Which plan, and what to confirm before you pay

If your interview is in the next few weeks, spend them on the five intersection problems with a timer; no subscription substitutes for that. If you want structured content covering both the DSA patterns and LLD in one place, AlgoMonster's Pro plan is the fit: annual (~$99/year as of the October 2026 check) for a single prep cycle, lifetime (~$189) only if you'll be interviewing on and off for years. 👉 [Open AlgoMonster's current plans and pricing](https://algo.monster/subscribe?fpr=li69)

Two things to verify on the official page before paying: the live price, since third-party figures have differed across the year, and whether any specialized partner course you want is included in Pro or sold separately.
