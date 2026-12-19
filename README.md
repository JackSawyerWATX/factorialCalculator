# Factorial Calculator

A small JavaScript program that calculates the factorial of a non-negative integer and prints the result in the terminal.

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Security](#security)
- [How to Contribute?](#how-to-contribute)
- [What's Next?](#whats-next)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Author](#author)

## About

The factorial of a positive integer, written as `n!`, is the product of all integers from 1 through `n`. For example, `5! = 1 x 2 x 3 x 4 x 5 = 120`. By definition, `0! = 1`.

## Features

- Calculates factorials using a loop.
- Prints the input and result together.
- Runs without third-party packages.

## Tech Stack

- **Language** JavaScript
- **Runtime** Node.js

## Architecture

The script passes `num` to `factorialCalculator(num)`. The function starts with a result of 1 and multiplies it by each integer from 1 through `num`. For zero, the loop runs zero times, leaving the result at 1. The script then formats the returned value and prints it with `console.log()`.

## Project Structure

```text
factorialCalculator/
|-- README.md    Project documentation
`-- script.js    Input, factorial function, and console output
```

## Getting Started

Install [Node.js](https://nodejs.org/), open a terminal in the project directory, and run the script.

```sh
node script.js
```

The default input is 18. You should see this output.

```text
Factorial of 18 is 6402373705728000
```

## Configuration

To calculate a different factorial, edit the first line of [script.js](script.js). For example, set the input to 5.

```js
const num = 5
```

Save the file and run `node script.js` again. It should print `Factorial of 5 is 120`.

JavaScript's `Number` type can lose precision for large factorials. Inputs of 171 or higher produce `Infinity` if the loop completes.

## Security

The script uses a value defined in the source code and performs no network requests or file writes. It does not validate the input. If you adapt it to accept user input, check that the value is a non-negative integer and set an upper limit to prevent excessive computation.

## How to Contribute?

1. Fork the repository and create a branch for your change.
2. Make your changes and run the script with several inputs. Check that 0 and 1 both return 1 and that 5 returns 120.
3. Restore the default input of 18 unless your change intentionally modifies it.
4. Open a pull request describing the change and how you tested it.

## What's Next?

Possible improvements include accepting a command-line argument, validating inputs, adding automated tests, and using `BigInt` for exact results with larger integers.

## License

The repository does not currently specify a license.

## Acknowledgements

Thanks to the Node.js contributors for maintaining the JavaScript runtime used by this project.

## Author

Jack Sawyer
