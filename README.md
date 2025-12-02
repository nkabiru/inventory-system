# Smart Inventory & Sales Analytics System

## Core description

A system that:

- Syncs product and stock data from an external supplier API
- Stores local product + sales + inventory data
- Caches frequently accessed catalog + analytics
- Runs scheduled queued jobs for synchronization and forecasting
- Provides data visualizations for daily, weekly, monthly sales and stock projections
- Has an analytics-focused dashboard UI

## Backend (NestJS) Requirements

### Database (PostgreSQL)

Tables:

- product
- supplier
- inventory
- sale
- forecast_cache
- alert (optional)
- user (optional, for UI auth)

### External API

Pulls from a supplier system:

- /products
- /stock
- /price-updates
- /restock-estimates

Simulate real-world unpredictability:

- Sometimes the API fails
- Sometimes response is delayed
- Good practice for resilient code.

### Caching (Redis)

Cache:

- product list
- product detail
- aggregated sales reports
- current inventory summaries

TTL:

- product list: 12h
- product detail: 30min
- sales aggregates: 5min

### Queued Jobs (BullMQ)

- FetchSupplierProductsJob (every few hours)
- UpdateInventoryLevelsJob (every hour)
- ComputeSalesForecastJob (nightly)
- SendLowStockAlertsJob (when stock < threshold)
- GenerateDailySummaryReportJob (evening)

## UI / Dashboard Design

### Pages and features

#### 1. Inventory Overview

- total SKUs
- total stock on hand
- stock distribution by category
- bar chart of product stock levels

color coding for:

- green = healthy stock
- orange = low
- red = critical

#### 2. Sales Analytics

Charts:

- line graph for revenue trend (last 12 months)
- heatmap: sales by weekday
- pie chart: revenue split by category
- list: top-selling products
- list: worst-selling products

#### 3. Product Detail Page

For each product:

- current stock
- historical stock levels
- sales performance last 30 days
- supplier restock ETA
- price history
- forecast demand over next 90 days

#### 4. Alerts Page

automated alerts:

- low stock
- predicted stock-out date
- supplier delay warnings

#### 5. Settings (optional)

- adjust alert thresholds
- API key settings
- automatic ordering toggle

#### UI Style

- clean business dashboard look
- mostly white/light or muted blue grey
- heavy use of iconography
- well-spaced tables
- draggable panels (optional)

Example API endpoints

- get /products
- get /products/:id
- get /products/:id/sales-history
- get /products/:id/forecast
- get /inventory/status
- get /inventory/risk
- get /sales/analytics
- get /alerts

What this project tests:

- NestJS modular architecture
- DTO validation and transformation
- PostgreSQL relational design
- Redis caching strategy
- queue + worker implementation
- cron scheduling for background tasks
- economic forecasting logic
- stock consumption prediction
- error handling from unreliable external API
- building analytics visualizations in UI
