# SDateTime

`#include <certpp/time.hpp>` --- `certpp`

Represents a point in time as decomposed calendar fields, as carried by
the ASN.1 UTCTime and GeneralizedTime types.

## Fields

- `uint16_t year` --- Full year (e.g. 2025). UTCTime's 2-digit year is expanded per RFC 5280 (>=50 -> 19xx, <50 -> 20xx).
- `uint8_t month` --- 1-12.
- `uint8_t day` --- 1-31.
- `uint8_t hour` --- 0-23.
- `uint8_t minute` --- 0-59.
- `uint8_t second` --- 0-59.
- `uint16_t millisecond` --- 0-999. Always 0 for UTCTime; GeneralizedTime only, from its optional fractional-seconds part.
- `bool isUtc` --- True if the time is UTC ('Z' suffix). CEncoder only ever produces true (DER-canonical form).

## Methods

### `constexpr SDateTime(uint16_t y = 0, uint8_t m = 0, uint8_t d = 0, uint8_t h = 0, uint8_t min = 0, uint8_t s = 0, uint16_t ms = 0, bool utc = false) noexcept`

Constructs an SDateTime instance with the specified fields.

### `constexpr bool isZero() const noexcept`

Checks if this SDateTime instance represents the zero time (all fields are zero).

**Returns:** True if all fields are zero, false otherwise.

### `static SDateTime now(bool asUtc = false) noexcept`

Returns the current system time as an SDateTime instance,
with the isUtc flag set to true.

- **`asUtc`** --- If true, the returned SDateTime instance represents the current time in UTC. Otherwise, it represents the current local time.

### `static SDateTime from(uint64_t ms, bool asUtc = false) noexcept`

Constructs an SDateTime instance from the specified number of milliseconds from the Unix epoch (1970-01-01 00:00:00 UTC).

- **`ms`** --- The number of milliseconds (unix timestamp).
- **`asUtc`** --- If false, the returned SDateTime instance represents the local time. Otherwise, it represents the time in UTC.

**Returns:** A new SDateTime instance representing the specified point in time.

### `SDateTime toUtc() const noexcept`

Converts the SDateTime instance to UTC.

**Returns:** A new SDateTime instance representing the same point in time in UTC.

### `SDateTime toLocal() const noexcept`

Converts the SDateTime instance to the local time zone.

**Returns:** A new SDateTime instance representing the same point in time in the local time zone.

### `uint64_t toSeconds() const noexcept`

Converts the SDateTime instance to the number of seconds.

**Returns:** The number of seconds (unix timestamp).

### `uint64_t toMilliseconds() const noexcept`

Converts the SDateTime instance to the number of milliseconds.

**Returns:** The number of milliseconds (unix timestamp style).

### `SDateTime add(uint64_t ms) const noexcept`

Adds the specified number of milliseconds to the SDateTime instance.

- **`ms`** --- The number of milliseconds to add.

**Returns:** A new SDateTime instance representing the result of adding the milliseconds.

### `SDateTime subtract(uint64_t ms) const noexcept`

Subtracts the specified number of milliseconds from the SDateTime instance.

- **`ms`** --- The number of milliseconds to subtract.

**Returns:** A new SDateTime instance representing the result of subtracting the milliseconds.

### `SDateTime add(const STimeSpan& span) const noexcept`

Adds a time span to the SDateTime instance.

- **`span`** --- The time span to add.

**Returns:** A new SDateTime instance representing the result of adding the time span.

### `inline SDateTime subtract(const STimeSpan& span) const noexcept`

Subtracts a time span from the SDateTime instance.

- **`span`** --- The time span to subtract.

**Returns:** A new SDateTime instance representing the result of subtracting the time span.

### `STimeSpan diff(const SDateTime& other) const noexcept`

Calculates the difference between the current SDateTime instance and another SDateTime instance.

- **`other`** --- The other SDateTime instance to compare with.

**Returns:** A STimeSpan instance representing the difference between the two SDateTime instances.

### `inline SDateTime operator+(const STimeSpan& span) const noexcept`

Adds a time span to the current SDateTime instance using the + operator.

- **`span`** --- The time span to add.

**Returns:** A new SDateTime instance representing the result of adding the time span.

### `inline SDateTime operator-(const STimeSpan& span) const noexcept`

Subtracts a time span from the current SDateTime instance using the - operator.

- **`span`** --- The time span to subtract.

**Returns:** A new SDateTime instance representing the result of subtracting the time span.

### `inline SDateTime operator+=(const STimeSpan& span) noexcept`

Adds a time span to the current SDateTime instance using the += operator.

- **`span`** --- The time span to add.

**Returns:** A reference to the current SDateTime instance after adding the time span.

### `inline SDateTime operator-=(const STimeSpan& span) noexcept`

Subtracts a time span from the current SDateTime instance using the -= operator.

- **`span`** --- The time span to subtract.

**Returns:** A reference to the current SDateTime instance after subtracting the time span.

## Example

Reads the current time and checks it against a validity bound. now() and from() default to *local* time -- pass true for UTC, which is the only form X.509 encodes and the only one the two sides of a comparison can safely share.

```cpp
// given: const SDateTime& notAfter
if (notAfter.isZero()) {
    return;   // the field was absent, or never decoded
}

const SDateTime now = SDateTime::now(true);
const SDateTime bound = notAfter.isUtc ? notAfter : notAfter.toUtc();

if (now.toMilliseconds() > bound.toMilliseconds()) {
    return;   // already expired
}

const STimeSpan left = bound.diff(now);
if (left.totalDays() < 30) {
    // renew soon
}
```

---

*Reference generated from [`certpp/time.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/time.hpp) at commit `0834b29` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
