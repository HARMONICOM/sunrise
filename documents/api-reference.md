# API Reference

Complete API documentation for Sunrise DateTime methods.

## Table of Contents

- [Types](#types)
- [Creation Methods](#creation-methods)
- [Arithmetic Methods](#arithmetic-methods)
- [Range Methods](#range-methods)
- [Comparison Methods](#comparison-methods)
- [Difference Methods](#difference-methods)
- [Formatting Methods](#formatting-methods)
- [Format Tokens](#format-tokens)
- [Parse Options](#parse-options)

## Types

### `DateTime`

The main DateTime type that wraps a Unix timestamp and provides method chaining.

```zig
pub const DateTime = struct {
    timestamp: i64,
    // ... methods
};
```

### `ParseError`

Errors that can occur during date parsing.

```zig
pub const ParseError = error{
    InvalidFormat,
    InvalidDate,
    InvalidTime,
    OutOfRange,
    InvalidFormatString,
    OutOfMemory,
};
```

### `ParseOptions`

Options for parsing date strings.

```zig
pub const ParseOptions = struct {
    /// Format string (null = auto-detect)
    format: ?[]const u8 = null,
    /// Reference date for missing components (default: epoch)
    reference_date: i64 = 0,
};
```

### `FormatOptions`

Options for formatting DateTime objects.

```zig
pub const FormatOptions = struct {
    /// Custom format string (null = use default format)
    format: ?[]const u8 = null,
    /// Use ISO8601 format (only when format is null)
    iso8601: bool = false,
    /// Reserved for future timezone support
    include_timezone: bool = false,
};
```

## Creation Methods

### `DateTime.parse(date_str, options)`

Parse a date string into a DateTime object.

**Signature:**
```zig
pub fn parse(date_str: []const u8, options: ParseOptions) ParseError!DateTime
```

**Parameters:**
- `date_str` – The date string to parse
- `options` – Parse options (format, reference date)

**Returns:** `ParseError!DateTime`

**Examples:**

```zig
// Auto-detect format
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});
const dt3 = try sunrise.DateTime.parse("2024-01-15T10:30:45Z", .{});

// Custom format
const dt4 = try sunrise.DateTime.parse("15/01/2024", .{
    .format = "DD/MM/YYYY"
});

const dt5 = try sunrise.DateTime.parse("January 15, 2024", .{
    .format = "MMMM DD, YYYY"
});
```

### `DateTime.fromTimestamp(timestamp)`

Create a DateTime from a Unix timestamp.

**Signature:**
```zig
pub fn fromTimestamp(timestamp: i64) DateTime
```

**Parameters:**
- `timestamp` – Unix timestamp (seconds since 1970-01-01 00:00:00 UTC)

**Returns:** `DateTime`

**Example:**

```zig
const dt = sunrise.DateTime.fromTimestamp(1705314645);
// Represents 2024-01-15 10:30:45
```

### `DateTime.now()`

Create a DateTime from the current system time.

**Signature:**
```zig
pub fn now() DateTime
```

**Returns:** `DateTime`

**Example:**

```zig
const now = sunrise.DateTime.now();
const formatted = try now.format(allocator, "YYYY-MM-DD hh:mm:ss");
defer allocator.free(formatted);
```

## Arithmetic Methods

### `addDays(days)`

Add days to the DateTime.

**Signature:**
```zig
pub fn addDays(self: DateTime, days: i64) DateTime
```

**Parameters:**
- `days` – Number of days to add (can be negative)

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const tomorrow = dt.addDays(1);
const next_week = dt.addDays(7);
```

### `addMonths(months)`

Add months to the DateTime.

**Signature:**
```zig
pub fn addMonths(self: DateTime, months: i32) DateTime
```

**Parameters:**
- `months` – Number of months to add (can be negative)

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const next_month = dt.addMonths(1);
const quarter_later = dt.addMonths(3);

// Handles month boundaries correctly
const dt2 = try sunrise.DateTime.parse("2024-01-31", .{});
const result = dt2.addMonths(1); // 2024-02-29 (leap year)
```

### `addYears(years)`

Add years to the DateTime.

**Signature:**
```zig
pub fn addYears(self: DateTime, years: i32) DateTime
```

**Parameters:**
- `years` – Number of years to add (can be negative)

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const next_year = dt.addYears(1);
const decade_later = dt.addYears(10);
```

### `subDays(days)`

Subtract days from the DateTime.

**Signature:**
```zig
pub fn subDays(self: DateTime, days: i64) DateTime
```

**Parameters:**
- `days` – Number of days to subtract

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const yesterday = dt.subDays(1);
const last_week = dt.subDays(7);
```

### `subMonths(months)`

Subtract months from the DateTime.

**Signature:**
```zig
pub fn subMonths(self: DateTime, months: i32) DateTime
```

**Parameters:**
- `months` – Number of months to subtract

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const last_month = dt.subMonths(1);
const year_ago_month = dt.subMonths(12);
```

### `subYears(years)`

Subtract years from the DateTime.

**Signature:**
```zig
pub fn subYears(self: DateTime, years: i32) DateTime
```

**Parameters:**
- `years` – Number of years to subtract

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const last_year = dt.subYears(1);
const decade_ago = dt.subYears(10);
```

## Range Methods

### `startOfDay()`

Get the start of the day (00:00:00).

**Signature:**
```zig
pub fn startOfDay(self: DateTime) DateTime
```

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});
const start = dt.startOfDay();
// Result: 2024-01-15 00:00:00
```

### `endOfDay()`

Get the end of the day (23:59:59).

**Signature:**
```zig
pub fn endOfDay(self: DateTime) DateTime
```

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});
const end = dt.endOfDay();
// Result: 2024-01-15 23:59:59
```

### `startOfMonth()`

Get the first day of the month.

**Signature:**
```zig
pub fn startOfMonth(self: DateTime) DateTime
```

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const start = dt.startOfMonth();
// Result: 2024-01-01 00:00:00
```

### `endOfMonth()`

Get the last day of the month.

**Signature:**
```zig
pub fn endOfMonth(self: DateTime) DateTime
```

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const end = dt.endOfMonth();
// Result: 2024-01-31 23:59:59
```

### `startOfYear()`

Get the first day of the year.

**Signature:**
```zig
pub fn startOfYear(self: DateTime) DateTime
```

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-06-15", .{});
const start = dt.startOfYear();
// Result: 2024-01-01 00:00:00
```

### `endOfYear()`

Get the last day of the year.

**Signature:**
```zig
pub fn endOfYear(self: DateTime) DateTime
```

**Returns:** `DateTime`

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-06-15", .{});
const end = dt.endOfYear();
// Result: 2024-12-31 23:59:59
```

## Comparison Methods

### `isAfter(other)`

Check if this DateTime is after another DateTime.

**Signature:**
```zig
pub fn isAfter(self: DateTime, other: DateTime) bool
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `bool`

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-20", .{});

if (dt2.isAfter(dt1)) {
    std.debug.print("dt2 is after dt1\n", .{});
}
```

### `isBefore(other)`

Check if this DateTime is before another DateTime.

**Signature:**
```zig
pub fn isBefore(self: DateTime, other: DateTime) bool
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `bool`

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-20", .{});

if (dt1.isBefore(dt2)) {
    std.debug.print("dt1 is before dt2\n", .{});
}
```

### `isEqual(other)`

Check if this DateTime is equal to another DateTime.

**Signature:**
```zig
pub fn isEqual(self: DateTime, other: DateTime) bool
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `bool`

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});

if (dt1.isEqual(dt2)) {
    std.debug.print("Dates are equal\n", .{});
}
```

### `isSameDay(other)`

Check if this DateTime is on the same day as another DateTime.

**Signature:**
```zig
pub fn isSameDay(self: DateTime, other: DateTime) bool
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `bool`

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-15 18:45:30", .{});

if (dt1.isSameDay(dt2)) {
    std.debug.print("Same day\n", .{});
}
```

### `isSameMonth(other)`

Check if this DateTime is in the same month as another DateTime.

**Signature:**
```zig
pub fn isSameMonth(self: DateTime, other: DateTime) bool
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `bool`

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-25", .{});

if (dt1.isSameMonth(dt2)) {
    std.debug.print("Same month\n", .{});
}
```

### `isSameYear(other)`

Check if this DateTime is in the same year as another DateTime.

**Signature:**
```zig
pub fn isSameYear(self: DateTime, other: DateTime) bool
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `bool`

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-12-31", .{});

if (dt1.isSameYear(dt2)) {
    std.debug.print("Same year\n", .{});
}
```

## Difference Methods

### `diffInDays(other)`

Calculate the difference in days between two DateTimes.

**Signature:**
```zig
pub fn diffInDays(self: DateTime, other: DateTime) i64
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `i64` (positive if self > other, negative if self < other)

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-20", .{});

const diff = dt2.diffInDays(dt1);
std.debug.print("Difference: {d} days\n", .{diff}); // Output: 5 days
```

### `diffInMonths(other)`

Calculate the difference in months between two DateTimes.

**Signature:**
```zig
pub fn diffInMonths(self: DateTime, other: DateTime) i32
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `i32` (positive if self > other, negative if self < other)

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-06-15", .{});

const diff = dt2.diffInMonths(dt1);
std.debug.print("Difference: {d} months\n", .{diff}); // Output: 5 months
```

### `diffInYears(other)`

Calculate the difference in years between two DateTimes.

**Signature:**
```zig
pub fn diffInYears(self: DateTime, other: DateTime) i32
```

**Parameters:**
- `other` – The DateTime to compare against

**Returns:** `i32` (positive if self > other, negative if self < other)

**Example:**

```zig
const dt1 = try sunrise.DateTime.parse("2020-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-15", .{});

const diff = dt2.diffInYears(dt1);
std.debug.print("Difference: {d} years\n", .{diff}); // Output: 4 years
```

## Formatting Methods

### `format(allocator, format_str)`

Format the DateTime as a string with a custom format.

**Signature:**
```zig
pub fn format(self: DateTime, allocator: std.mem.Allocator, format_str: []const u8) ![]const u8
```

**Parameters:**
- `allocator` – Memory allocator for the result string
- `format_str` – Format string using format tokens

**Returns:** `![]const u8` (remember to free with allocator)

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});

const f1 = try dt.format(allocator, "YYYY-MM-DD");
defer allocator.free(f1); // Output: 2024-01-15

const f2 = try dt.format(allocator, "MM/DD/YYYY hh:mm:ss");
defer allocator.free(f2); // Output: 01/15/2024 10:30:45

const f3 = try dt.format(allocator, "MMMM DD, YYYY");
defer allocator.free(f3); // Output: January 15, 2024
```

### `formatWithOptions(allocator, options)`

Format the DateTime with FormatOptions.

**Signature:**
```zig
pub fn formatWithOptions(self: DateTime, allocator: std.mem.Allocator, options: FormatOptions) ![]const u8
```

**Parameters:**
- `allocator` – Memory allocator for the result string
- `options` – Format options

**Returns:** `![]const u8` (remember to free with allocator)

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});

// ISO8601 format
const iso = try dt.formatWithOptions(allocator, .{ .iso8601 = true });
defer allocator.free(iso); // Output: 2024-01-15T10:30:45Z

// Custom format via options
const custom = try dt.formatWithOptions(allocator, .{
    .format = "DD/MM/YYYY"
});
defer allocator.free(custom); // Output: 15/01/2024
```

### `toTimestamp()`

Convert the DateTime to a Unix timestamp.

**Signature:**
```zig
pub fn toTimestamp(self: DateTime) i64
```

**Returns:** `i64` (Unix timestamp)

**Example:**

```zig
const dt = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});
const timestamp = dt.toTimestamp();
std.debug.print("Timestamp: {d}\n", .{timestamp}); // Output: 1705314645
```

## Format Tokens

Format strings support the following tokens:

### Date Tokens

| Token | Description | Example |
|-------|-------------|---------|
| `YYYY` | 4-digit year | 2024 |
| `YY` | 2-digit year | 24 |
| `MMMM` | Full month name | January |
| `MMM` | Short month name | Jan |
| `MM` | 2-digit month (01-12) | 01 |
| `M` | 1-2 digit month (1-12) | 1 |
| `DD` | 2-digit day (01-31) | 15 |
| `D` | 1-2 digit day (1-31) | 15 |

### Time Tokens (24-hour format)

| Token | Description | Example |
|-------|-------------|---------|
| `hh` | 2-digit hour (00-23) | 10 |
| `h` | 1-2 digit hour (0-23) | 10 |
| `mm` | 2-digit minute (00-59) | 30 |
| `m` | 1-2 digit minute (0-59) | 30 |
| `ss` | 2-digit second (00-59) | 45 |
| `s` | 1-2 digit second (0-59) | 45 |

### Time Tokens (12-hour format)

| Token | Description | Example |
|-------|-------------|---------|
| `ii` | 2-digit hour (01-12) | 02 |
| `i` | 1-2 digit hour (1-12) | 2 |
| `A` | AM/PM (uppercase) | PM |
| `a` | am/pm (lowercase) | pm |

### Day of Week Tokens

| Token | Description | Example |
|-------|-------------|---------|
| `EEEE` | Full day name | Monday |
| `EEE` | Short day name | Mon |
| `EE` | Short day name | Mon |
| `E` | Short day name | Mon |
| `e` | Day of week number (1-7, Monday=1) | 1 |

### Special Tokens

| Token | Description | Example |
|-------|-------------|---------|
| `[text]` | Escaped text (literal) | Year: |
| `[*]` | Skip arbitrary text (wildcard) | (any text) |

**Examples:**

```zig
"YYYY-MM-DD"                         // 2024-01-15
"DD/MM/YYYY"                         // 15/01/2024
"MMMM DD, YYYY"                      // January 15, 2024
"MMM DD, YYYY"                       // Jan 15, 2024
"YYYY-MM-DD hh:mm:ss"                // 2024-01-15 10:30:45
"hh:mm:ss"                           // 10:30:45
"ii:mm A"                            // 02:30 PM
"EEEE, MMMM DD, YYYY"                // Monday, January 15, 2024
"EEE, MMM DD"                        // Mon, Jan 15
"[Today is] EEEE [at] i:mm A"        // Today is Monday at 2:30 PM
"[*]YYYY-MM-DD"                      // Skip prefix, extract date
"[*]YYYY-MM-DD hh:mm:ss[*]"          // Skip prefix and suffix
```

### Wildcard Pattern Examples

The `[*]` wildcard token allows you to skip arbitrary text until the next token is matched:

```zig
// Skip prefix
const dt1 = try DateTime.parse("Date: 2024-01-15", .{
    .format = "[*]YYYY-MM-DD"
});

// Skip suffix
const dt2 = try DateTime.parse("2024-01-15 (updated)", .{
    .format = "YYYY-MM-DD[*]"
});

// Skip in the middle
const dt3 = try DateTime.parse("2024-some text-01-15", .{
    .format = "YYYY[*]MM-DD"
});

// Real-world log format
const dt4 = try DateTime.parse("[INFO] 2024-01-15 10:30:45 - Application started", .{
    .format = "[*]YYYY-MM-DD hh:mm:ss[*]"
});

// Email date format
const dt5 = try DateTime.parse("Received: Mon, 15 Jan 2024 14:30:00", .{
    .format = "[*]EEE, DD MMM YYYY hh:mm:ss"
});
```

## Parse Options

### Auto-Detection

When no format is specified, Sunrise attempts to auto-detect the format:

```zig
// Supported auto-detected formats:
const dt1 = try DateTime.parse("2024-01-15", .{});                    // YYYY-MM-DD
const dt2 = try DateTime.parse("2024-01-15 10:30:45", .{});          // YYYY-MM-DD HH:MM:SS
const dt3 = try DateTime.parse("2024-01-15T10:30:45Z", .{});         // ISO8601
const dt4 = try DateTime.parse("20240115", .{});                      // YYYYMMDD
const dt5 = try DateTime.parse("20240115103045", .{});                // YYYYMMDDHHmmss
```

### Custom Format

Specify a custom format when auto-detection doesn't work:

```zig
const dt1 = try DateTime.parse("15/01/2024", .{
    .format = "DD/MM/YYYY"
});

const dt2 = try DateTime.parse("01/15/2024 10:30 AM", .{
    .format = "MM/DD/YYYY ii:mm A"
});

const dt3 = try DateTime.parse("January 15, 2024", .{
    .format = "MMMM DD, YYYY"
});
```

### Reference Date

Use a reference date for incomplete date strings:

```zig
const ref_date = sunrise.DateTime.now().toTimestamp();

// Parse time only, use today's date
const dt = try DateTime.parse("10:30:45", .{
    .format = "hh:mm:ss",
    .reference_date = ref_date
});
```

## Method Chaining Examples

### Complex Operations

```zig
// Calculate a deadline: 2 months + 5 days from now, end of day
const deadline = try sunrise.DateTime.now()
    .addMonths(2)
    .addDays(5)
    .endOfDay()
    .format(allocator, "YYYY-MM-DD hh:mm:ss");
defer allocator.free(deadline);
```

### Date Ranges

```zig
// Get the date range for this month
const now = sunrise.DateTime.now();
const month_start = try now.startOfMonth().format(allocator, "YYYY-MM-DD");
defer allocator.free(month_start);

const month_end = try now.endOfMonth().format(allocator, "YYYY-MM-DD");
defer allocator.free(month_end);
```

### Comparison and Calculation

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-03-20", .{});

if (dt2.isAfter(dt1)) {
    const days_diff = dt2.diffInDays(dt1);
    const months_diff = dt2.diffInMonths(dt1);

    std.debug.print("Difference: {d} days, {d} months\n", .{days_diff, months_diff});
}
```

## Error Handling

All parse operations can return errors:

```zig
const dt = sunrise.DateTime.parse("invalid-date", .{}) catch |err| {
    switch (err) {
        error.InvalidFormat => std.debug.print("Invalid format\n", .{}),
        error.InvalidDate => std.debug.print("Invalid date values\n", .{}),
        error.OutOfRange => std.debug.print("Date out of range\n", .{}),
        else => std.debug.print("Parse error: {}\n", .{err}),
    }
    return err;
};
```

## Memory Management

Format operations allocate memory that must be freed:

```zig
// Always free formatted strings
const formatted = try dt.format(allocator, "YYYY-MM-DD");
defer allocator.free(formatted);

// Or use arena allocator for temporary strings
var arena = std.heap.ArenaAllocator.init(std.heap.page_allocator);
defer arena.deinit();

const temp_str = try dt.format(arena.allocator(), "YYYY-MM-DD");
// No need to free individually, arena.deinit() handles it
```
