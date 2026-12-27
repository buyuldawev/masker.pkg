# @buyuldawevv/masker

A lightweight and flexible number masking utility for JavaScript and TypeScript applications.

Easily hide sensitive numeric information such as phone numbers, wallet numbers, account numbers, and other private identifiers.

[![npm version](https://img.shields.io/npm/v/@buyuldawevv/masker?color=green&logo=npm&logoColor=white)](https://www.npmjs.com/package/@buyuldawevv/masker)
[![npm downloads](https://img.shields.io/npm/dm/@buyuldawevv/masker?color=green&logo=npm&logoColor=white)](https://www.npmjs.com/package/@buyuldawevv/masker)
[![License](https://img.shields.io/npm/l/@buyuldawevv/masker?color=green)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-buyuldawev-4a95f7?logo=github&logoColor=white)](https://github.com/buyuldawev)

## Features

- **Flexible masking** — configurable visible characters at the beginning and end.
- **Custom mask character** — choose your preferred character for hiding sensitive information.
- **Multiple use cases** — supports phone numbers, wallet numbers, account numbers, and other identifiers.
- **TypeScript support** — includes type declarations.
- **Simple API** — minimal configuration and straightforward usage.
- **Input validation** — validates masking options and input values.

## Installation

Using npm:

```bash
npm install @buyuldawevv/masker
```

Using pnpm:

```bash
pnpm add @buyuldawevv/masker
```

Using yarn:

```bash
yarn add @buyuldawevv/masker
```

## Usage

Import the `mask` function:

```typescript
import { mask } from "@buyuldawevv/masker";
```

### Basic Usage

```typescript
mask("1234567890");

// "12******90"
```

### Custom Masking

Customize the number of visible characters and the masking character.

```typescript
mask("1234567890123456", {
  start: 4,
  end: 4,
  maskChar: "*"
});

// "1234********3456"
```

### Phone Number Masking

```typescript
mask("+998901234567", {
  start: 4,
  end: 4
});

// "+998******4567"
```

### Wallet Number Masking

```typescript
mask("1234567890123456", {
  start: 4,
  end: 4
});

// "1234********3456"
```

## Options

The `mask` function accepts an optional configuration object.

| Option | Type | Default | Description |
|---|---|---|---|
| `start` | `number` | `2` | Number of visible characters at the beginning |
| `end` | `number` | `2` | Number of visible characters at the end |
| `maskChar` | `string` | `"*"` | Character used for masking |

## TypeScript Support

The package is written in TypeScript and includes type declarations.

Import the available types:

```typescript
import { mask } from "@buyuldawevv/masker";
import type { MaskOptions } from "@buyuldawevv/masker";
```

### MaskOptions

```typescript
interface MaskOptions {
  start?: number;
  end?: number;
  maskChar?: string;
}
```

Example:

```typescript
const options: MaskOptions = {
  start: 3,
  end: 3,
  maskChar: "#"
};

const result = mask("1234567890", options);

// "123####890"
```

## Error Handling

The function throws an error when:

- The input value is empty.
- `start` is not a non-negative integer.
- `end` is not a non-negative integer.
- `maskChar` is not a single character.

## API Reference

### `mask(value, options?)`

Masks a string by hiding a specified number of characters.

| Parameter | Type | Required | Default |
|---|---|---|---|
| `value` | `string` | Yes | — |
| `options` | `MaskOptions` | No | `{}` |

**Parameters:**

- `value` — The original value to be masked.
- `options` — Optional masking configuration.

**Returns:** `string`

## Important Note

This package provides visual masking, not cryptographic hashing or encryption.

The original value is not encrypted or securely stored. Masking should not be considered a replacement for proper data protection.

## Requirements

- Node.js environment or a compatible JavaScript runtime.
- JavaScript or TypeScript project.

## Author

**buyuldawevv**

[![GitHub](https://img.shields.io/badge/GitHub-buyuldawev-4a95f7?logo=github&logoColor=white)](https://github.com/buyuldawev)
[![npm](https://img.shields.io/badge/npm-%40buyuldawevv-green?logo=npm&logoColor=white)](https://www.npmjs.com/~buyuldawevv)
[![License](https://img.shields.io/npm/l/@buyuldawevv/masker?color=green&logo=opensourceinitiative&logoColor=white)](LICENSE)

---

<div align="center">

**Simple masking. Protected visibility. Better development.**

</div>