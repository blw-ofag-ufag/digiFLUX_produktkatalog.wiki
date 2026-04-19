# Overview

The **digiFLUX Product Catalog** provides a central set of interfaces for managing and retrieving product-related master data.

It covers multiple product domains and supports both functional and technical use cases. The API is intended to provide a structured and consistent way to access, maintain, and process catalog data across the digiFLUX context.

## Scope

The product catalog includes interfaces for several product areas, including:

- retail products
- feedstuff
- fertiliser products
- manure recycling products
- plant protection products
- dressed seed
- substances
- administrative and general functions

## Purpose

The main purpose of the product catalog is to provide a reliable and structured interface layer for product-related information.

This includes, among others:

- retrieving product data
- creating and updating catalog entries
- handling domain-specific product information
- supporting validation and consistency of catalog data
- enabling technical integration with surrounding systems and processes

## Functional Perspective

From a business perspective, the product catalog helps to structure different product types in a unified way while still allowing domain-specific handling where required.

Depending on the domain, the interfaces may support:

- search and lookup of products
- maintenance of product records
- management of validity periods
- export and import processes
- administration and supporting functions

## Technical Perspective

From a technical perspective, the API is described using OpenAPI and follows a structured interface model with multiple domain areas.

The available endpoints are grouped by functional tags, which makes it easier to navigate the API by business domain.

This wiki complements the technical specification by adding context, structure, and explanations that are easier to understand for non-developers and project stakeholders.

## Structure of this Wiki

This wiki is structured to support both quick orientation and more detailed documentation.

The main sections include:

- authentication
- interface overview
- product types
- general conventions
- error handling
- admin interfaces
- changelog

## Related Documentation

The OpenAPI specification remains the technical source for endpoint-level details.  
This wiki should be used as the complementary documentation for orientation, context, and shared understanding.