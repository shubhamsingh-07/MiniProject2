# Weight Converter (Java)

[![Language](https://img.shields.io/badge/Language-Java-orange.svg)](https://www.java.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A small menu-driven Java console application that converts weights between pounds (lb) and kilograms (kg).

## Features

- Convert pounds to kilograms.
- Convert kilograms to pounds.
- Display results rounded to two decimal places.
- Select the conversion direction from a simple console menu.

The program uses the conversion factor **1 kg ≈ 2.20462 lb**.

## Project Structure

```text
weight-converter-program/
├── MiniProject2.java
├── README.md
└── LICENSE
```

## Requirements

Install a JDK and ensure `java` and `javac` are available in your terminal.

## Compile and Run

```bash
javac MiniProject2.java
java MiniProject2
```

Choose option 1 to convert pounds to kilograms, or option 2 to convert kilograms to pounds, then enter the value when prompted.

## Concepts Practiced

- Console input with `Scanner`.
- Conditional branching with `if/else`.
- Numeric conversion and formatted output.
- Basic input-driven program flow.

## Limitations

- The program handles a single conversion per run.
- It does not validate non-numeric input or negative weights.
- Invalid menu choices display an error rather than prompting again.

## License

Licensed under the MIT License. See [LICENSE](LICENSE).
