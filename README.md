# farsiui-icons

React icons for Iranian brands and services. Copy only what you need via CLI. Nothing is added to your `package.json`.

**Site:** [icons.FarsiUI.ir](https://icons.FarsiUI.ir)

## Hosting

This project is hosted on [Paasta](https://paasta.cloud), a platform for deploying applications in Iran.

<p align="center">
  <a href="https://paasta.cloud">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://icons.farsiui.ir/sponsors/paasta-dark.png">
      <source media="(prefers-color-scheme: light)" srcset="https://icons.farsiui.ir/sponsors/paasta-light.png">
      <img src="https://icons.farsiui.ir/sponsors/paasta-light.png" alt="Powered by Paasta" width="180">
    </picture>
  </a>
</p>

## Usage

```bash
npx farsiui-icons add bank-melli
npx farsiui-icons add bank-melli website-digikala
```

Writes to `src/components/icons` (or `components/icons`).

```tsx
import { BankMelliIcon } from "@/components/icons/BankMelliIcon";

<BankMelliIcon size={32} />
<BankMelliIcon size={32} variant="mono" style={{ color: "#111" }} />
```

## CLI Options

| Flag | Description |
|------|-------------|
| `--lucide` | Lucide stroke icons |
| `--out <dir>` | Output directory |
| `--registry <url>` | Registry base URL |
| `--force` | Overwrite existing file |

## Lucide

```bash
npx farsiui-icons add house --lucide
```

Output: `src/components/lucide` (or `components/lucide`).

## Props

| Prop | Description |
|------|-------------|
| `size` | Square size |
| `variant` | `"color"` or `"mono"` (`currentColor`) |
| `title` | Accessible name |
| `className` | Applied to `<svg>` |

Requires React / React DOM 18 or 19.

## License

MIT (package code). Artwork keeps its original licenses under `assets/`. Lucide icons are ISC ([Lucide](https://lucide.dev)).
