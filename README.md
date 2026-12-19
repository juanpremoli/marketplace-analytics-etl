# Marketplace Analytics ETL

## Overview

A Python-based ETL prototype for marketplace analytics, designed to retrieve authorized data from Mercado Libre APIs and prepare it for SQL-based reporting.

## Proposed architecture

Mercado Libre API → Python → PostgreSQL → SQL Analytics

## Current development status

API validation in progress. The complete ETL is not yet implemented.

## Initial API connectivity tests

Tests performed on December 19, 2026, without authentication.

| Endpoint | HTTP status |
|---|---|
| /currencies | 200 OK |
| /currency_conversions/search | 401 Unauthorized |
| /sites/MLA/search | 403 Forbidden |
| /items/{id} | 403 Forbidden |

## Reproduce the successful connectivity test

```bash
curl https://api.mercadolibre.com/currencies
```

## Planned features

- Authorized API access through OAuth 2.0
- Configurable and paginated data extraction
- Data quality validation
- Historical snapshots
- SQL-based reporting
- Execution monitoring

This is an independent technical prototype for educational purposes. No credentials or confidential information are stored in this repository.
