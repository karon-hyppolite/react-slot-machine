# React Slot Machine

A simple slot machine game built with React 17, TypeScript, and Sass.

## Overview

This project was originally bootstrapped with Create React App and organized with a component-based structure for reuse and testing.

## Dependencies

Additional packages included in this project:

- `@testing-library/react-hooks`
- `@types/enzyme`
- `@wojtekmaj/enzyme-adapter-react-17`
- `enzyme`
- `node-sass`

## Game Behavior

1. The machine has 3 wheels.
2. Each wheel has 4 possible symbols: strawberry, banana, orange, and monkey.
3. The machine starts with symbols in random positions.
4. Clicking the start button begins spinning the wheels, updating symbols every `50ms`.
5. If the start button is not clicked, the machine starts automatically after `5` seconds.
6. If the stop button is not clicked, the machine stops automatically after `10` seconds.
7. Prize rules:
   - Two identical non-consecutive symbols: `$10`
   - Two identical consecutive symbols: `$20`
   - Three matching symbols: `$100`

## Project Structure

```text
src
  components
    Button
    Message
    Wheel

    Each component follows this structure:
    ComponentName
      ComponentName.module.scss
      ComponentName.test.tsx
      ComponentName.tsx
      index.ts

  containers
    SlotMachine

  hooks
    useSlotMachine

  lib
    scripts
      utils.ts
    styles
      abstracts
        _mixins.scss
        _variables.scss
      main.scss

  index.tsx
```

## Getting Started

Make sure Node.js and npm are installed, then install dependencies:

```bash
npm install
```

### Development

```bash
npm start
```

Starts the app in development mode on the default local development server.

### Production Build

```bash
npm run build
```

Builds the app for production in the `build` directory.

### Testing

```bash
npm test
```

Runs the test suite in watch mode.

### Eject

```bash
npm run eject
```

This is a one-way operation that copies the build configuration into the project for direct customization.

## Notes

- The project targets React 17.
- The repository includes both component tests and hook-related testing utilities.
