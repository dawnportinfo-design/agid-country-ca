# Canada AGID Country Pack

Seed repository for Canada (CA).

## Purpose

This repo defines the safe AGID country model, postal status, source policy, quality gates, and synthetic conformance fixtures for Canada. It is not a dump of personal addresses.

## Postal status

`postal-code-available-reliable-api`

## Address model

1. `country`
2. `province_or_territory`
3. `municipality`
4. `locality`
5. `street_or_route`
6. `delivery_point`
7. `unit`

## Notes

Province/territory child repos plus major metro repos are recommended.

## Privacy boundary

This repo stores AGID-compatible rules and metadata only. It must not contain personal address records, recipients, private coordinates, proof witnesses, private keys, or connector secrets.
