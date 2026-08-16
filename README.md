# MoMo Essentials Finder

> A mobile-first Mini App concept that helps people find nearby essential goods and services, compare options, and start a simple MoMo payment journey.

## Overview

MoMo Essentials Finder helps users quickly discover nearby everyday essentials such as grocery stores, pharmacies, clinics, water suppliers, electricity vendors, gas suppliers and other local services.

The app brings essential services into one easy-to-use experience. Users can search by category or location, view available providers, compare key details such as distance, opening hours and estimated price, then select a provider and begin a MoMo payment flow.

## Problem

Finding affordable and reliable everyday essentials can be difficult, especially when users need to compare nearby options quickly.

People often rely on word of mouth, multiple searches, social-media groups or travelling between shops to find:

- Affordable groceries and household supplies
- Pharmacies and health-related services
- Water, gas and electricity services
- Nearby merchants with available stock
- Convenient payment options

Local merchants may also lack an accessible digital channel to show their products, location, operating hours and available services.

## Solution

MoMo Essentials Finder is a Mini App that connects users with nearby providers of essential goods and services.

Users can:

- Search for essential services by category
- Browse nearby merchants and providers
- Filter options by location, price range and opening status
- View provider details, products, service availability and directions
- Save favourite providers
- Select products or services
- Start a simple MoMo payment journey
- Receive an order or payment reference

The hackathon prototype will use a simulated MoMo payment flow unless official MTN MoMo sandbox access is provided.

## Target users

- Individuals and households looking for everyday essentials
- Students and young professionals
- People new to an area
- Communities with limited access to organised service information
- Local small businesses, spaza shops, pharmacies and service providers

## Main user journey

1. A user opens MoMo Essentials Finder.
2. The user selects an essential category, such as Groceries, Pharmacy, Water, Electricity or Gas.
3. The app displays nearby or sample providers.
4. The user views provider information, available items, price estimates and operating hours.
5. The user selects an item or service.
6. The app opens a mock MoMo payment confirmation screen.
7. The user receives a payment or order reference and collection details.

## Core features

### User features

- User registration and login
- Browse essential-service categories
- Search providers by name, category or location
- Filter providers by distance, price and availability
- View merchant profiles and product listings
- Save favourite merchants
- Add items to a simple cart
- Simulate a MoMo payment
- View order, payment and collection history

### Merchant features

- Merchant registration and profile management
- Add products or services
- Set prices, operating hours and availability
- View incoming customer orders
- Update order and collection status

### Admin features

- Manage categories and merchants
- Review reported listings
- Monitor simulated payment records
- View basic platform usage analytics

## Hackathon MVP

The first version will focus on one complete customer experience:

> Find an essential provider → view available item/service → select it → simulate a MoMo payment → receive an order reference.

The MVP will include seeded sample providers and products. It will not process real payments unless official MoMo integration access is granted.

## Technology stack

### Front end

- React
- JavaScript or TypeScript
- HTML and CSS
- Responsive mobile-first user interface

### Back end

- Node.js and Express, or Python and FastAPI
- REST API
- JWT-based authentication
- Role-based permissions for users, merchants and administrators

### Database

- PostgreSQL for users, merchants, categories, products, orders and payment records
- SQLite for quick local development and testing
- MongoDB optionally for flexible activity logs, feedback and notification records

### Tools and integrations

- GitHub for version control
- Mock MoMo payment service for the prototype
- Optional maps or geolocation API
- Optional email or SMS notification service

## Proposed architecture

```text
React Front End
       |
       v
Node.js/Express or Python/FastAPI REST API
       |
       v
PostgreSQL Database
       |
       +------------------------+
       |                        |
       v                        v
Mock MoMo Payment Service   Optional Maps/Location API
```

## Data model

| Entity | Purpose |
|---|---|
| User | Stores customer, merchant and administrator accounts |
| Merchant | Stores provider profile, location and operating hours |
| Category | Groups services such as groceries, pharmacy and utilities |
| Product | Stores available products and services |
| Order | Stores a user’s selected product or service |
| Payment | Stores mock payment status and payment reference |
| Favourite | Stores providers saved by a user |
| Review | Stores user ratings and feedback |

## Example provider

```json
{
  "name": "Limpopo Fresh Market",
  "category": "Groceries",
  "location": "Polokwane",
  "distance": "1.8 km",
  "openingHours": "08:00 - 18:00",
  "items": [
    {
      "name": "10kg Maize Meal",
      "price": 129.99,
      "available": true
    },
    {
      "name": "2L Cooking Oil",
      "price": 54.99,
      "available": true
    }
  ]
}
```

## Planned API endpoints

```text
POST   /api/auth/register
POST   /api/auth/login

GET    /api/categories
GET    /api/merchants
GET    /api/merchants/:id
POST   /api/merchants

GET    /api/products
GET    /api/products/:id

POST   /api/orders
GET    /api/orders/:id
GET    /api/users/:id/orders

POST   /api/payments/mock-momo
GET    /api/payments/:reference

POST   /api/favourites
GET    /api/users/:id/favourites

POST   /api/reviews
```

## Success criteria

The prototype is successful when a user can:

- Browse an essentials category
- Find and view a nearby provider
- Select an available item or service
- Complete a simulated payment process
- Receive a unique order or payment reference

## Future improvements

- Official MTN MoMo payment API integration
- Live merchant stock updates
- Real-time maps and directions
- Delivery partner integration
- WhatsApp notifications
- Multi-language support
- Merchant verification
- Personalised nearby recommendations
- Price comparison across multiple merchants
- Community reporting of incorrect prices or closed providers

## Team

Built for the MoMo Mini App Hackathon 2026.

## Disclaimer

This is a hackathon concept and prototype. MoMo payments are simulated unless official MTN MoMo sandbox credentials and integration documentation are provided. The prototype does not process real financial transactions.
