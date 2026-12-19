# TKH Factory: ERP prototype

The clickable prototype of **TKH Factory**, a multi-tenant ERP for small manufacturing units in India, built at THEKULTHOUSE. It was made to pitch the product to factory owners before the real system was built. Every screen runs on mock data in the browser, with no backend.

![Dashboard: products, open work orders, low-stock alerts, attendance, weekly production output and inventory health](docs/images/dashboard.jpg)

| Reports | Pricing |
|---|---|
| ![Reports: orders, revenue, staff, low-stock SKUs, revenue trend and order status breakdown](docs/images/reports.jpg) | ![Pricing: margin calculator, bulk price updates and per-product margins](docs/images/pricing.jpg) |

**Walkthrough:** a 2 min 47 s screen recording is attached to the [prototype release](https://github.com/phoenix2610/factory-ERP-prototype/releases/tag/prototype-walkthrough), and a shorter cut is on [my portfolio](https://www.tathyadubey.online/work/tkh).

## Try it

```bash
python3 -m http.server 3000    # from the repository root
```

Open http://localhost:3000 and sign in with one of the demo accounts. Each role sees a different sidebar, which is how the prototype shows role-based access:

| Role | Email | Password | Sees |
|---|---|---|---|
| Admin | `admin@factory.demo` | `admin123` | Every module |
| Manager | `manager@factory.demo` | `manager123` | Inventory, production, purchase, reports |
| Staff | `staff@factory.demo` | `staff123` | Production tasks and attendance |

## What's in it

The full product was planned as 18 modules. The prototype builds the ones that sell the idea in a demo and shows the rest as placeholders:

- **Built:** sign-in and roles, inventory, production (including a Kanban board), reports, settings.
- **Shown with sample data:** purchase, sales and billing, customers, orders and delivery, notifications, employees and attendance, invoice history, returns, pricing.
- **Marked "coming soon":** accounting, multi-branch, integrations, security and backup.

Once it was clear how these factories actually sell, the sales side pivoted from a retail point-of-sale to B2B: quotations, invoices on 30 to 90 days' credit, and returns. The reasoning is in [docs/srs_pivoted_scope.md](docs/srs_pivoted_scope.md), and the full screen-by-screen spec is in [docs/srs-prototype.md](docs/srs-prototype.md).

It is plain HTML, CSS and JavaScript: shared components (sidebar, top bar, modals, toasts) are fetched into each page, `auth.js` keeps the session and hides what a role can't open, and `mockdata.js` is the whole "database".

## The production system

The real TKH Factory is private. It is a Next.js 15 and Supabase application with 10 modules that each factory buys separately. Every page and API route checks the tenant's subscription and the user's role, every table has row-level security, and there is an append-only audit log.
