# SalesPilot

**Sales and inventory management for small shops**

[**Try the interactive demo**](https://parhamesmaeilidev-cmd.github.io/salespilot/#demo) · [Explore the desktop screens](https://parhamesmaeilidev-cmd.github.io/salespilot/#tour) · [Developer portfolio](https://parhamesmaeilidev-cmd.github.io/)

![Desktop: Python](https://img.shields.io/badge/Desktop-Python-366994) ![Storage: SQLite](https://img.shields.io/badge/Storage-SQLite-155675) ![Demo: JavaScript](https://img.shields.io/badge/Demo-JavaScript-5946B8) ![Charts: Chart.js](https://img.shields.io/badge/Charts-Chart.js-963455)

SalesPilot helps a shop owner answer two questions at the end of the day: how much did we sell, and which products need restocking? The Windows desktop project connects orders, inventory and financial reports in a local workspace.

This repository contains the **browser demo**, built with fictional shop data. It runs without a login or installation. The desktop application is a separate release candidate, not included here.

[![SalesPilot desktop overview with sales figures and inventory indicators](view0.jpg)](https://parhamesmaeilidev-cmd.github.io/salespilot/#demo)

## A one-minute walkthrough

1. In **Overview**, switch from 30 days to 7 days. Compare the daily average and best day rather than totals across unequal periods.
2. Open **Daily sales** to find the date behind the peak on the chart.
3. Switch to **Inventory**. The sample shop flags two products: the oak tray (4 left) and desk lamp (5 left). Both are below the six-unit threshold.
4. Under **Preview your brand**, change the shop name and accent colour. Logo previews stay in your browser.

## Desktop workflows

| Task | What the desktop project supports |
| --- | --- |
| Process an order | Add multiple products, apply discounts and tax, and print an A4 invoice. |
| Monitor stock | Record purchases, review stock levels and handle returns. |
| Review finances | Track instalments, recurring expenses and profit and loss. |
| Manage records | Import CSV or XLSX files, create backups and restore saved data. |
| Assign access | Separate administrator, employee and accountant roles. |

## Screen gallery

| Analytics | Smart insights |
| :---: | :---: |
| [![Analytics](view1.jpg)](view1.jpg) | [![Smart insights](view2.jpg)](view2.jpg) |
| **Orders** | **Products** |
| [![Orders](view3.jpg)](view3.jpg) | [![Products](view4.jpg)](view4.jpg) |

[View the customer management screen](view5.jpg)

## Architecture

**Desktop:** A Python service runs on the user's computer, serves the browser interface and stores records in SQLite. The design targets a single computer rather than a shared cloud database.

**Public demo:** Static HTML, CSS and JavaScript render a separate sample dataset. Chart.js draws the sales chart and Lucide supplies the icons. The demo has no connection to the desktop database.

To explore the demo locally, download and extract this repository, then open `index.html`. No build step is required. The sample records are in [`data.js`](data.js), and [`script.js`](script.js) handles filtering, chart updates and branding controls.

### Languages

[English](https://parhamesmaeilidev-cmd.github.io/salespilot/) · [فارسی](https://parhamesmaeilidev-cmd.github.io/salespilot/fa.html) · [العربية](https://parhamesmaeilidev-cmd.github.io/salespilot/ar.html) · [Español](https://parhamesmaeilidev-cmd.github.io/salespilot/es.html) · [Français](https://parhamesmaeilidev-cmd.github.io/salespilot/fr.html) · [Deutsch](https://parhamesmaeilidev-cmd.github.io/salespilot/de.html)

The navigation and dashboard panels stay in the same positions across all six languages.

## Licensing

The original showcase materials are covered by the [SalesPilot proprietary license](LICENSE). Third-party components retain their own licenses: [Chart.js](licenses/Chart-LICENSE.txt), [Lucide](licenses/Lucide-LICENSE.txt), [Manrope](licenses/Manrope-OFL.txt) and [Vazirmatn](licenses/Vazirmatn-OFL.txt).

## Developer

**Parham Esmaeili** · Python developer and computer engineering student at Islamic Azad University, Babol Branch

[Portfolio](https://parhamesmaeilidev-cmd.github.io/) · [GitHub](https://github.com/parhamesmaeilidev-cmd) · [parham.esmaeili.dev@gmail.com](mailto:parham.esmaeili.dev@gmail.com)
