# SST_ApiFeatureTemplate

`SST_ApiFeatureTemplate.c` is a reference implementation and starting point for adding new API-backed features to SST.

It defines the standard pattern used throughout SST for safely passing data between the DayZ server and the external API using JSON queue and result files.

This file is not intended to provide gameplay functionality by itself. It exists to:
- Enforce consistency across features
- Reduce boilerplate for contributors
- Prevent unsafe or poorly structured API integrations

## What this file demonstrates

The template shows both directions of SST’s file-based bridge:

### API → Server
- The external API writes a JSON queue file
- The server periodically reads and processes requests
- Results are written back to disk for the API to read

### Server → API
- The server writes optional snapshot/export JSON files
- The API reads these and exposes them via HTTP endpoints

This pattern is used by inventory actions, vehicle commands, economy features, and admin tools.

## File responsibilities

This template includes examples of:

- JSON DTO (Data Transfer Object) definitions
- Queue and result file schemas
- Safe timed polling loops
- Request validation and processing
- Optional server-side export snapshots
- Helper utilities for testing and debugging

It is designed to be copied and adapted, not modified directly.

## How to use this template

To create a new API-backed feature:

1. Copy `SST_ApiFeatureTemplate.c`
2. Rename the file to match your feature  
   Example: `SST_MyFeature.c`
3. Rename all classes prefixed with `SST_Template*`
4. Choose unique filenames for:
   - Queue file
   - Results file
   - Optional export file
5. Call `Start()` on your service from the mod init entrypoint
6. Add matching endpoints in the Node API:
   - One endpoint to write queue JSON
   - One endpoint to read results and/or exports

## JSON flow overview

### Queue file (API → Server)

Written by the API under:

$profile:SST/api/


Contains an array of requests with fields such as:
- requestId
- playerId (optional)
- action
- payload values
- processed / status / result (written by server)

The server:
- Reads the queue
- Processes unhandled requests
- Annotates each request with results
- Writes the results file
- Clears the queue

### Result file (Server → API)

Written after processing the queue.

The API:
- Reads this file
- Returns results to the caller
- Uses requestId to correlate responses

### Optional export file (Server → API)

Used for periodic snapshots or logs that do not require requests, such as:
- Heartbeats
- State dumps
- Summary data

## Execution model

- Runs only on the server
- Uses timed polling via the call queue
- Never blocks the game thread
- Processes requests in small, controlled batches

All heavy logic and querying is handled externally by the API.

## Safety rules enforced by this pattern

- No direct network sockets in-game
- No real-time RPC spam
- No long-running loops
- No secrets stored in JSON
- All player actions validated server-side

This keeps SST stable and predictable under load.

## Helper utilities

The template includes a small helper API that allows:
- Creating requests from in-game scripts
- Enqueueing actions without rewriting JSON logic
- Generating example JSON files for testing

In production, the external API is expected to own queue creation.

## When to use this template

Use this template when adding features such as:
- New admin commands
- Player-targeted actions
- Economy or trader operations
- Vehicle or inventory workflows
- Any feature requiring API ↔ server communication

Do not use it for:
- Purely internal logic
- One-off debug scripts
- Client-side features

## Summary

`SST_ApiFeatureTemplate.c` defines the contract between the DayZ server and the SST API.

If a feature talks to the API, it should follow this pattern.

Consistency here is what allows SST to scale without turning into a mess of custom logic.



