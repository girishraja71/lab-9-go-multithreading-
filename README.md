# Go Multithreading Banking Lab

A hands-on lab that shows how concurrency works in Go, using a simple bank account as the example. Each part builds on the last: it starts with plain sequential code, then shows a **race condition**, and then fixes it two ways: with **channels** and with a **mutex**.

## What you'll learn

- How goroutines run code at the same time
- Why shared data without protection causes race conditions
- How to send work through a **channel** so that one goroutine handles it
- How to protect shared data with `sync.Mutex` and wait for goroutines with `sync.WaitGroup`

## Project structure

```
lab-9-go-multithreading-/
├── README.md
└── go-multithreading-lab-main/
    └── go-multithreading-lab-main/
        ├── part3_sequential/   # Part 3: Basic sequential operations
        ├── part4_race/         # Part 4: Concurrent operations (race condition)
        ├── part5_channel/      # Part 5: Channel-based transaction processing
        ├── part6_mutex/        # Part 6: Concurrent operations with mutex
        └── Screenshot/         # Output screenshots for each part
```

## Requirements

- [Go](https://go.dev/dl/) 1.25 or later
- Any editor (VS Code with the Go extension was used here)

## How to run

Clone the repository, then run each part from its own folder:

```bash
git clone https://github.com/girishraja71/lab-9-go-multithreading-.git
cd lab-9-go-multithreading-/go-multithreading-lab-main/go-multithreading-lab-main

cd part3_sequential && go run main.go && cd ..
cd part4_race       && go run main.go && cd ..
cd part5_channel    && go run main.go && cd ..
cd part6_mutex      && go run main.go && cd ..
```

To see Go's race detector flag the bug in Part 4:

```bash
cd part4_race
go run -race main.go
```

## The lab, part by part

Every part starts with a customer balance of **$1000**.

### Part 3: Basic sequential operations

Two withdrawals run one after the other: a $700 phone transfer, then a $500 ATM withdrawal. The first goes through and the second is declined, because only $300 is left.

```
[Phone Transfer] Withdrawal successful. New balance: $300
[ATM Withdrawal] Insufficient funds for withdrawal of $500
Final Balance: $300
```

![Part 3 output](go-multithreading-lab-main/go-multithreading-lab-main/Screenshot/part3_sequential.png)

### Part 4: Concurrent operations (race condition)

The same two withdrawals now run as **goroutines** with no lock. Both check the balance before either one subtracts from it, so both see $1000 and both succeed. The account ends up **overdrawn**.

```
[Phone Transfer] Withdrawal successful. New balance: $300
[ATM Withdrawal] Withdrawal successful. New balance: $-200
Final Balance: $-200 (May be incorrect due to race condition)
```

A short `time.Sleep` between the check and the update makes the race easy to reproduce. This is a classic "check-then-act" bug.

![Part 4 output](go-multithreading-lab-main/go-multithreading-lab-main/Screenshot/part4_race.png)

### Part 5: Channel-based transaction processing

Instead of letting many goroutines touch the balance, every transaction is sent through a **channel** to one processor goroutine. Because a single goroutine handles them in order, they can't overlap. The processor also keeps a bank ledger. A negative amount stands for a deposit.

| Transaction      | Amount  | Result   |
|------------------|---------|----------|
| Phone Transfer   | $700    | Approved |
| ATM Withdrawal   | $500    | Declined |
| Online Purchase  | $200    | Approved |
| Salary Deposit   | -$1500  | Deposit  |

![Part 5 output](go-multithreading-lab-main/go-multithreading-lab-main/Screenshot/part5_channel.png)

> **Note:** `main()` closes the channel and returns without waiting for the processor to finish, so the program can exit before the last transaction and the final summary print (as in the screenshot). Adding a `sync.WaitGroup` or a `done` channel would make sure everything is processed.

### Part 6: Concurrent operations with mutex synchronization

Three goroutines run at the same time: two withdrawals and a $1500 salary deposit. Each one locks a `sync.Mutex` before reading or changing the balance, so only one can work on it at a time. A `sync.WaitGroup` waits for all three to finish.

```
[Salary Deposit] Deposit successful. New balance: $2500
[Phone Transfer] Withdrawal successful. New balance: $1800
[ATM Withdrawal] Withdrawal successful. New balance: $1300
Final Balance: $1300 (Guaranteed correct with mutex)
```

The order of the goroutines can change from run to run, but the balance stays correct and is never overdrawn.

![Part 6 output](go-multithreading-lab-main/go-multithreading-lab-main/Screenshot/part6_mutex.png)

## Comparison

| Part | Approach            | Safe? | Final balance           |
|------|---------------------|-------|-------------------------|
| 3    | Sequential          | Yes   | $300                    |
| 4    | Goroutines, no lock | No    | $-200 (wrong)           |
| 5    | Channel             | Yes   | Correct, in order       |
| 6    | Mutex + WaitGroup   | Yes   | $1300                   |

## Key takeaways

- **Don't share memory without protection.** Unprotected reads and writes from several goroutines lead to wrong results.
- **Channels** are Go's preferred way to coordinate: "Don't communicate by sharing memory; share memory by communicating."
- **Mutexes** are a simple, direct way to guard shared state when it must be shared.
- Use `sync.WaitGroup` (not `time.Sleep`) to wait for goroutines to finish.
- Run `go run -race` to catch race conditions early.

## Author

Girish Raja
