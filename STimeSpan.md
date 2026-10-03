# STimeSpan

`#include <certpp/time.hpp>` --- `certpp`

Represents a time span or duration.
This structure represents a duration of time in terms of milliseconds.

## Fields

- `int64_t milliseconds`

## Methods

### `constexpr STimeSpan(int64_t ms = 0) noexcept`

Constructs an STimeSpan instance with the specified duration.

### `constexpr STimeSpan absolute() const noexcept`

Returns the absolute value of the time span.

**Returns:** A new STimeSpan instance representing the absolute value of the duration.

### `constexpr int64_t totalSeconds() const noexcept`

Returns the total number of seconds represented by the time span.

**Returns:** The total number of seconds.

### `constexpr int64_t seconds() const noexcept`

Returns the number of seconds represented by the time span, excluding complete minutes.

**Returns:** The number of seconds.

### `constexpr int64_t totalMinutes() const noexcept`

Returns the total number of minutes represented by the time span.

**Returns:** The total number of minutes.

### `constexpr int64_t minutes() const noexcept`

Returns the number of minutes represented by the time span, excluding complete hours.

**Returns:** The number of minutes.

### `constexpr int64_t totalHours() const noexcept`

Returns the total number of hours represented by the time span.

**Returns:** The total number of hours.

### `constexpr int64_t hours() const noexcept`

Returns the number of hours represented by the time span, excluding complete days.

**Returns:** The number of hours.

### `constexpr int64_t totalDays() const noexcept`

Returns the total number of days represented by the time span.

**Returns:** The total number of days.

### `constexpr int64_t daysInWeek() const noexcept`

Returns the number of days represented by the time span, excluding complete weeks.

**Returns:** The number of days.

### `constexpr int64_t totalWeeks() const noexcept`

Returns the total number of weeks represented by the time span.

**Returns:** The total number of weeks.

### `constexpr STimeSpan operator+(const STimeSpan& other) const noexcept`

Adds the specified time span to this time span.

- **`other`** --- The time span to add.

**Returns:** The resulting time span.

### `constexpr STimeSpan operator-(const STimeSpan& other) const noexcept`

Subtracts the specified time span from this time span.

- **`other`** --- The time span to subtract.

**Returns:** The resulting time span.

### `constexpr STimeSpan operator-() const noexcept`

Negates the time span.

**Returns:** The resulting time span with the opposite sign.

### `constexpr STimeSpan& operator+=(const STimeSpan& other) noexcept`

Adds the specified time span to this time span in-place.

- **`other`** --- The time span to add.

**Returns:** A reference to this time span after addition.

### `constexpr STimeSpan& operator-=(const STimeSpan& other) noexcept`

Subtracts the specified time span from this time span in-place.

- **`other`** --- The time span to subtract.

**Returns:** A reference to this time span after subtraction.

### `constexpr bool operator==(const STimeSpan& other) const noexcept`

Checks if this time span is equal to another time span.

- **`other`** --- The other time span to compare with.

**Returns:** True if the time spans are equal, false otherwise.

### `constexpr bool operator!=(const STimeSpan& other) const noexcept`

Checks if this time span is not equal to another time span.

- **`other`** --- The other time span to compare with.

**Returns:** True if the time spans are not equal, false otherwise.

### `constexpr bool operator<(const STimeSpan& other) const noexcept`

Checks if this time span is less than another time span.

- **`other`** --- The other time span to compare with.

**Returns:** True if this time span is less than the other time span, false otherwise.

### `constexpr bool operator<=(const STimeSpan& other) const noexcept`

Checks if this time span is less than or equal to another time span.

- **`other`** --- The other time span to compare with.

**Returns:** True if this time span is less than or equal to the other time span, false otherwise.

### `constexpr bool operator>(const STimeSpan& other) const noexcept`

Checks if this time span is greater than another time span.

- **`other`** --- The other time span to compare with.

**Returns:** True if this time span is greater than the other time span, false otherwise.

### `constexpr bool operator>=(const STimeSpan& other) const noexcept`

Checks if this time span is greater than or equal to another time span.

- **`other`** --- The other time span to compare with.

**Returns:** True if this time span is greater than or equal to the other time span, false otherwise.

## Example

A signed duration in milliseconds. Every accessor is taken from absolute(), so totalDays() of a negative span comes back positive -- the sign survives only in the milliseconds field, which is what to test when the direction is the thing you care about.

```cpp
// given: const SDateTime& notBefore, const SDateTime& notAfter
const STimeSpan validity = notAfter.diff(notBefore);
if (validity.milliseconds <= 0) {
    return;   // notAfter is not actually after notBefore; totalDays() would not have shown it
}

if (validity.totalDays() > 398) {
    return;   // longer than a public TLS certificate is allowed to live
}

// Arithmetic is plain +/-; a literal is implicitly a millisecond count.
const STimeSpan skew(5 * 60 * 1000);
const SDateTime earliest = notBefore.subtract(skew);
if (earliest.isZero()) {
    return;
}
```

---

*Reference generated from [`certpp/time.hpp`](https://github.com/jay94ks/libcertpp/blob/main/include/certpp/time.hpp) at commit `dbd30c3` (v1.0.1). The header is authoritative --- if this page disagrees with it, the header is right and this page needs regenerating.*
