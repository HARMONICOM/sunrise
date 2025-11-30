# Getting Started

This guide will help you set up Sunrise in your Zig project and start manipulating dates with the fluent API.

## Prerequisites

- **Zig 0.15.2 or later** installed on your system
- Basic familiarity with Zig programming

## Installation

### Step 1: Fetch Sunrise

Use Zig's package manager to fetch Sunrise as a dependency:

```bash
zig fetch --save-exact=sunrise https://github.com/HARMONICOM/sunrise/archive/refs/tags/v0.2.0.tar.gz
```

This command downloads Sunrise and adds it to your `build.zig.zon` file.

### Step 2: Configure build.zig

Add Sunrise to your project's `build.zig`:

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    // Add Sunrise dependency
    const sunrise_dep = b.dependency("sunrise", .{
        .target = target,
        .optimize = optimize,
    });

    // Create your executable
    const exe = b.addExecutable(.{
        .name = "my-app",
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });

    // Import Sunrise module
    exe.root_module.addImport("sunrise", sunrise_dep.module("sunrise"));

    b.installArtifact(exe);

    // Add run step
    const run_cmd = b.addRunArtifact(exe);
    run_cmd.step.dependOn(b.getInstallStep());
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);
}
```

### Step 3: Verify Installation

Create a simple test program in `src/main.zig`:

```zig
const std = @import("std");
const sunrise = @import("sunrise");

pub fn main() !void {
    const dt = sunrise.DateTime.now();
    const timestamp = dt.toTimestamp();
    std.debug.print("Current timestamp: {d}\n", .{timestamp});
}
```

Build and run:

```bash
zig build run
```

If you see the current timestamp printed, Sunrise is successfully installed!

## Your First Sunrise Program

Let's create a more comprehensive example demonstrating Sunrise's capabilities:

```zig
const std = @import("std");
const sunrise = @import("sunrise");

pub fn main() !void {
    // Set up allocator for string formatting
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const allocator = gpa.allocator();

    // Example 1: Get current time
    std.debug.print("=== Current Time ===\n", .{});
    const now = sunrise.DateTime.now();
    const now_formatted = try now.format(allocator, "YYYY-MM-DD hh:mm:ss");
    defer allocator.free(now_formatted);
    std.debug.print("Current time: {s}\n\n", .{now_formatted});

    // Example 2: Parse and manipulate dates
    std.debug.print("=== Date Manipulation ===\n", .{});
    const dt = try sunrise.DateTime.parse("2024-01-15", .{});

    const one_week_later = try dt.addDays(7).format(allocator, "YYYY-MM-DD");
    defer allocator.free(one_week_later);
    std.debug.print("One week later: {s}\n", .{one_week_later});

    const next_month = try dt.addMonths(1).format(allocator, "YYYY-MM-DD");
    defer allocator.free(next_month);
    std.debug.print("Next month: {s}\n\n", .{next_month});

    // Example 3: Chain multiple operations
    std.debug.print("=== Method Chaining ===\n", .{});
    const complex = try dt
        .addMonths(2)
        .addDays(10)
        .endOfDay()
        .format(allocator, "YYYY-MM-DD hh:mm:ss");
    defer allocator.free(complex);
    std.debug.print("Complex operation result: {s}\n\n", .{complex});

    // Example 4: Date comparison
    std.debug.print("=== Date Comparison ===\n", .{});
    const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});
    const dt2 = try sunrise.DateTime.parse("2024-01-20", .{});

    if (dt2.isAfter(dt1)) {
        std.debug.print("2024-01-20 is after 2024-01-15\n", .{});
        const diff = dt2.diffInDays(dt1);
        std.debug.print("Difference: {d} days\n\n", .{diff});
    }

    // Example 5: Custom format
    std.debug.print("=== Custom Formatting ===\n", .{});
    const custom = try sunrise.DateTime.parse("15/01/2024", .{ .format = "DD/MM/YYYY" });
    const us_format = try custom.format(allocator, "MM/DD/YYYY");
    defer allocator.free(us_format);
    std.debug.print("European to US format: {s}\n", .{us_format});

    const readable = try custom.format(allocator, "MMMM DD, YYYY");
    defer allocator.free(readable);
    std.debug.print("Readable format: {s}\n", .{readable});
}
```

## Basic Concepts

### Creating DateTime Objects

There are three ways to create a DateTime:

```zig
// 1. From current time
const now = sunrise.DateTime.now();

// 2. From Unix timestamp
const dt = sunrise.DateTime.fromTimestamp(1705314645);

// 3. From string (with error handling)
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
```

### Method Chaining

All DateTime methods return a new DateTime, allowing fluent chaining:

```zig
const result = try sunrise.DateTime.parse("2024-01-15", .{})
    .addMonths(1)
    .addDays(5)
    .startOfDay();
```

### Formatting

Convert DateTime to string:

```zig
// With custom format string
const formatted = try dt.format(allocator, "YYYY-MM-DD");
defer allocator.free(formatted);

// With options (e.g., ISO8601)
const iso = try dt.formatWithOptions(allocator, .{ .iso8601 = true });
defer allocator.free(iso);
```

### Error Handling

Parsing can fail, so always handle errors:

```zig
const dt = sunrise.DateTime.parse("invalid-date", .{}) catch |err| {
    std.debug.print("Parse error: {}\n", .{err});
    return err;
};
```

## Common Patterns

### Calculate Age

```zig
pub fn calculateAge(birthdate_str: []const u8) !i32 {
    const birthdate = try sunrise.DateTime.parse(birthdate_str, .{});
    const today = sunrise.DateTime.now();
    return today.diffInYears(birthdate);
}
```

### Add Business Days

```zig
pub fn addBusinessDays(start_date: sunrise.DateTime, days: i32) sunrise.DateTime {
    var current = start_date;
    var remaining = days;

    while (remaining > 0) {
        current = current.addDays(1);
        // Check if weekend (simplified)
        const ts = current.toTimestamp();
        const day_of_week = @mod(@divFloor(ts, 86400) + 4, 7);
        if (day_of_week != 5 and day_of_week != 6) {
            remaining -= 1;
        }
    }

    return current;
}
```

### Format for Display

```zig
pub fn formatForDisplay(allocator: std.mem.Allocator, dt: sunrise.DateTime) ![]const u8 {
    return try dt.format(allocator, "MMMM DD, YYYY at hh:mm:ss");
}
```

## Format Strings

Sunrise supports these format tokens:

| Token | Description | Example |
|-------|-------------|---------|
| `YYYY` | 4-digit year | 2024 |
| `YY` | 2-digit year | 24 |
| `MMMM` | Full month name | January |
| `MMM` | Short month name | Jan |
| `MM` | 2-digit month | 01 |
| `M` | 1-2 digit month | 1 |
| `DD` | 2-digit day | 15 |
| `D` | 1-2 digit day | 15 |
| `hh` | 2-digit hour | 10 |
| `h` | 1-2 digit hour | 10 |
| `mm` | 2-digit minute | 30 |
| `m` | 1-2 digit minute | 30 |
| `ss` | 2-digit second | 45 |
| `s` | 1-2 digit second | 45 |

## Parse Options

When parsing dates, you can specify options:

```zig
// Auto-detect format (default)
const dt1 = try sunrise.DateTime.parse("2024-01-15", .{});

// Specify custom format
const dt2 = try sunrise.DateTime.parse("15/01/2024", .{
    .format = "DD/MM/YYYY"
});

// With reference date for missing components
const dt3 = try sunrise.DateTime.parse("10:30:45", .{
    .format = "hh:mm:ss",
    .reference_date = sunrise.DateTime.now().toTimestamp()
});
```

## Next Steps

- **[API Reference](api-reference.md)** - Complete method documentation
- **[Overview](overview.md)** - Architecture and design philosophy
- **Examples** - Check the `examples/` directory for more patterns

## Troubleshooting

### Parse Errors

If parsing fails:
- Check that the date string matches the expected format
- Ensure date values are valid (e.g., day <= 31, month <= 12)
- Use custom format if the auto-detection doesn't work

### Memory Issues

If you encounter memory issues:
- Always free formatted strings with `defer allocator.free()`
- Use `ArenaAllocator` for temporary strings
- Consider using `toTimestamp()` instead of formatting for storage

### Build Errors

If Sunrise isn't found:
- Verify `zig fetch` completed successfully
- Check that `build.zig.zon` includes the Sunrise dependency
- Ensure `build.zig` correctly imports and adds the module

## Getting Help

- **Documentation**: Start with the [API Reference](api-reference.md)
- **Examples**: See `examples/method_chaining_example.zig`
- **Issues**: Report bugs on [GitHub Issues](https://github.com/HARMONICOM/sunrise/issues)
