<div align="center">
  <img src="docs/sunrise_logo.png" alt="Sunrise Logo" width="200" />
</div>

# Sunrise

**Sunrise** is a modern date and time manipulation library for Zig with fluent method chaining API.

📚 **[Full Documentation](documents/README.md)**

## Features

- **Fluent API** – Chain date operations with intuitive method syntax
- **Date Parsing** – Parse date strings to DateTime objects (multiple format support)
- **Date Formatting** – Format DateTime objects to strings (standard and ISO8601)
- **Date Arithmetic** – Add/subtract days, months, and years
- **Date Comparison** – Compare dates and check if dates are in same day/month/year
- **Date Ranges** – Get start/end of day, month, and year
- **Date Differences** – Calculate differences in days, months, and years
- **Type Safety** – Leverages Zig's compile-time guarantees
- **Zero Dependencies** – Built on Zig's standard library only

## Requirements

- **Zig** 0.15.2 or later

## Quick Start

### Using Sunrise in Your Project

1. **Fetch Sunrise as a dependency:**

```bash
zig fetch --save-exact=sunrise https://github.com/HARMONICOM/sunrise/archive/refs/tags/v0.1.0.tar.gz
```

2. **Configure `build.zig`:**

```zig
const sunrise_dep = b.dependency("sunrise", .{
    .target = target,
    .optimize = optimize,
});

const exe = b.addExecutable(.{
    .name = "app",
    .root_source_file = b.path("src/main.zig"),
    .target = target,
    .optimize = optimize,
});

exe.root_module.addImport("sunrise", sunrise_dep.module("sunrise"));
b.installArtifact(exe);
```

3. **Build and run:**

```bash
zig build run
```

📖 See [**Getting Started Guide**](documents/getting-started.md) for detailed setup instructions.

## Minimal Example

Work with dates and times in Zig using method chaining:

```zig
const std = @import("std");
const sunrise = @import("sunrise");

pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();

    // Get current DateTime
    const now = sunrise.DateTime.now();
    const formatted = try now.format(allocator, "YYYY-MM-DD hh:mm:ss");
    defer allocator.free(formatted);
    std.debug.print("Current time: {s}\n", .{formatted});

    // Parse and chain operations
    const dt = try sunrise.DateTime.parse("2024-01-15", .{});
    const result = try dt
        .addDays(7)
        .format(allocator, "YYYY-MM-DD");
    defer allocator.free(result);
    std.debug.print("7 days later: {s}\n", .{result});

    // Complex chaining
    const complex = try sunrise.DateTime.parse("2024-01-15 10:30:45", .{});
    const complex_result = try complex
        .addMonths(2)
        .addDays(10)
        .subDays(3)
        .endOfDay()
        .format(allocator, "YYYY-MM-DD hh:mm:ss");
    defer allocator.free(complex_result);
    std.debug.print("After operations: {s}\n", .{complex_result});

    // Parse with custom format
    const custom = try sunrise.DateTime.parse("15/01/2024", .{ .format = "DD/MM/YYYY" });
    const custom_result = try custom.format(allocator, "MMMM DD, YYYY");
    defer allocator.free(custom_result);
    std.debug.print("Custom format: {s}\n", .{custom_result});

    // Date comparison
    const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
    const dt2 = try sunrise.DateTime.parse("2024-01-20", .{});
    if (dt1.isBefore(dt2)) {
        const diff = dt2.diffInDays(dt1);
        std.debug.print("Difference: {d} days\n", .{diff});
    }
}
```

## DateTime API

### Creation Methods

- **`DateTime.parse(date_str, options)`** – Parse date string to DateTime
- **`DateTime.fromTimestamp(timestamp)`** – Create from Unix timestamp
- **`DateTime.now()`** – Create from current time

### Date Arithmetic

**Addition:**
- **`addDays(days)`** – Add days
- **`addMonths(months)`** – Add months
- **`addYears(years)`** – Add years

**Subtraction:**
- **`subDays(days)`** – Subtract days
- **`subMonths(months)`** – Subtract months
- **`subYears(years)`** – Subtract years

### Date Ranges

**Day:**
- **`startOfDay()`** – Get start of day (00:00:00)
- **`endOfDay()`** – Get end of day (23:59:59)

**Month:**
- **`startOfMonth()`** – Get first day of month
- **`endOfMonth()`** – Get last day of month

**Year:**
- **`startOfYear()`** – Get first day of year
- **`endOfYear()`** – Get last day of year

### Date Comparison

**Comparison:**
- **`isAfter(other)`** – Check if this date is after another
- **`isBefore(other)`** – Check if this date is before another
- **`isEqual(other)`** – Check if dates are equal

**Same Period:**
- **`isSameDay(other)`** – Check if dates are on same day
- **`isSameMonth(other)`** – Check if dates are in same month
- **`isSameYear(other)`** – Check if dates are in same year

### Date Differences

- **`diffInDays(other)`** – Calculate difference in days
- **`diffInMonths(other)`** – Calculate difference in months
- **`diffInYears(other)`** – Calculate difference in years

### Formatting

- **`format(allocator, format_str)`** – Format as string with custom format
- **`formatWithOptions(allocator, options)`** – Format with options (e.g., ISO8601)
- **`toTimestamp()`** – Convert to Unix timestamp

## Format Strings

Sunrise supports the following format tokens:

**Date:**
- **YYYY** – 4-digit year (e.g., 2024)
- **YY** – 2-digit year (e.g., 24)
- **MMMM** – Full month name (e.g., January)
- **MMM** – Short month name (e.g., Jan)
- **MM** – 2-digit month (01-12)
- **M** – 1-2 digit month (1-12)
- **DD** – 2-digit day (01-31)
- **D** – 1-2 digit day (1-31)

**Time (24-hour):**
- **hh** – 2-digit hour (00-23)
- **h** – 1-2 digit hour (0-23)
- **mm** – 2-digit minute (00-59)
- **m** – 1-2 digit minute (0-59)
- **ss** – 2-digit second (00-59)
- **s** – 1-2 digit second (0-59)

**Time (12-hour):**
- **ii** – 2-digit hour (01-12)
- **i** – 1-2 digit hour (1-12)
- **A** – AM/PM (uppercase)
- **a** – am/pm (lowercase)

**Day of Week:**
- **EEEE** – Full day name (e.g., Monday)
- **EEE** / **EE** / **E** – Short day name (e.g., Mon)
- **e** – Day of week as number (1-7, Monday=1)

**Special:**
- **[text]** – Escaped text (literal)
- **[*]** – Skip arbitrary text until next token (wildcard)

## Examples

### Basic Date Manipulation

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const result = try dt.addDays(7).format(allocator, "YYYY-MM-DD");
// Result: 2024-01-22
```

### Complex Operations

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const result = try dt
    .addMonths(1)
    .addDays(5)
    .endOfDay()
    .format(allocator, "YYYY-MM-DD hh:mm:ss");
// Result: 2024-02-20 23:59:59
```

### Date Comparison

```zig
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
const dt2 = try sunrise.DateTime.parse("2024-01-20", .{});

if (dt2.isAfter(dt1)) {
    const diff = dt2.diffInDays(dt1);
    std.debug.print("Difference: {d} days\n", .{diff});
}
```

### Custom Format

```zig
const dt = try sunrise.DateTime.parse("15/01/2024", .{ .format = "DD/MM/YYYY" });
const result = try dt.addYears(1).format(allocator, "MMMM DD, YYYY");
// Result: January 15, 2025
```

### 12-Hour Format with AM/PM

```zig
const dt = try sunrise.DateTime.parse("2:30 PM", .{ .format = "i:mm A" });
const result = try dt.format(allocator, "EEEE [at] i:mm A");
// Result: Monday at 2:30 PM
```

### Day of Week

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const result = try dt.format(allocator, "EEEE, MMMM DD, YYYY");
// Result: Monday, January 15, 2024
```

### Wildcard Pattern

```zig
// Skip arbitrary text with [*]
const dt1 = try sunrise.DateTime.parse("Date: 2024-01-15", .{
    .format = "[*]YYYY-MM-DD"
});
// Extracts: 2024-01-15

// Real-world example: log format
const dt2 = try sunrise.DateTime.parse("[INFO] 2024-01-15 10:30:45 - Application started", .{
    .format = "[*]YYYY-MM-DD hh:mm:ss[*]"
});
// Extracts: 2024-01-15 10:30:45
```

### Run the Complete Example

```bash
make zig build example
```

## Project Structure

```
sunrise/
├── src/
│   ├── sunrise.zig                     # Main module export
│   └── sunrise/
│       ├── datetime.zig                # DateTime type with method chaining
│       ├── helpers.zig                 # Helper functions
│       ├── format.zig                  # Date formatting
│       ├── parse.zig                   # Date parsing
│       ├── add.zig                     # Date addition operations
│       ├── subtract.zig                # Date subtraction operations
│       ├── difference.zig              # Date difference calculations
│       ├── startEnd.zig                # Start/end of periods
│       └── compare.zig                 # Date comparison operations
├── tests/                              # Test suite
│   └── datetime_test.zig               # Comprehensive tests
├── examples/                           # Example code
│   └── method_chaining_example.zig     # Complete usage examples
├── documents/                          # User documentation
│   ├── README.md
│   ├── overview.md
│   ├── getting-started.md
│   └── api-reference.md
├── docker/                             # Docker environment
├── build.zig                           # Build configuration
├── build.zig.zon                       # Dependencies
├── compose.yml                         # Docker Compose
├── Makefile                            # Development helpers
└── README.md                           # This file
```

## Testing

Sunrise includes a comprehensive test suite:

```bash
# Run all tests
make zig build test

# Or using Docker
docker compose run --rm app zig build test
```

**Test Coverage:**
- **Parse/Format** – All date formats and edge cases
- **Arithmetic** – Date addition and subtraction
- **Comparison** – All comparison operations
- **Differences** – Day, month, and year calculations
- **Ranges** – Start/end of day, month, and year
- **Chaining** – Complex method chaining scenarios

## Learn More

Sunrise offers comprehensive date and time manipulation. Explore the full documentation:

- 📘 [**Overview**](documents/overview.md) – Architecture and design philosophy
- 🚀 [**Getting Started**](documents/getting-started.md) – Complete setup guide
- 📚 [**API Reference**](documents/api-reference.md) – Complete API documentation

## License

MIT
