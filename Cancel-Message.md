This page explains what the cancel message does.

### 1. How the cancel message works
The cancel message reused the `undo` field in the `sync` table. The cancel message does exactly the same thing as the undo message except that **the cancel message does NOT cancel a cancel message**.

Here is how it works:

1. **Create a cancel message**:
    1. Get the message `M` which we want to cancel. If `M` doesn't exist, we raise an exception.
    2. If `M` has been cancelled (or undone) before (whose `undo` is not 0), we raise an exception.
    3. Create a cancel message for `M`. If `M` a message is in our own channel, a `dispersy-cancel-own` message will be created. Otherwise, a `dispersy-cancel-other` will be created.

2. **Check an incoming cancel message**:
    1. Make sure the message we want to cancel exists.
    2. Check timeline.

3. **On incoming cancel messages**:
    1. Update the `undo` field in the database with the latest cancel messages.
    2. Call `cancel_callback`.

### 2. Scenarios
1. **A owns channel C1. A cancels A's message(s)**: allowed.
2. **A owns channel C1. A cancels B's message(s)**: allowed.
3. **A owns channel C1. B has cancel permission. B cancels B's message(s)**: allowed.
4. **A owns channel C1. B has cancel permission. B cancels A's message(s)**: allowed.
5. **A owns channel C1. B doesn't have cancel permission. B cancels B's message(s)**: NOT allowed.
6. **A owns channel C1. B doesn't have cancel permission. B cancels A's message(s)**: NOT allowed.
7. **A owns channel C1. B doesn't have cancel permission. A grants B the cancel permission. B cancels B's message(s)**: allowed.
8. **A owns channel C1. B doesn't have cancel permission. A grants B the cancel permission. B cancels A's message(s)**: allowed.
9. **A owns channel C1. B has cancel permission. A revokes B's cancel permission. B cancels A's message(s)**: NOT allowed. BUT the problem is whether we should keep B's earlier cancel messages (before the point his permission gets revoked) or not.


