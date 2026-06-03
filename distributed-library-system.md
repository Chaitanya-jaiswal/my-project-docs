# Distributed Library System

**GitHub:** [minedcaesar/os-library](https://github.com/minedcaesar/os-library)

A multi-process, multi-threaded library management system built as an Operating Systems course project. The system demonstrates core OS concepts including inter-process communication via named pipes, POSIX threads, mutex-based concurrency control, and Unix signal handling.

---

## Overview

The system simulates a network of independent library nodes. Each library runs as a separate OS process with its own in-memory book catalog. Clients interact with libraries by sending messages through named pipes (FIFOs). Multiple clients can communicate with the same library concurrently — each request is handled by a dedicated worker thread.

---

## Architecture

### `library.c` — Library Backend Process

Each library instance is a C process that:

- Loads a book catalog from a CSV file into memory at startup.
- Creates a named pipe at `/tmp/lib_cmd_<id>` to receive incoming requests.
- Spawns a **listener thread** that continuously reads from this pipe and dispatches each message to a new **worker thread**.
- Keeps the main thread idle in `sigwait()`, reserved exclusively for handling management signals (`SIGUSR1`, `SIGTERM`). This is intentional — it avoids the pitfalls of asynchronous signal handlers, which are unsafe for file I/O and locking.

**Concurrency model:**

The library maintains two levels of locking:
- A `users_lock` mutex guards the user registry (registration, lookups, reallocation).
- Each `Book` and each `User` has its own per-object mutex for fine-grained locking.

Lock ordering is enforced throughout: user lock is always acquired before book lock. This prevents circular waits and deadlocks.

**Dynamic memory:**

The user registry starts with a capacity of 50 and doubles via `realloc()` when full — a standard dynamic array growth strategy.

### `user.sh` — Client Script

A Bash script that acts as the command-line interface for library users.

```bash
./user.sh <username> <library_id> <operation> [args]
```

Supported operations:

| Command | Example |
|---|---|
| Register | `./user.sh Alice 1 register` |
| Borrow | `./user.sh Alice 1 borrow "1984"` |
| Return | `./user.sh Alice 1 return "1984"` |
| Search by title | `./user.sh Bob 1 search --by title "1984"` |
| Search by author | `./user.sh Bob 1 search --by author "Orwell"` |
| Search by year | `./user.sh Bob 1 search --by year 1949` |

**How it works:**

1. Creates a unique temporary response FIFO at `/tmp/<USERNAME>_<PID>` — the PID (`$$`) ensures no two concurrent invocations collide.
2. Formats the request as a pipe-delimited message, e.g. `USER|BORROW|ALICE|1984|/tmp/ALICE_1234`.
3. Writes the message to the library's input pipe in the background.
4. Reads the response with a 10-second `timeout` to avoid blocking indefinitely.
5. A `trap` statement ensures the temporary FIFO is always removed on exit, even if the script fails.

**Message format:**

```
Request:  USER|<OPERATION>|<USERNAME>|[args]|<RESPONSE_PIPE>
Response: <STATUS_CODE>|<MESSAGE>
```

Status code `0` indicates success; any other value indicates an error.

### `bootstrap.sh` — System Launcher

Initializes and launches the full multi-library system from a single CSV catalog.

1. Distributes books round-robin across N library instances into separate per-library CSV files.
2. Launches each `library` process in the background.

```bash
./bootstrap.sh <num_libraries> <catalog.csv>
```

### `manage.sh` — Admin Control Script

An administrative interface for querying and controlling running library processes.

```bash
./manage.sh status      # Dump diagnostics from all running libraries
./manage.sh list_books  # Print real-time book catalog from each library
./manage.sh list_users  # Print registered users and borrow status
./manage.sh stop        # Gracefully shut down all library processes
```

- `status` broadcasts `SIGUSR1` to all library processes, causing each to write a status file.
- `list_books` and `list_users` send `MGMT|LIST_*` messages through each library's command pipe.
- `stop` sends `SIGTERM`, triggering each library to clean up its FIFO, free memory, and exit.

---

## IPC Design

All communication between components uses **named pipes (FIFOs)**:

```
user.sh  ──[/tmp/lib_cmd_1]──▶  library (process 1)
                                      │
                        ◀──[/tmp/ALICE_$$]──
```

Each request carries the path of the caller's response pipe, so the library knows exactly where to write the reply. This gives each invocation of `user.sh` its own isolated response channel.

---

## OS Concepts Demonstrated

| Concept | Implementation |
|---|---|
| Named pipes (FIFOs) | Primary IPC mechanism between all components |
| POSIX threads (`pthreads`) | Each user request handled by a dedicated worker thread |
| Mutex locks | Per-user and per-book locks; global users registry lock |
| Deadlock prevention | Strict lock ordering enforced throughout (user → book) |
| Signal handling | `SIGUSR1` for diagnostics, `SIGTERM` for graceful shutdown via `sigwait()` |
| `SIGPIPE` suppression | `SIG_IGN` prevents crashes when clients disconnect mid-write |
| Dynamic memory | User registry grows with `realloc()`; all memory freed on shutdown |
| Process management | `bootstrap.sh` forks library processes; `manage.sh` signals and terminates them |
| Re-entrant functions | `strtok_r` used instead of `strtok` for thread-safe string parsing |

---

## File Structure

```
os-library/
├── library.c       # Library backend process (C)
├── user.sh         # User-facing client script (Bash)
├── bootstrap.sh    # System launcher — distributes catalog and starts libraries
├── manage.sh       # Admin control — status, list, stop
├── Makefile        # Build rules
└── csv_books/      # Sample book catalog CSV files
```

---

## Build & Run

```bash
# Build the library binary
make

# Start 3 library instances from a catalog
./bootstrap.sh 3 csv_books/catalog.csv

# Interact as a user
./user.sh Alice 1 register
./user.sh Alice 1 borrow "The Great Gatsby"
./user.sh Alice 1 return "The Great Gatsby"

# Admin operations
./manage.sh list_books
./manage.sh stop
```

---

## Team

This project was built collaboratively:

- **Chaitanya** — `user.sh` (client interface)
- **Gaspare** — `library.c` (backend process)
- **Giorge** — `bootstrap.sh` + `manage.sh` (orchestration)
