# UK Business Directory Scraper (Hotfrog)

## What does this scraper do?

Extracts UK businesses with phone, address, website from Hotfrog UK. Covers dentists, plumbers, restaurants, legal and healthcare.

## Why use this scraper?

- Broad coverage of UK business categories on Hotfrog
- Extracts name, phone, address, website, and description
- Covers London and nationwide listings
- Pay-per-result pricing — only pay for data you receive

## Input

| Parameter | Type | Description | Default |
|-----------|------|-------------|---------|
| maxItems | integer | Maximum number of results | 500 |
| maxRunTimeMinutes | integer | Kill switch timeout in minutes | 5 |

## Output

Each result contains:
- `name` — Business name
- `phone` — Phone number (UK format)
- `address` — Full address with postcode
- `website` — External website URL
- `description` — Business description
- `sourceUrl` — URL where data was found

## Pricing

$0.005 per result (Pay Per Event).
