Below will be moved to the docs on realm.io. But be better explained with workarounds.

## Current Limitations
- `NULL` values are not supported (add an additional `isNULL` field instead).
- Inheritance not supported (use composition instead).
- Notifications about changes in a Realm does not say what changed, just that something changed.
- Date is truncated to precision of one second, and dates before 1900-12-13 and after 2038-01-19 are not supported.
- Realm files cannot be accessed by concurrent processes. Although Realm files can be accessed by multiple threads concurrently, they can only be accessed by a single process at a time. Moreover, it is not possible to hand over objects to another thread. 
- Nested Transactions not supported.