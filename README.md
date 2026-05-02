# Boolean Algebra Calculator

A Flex/Bison-based Boolean algebra calculator that evaluates TRUE/FALSE postfix expressions using logical operators.

## Features
- Supports TRUE and FALSE values
- Accepts case-insensitive Boolean input
- Supports logical AND (`&`), OR (`|`), and NOT (`!`)
- Evaluates postfix Boolean expressions
- Processes input from the command line and exits on EOF

## Technologies
- Flex
- Bison
- C
- Command-line programming

## How to Compile

```bash
bison -d boolcalc.y
flex boolcalc.l
gcc boolcalc.tab.c lex.yy.c -o boolcalc
```

## How to Run

```bash
./boolcalc
```

Example input:

```text
TRUE FALSE &
TRUE !
TRUE FALSE |
```

Example output:

```text
FALSE
FALSE
TRUE
```

## Status

Academic coursework project / programming exercise.
