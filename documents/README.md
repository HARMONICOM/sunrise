# Sunrise Documentation

Welcome to the Sunrise documentation! This directory contains comprehensive guides and references for working with the Sunrise date and time manipulation library for Zig.

## Documentation Structure

### 📘 [Overview](overview.md)
Understand Sunrise's architecture, design philosophy, and core concepts. Learn about the DateTime type and method chaining approach.

### 🚀 [Getting Started](getting-started.md)
Complete setup guide to get Sunrise running in your project. Includes installation instructions, basic configuration, and your first Sunrise program.

### 📚 [API Reference](api-reference.md)
Comprehensive API documentation covering all DateTime methods with detailed examples and usage patterns.

## Quick Links

- **GitHub Repository**: [HARMONICOM/sunrise](https://github.com/HARMONICOM/sunrise)
- **Main README**: [../README.md](../README.md)
- **GitHub Pages**: [https://harmonicom.github.io/sunrise/](https://harmonicom.github.io/sunrise/)

## Key Concepts

### DateTime Type

Sunrise uses a `DateTime` struct that wraps a Unix timestamp and provides fluent method chaining:

```zig
const dt = try sunrise.DateTime.parse("2024-01-15", .{});
const result = try dt
    .addMonths(2)
    .addDays(10)
    .endOfDay()
    .format(allocator, "YYYY-MM-DD hh:mm:ss");
```

### Method Chaining

All DateTime methods return a new DateTime instance, allowing you to chain operations:

```zig
// Chain arithmetic operations
const future = dt.addYears(1).addMonths(3).addDays(7);

// Chain with ranges
const end_of_next_month = dt.addMonths(1).endOfMonth();

// Chain with formatting
const formatted = try dt.addDays(7).format(allocator, "YYYY-MM-DD");
```

## Getting Help

If you encounter issues or have questions:

1. Check the [API Reference](api-reference.md) for detailed method documentation
2. Review the [Getting Started](getting-started.md) guide for setup help
3. Look at the examples in the `examples/` directory
4. Open an issue on [GitHub](https://github.com/HARMONICOM/sunrise/issues)

## Contributing

Contributions are welcome! Please see the main repository for contribution guidelines.

## License

MIT
