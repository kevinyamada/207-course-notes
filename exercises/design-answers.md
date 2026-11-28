# Design exercise answers

## Chapter 3 — Reading the account diagram

`Account` supplies the balance and deposit operation. Each subclass decides when it can honour a withdrawal. A savings account also promises to implement `InterestBearing`. The diagram leaves the account policies open. In this implementation, an overdraft limit is a nonnegative amount, and a rate of `0.02` means 2% per interest period.

```java
abstract class Account {
    protected double balance;

    public Account(double balance) {
        this.balance = balance;
    }

    public void deposit(double amount) {
        balance += amount;
    }

    public abstract boolean withdraw(double amount);
}

interface InterestBearing {
    void addInterest();
}

class ChequingAccount extends Account {
    private final double overdraftLimit;

    public ChequingAccount(double balance, double overdraftLimit) {
        super(balance);
        this.overdraftLimit = overdraftLimit;
    }

    @Override
    public boolean withdraw(double amount) {
        if (amount < 0 || balance - amount < -overdraftLimit) {
            return false;
        }
        balance -= amount;
        return true;
    }
}

class SavingsAccount extends Account implements InterestBearing {
    private final double rate;

    public SavingsAccount(double balance, double rate) {
        super(balance);
        this.rate = rate;
    }

    @Override
    public boolean withdraw(double amount) {
        if (amount < 0 || amount > balance) {
            return false;
        }
        balance -= amount;
        return true;
    }

    @Override
    public void addInterest() {
        deposit(balance * rate);
    }
}
```

The second exercise translates the vehicle code in the other direction. The solid arrows point from each subclass to its parent. The dashed arrow connects `ElectricCar` to the interface that supplies its charging contract. [Vehicle class diagram](../plantuml/exercises/vehicles-uml-starter.puml)

## Chapter 8 — Modelling the library

### 1. Nouns and responsibilities

| Noun or phrase | Design choice |
| --- | --- |
| Library, catalogue | The library is the system being modelled. A `Catalogue` keeps track of individual copies by their unique catalogue numbers. |
| Item, title, catalogue number | `Item` holds the two values. Two copies can have the same title and different catalogue numbers. |
| Book, DVD, three weeks, one week | A circulating `Book` starts with a 21-day loan period and a `DVD` with a 7-day period. Both inherit the same lending code from `CirculatingItem`. The periods are values in days. |
| Reference-only item | `ReferenceOnlyItem` keeps its format and catalogue identity. Only circulating items implement the `Borrowable` interface. A reference copy of a book can therefore appear in the catalogue without offering a borrowing operation. |
| Member, member number, librarian | A `Member` has a member number and a fee balance. A `Librarian` can update the catalogue and waive a fee. The specification gives them no shared account data or operations, so these are separate roles. |
| Loan, hold | A `Loan` records who borrowed one copy and when it is due. A `Hold` records who is waiting for that copy and when they joined its queue. |
| Late fee | The only required action on the fee is waiving a member's balance. An amount in cents on `Member` is enough for that action. |

| Verb phrase | Who carries it out |
| --- | --- |
| Log in with a member number | `MemberDirectory.logIn` looks up the member account. |
| Add an item to the catalogue | `Librarian.addItem` asks `Catalogue.addItem` to register the copy. The catalogue checks that its number is unique. |
| Borrow an item | `Member.borrow` asks the `Borrowable` copy to lend itself. A circulating copy with no active loan creates one, records the borrower, and calculates the due date from its loan period. |
| Place a hold | `Member.placeHold` asks the copy to record a `Hold`. The copy checks its current loan and keeps the holds in request order. |
| Waive a late fee | `Librarian.waiveFee` asks the member account to set its fee balance to zero. |

The loan and hold associations have different multiplicities. A circulating copy can have one current loan and several waiting members. [Library class diagram](../plantuml/exercises/library-uml-starter.puml)

### 2. Walking through a hold

1. Mina signs in. The member directory uses her member number to find her account.
2. Mina selects copy D42. The catalogue finds the `Item` for D42. It is a circulating DVD, so it supports `Borrowable`.
3. Mina's `Member` object calls `placeHold` on the copy. The copy checks `isOnLoan()` as part of recording the hold. If the loan ended after Mina selected D42, the request ends without adding a hold.
4. D42 has an active loan. It creates a `Hold` for Mina, appends it to its queue, and returns the recorded hold. The existing borrower and due date stay the same. Looking up D42 again gives access to the same queue.

The copy can answer “is this item on loan?” by checking its one current-loan link. That keeps the decision to accept a hold beside the state it uses. A separate loan register keyed by catalogue number could answer the same question and make library-wide overdue searches easier. In that design, borrowing, returns and holds all have to use the register so they agree on a copy's status.

### 3. Reserving a study room

| Use-case element | Answer |
| --- | --- |
| Name | Reserve a study room |
| Primary actor | A student |
| Preconditions | The student is signed in and has selected a room, date and time slot. |
| Trigger | The student requests the reservation. |
| Success outcome | One reservation belongs to the student for that room and time. Overlapping requests can no longer reserve it, and the student sees a confirmation. |

**Main success scenario**

1. The student submits the selected room and time.
2. The system reserves the requested slot for the student if it is still available. Even if two requests arrive together, at most one succeeds.
3. The system confirms the room, date and time to the student.

**Extensions**

- **2a. The room was taken after selection.** The system tells the student that the slot is unavailable and lets them choose another. The other student's reservation stays in place and the requesting student receives no booking.
- **2b. The reservation cannot be recorded because the booking service is unavailable.** The system reports that the booking failed and the student can retry. No reservation is created or confirmed.

## Chapter 9 — Applying SOLID

| Java feature | Connection to a design principle |
| --- | --- |
| Superclass constructor | Calling `super` gives the parent a chance to establish its invariants for every subclass. A subclass must also preserve the parent's behavioural contract for Liskov substitution to hold. |
| Generic type bound | `Box.max` can already compare any new type that implements `Comparable`. That illustrates the open–closed principle. |
| Private field | Keeping a balance private to its owner can confine changes in how it is stored to one class. This supports a class with a single responsibility. |
| Interface reference | A `Manager` that accepts an `IWorker` can manage a new kind of worker without knowing its concrete class. This is dependency inversion. |

The report example combines three reasons for a change. A tax calculation or wording change affects the report, a file format change affects saving, and a mail service change affects delivery. Keep report generation in `Report`, and give file writing and email delivery to separate classes. Each output class can consume the generated report without duplicating its content rules.

## Chapter 12 — Relating patterns to design principles

| Pattern | How the principle leads to the design |
| --- | --- |
| Simple factory | If several callers choose which concrete product to construct, each repeats the choice. Giving construction to one factory keeps that responsibility in one place. |
| Abstract factory | A caller that needs compatible products can depend on a factory interface. Adding a family of products supplies another implementation of that interface. |
| Builder | Moving step-by-step assembly into a builder gives the product and its construction process separate reasons to change. |
| Strategy | When the route algorithm varies, give each algorithm the same directions interface. A new strategy then works with the existing navigator. |
| Observer | When several views respond to a change, let them subscribe through a common interface. The publisher can notify a new view without changing its update code. |
| Façade | A caller that only needs to perform one task can use a narrow operation that coordinates the subsystem. This limits the interfaces and dependencies the caller needs to know. |
| Adapter | A client can keep using its expected interface when a service has different method names or parameters. An adapter translates calls and keeps the service-specific code together. |
