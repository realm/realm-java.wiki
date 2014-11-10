Below will be moved to the docs on realm.io. But be better explained with workarounds.

## Current Limitations
- You can only create an object in Realm. You can't add a "standalone" object.
- NULL values are not supported (add an additional isNULL field instead)
- Inheritance not supported (use composition instead)
- Notifications about changes in a Realm does not say what changed, just that something changed.
- Date is truncated to seconds
- Realm files cannot be accessed by concurrent processes. Although Realm files can be accessed by multiple threads concurrently, they can only be accessed by a single process at a time. 
- Nested Transactions not supported