<p align="center">
<img src="docs/assets/notificapag_logo.webp" width="96" alt="NotificaPag logo" />
</p>

<h1 align="center">NotificaPag — Mock Database</h1>

<p align="center">
<strong>English</strong> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

> **Academic Prototype (MVP):** Developed in 2026 as a university coursework project. Maintained as an archived reference of the project ecosystem.

Synthetic JSON dataset consumed by [`notificapag-api-core`](https://github.com/EuFellipeLima/notificapag-api-core) via Git submodule to simulate customer profiles and installment billing states during development and demonstrations.

## Dataset Overview

`banco.json` contains **6 fictional client records** with synthetic CPFs, birthdates, phone numbers, and installment lists covering multiple billing scenarios:

- Mixed statuses (`aberta`, `atrasada`, `paga`)
- Fully paid history
- Multiple overdue installments
- High-value open installments

> All personal identifiers in `banco.json` are synthetic and created strictly for testing and academic presentation.

## Related Repositories

| Repository | Role |
| :--- | :--- |
| [`notificapag-app-mobile`](https://github.com/EuFellipeLima/notificapag-app-mobile) | React Native (Expo) client application |
| [`notificapag-api-core`](https://github.com/EuFellipeLima/notificapag-api-core) | Node.js / Express REST API |
| **`notificapag-db-mock`** | Synthetic JSON dataset (this repository) |

## License

All rights reserved — © 2026 Fellipe Lima. Provided solely for academic evaluation and portfolio demonstration. See [`LICENSE`](./LICENSE) for details.
