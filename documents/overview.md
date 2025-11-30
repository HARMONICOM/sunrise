# Overview

## What is Sunrise?

Sunrise is a modern date and time manipulation library for Zig that provides a fluent method chaining API for working with dates and times. Built entirely on Zig's standard library with zero external dependencies, Sunrise offers type-safe date operations with an intuitive, chainable interface.

## Design Philosophy

### Fluent API First

Sunrise is designed around method chaining, allowing you to express date operations naturally:

```zig
const result = try sunrise.DateTime.parse("2024-01-15", .{})
    .addMonths(2)
    .addDays(10)
    .endOfDay()
    .format(allocator, "YYYY-MM-DD hh:mm:ss");
```

### Type Safety

Leverages Zig's compile-time guarantees to prevent common date manipulation errors:

- **DateTime Type**: Wraps Unix timestamps with type-safe methods
- **Error Handling**: Parse errors are explicit with `ParseError`
- **No Implicit Conversions**: Clear distinction between timestamps and DateTime objects

### Zero Dependencies

Built entirely on Zig's standard library (`std.time.epoch`) with no external dependencies. This ensures:

- **Minimal Footprint**: Small binary size
- **Easy Integration**: No dependency management hassles
- **Stability**: No breaking changes from external libraries

### Performance

Designed for efficiency:

- **Minimal Allocations**: Only string formatting requires allocation
- **Direct Calculations**: Mathematical operations are allocation-free
- **Optimized Implementations**: Efficient use of Zig's standard library

## Core Concepts

### DateTime Type

The `DateTime` struct is the central type in Sunrise:

```zig
pub const DateTime = struct {
    timestamp: i64,

    // Creation methods
    pub fn parse(date_str: []const u8, options: ParseOptions) !DateTime
    pub fn fromTimestamp(timestamp: i64) DateTime
    pub fn now() DateTime

    // Arithmetic methods
    pub fn addDays(self: DateTime, days: i64) DateTime
    pub fn addMonths(self: DateTime, months: i32) DateTime
    // ... more methods
};
```

### Method Chaining

Every operation returns a new `DateTime`, enabling fluent chaining:

```zig
// Each method returns a DateTime
const dt1 = DateTime.now();
const dt2 = dt1.addDays(7);      // Returns DateTime
const dt3 = dt2.startOfDay();     // Returns DateTime
```

### Immutability

DateTime objects are immutable. Operations create new instances:

```zig
const dt = try DateTime.parse("2024-01-15", .{});
const future = dt.addDays(7);

// dt is unchanged
// future is a new DateTime with the added days
```

## Architecture

### Module Structure

```
sunrise/
├── src/
│   ├── sunrise.zig           # Main exports
│   └── sunrise/
│       ├── datetime.zig      # DateTime type
│       ├── helpers.zig       # Core utilities
│       ├── format.zig        # Formatting logic
│       ├── parse.zig         # Parsing logic
│       ├── add.zig           # Addition operations
│       ├── subtract.zig      # Subtraction operations
│       ├── difference.zig    # Difference calculations
│       ├── startEnd.zig      # Period boundaries
│       └── compare.zig       # Comparison operations
```

### DateTime Methods

The DateTime type provides methods in several categories:

**Creation:**
- `parse()` - Parse from string
- `fromTimestamp()` - Create from Unix timestamp
- `now()` - Create from current time

**Arithmetic:**
- `addDays()`, `addMonths()`, `addYears()`
- `subDays()`, `subMonths()`, `subYears()`

**Ranges:**
- `startOfDay()`, `endOfDay()`
- `startOfMonth()`, `endOfMonth()`
- `startOfYear()`, `endOfYear()`

**Comparison:**
- `isAfter()`, `isBefore()`, `isEqual()`
- `isSameDay()`, `isSameMonth()`, `isSameYear()`

**Differences:**
- `diffInDays()`, `diffInMonths()`, `diffInYears()`

**Formatting:**
- `format()` - Format with custom format string
- `formatWithOptions()` - Format with options
- `toTimestamp()` - Convert to Unix timestamp

## Use Cases

### Date Manipulation

```zig
// Calculate a future date
const deadline = try DateTime.parse("2024-01-15", .{})
    .addMonths(3)
    .endOfMonth();
```

### Date Comparison

```zig
const dt1 = try DateTime.parse("2024-01-15", .{});
const dt2 = try DateTime.parse("2024-01-20", .{});

if (dt2.isAfter(dt1)) {
    const diff = dt2.diffInDays(dt1);
    std.debug.print("Difference: {d} days\n", .{diff});
}
```

### Formatting

```zig
const dt = DateTime.now();
const formatted = try dt.format(allocator, "YYYY-MM-DD hh:mm:ss");
defer allocator.free(formatted);
```

### Complex Operations

```zig
// Business logic with multiple operations
const dt = try DateTime.parse("2024-01-01", .{});
const result = try dt
    .addYears(1)
    .addMonths(2)
    .addDays(14)
    .startOfDay()
    .format(allocator, "MMMM DD, YYYY");
```

## Comparison with Other Libraries

### vs. Manual Timestamp Manipulation

**Without Sunrise:**
```zig
var timestamp: i64 = 1705276800;
timestamp += 7 * 86400;  // Add 7 days
// Complex month/year arithmetic is error-prone
```

**With Sunrise:**
```zig
const dt = DateTime.fromTimestamp(1705276800);
const future = dt.addDays(7);
```

### vs. Function-Based APIs

**Function-based (other libraries):**
```zig
var ts = parse("2024-01-15");
ts = addDays(ts, 7);
ts = startOfDay(ts);
const result = format(allocator, ts, "YYYY-MM-DD");
```

**Sunrise method chaining:**
```zig
const result = try DateTime.parse("2024-01-15", .{})
    .addDays(7)
    .startOfDay()
    .format(allocator, "YYYY-MM-DD");
```

## Best Practices

### Always Handle Errors

Parsing can fail, so always handle errors:

```zig
const dt = try DateTime.parse("2024-01-15", .{});
// or
const dt = DateTime.parse("2024-01-15", .{}) catch |err| {
    std.debug.print("Parse error: {}\n", .{err});
    return err;
};
```

### Free Formatted Strings

Format methods allocate memory, so remember to free:

```zig
const formatted = try dt.format(allocator, "YYYY-MM-DD");
defer allocator.free(formatted);
```

### Use Appropriate Allocators

Choose the right allocator for your use case:

```zig
// For long-lived strings
const formatted = try dt.format(std.heap.page_allocator, "YYYY-MM-DD");

// For temporary strings (arena)
var arena = std.heap.ArenaAllocator.init(std.heap.page_allocator);
defer arena.deinit();
const formatted = try dt.format(arena.allocator(), "YYYY-MM-DD");
```

## Next Steps

- **[Getting Started](getting-started.md)** - Set up Sunrise in your project
- **[API Reference](api-reference.md)** - Explore all available methods
- **Examples** - Check the `examples/` directory for more usage patterns
