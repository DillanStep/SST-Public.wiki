# JSON Performance Concerns

A common concern when looking at SST is the use of JSON files for data exchange between the DayZ server and the API.  
This page explains why this approach does **not** negatively impact server performance when implemented correctly.

## Short answer

No, SST does not harm server performance.

The JSON files used by SST are:
- Written at controlled intervals
- Lightweight
- Processed outside the game engine
- Archived to prevent growth

This is significantly safer than many alternatives.

## How SST uses JSON

SST uses JSON as a **bridge format**, not a real-time data store.

The DayZ server:
- Collects data during normal gameplay
- Writes structured JSON files on a timer
- Reads command queues at safe intervals

The API and dashboard:
- Read the JSON files externally
- Process, cache, and archive the data
- Never block or hook into the game thread

At no point is the server waiting on the API or web dashboard.

## Why JSON is safe in this context

### 1. File I/O is already normal in DayZ

DayZ already uses file I/O heavily:
- Player persistence
- Vehicle persistence
- Expansion data
- Logs and RPT output

SST operates within the same patterns the engine already uses.

### 2. Writes are batched and timed

SST does **not** write data every frame.

Examples:
- Position updates are batched
- Life events are logged on event triggers
- Inventory snapshots are written on demand or interval

This keeps disk activity predictable and low.

### 3. JSON size is controlled

SST prevents uncontrolled growth by:
- Rotating files
- Archiving old data to SQLite
- Keeping active JSON files small and focused

Large historical datasets are never reloaded by the game.

### 4. No real-time parsing in-game

The DayZ server:
- Writes JSON
- Reads command queues

It does **not** parse large datasets, perform queries, or filter data in-game.

All heavy work happens:
- In the API
- In the database
- In the dashboard

Outside the game process.

### 5. Compared to alternatives, this is safer

Common alternatives that are worse for performance:
- Constant RPC spam
- Real-time network sockets inside the game
- Heavy script hooks on every tick
- Long-running background loops

JSON + timers avoids all of these.

## Real-world usage

This approach is already proven in:
- Expansion logging systems
- Popular admin tools
- Community mods
- Server-side analytics setups

SST simply formalises and standardises the pattern.

## When performance issues can happen

Performance problems are usually caused by:
- Excessively short write intervals
- Unbounded file growth
- Poorly written custom scripts
- Slow or failing storage devices

SST avoids these by default and documents safe limits.

## Best practices

- Keep write intervals sensible
- Do not log data you do not need
- Allow the archive system to run
- Run the API on the same machine or fast storage

## Summary

JSON is not the problem.

Uncontrolled writes, poor timing, and bad scripting are.

SST uses JSON deliberately because it is:
- Simple
- Transparent
- Debuggable
- Safe when rate-limited

Used correctly, it has no meaningful impact on DayZ server performance.
