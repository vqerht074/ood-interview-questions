# OOD Interview Questions: The 10 Problems Worth Practicing, a 6-Step Answer Framework, and What Interviewers Actually Grade (Plus Free and Paid Prep Options)

Object-oriented design (OOD) interview questions hand you a deliberately vague prompt, like "design a parking lot," plus a couple of loose constraints, and then leave you alone with the silence. There is no single right answer. What interviewers who run these rounds, including teams at Amazon, Uber, and Microsoft, are really grading is whether you can articulate the trade-offs between a solution that works now and one that handles change later.

Below you'll find what actually gets graded, a six-step framework sized for a 45-60 minute slot, the ten problems that come up most often with the follow-ups each one triggers, the mistakes that cost points, and how to prepare on a free budget versus paying for a course.

> **In a hurry?** AlgoMonster trains exactly the skill these rounds grade, pattern recognition under trade-offs, offers free sample lessons, and has sold full access as a one-time payment instead of another subscription. 👉 [See AlgoMonster's current plans and pricing](https://algo.monster?fpr=li69)

## AlgoMonster plans at a glance

There are two ways in: sample the free lessons, or buy full access to the complete pattern curriculum.

| Plan | What you get | Billing | Link |
| --- | --- | --- | --- |
| Free sample lessons | A portion of the pattern-based curriculum, enough to judge whether the teaching style works for you | Free | [Start with the free lessons](https://algo.monster?fpr=li69) |
| Full access | The complete pattern curriculum with guided practice problems | One-time payment | [See the current price and what's included](https://algo.monster?fpr=li69) |

Because full access has been sold as a one-time purchase rather than a subscription, the second year of ownership costs nothing extra, the opposite of subscription course platforms where the bill resets at every renewal. Promotions rotate, so treat the checkout page as the source of truth for today's price and the refund window before you pay.

## What OOD interview questions actually test

The vagueness of the prompt is deliberate, and the grading is predictable. Fahim ul Haq, Educative's CEO and a former senior software engineer at Microsoft, sums up the three things interviewers watch:

- Whether you can translate a complex, fuzzy problem into a concrete set of objects.
- Whether you understand how those objects interact.
- Whether you can recognize which proven design patterns fit and apply them.

Why do strong engineers still stumble? An engineer who says he has screened hundreds of candidates at Facebook and Microsoft points to four reasons: these problems turn abstract within minutes, several different designs can all be correct (which makes self-study feedback hard), most developers have never designed a complex system from scratch, and college teaches interfaces and inheritance as syntax rather than as decisions made under constraints.

## The question to ask in the first minute

Before you draw a single box, ask: "Are we focusing on a high-level class diagram, code structure, or a full implementation?" A typical round runs 45-60 minutes, and the three formats demand different time budgets. Asking costs about ten seconds and, in the words of the same Facebook and Microsoft interviewer, saves a tremendous amount of time later.

One deliverable has become increasingly popular in modern interviews: the code skeleton, where you write class and method declarations and leave the method bodies empty. It mirrors day-to-day development more closely than a pure diagram. When interviewers do want a full implementation, they typically simplify the problem so it fits the clock.

## A six-step framework for any OOD problem

Run the same sequence every time:

1. **Clarify the requirements** (5-10 minutes). Confirm the features in scope, ask about edge cases, and state your assumptions out loud. Skipping this is the most expensive mistake in the round.
2. **Identify the core objects** (3-7 minutes). Pick one primary use case and walk it end to end, mapping nouns in the requirements to classes. A parking lot produces ParkingLot, ParkingSpot, Vehicle, Level, and Ticket.
3. **Identify behaviors.** Verbs become methods: park(), remove(), find_available_spot(), calculate_fee().
4. **Define relationships.** Decide between inheritance, composition, and association for each pair. Check the has-a versus is-a question and the cardinality: one ParkingLot has many Levels, and each Level has many ParkingSpots.
5. **Apply SOLID.** The table in the next section shows what each principle looks like in the parking lot design.
6. **Address concurrency.** Find the shared mutable state and add appropriate locking. Double-bookings in a ticket system are the classic trigger, and mentioning optimistic locking or your language's synchronization primitives scores well here.

If time remains, the round usually closes with a deep dive of 10-15 minutes covering edge cases, inconsistencies the interviewer spotted, or a follow-up that stresses one part of your design. Budget for it mentally even though it is technically optional.

Data structure choices are part of the grade too. Pick between a List and a Set based on the access pattern, and remember a HashSet and a TreeSet are not interchangeable. Say your reasoning in one sentence and move on. Exhaustive analysis, or inventing your own structure, works against you.

### A 90-second lesson from the Blackjack question

A common warm-up is designing a program to play Blackjack, and it contains the whole lesson of the round in miniature. A first-cut design often puts scoring inside the Player class. Add one house rule, say ties counting as wins for the player, and you suddenly need a second Player subclass whose only difference is the scoring algorithm. The cleaner move is a separate ScoreManager object whose only job is scoring: the Game hands over a hand and gets back a winner. Change the rules again and only ScoreManager changes. Wire in Poker instead of Blackjack and almost nothing structural changes at all. That is Open/Closed thinking made visible, which is exactly what the interviewer wants to see.

## The 10 OOD interview questions worth practicing

Each problem below includes what interviewers typically probe. Practice them against the clock, talking out loud.

1. **Design a parking lot.** The canonical question. Expect probing on spot types (motorcycle, compact, large) versus vehicle types (motorcycle, car, truck), a fee schedule with hourly tiers (one common spec: $4 for the first hour, $3.50 for hours two and three, $2.50 after), payment at a floor console or at the exit gate in cash, card, or coupon, behavior when the lot is full, electric and accessible spots, and how you locate a specific parked car.
2. **Design an elevator system.** Elevator, ElevatorController, Floor, and Request objects. The hard part is the scheduling algorithm (look up SCAN and LOOK) and requests arriving from many floors at once.
3. **Design a chess game.** The graded core is per-piece behavior: every Piece subclass implements its own valid-move logic, and check detection is the standard follow-up.
4. **Design a library management system.** Books move through states (available, checked out, reserved), loans carry due dates, members have borrowing caps and fines, and search runs on title and author.
5. **Design a movie ticket booking system.** One cinema runs several halls showing different films at the same time, seat selection must stop two users from booking the same chair (your opening to discuss locking), and pricing varies for children, veterans, and other groups.
6. **Design an online shopping system.** (Amazon-style) How search surfaces products, cart and checkout semantics including something like one-click purchase, payment via credit card or gift card, and how useful reviews get weighted up while junk gets buried.
7. **Design a social network.** (Facebook-style) Profile search, following people without becoming direct connections, groups and pages alongside personal profiles, privacy lists that show content only to chosen connections, and notifications for pre-selected events.
8. **Design a car rental system.** Vehicles need unique identifiers and location tracking. Expect late fees, per-vehicle and per-member activity logs, and add-ons like GPS, full insurance, or roadside assistance. Branches are multiple and often sit near airports.
9. **Design a hotel reservation system.** Availability checks, overbooking handling, and cancellation policies are the graded core.
10. **Design an airline management system.** Flight scheduling, booking and cancellation, and daily flight updates. A related variant, the online stock brokerage, grades one thing above all: speed.

## The mistakes interviewers see most

The same principle violations show up again and again:

- **Single Responsibility (SRP)** is the most commonly violated. The symptom is a class with many reasons to change, like a UserService that handles authentication, profile management, email sending, and analytics. The fix is a split into UserAuthService, UserProfileService, and an EmailService.
- **Open/Closed (OCP)** fails when adding a behavior means editing existing code, usually a large if/else or switch keyed on type. Strategy or Factory patterns let you add new types without touching what already works.
- **Liskov Substitution (LSP)** violations announce themselves as a subclass that throws exceptions on inherited methods. When you see that, the inheritance hierarchy itself is wrong.

For the parking lot, the mapping looks like this:

| Principle | Parking lot example |
| --- | --- |
| Single Responsibility | ParkingSpot owns spot state; ParkingLot owns allocation |
| Open/Closed | Add vehicle types by extending the compatibility mapping, not by editing ParkingSpot |
| Liskov Substitution | Any Vehicle subtype works wherever Vehicle is expected |
| Interface Segregation | Spot, Level, and Lot each expose focused interfaces |
| Dependency Inversion | ParkingLot depends on the ParkingLevel abstraction, not a concrete class |

Save inheritance for genuine type hierarchies, like a Dog that is-a Animal. Deep chains hurt because a change to the base class breaks every subclass, and Java and Python only allow single inheritance anyway. Composition, where one class holds a reference to another and delegates to it, lets you swap behavior at runtime. The classic GoF guideline says to favor composition over inheritance, and Strategy, Decorator, and Proxy are all built on it.

## When the interview goes sideways

Real interviews rarely stay on the linear path, so have answers ready for the four most common curveballs:

- **Requirements change midway.** Acknowledge the new requirement, briefly assess its impact, then explain how your current design absorbs it or what trade-off it forces. If the interviewer keeps expanding one area, flexibility and scalability are probably part of what they're testing. Shifting scope can also hint at a blind spot in your design, so take a moment to re-evaluate.
- **The interviewer goes quiet.** Ask directly: "Would it be helpful if I clarified anything, or focused on a specific part of the design?"
- **You get stuck.** Say: "Here's the direction I'd take for now. Completing the rest of the system will give me the context to refine this." Then actually circle back later. It shows follow-through.
- **You disagree.** Stay calm, use a concrete example, and lean on trade-off vocabulary like time complexity, extensibility, and maintainability. Offer alternatives: "I considered both inheritance and composition. I chose inheritance here because..." If you're unsure what they're getting at, ask: "Would you mind giving a specific case where you see this approach falling short?"

Presentation habits that earn points: open with a high-level summary ("The system has three main components: A, B, and C. Here's how they interact."), sketch a class diagram or skeleton to anchor the conversation, explain the why behind each decision, and pick intuitive names so you explain less. Poor clarifying questions are the ones whose answers you already have, repeats of questions already answered (which signal inattentiveness), or tangents into irrelevant complexity.

## How to prepare, and when paying is worth it

Preparation itself costs nothing but time. Paying buys structure, curated problems, and feedback.

The free route is a timer, the six steps above, and the ten problems. Run each one in a realistic slot, talking out loud, because speaking the use cases surfaces expectations you would miss on paper. Write your solutions in a mainstream OOP language; Java, Python, C++, JavaScript, and Ruby are all accepted at big tech interviews.

If you want finished UML diagrams and reference code for exactly the ten problems above, dedicated OOD courses sell that. Educative's Grokking the Object-Oriented Design Interview has been the long-running option, and ByteByteGo teaches a deliverable-first framework similar to the one in this guide.

AlgoMonster attacks the same skill from the patterns side: learn a compact set of patterns, then drill mapping unfamiliar problems onto them. That is the third ability interviewers grade, and it transfers directly to the coding rounds that usually share your loop. Sample the free lessons first, and take the one-time full access if the teaching style clicks. 👉 [Start with AlgoMonster's free lessons](https://algo.monster?fpr=li69)

## FAQ

**How long is an OOD interview?** Usually 45-60 minutes, including a short requirements phase, the main design work, and a deep dive if time allows.

**Do I have to write runnable code?** Ask. The code skeleton format, declarations with empty bodies, has become increasingly common. When a full implementation is requested, the problem is usually scaled down to fit.

**Which programming language should I use?** Any mainstream OOP language. Java, Python, C++, JavaScript, and Ruby all work at big tech interviews.

**Is this the same as a system design interview?** No. OOD, often called low-level design, concerns the classes, objects, and relationships inside one component. System design concerns architecture, scaling, and infrastructure across services. Senior loops often include both.

## The short version

How to choose, depending on how you study:

- Disciplined with time to spare: the framework and the ten problems above cost nothing and cover exactly what the round tests.
- Want curated patterns and structured practice without stacking renewals: start with AlgoMonster's free lessons, then take the one-time full access if the style suits you. 👉 [Check AlgoMonster's current price and what's included](https://algo.monster?fpr=li69)
- Need UML walkthroughs of these exact problems: a dedicated OOD course is the better spend.

Before paying for anything, confirm two things on the checkout page: today's price and the refund window. And finish the free sample first. It is the cheapest possible filter.
