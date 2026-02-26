# Toda MakeUP

> Full-featured e-commerce platform for cosmetics and beauty products

![Status](https://img.shields.io/badge/Status-Production-brightgreen)
![PHP](https://img.shields.io/badge/PHP-8.1+-777BB4)

---

## Overview

Toda MakeUP is a complete e-commerce platform built from scratch in PHP. It handles the full purchasing lifecycle — from product browsing with advanced filters, through checkout with real-time shipping quotes, to order management and delivery tracking.

The platform includes a loyalty program, wishlist system, product reviews with moderation, abandoned cart recovery, and a full admin panel with business KPIs.

---

## Key Features

**Shopping Experience**
- Product catalog with filters (category, price range, brand)
- Real-time stock validation on cart operations
- Wishlist with persistent storage
- Product reviews and ratings with admin moderation
- Dark mode (auto-detects system preference)
- PWA-ready, fully responsive

**Checkout & Payments**
- Coupon and discount system
- Real-time shipping quotes via Melhor Envio API
- Automated shipping label generation
- Multiple address management per customer

**Customer Engagement**
- Loyalty program with 3 tiers (Bronze, Silver, Gold)
- Abandoned cart detection and recovery
- Stock notification alerts (back-in-stock emails)
- Newsletter system
- WhatsApp notifications via Evolution API

**Admin Panel**
- Dashboard with real-time KPIs
- Order management with status workflow
- Product management with variations (size, color)
- Customer management and metrics
- Low stock alerts
- Email templates for all order lifecycle events

**Email System** (12+ templates)
- Welcome, order confirmation, payment approved
- Shipping code, delivery confirmation
- Password reset, custom messages
- Admin notifications (new orders, low stock)

---

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Public Frontend                     │
│          (PHP Views + Vanilla CSS/JS)                │
│   Home, Catalog, Cart, Checkout, Account, Contact    │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│                  PHP Backend                          │
│                                                      │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │
│  │  Services    │  │Repositories │  │   Views     │  │
│  │ (Business    │  │  (Data      │  │  (PHP       │  │
│  │  Logic)      │  │   Access)   │  │ Templates)  │  │
│  └─────────────┘  └─────────────┘  └─────────────┘  │
│                                                      │
│  Services: Auth, Cart, Payment, Shipping, Email,     │
│  WhatsApp, Newsletter, Recommendations, Stock...     │
│                                                      │
│  Repositories: Product, Order, Customer, Category,   │
│  Coupon, Review, Wishlist, Loyalty, Notification...  │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│          Database (MySQL / SQLite)                    │
│              PDO Singleton Connection                 │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│               External Integrations                  │
│  Melhor Envio (shipping) | Evolution API (WhatsApp)  │
└─────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | PHP 8.1+ |
| **Database** | MySQL 5.7+ (production), SQLite (development) |
| **ORM** | PDO with Repository Pattern |
| **Auth** | JWT (custom implementation) |
| **Shipping** | Melhor Envio API (quotes + labels) |
| **Notifications** | WhatsApp (Evolution API), Email (SMTP) |
| **Testing** | Playwright (end-to-end tests) |
| **Frontend** | Vanilla JavaScript, CSS3 |
| **Design** | Responsive, PWA-ready, Dark Mode |

---

## Project Stats

| Metric | Value |
|--------|-------|
| Total files | 455 |
| PHP Services | 15 |
| Data Repositories | 16 |
| Email templates | 12+ |
| Views/Pages | 25+ |
| Development period | Oct 2025 — Feb 2026 |

---

*This is a showcase repository. The source code is in a private repository.*
