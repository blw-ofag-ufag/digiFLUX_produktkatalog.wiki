# digiFLUX Product Catalog Wiki

This page documents the current OpenAPI specification of the **digiFLUX product catalogue API**.

## Home

Welcome to the **digiFLUX Product Catalog Wiki**.

This wiki page provides a structured overview of the API information currently defined in the OpenAPI specification and the related OpenAPI reference documentation.

## Overview

The API is described in an OpenAPI specification.

According to the current reference:

- **API title:** produktkatalog-backend
- **OpenAPI version:** 3.0.3
- **API version:** 0.123.23
- **Base path:** `/digiflux/produktkatalog/produktkatalog-backend`
- **Unique paths:** 118
- **Operations:** 143
- **Schemas (DTOs):** 115
- **Security roles:** 7
- **Tags:** 9

The reference documents the complete OpenAPI specification of the digiFLUX product catalogue across **14 functional groups**.

## Server

The current reference defines the following production URL:

- `https://www.agate.ch/digiflux/produktkatalog/produktkatalog-backend`

## Authentication

The API uses **OpenID Connect via eIAM/Agate (Bearer JWT)**.

The reference confirms the authentication mechanism, but does not describe full onboarding or operational details such as:

- identity provider setup
- client registration process
- token retrieval flow
- environment-specific access process

## Interface Areas

The OpenAPI specification contains **9 tags**.

The related reference documentation structures the API into **14 functional groups**:

1. Plant protection products (PPP)
2. Manure and recycling fertiliser (HofRec)
3. Fertiliser
4. Feedstuff
5. Dressed seed
6. Retail products
7. Substances
8. GTIN management
9. Import workflows (Excel/XML)
10. File upload
11. InfoFito/RPC (source system integration)
12. BUR/UID (address integration)
13. Administration and API lock
14. Master data / lookup

## Interface Overview

The API structure is grouped functionally in the reference documentation.

### Endpoint summary by group

| Group | Paths | Operations |
|---|---:|---:|
| PPP | 7 | 10 |
| HofRec | 12 | 16 |
| Fertiliser | 8 | 10 |
| Feedstuff | 12 | 16 |
| Dressed seed | 4 | 8 |
| Retail | 5 | 9 |
| Substances | 3 | 6 |
| GTIN | 3 | 3 |
| Import | 10 | 10 |
| Upload | 1 | 1 |
| InfoFito/RPC | 6 | 6 |
| BUR/UID | 3 | 3 |
| Admin/Lock | 10 | 12 |
| Master data | 34 | 34 |
| **TOTAL** | **118** | **143** |

### HTTP method distribution

| Method | Count | Share | Typical usage |
|---|---:|---:|---|
| GET | 90 | 62.9% | Lists, detail, export, master data, status |
| PUT | 26 | 18.2% | Update, validity, replacement, lock |
| POST | 18 | 12.6% | Create, import, upload, transfer |
| DELETE | 9 | 6.3% | Deletion |

The documented read-to-write ratio is **90:53 = 63:37**.

## Product Types

The reference includes the following product-related functional areas:

- Plant protection products (PPP)
- Manure and recycling fertiliser (HofRec)
- Fertiliser
- Feedstuff
- Dressed seed
- Retail products
- Substances

## General Conventions

The reference documents the following API conventions.

### Pagination

For list endpoints:

- `max`: integer, default `100`, maximum `500`
- `offset`: integer, default `0`
- `sort`: string
- `order`: `ASC` or `DESC`
- `id`: exact ID filtering
- `alternateId`: exact alternateId filtering
- `X-count` response header: total count for pagination calculation

### Content types

- `application/json` for standard CRUD operations
- `multipart/form-data` for file upload and Excel/XML import
- `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` for Excel export and template download
- `application/xml` for XML import

### Lock mechanism

The API provides a lock mechanism via `/apilockconfig`, which allows write access to be temporarily blocked per product family and access type (`READ`, `WRITE`). Lock history and lock status are available via separate endpoints.

### Versioning

The API does not use URL-based versioning.  
The current version can be queried via `GET /version`.

## Error Handling

This overview page does not provide a dedicated error catalogue.

The reference does, however, mention error-related and validation-related aspects in several areas, including:

- import error log endpoints
- OpenAPI validation results
- known discrepancies between interface specification and OpenAPI
- confirmed missing or phantom endpoints

Detailed request, response, schema, and validation information is intended to be accessed via Swagger UI.

## Admin Interfaces

The reference contains a dedicated administrative area covering:

- API lock configuration
- lock history
- lock status
- background jobs
- release notes
- version information

It also notes that **POST** on `/releasenotes` functions as **upsert**, while **PUT** is described as a phantom method.

## Changelog

The reference document contains the following change history entry:

- **14.03.2026 — Ryan Studer — Initial creation**

The reference itself is marked as:

- **Type:** API reference
- **Status:** Refactored
- **Last updated:** 14.03.2026
- **Review cycle:** quarterly
- **Next review:** 14.06.2026

## Source

This page is based on the document **“8.3.1 OpenAPI Reference”** and the OpenAPI specification of the digiFLUX product catalogue API.