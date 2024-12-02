# Supported Commands

## 1. Status

**Command**:
```bash
status
```

**Parameters**:
- None.

**Description**:
- Retrieves the last event from the database, which could be one of the following statuses: `up`, `down`, `starting`, or `stopping`.
- If the last event indicates the server is `up`, it calculates the uptime (in `hh:mm:ss`) based on the time elapsed since the last `up` event.

***

## 2. Start Server (`up`)

**Command**:
```bash
up [--before yyyy-mm-dd hh:mm]
```

**Parameters**:
- `--before yyyy-mm-dd hh:mm` (optional): Specifies a time when the server should automatically go down.

**Description**:
- If the server has not already started, it generates the following events:
    1. `status=starting` with the current timestamp.
    2. `status=up` or `status=failed` (randomly determined) with a pause of 3-10 seconds between events.
- If the server is already started, no events are added.
- If the `--before` parameter is provided, the server will automatically stop at the specified time.

***

## 3. Stop Server (`down`)

**Command**:
```bash
down
```

**Parameters**:
- None.

**Description**:
- If the server is running, it generates the following events:
    1. `status=stopping` with the current timestamp.
    2. `status=down` or `status=failed` (randomly determined) with a pause of 3-10 seconds between events.
- If the server is already stopped, no events are added.

***

## 4. View History

**Command**:
```bash
history [--from yyyy-mm-dd] [--to yyyy-mm-dd] [--sort asc|desc] [--status up|down|starting|stopping]
```

**Parameters**:
- `--from yyyy-mm-dd` (optional): Filters events starting from the specified date.
- `--to yyyy-mm-dd` (optional): Filters events up to the specified date.
- `--sort asc|desc` (optional): Sorts the events in ascending (`asc`) or descending (`desc`) order. Default is descending.
- `--status up|down|starting|stopping` (optional): Filters events by status.

**Description**:
- Displays a list of events based on the given filters.
- If no parameters are provided, all events are shown, sorted by date (newest to oldest by default).
- If no matching events are found, outputs `No events found`.
