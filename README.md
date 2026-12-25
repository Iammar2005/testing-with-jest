# Testing a JavaScript stack with Jest

A small university project exploring how to test state changes in a last-in, first-out stack. The [stack module](src/stack.js) holds the data and the [browser interface](src/index.js) connects the operations to buttons.

## Run the tests

With Node.js and npm installed, run these commands from the project root.

```sh
npm install
npm test
```

The test script runs Jest against the `tests` directory. The project also includes Webpack for bundling and Selenium WebDriver with geckodriver for browser testing.

## Example

Push `A` and then `B`. Calling `peek()` returns `B` and leaves the size at two. Calling `pop()` returns the same value but removes it, leaving `A` on top. Calling `clear()` resets the size to zero.
