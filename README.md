🇺🇸 English | 🇪🇸 [Español](README.es.md)

# TRIBUTO Case Study: Point-of-Sale and Management System for Restaurants

> Case study — point-of-sale and management system for restaurants built on Odoo Community 19.0 with custom modules: table service, kitchen tickets, kitchen display screen (KDS), bill splitting, payments and cash register closing, plus recipes with cost per dish, management reports and accounting (Python, JavaScript, PostgreSQL, OCA modules, Claude Code).

**A system that I am currently selling to restaurants: point of sale and back office with the restaurant's own branding. It covers the daily operation (tables, orders, kitchen, payments and cash register closing) and the management side (recipes, inventory, costs, reports and accounting), adapted to Bolivia.**

![Odoo](https://img.shields.io/badge/Odoo%20Community%2019.0-714B67?style=flat-square&logo=odoo&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![OCA](https://img.shields.io/badge/OCA%20modules-6A1B9A?style=flat-square) ![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white)

> **Note:** demonstration built for TRIBUTO, a restaurant in Santa Cruz de la Sierra, Bolivia (December 2026). It uses the restaurant's public menu and sample data: prices, recipes, costs, suppliers and sales are examples. This repository documents the case without source code, credentials or internal data. The system is a commercial product that I am currently selling, so its source code is not published.

---

## Problem

- A mid-sized restaurant in Bolivia runs its point of sale and its accounting in two separate systems, with manual work to move data between them.
- The operation needs tables, waiters, kitchen tickets, bill splitting, payments and cash register closing in one flow that staff can use on a tablet.
- Management needs to know the cost and margin of each dish, inventory movements, and sales by shift, waiter and product, without rebuilding the reports by hand.
- The solution had to fit Bolivian rules (bolivianos, VAT included in prices, VAT books) and be reusable for other restaurants, keeping each restaurant's data and rules in configuration instead of hard-coding them.

## Solution

- **Point of sale for restaurants** with a floor plan for the bar and the dining room, table orders, dine-in, takeaway and delivery presets, and staff sign-in by PIN.
- **Kitchen display screen (KDS):** tickets from tables and the counter appear on the kitchen screen, with states and cancellations.
- **Bill splitting and table transfer**, payments in cash, card and QR, and **cash register closing** by payment method.
- **Own branding:** the restaurant's logo, colors and images replace Odoo's branding on the login screen, the point of sale, the receipts and the customer display.
- **Recipes and sub-recipes** (prepared in batches or on demand) with **cost and margin per dish**; each sale deducts the ingredients from inventory.
- **Bolivian setup:** boliviano format, VAT included in sales and purchases, and average cost.
- **Management reports:** sales and profit, payments, purchases, VAT books, journal entries and valued inventory ledger (kárdex), exportable to PDF and Excel.
- **Accounting:** journals, financial statements and assets built on OCA community modules, with perpetual inventory.
- **Simplified menus** that hide what the restaurant does not use, and **on-screen help** that explains each button at the register.
- **Reusable product:** the restaurant-specific data (menu, images, colors) lives in a separate demonstration module, so adapting the system to another restaurant means copying that module and changing its data.

## Architecture and modules

```mermaid
flowchart LR
    subgraph POS["Point of sale"]
        M["Tables<br/>bar · dining room"] --> O["Orders and<br/>kitchen tickets"]
        O --> K["Kitchen display<br/>(KDS)"]
        O --> P["Bill splitting<br/>cash · card · QR"]
        P --> C["Cash register<br/>closing"]
    end
    subgraph BACK["Back office"]
        R["Recipes and sub-recipes<br/>cost per dish"] --> I["Inventory and<br/>purchases"]
        I --> REP["Management reports<br/>PDF · Excel"]
        REP --> ACC["Accounting<br/>books · financial statements"]
    end
    P -->|"sale deducts<br/>recipe ingredients"| I
    BR["Own branding · simplified menus · on-screen help"] --- POS
```

| Custom module | What it adds |
|---|---|
| Bolivian setup | Bolivianos, VAT included in sales and purchases, average cost |
| Own branding | Restaurant logo and name instead of Odoo, login with photo, branded receipts |
| Recipes and sub-recipes | Batch or on-demand sub-recipes, cost and margin per dish |
| Kitchen display | Kitchen tickets from tables and counter on screen |
| Management reports | Sales, payments, purchases, VAT books, journal entries, valued inventory ledger; PDF and Excel |
| Accounting | Journals, financial statements and assets (OCA modules); perpetual inventory |
| Simplified menus | Hides unused menus; an "advanced menus" permission brings them back |
| On-screen help | Explains each register button on hover and fixes confusing labels |
| TRIBUTO demonstration | Restaurant branding and menu, with sample prices, recipes and sales |
| Sample data | Fictitious restaurant for generic demos |

## Screenshots

Demonstration environment with sample data.

| Bar tables | Dining-room tables |
|---|---|
| ![Bar tables](docs/capturas/01-barra.jpg) | ![Dining-room tables](docs/capturas/02-salon.jpg) |

| Order at table 3 | Bill splitting |
|---|---|
| ![Order at table 3](docs/capturas/03-pedido-mesa3.jpg) | ![Bill splitting](docs/capturas/05-dividir-cuenta.jpg) |

| Receipt, cash payment | Receipt, QR payment (simulated) |
|---|---|
| ![Cash receipt](docs/capturas/07-recibo-efectivo.jpg) | ![QR receipt, simulated](docs/capturas/06-recibo-qr.jpg) |

| Kitchen display screen | Cash register closing |
|---|---|
| ![Kitchen display](docs/capturas/08-cocina.jpg) | ![Cash register closing](docs/capturas/09-cierre-caja.jpg) |

## Results and current status

- **Functional demonstration** that covers the full flow: open a table, take the order, send the ticket to the kitchen, split the bill, charge and close the cash register.
- **55 automated tests** across the custom modules (kitchen tickets, bill splitting, recipes and costs, Bolivian setup, reports, accounting, branding and the TRIBUTO demonstration).
- Each module is verified in order: installation on a clean database, automated tests, Odoo log review and a walkthrough in the browser.
- **Simulated:** QR payment, and the invoices shown in the demonstration (labeled as simulated in the reports).
- **Planned or pending:** online invoicing through SIAT (Bolivian tax authority) via an authorized provider, delivery integration with PedidosYa, and the bridge to the NITRO accounting system.
- Business results: **pending**. The system is in the demonstration and sales stage.

## My role

Analysis of the restaurant's processes, product design, development of the custom Odoo modules, automated tests, demonstration data and documentation, as an independent developer, with AI-assisted development (Claude Code).

## Stack

Odoo Community 19.0 (custom modules) · Python · JavaScript (OWL) · XML/QWeb · SCSS · PostgreSQL · OCA community modules · Bash scripts · Claude Code

## Rights

© 2026 Ivan Fabricio Pedraza Araujo. **All rights reserved.** This repository is a documentary case study: it contains no source code, credentials or client data.
