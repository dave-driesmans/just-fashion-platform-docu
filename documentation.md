# EU Textile Legislation API Documentation

## Table of Contents
- [API Endpoints](#api-endpoints)

---

### Open Questions 16 DEC 2025
- Should profiles be submitted with each request (as shown in the example below), or should we store profiles and reference them by api ID?
- If we pre-generate and cache responses for common legislation updates. This would require storing profile IDs in the backend
- Trade-off?
- profile versions make it more complex, see limited budget
- I would expect the legislation structure belongs in the api, the web app only reads it... We don't expect updates on it within this project.

---


## API Endpoints

### 1. POST /api/v1/legislation

Retrieve legislation information based on company profile and selected regulations.


#### Request Body

```json
{
  "profile": {
    "profile_name": "Xandres version 2025 - new employees",
    "company_name": "Xandres",
    "size": "250",
    "headquarters_location": "Belgium",
    "retail_locations": ["Belgium", "France"],
    "company_type": null,
    "turnover": "medium",
    "legal_form": "bvba"
  },
  "request": {
    "legislation": [
      "epr-waste-framework-directive",
      "textile-waste-export-restrictions",
      "reuse-recycling-targets"
    ],
    "summary": true,
    "only_new": false
  }
}
```

#### Response Body

```json
{
  "legislation": {
    "title": "Extended Producer Responsibility (EPR) & Waste Framework Directive",
    "content": "<p>Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p><p>Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>"
  },
  "dates": {
    "published_at": "2020-01-01",
    "active_from": "2020-01-01",
    "active_until": null,
    "updated_at": null
  },
  "sources": [
    {
      "title": "EU Official Journal",
      "url": "https://example.com/source-1"
    },
    {
      "title": "Commission Implementing Decision",
      "url": "https://example.com/source-2"
    }
  ]
}
```

---
### 2. GET /api/v1/legislation-structure

### Legislation Categories

The system organizes EU textile and clothing regulations into four main categories:

#### 1. ESPR Actions
Actions related to ESPR (Eco-design for sustainable products regulation)

- Mandatory eco-design requirements (Ecodesign for Sustainable Products Regulation)
- Digital product passport
- Green public procurement
- Ban on destruction of unsold goods

#### 2. Sustainable Production and Consumption
Actions related to sustainable production and consumption

- Green claims directive & Empowering Consumers in the Green Transition Directive
- Revision of Textile labeling regulation
- Revision of EU-ecolabel
- Product Environmental Footprint (PEF)
- Microplastics (Eco-design, REACH, WFD...)
- Review BBT Textile
- CSDD (due diligence)

#### 3. Waste Challenge
Actions on waste challenge

- Extended Producer responsibility (EPR) & Waste Framework Directive
- Restrictions on export of textile waste outside OECD (Waste Shipment Regulation)
- Prepare for re-use and recycling targets

#### 4. Other Legislation
Other legislation with impact on textile and clothing sector

- Industrial Emissions
- Skin sensitizers
- Sustainable finance
- Bisphenol
- PFAS restriction
- PFHxA restriction

#### Response Body

```json
{
  "espr_actions": {
    "title": "Actions related to ESPR (Eco-design for sustainable products regulation)",
    "slug": "espr-actions",
    "is_active": true,
    "order": 1,
    "description": null,
    "items": [
      {
        "title": "Mandatory eco-design requirements (Ecodesign for Sustainable Products Regulation)",
        "slug": "mandatory-ecodesign-requirements",
        "is_active": true,
        "order": 1,
        "description": null
      },
      {
        "title": "Digital product passport",
        "slug": "digital-product-passport",
        "is_active": true,
        "order": 2,
        "description": null
      },
      {
        "title": "Green public procurement",
        "slug": "green-public-procurement",
        "is_active": true,
        "order": 3,
        "description": null
      },
      {
        "title": "Ban on destruction of unsold goods",
        "slug": "ban-destruction-unsold-goods",
        "is_active": true,
        "order": 4,
        "description": null
      }
    ]
  },
  "sustainable_production_consumption": {
    "title": "Actions related to sustainable production and consumption",
    "slug": "sustainable-production-consumption",
    "is_active": true,
    "order": 2,
    "description": null,
    "items": [
      {
        "title": "Green claims directive & Empowering Consumers in the Green Transition Directive",
        "slug": "green-claims-empowering-consumers",
        "is_active": true,
        "order": 1,
        "description": null
      },
      {
        "title": "Revision of Textile labeling regulation",
        "slug": "revision-textile-labeling-regulation",
        "is_active": true,
        "order": 2,
        "description": null
      },
      {
        "title": "Revision of EU-ecolabel",
        "slug": "revision-eu-ecolabel",
        "is_active": true,
        "order": 3,
        "description": null
      },
      {
        "title": "Product Environmental Footprint (PEF)",
        "slug": "product-environmental-footprint-pef",
        "is_active": true,
        "order": 4,
        "description": null
      },
      {
        "title": "Microplastics (Eco-design, REACH, WFD...)",
        "slug": "microplastics-regulations",
        "is_active": true,
        "order": 5,
        "description": null
      },
      {
        "title": "Review BBT Textile",
        "slug": "review-bbt-textile",
        "is_active": true,
        "order": 6,
        "description": null
      },
      {
        "title": "CSDD (due diligence)",
        "slug": "csdd-due-diligence",
        "is_active": true,
        "order": 7,
        "description": null
      }
    ]
  },
  "waste_challenge": {
    "title": "Actions on waste challenge",
    "slug": "waste-challenge",
    "is_active": true,
    "order": 3,
    "description": null,
    "items": [
      {
        "title": "Extended Producer responsibility (EPR) & Waste Framework Directive",
        "slug": "epr-waste-framework-directive",
        "is_active": true,
        "order": 1,
        "description": null
      },
      {
        "title": "Restrictions on export of textile waste outside OECD (Waste Shipment Regulation)",
        "slug": "textile-waste-export-restrictions",
        "is_active": true,
        "order": 2,
        "description": null
      },
      {
        "title": "Prepare for re-use and recycling targets",
        "slug": "reuse-recycling-targets",
        "is_active": true,
        "order": 3,
        "description": null
      }
    ]
  },
  "other_legislation": {
    "title": "Other legislation with impact on textile and clothing sector",
    "slug": "other-legislation-textile-sector",
    "is_active": true,
    "order": 4,
    "description": null,
    "items": [
      {
        "title": "Industrial Emissions",
        "slug": "industrial-emissions",
        "is_active": true,
        "order": 1,
        "description": null
      },
      {
        "title": "Skin sensitizers",
        "slug": "skin-sensitizers",
        "is_active": true,
        "order": 2,
        "description": null
      },
      {
        "title": "Sustainable finance",
        "slug": "sustainable-finance",
        "is_active": true,
        "order": 3,
        "description": null
      },
      {
        "title": "Bisphenol",
        "slug": "bisphenol",
        "is_active": true,
        "order": 4,
        "description": null
      },
      {
        "title": "PFAS restriction",
        "slug": "pfas-restriction",
        "is_active": true,
        "order": 5,
        "description": null
      },
      {
        "title": "PFHxA restriction",
        "slug": "pfhxa-restriction",
        "is_active": true,
        "order": 6,
        "description": null
      }
    ]
  }
}
```
