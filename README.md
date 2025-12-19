# ts-play

A minimal TypeScript playground for experimenting with TypeScript features and testing code snippets.

## Features

- Modern TypeScript 5.9+ setup with strict type checking
- Watch mode for automatic compilation
- Source maps and declaration files generation
- Stricter type checking with `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`
- Clean project structure with separate source and output directories

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- [pnpm](https://pnpm.io/) package manager

### Installation

Install dependencies:

```bash
pnpm install
```

### Development

Run TypeScript compiler in watch mode:

```bash
pnpm dev
```

This will watch for changes in the `src/` directory and automatically compile TypeScript files to the `dist/` directory.

## Project Structure

```
ts-play/
├── src/           # TypeScript source files
├── dist/          # Compiled JavaScript output
├── tsconfig.json  # TypeScript configuration
└── package.json   # Project metadata and dependencies
```

## Configuration

The project uses a strict TypeScript configuration with the following features:

- **Module System**: ES Next with NodeNext module resolution
- **Target**: ES Next
- **Strict Mode**: Enabled with additional strict checks
- **Output**: Source maps, declarations, and declaration maps included

## Usage

Add your TypeScript code in the `src/` directory. The compiled JavaScript will be output to `dist/`.

Example:

```typescript
// src/index.ts
const message: string = "Hello, TypeScript!";
console.log(message);
```

Run the compiler to see the output in `dist/index.js`.

## License

ISC
