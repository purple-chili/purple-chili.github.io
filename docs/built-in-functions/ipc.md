# IPC

## Overview

IPC (Inter-Process Communication) in chili enables communication between processes, supporting both local and remote connections. It provides flexible authentication, adaptive compression based on network bandwidth, and compatibility with q and chili protocols.

As chili is supporting most q IPC protocol, most q interfacing packages can be used directly with chili.

## Environment Variables

- `CHILI_IPC_TOKEN`: On a client, if no password is provided, the connection uses this environment variable as the password (if set). On a listening process, when this variable is set every client must present the same value as its password, otherwise the connection is refused. When it is not set, only the username is checked (`--users`).
- `CHILI_NETWORK_BANDWIDTH`: Sets the network bandwidth in MB/s. If not set, defaults to 1000MB/s. The bandwidth value determines the IPC compression method.

## Compression

!!! tip

    The compression method is chosen based on the network bandwidth:

    - **> 2500MB/s**: No compression
    - **>= 1000MB/s**: LZ4 (better than ZSTD at this range)
    - **< 1000MB/s**: ZSTD (better than LZ4 at this range)

    Compression Ratios:

    - LZ4: ~62%
    - ZSTD: ~45%

## Connection Formats

- `q://` — Compatible with kdb+
- `chili://` — Only for `chili` and `pepper`

## Handle Types

- `Incoming`: Incoming connection from another process, used for receiving data,
- `Outgoing`: Outgoing connection to another process, used for sending data,
- `Publishing`: Publishing connection, used for asynchronously publishing data to a topic, (usually reusing an incoming connection)
- `Subscribing`: Subscribing connection, used for asynchronously subscribing to a topic, (usually reusing an outgoing connection)
- `Disconnected`: Indicates that the connection is disconnected
- `File`: File handle, used for writing strings to a file
- `Sequence`: Sequence file handle, used for writing mixed list to a sequence file
- `New`: an empty file handle, can be changed to `File` or `Sequence` when writing the first message(string for `File`, mixed list for `Sequence`)

## Functions

### `.handle.list`

No parameters, returns a dataframe of all current handles with the following columns:

- `num`: Handle number
- `socket`: Socket address
- `conn_type`: Connection type
- `ipc_type`: IPC type
- `is_local`: Whether the connection is local
- `on_disconnected`: Callback function for disconnected event

A finished inbound connection can appear as `Disconnected` until its slot is reused. A disconnected outgoing handle retains its number for `.handle.connect`.

| Parameters | Type | Description |
| ---------- | ---- | ----------- |
| None       | None | None        |

### `.handle.open`

Opens a handle to the specified socket and returns the handle number(i64).

| Parameters | Type       | Description    |
| ---------- | ---------- | -------------- |
| socket     | str or sym | Socket address |

New handles use the lowest available number from 4 through 1023. A number stays reserved while its IPC reader, hooks, or outstanding evaluation use it. Opening a handle fails if all 1,020 slots are occupied or reserved. A fresh handle starts with a zero tick count, and a sequence log starts with its existing message count.

Opening a `q://` or `chili://` handle waits up to 5 seconds to connect and up to 5 seconds for the server's handshake reply. If the server accepts the TCP connection but never replies, for example because it has run out of file descriptors, `.handle.open` fails with `handshake timed out` instead of blocking.

A sequence file (`file://`) is locked exclusively while it is open: opening a log that this or another process is already writing is an error, because a second writer would truncate at the last complete message and then overwrite the first writer's data.

=== "chili"

    ```chili
    handle:.handle.open(`q://:18000);
    handle:.handle.open(`chili://:18000);
    ```

=== "pepper"

    ```pepper
    .handle.open `q://:18000;
    .handle.open `chili://:18000;
    ```

### `.handle.exists`

Checks if a handle exists.

| Parameters | Type | Description   |
| ---------- | ---- | ------------- |
| handle     | i64  | Handle number |

=== "chili"

    ```chili
    .handle.exists(handle);
    ```

=== "pepper"

    ```pepper
    .handle.exists[handle];
    ```

### `.handle.close`

Closes the specified handle. For a connection this shuts the socket down, so the peer is disconnected and any reader thread on it stops. Subscriptions of the handle are removed.

Chili checks the connection before admitting the pre-eval hook and checks it again before admitting the query body. The pre-eval hook can deny the request by raising an error. Once admitted, a hook or query body can finish after the connection closes. A hook that returns after close cannot admit its query body. A timestamp recorded inside admitted work can be later than the close. Closing the connection in the open hook prevents its messages from reaching evaluation.

| Parameters | Type | Description   |
| ---------- | ---- | ------------- |
| handle     | i64  | Handle number |

### `.handle.connect`

Connects an existing handle, mainly for reconnecting a handle.

| Parameters | Type | Description   |
| ---------- | ---- | ------------- |
| handle     | i64  | Handle number |

### `.handle.onDisconnected`

Sets a callback function for the specified handle.

| Parameters | Type | Description       |
| ---------- | ---- | ----------------- |
| handle     | i64  | Handle number     |
| callback   | str  | Callback function |

### `.handle.rotate`

Swap a file handle's writer to a new `file://` path. Flushes the old writer first. Skips rotation when the target URI already exists in the handle map. For sequence files, accepts non-empty files and sets the handle tick count to the existing message count.

| Parameters | Type       | Description              |
| ---------- | ---------- | ------------------------ |
| handle     | i64        | Handle number            |
| uri        | str or sym | New `file://` path       |

### `.handle.rotateTick`

Same as `.handle.rotate`, and additionally sets the tick counter `tick_index` to the new file's message count in the same locked step. A tickerplant keeps its replay bound in `tick[0]`; resetting it in a separate statement leaves a window in which a concurrent `lpt` is counted against the old value. Rotating to the file that is already open changes nothing, counters included.

| Parameters | Type       | Description                                     |
| ---------- | ---------- | ----------------------------------------------- |
| handle     | i64        | Handle number                                   |
| uri        | str or sym | New `file://` path                              |
| tick_index | i64        | Tick counter to set to the new file's message count |

### `.handle.subscribing`

Start reading an outgoing handle: every message the peer publishes is evaluated as it arrives. The handle must be an outgoing connection; any other handle is left untouched and an error is returned.

| Parameters | Type | Description   |
| ---------- | ---- | ------------- |
| handle     | i64  | Handle number |

### `.handle.holding`

Start reading an outgoing handle in **hold mode**: published messages are read off the socket and parked in this process, not evaluated. Call it right after the subscribe request and before `replay`, then call `.handle.release`. The backlog that builds up during a slow replay then sits in the subscriber instead of the publisher's outbound queue.

| Parameters | Type | Description   |
| ---------- | ---- | ------------- |
| handle     | i64  | Handle number |

### `.handle.release`

Apply the messages parked by `.handle.holding` in arrival order, then switch the handle to live evaluation. Returns the number of messages processed. Live messages wait until the drain finishes.

If the connection closes before or during the drain, the call discards any remaining frames that have yet to be admitted and raises an error. The message ends with the stable suffix `(processed N, discarded M)`, where `N` and `M` are decimal frame counts. Previously processed frames keep their effects. A release with an empty buffer returns zero.

| Parameters | Type | Description   |
| ---------- | ---- | ------------- |
| handle     | i64  | Handle number |

=== "chili"

    ```chili
    info: h([`.tick.subscribe, []]);
    .handle.holding(h);
    replay(info(0), 0, info(3), [], 1b, h);
    .handle.release(h);
    ```

=== "pepper"

    ```pepper
    info: h (`.tick.subscribe; ());
    .handle.holding[h];
    replay[info[0]; 0; info[3]; (); 1b; h];
    .handle.release[h];
    ```

### `.handle.fsync`

Synchronize a file handle's data using Rust `File::sync_data` and the platform's
sync operation. In 0.11.4, the first non-interruption error propagates to the
caller. The engine preserves the original file description and advisory lock;
it does not reopen the path or retry a failed writeback on another descriptor.
Interrupted syscalls may retry on the same descriptor.

Normal return for a valid file handle means the OS sync operation succeeded.
After a writeback failure, durability is unknown; a later successful sync does
not prove that earlier failed writes were recovered. The host decides whether
to stop accepting publishes. This operation does not synchronize the parent
directory for file creation/rename and does not validate log frames or length.

| Parameters | Type | Description   |
| ---------- | ---- | ------------- |
| handle     | i64  | Handle number |

### `.handle.reply`

Fire-and-forget async write to any connected handle, including incoming caller connections (`this.h`).

| Parameters | Type | Description   |
| ---------- | ---- | ------------- |
| handle     | i64  | Handle number |
| msg        | any  | Message       |

## Code Snippet

=== "chili"

    ```chili
    // List all handles
    handles: .handle.list();

    // Open and connect a handle
    h: .handle.open (`chili://:18000);

    // Set a callback
    .handle.onDisconnected(h; my_callback);

    // Close a handle
    .handle.close(h);
    ```

=== "pepper"

    ```pepper
    // List all handles
    handles: .handle.list[]

    // Open and connect a handle
    h: .handle.open `chili://:18000

    // Set a callback
    .handle.onDisconnected[h; my_callback]

    // Close a handle
    .handle.close h
    ```
