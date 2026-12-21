# Santa Medidores

## One-line
Digitizing a field-reading and billing operation.

## Context
A private water-service organization needed a practical way to manage meter readings, customer records and billing from the field.

## Problem
The workflow depended heavily on manual processes. The system needed to support mobile reading, monthly billing, service status, customer balances and printed receipts.

## My role
- Requirements definition
- Process and workflow design
- Data model / database thinking
- Billing logic
- User-role planning
- Receipt workflow
- Implementation coordination

## Solution
Designed a web-based workflow connecting:
Field reading → customer database → tariff calculation → billing → receipt

The system includes:
- Customer records
- Meter number and previous reading
- Current consumption
- Outstanding balance
- Service status
- Role separation for admin / reader / cashier
- Tiered water tariffs
- 58mm thermal receipt output

## Evidence
September import:
- 488 customer records
- 7,388 m³ total consumption
- C$230,127.24 total billed

## Technical angle
MySQL · Web application · Data modeling · Billing logic · Thermal printing

## What this case proves
I can take an operational process and translate it into a usable digital system with business rules, data structure and physical-world output.
