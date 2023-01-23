# Welcome!

This is the Pseudo Code Translator wiki. Feel free to explore any of the contents described below in order to learn how to use the software.

## What is the Pseudo Code Translator?

The Pseudo Code Translator (from now on, the Translator) is a tool developed in order to better understand what pseudo code snippets actually do, and at the same time, provide with a simple tool to allow direct translation and execution via Python.

## Usage instructions

The application itself is really simple. There are two available windows: the main one and the translation one.

The main screen contains two buttons, one of each redirects the user to this page, which contains usage instructions. The other button opens another window so that the user can input the pseudo code, translate it and execute it. Let's dive deeper into this one.

It is composed of four text fields and two buttons.

![Window structure](https://user-images.githubusercontent.com/76848729/213950495-f6bfc35d-767f-49fd-817e-839858425c0f.png)

### Fields

* **Code input:** this is the field where the pseudo code should be written/pasted.
* **Translation:** this field contains the translated code.
* **Execution output:** this field contains the output after the execution of the translated code.
* **Execution status:** this last field contains information about the execution status (displays OK if there are no errors, and a brief description of the error if there are any).

### Buttons

* **Clear fields:** as the name indicates, this button clears the contents of all fields.
* **Execute code:** this button must be pressed every time the code is ready to be executed.

![Example usage](https://user-images.githubusercontent.com/76848729/213951413-dfb1c978-22a1-45c6-a8ab-f86f20bb00db.png)

## Limitations and rules

Currently, the internal behavior of the application is limited by a tiny set of rules:

1. Each pseudo code snippet must contain a main block, that is, a block that begins with `INICIO` and ends with `FIN`. Loose statements are ignored.
2. Variables can only be defined between the `INICIO` and `FIN` blocks. The `VARIABLES` block is skipped during translation for structural reasons.
3. All variables should be defined (`x <- 0`), not just declared (`x: Real`). While the latter might work, it can cause unnecessary errors during execution.
4. There is a set of pseudo code language structures that can be used. No other structure is supported and its usage might cause unexpected crashes.

## Syntax support

### Data types

| Data type | Translation | Supported |
| :-------: | :---------: | :-------: |
| `ENTERO` | `int` | ✅ |
| `REAL` | `float` | ✅ |
| `CARACTER` | `str` | ✅ |
| `REGISTRO` | `registro` | ❌ |

### Operators

| Operation | Symbol | Translation | Supported |
| :-------: | :----: | :---------: | :-------: |
| Assignment | `<-` | `=` | ✅ |
| Addition | `+` | `+` | ✅ |
| Subtraction | `-` | `-` | ✅ |
| Multiplication | `*` | `*` | ✅ |
| Division | `/` | `/` | ✅ |
| Modulus | `MOD` | `%` | ✅ |
| Equalto | `=` | `==` | ✅ |
| Different from | `<>` | `!=` | ✅ |
| Lower than | `<` | `<` | ✅ |
| Greater than | `>` | `>` | ✅ |
| Lower than or equal to | `<=` | `<=` | ✅ |
| Greater than or equal to | `>=` | `>=` | ✅ |

### Methods

| Method | Translation | Supported |
| :----: | :---------: | :-------: |
| `ESCRIBIR` | `print` | ✅ |
| `LEER` | `input` | ❌ |

### Control statements

| Statement | Structure | Translation | Supported |
| :-------: | :-------: | :---------: | :-------: |
| Conditional | `SI...ENTONCES` | `if` | ✅ |
| While | `MIENTRAS...HACER` | `while` | ✅ |
| Do While | `HACER...MIENTRAS` | `do while` | ✅ |
| For | `DESDE...HASTA` | `from` | ✅ |
| Match | `CASO...SEA` | `match` | ✅ |
| Function | `FUNCION...` | `def` | ❌ |
| Procedure | `PROCEDIMIENTO...` | `def` | ❌ |
| Main function[^4] | `INICIO...FIN` | `def main()` | ✅ |
