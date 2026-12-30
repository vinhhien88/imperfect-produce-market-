# 🥦 Imperfect Produce Market

> A web and mobile marketplace that sells misshapen but perfectly edible produce straight from farmers, with ordering, payment and delivery in one system.

![Demo](images/demo.gif)

## Overview

Misshapen or scuffed produce still tastes fine but is hard to sell. This market links farmers directly to buyers and handles delivery too. Buyers order single items, combos and mystery boxes; farmers manage their stock; staff run the warehouse; and shippers deliver with live GPS tracking.

This was a team project (Feb–Aug 2026). It later grew into my graduation thesis, **[CapNong](https://github.com/vinhhien88/capnong-produce-rescue)**.

## Links

- Source code (Backend): https://github.com/nongsanxauma-vn/FoodMarket_BE
- Source code (Frontend): https://github.com/nongsanxauma-vn/FoodMarket-FE
- The next version: https://github.com/vinhhien88/capnong-produce-rescue

## 📸 Demo

[▶️ Short demo (36 seconds)](demo/demo.mp4) · [Full web demo on YouTube](https://youtu.be/7f_GAWL3h9k) · [Mobile app on YouTube](https://youtube.com/shorts/7RLE5IRt17w)

| Home page | Mystery boxes |
| --- | --- |
| ![Home page](images/home.webp) | ![Mystery boxes](images/mystery-boxes.webp) |
| **Search and filters** | **Live order tracking** |
| ![Search and filters](images/search.webp) | ![Live order tracking](images/order-tracking.webp) |
| **Mobile app** |  |
| ![Mobile app](images/mobile-app.webp) |  |

Screens were recorded locally with sample data.

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5, Spring Security, JWT, OAuth2 Login, Spring Data JPA, WebSocket/STOMP, MapStruct, Springdoc OpenAPI |
| Frontend | React 19, TypeScript, Vite, React Router, Recharts, Leaflet, Tiptap, STOMP.js |
| Mobile | React Native, Expo, NativeWind, Expo Location, Google Sign-In |
| Database | MySQL |
| AI and integrations | Google GenAI (Gemini), PayOS, Goong Maps, Cloudinary |
| Reporting | Apache POI (Excel), OpenPDF (PDF) |
| DevOps | Docker, Docker Compose, NGINX |

## Highlights

- **Four roles, one system:** separate areas for buyers, farmers, staff/admin and shippers.
- **Checkout:** batch orders, shipping-fee preview by distance, cash on delivery or PayOS, and recovery of unfinished payments.
- **Delivery:** shippers pick up ready orders and share their GPS position, so buyers can follow the order on a map.
- **Warehouse and quality check:** goods can pass through a warehouse, where problems are sent back to the buyer to decide.
- **Real-time chat and notifications** over WebSocket.
- **AI assistant** built on Gemini for product questions and suggestions.

## Architecture

```mermaid
flowchart TD
    Web[React web app] -->|REST + STOMP| API[Spring Boot API]
    App[React Native app] -->|REST + STOMP| API
    API --> DB[(MySQL)]
    API --> PayOS[PayOS]
    API --> Maps[Goong Maps]
    API --> AI[Gemini]
    API --> Media[Cloudinary]
```

The backend follows a layered **Controller → Service → Repository → Entity** structure. The web and mobile apps share the same API.

### How an order is picked up

```mermaid
sequenceDiagram
    actor Buyer
    participant API as Spring Boot API
    participant PayOS
    actor Shipper
    Buyer->>API: Place order
    alt Online payment
        API->>PayOS: Create payment link
        PayOS-->>API: Payment confirmed
    else Cash on delivery
        API-->>Buyer: Order created
    end
    Note over API: Order is packed and marked READY
    Shipper->>API: Accept the order
    API-->>Shipper: Rejected if another shipper already took it
    Shipper->>API: Send GPS position
    API-->>Buyer: Live position on the map
```

## My Role

**Full-stack Developer — Delivery, Payments, Chat and Mobile App**

- **Delivery:** the shipper module with maps and GPS, shipping fees, and order tracking.
- **Payments:** PayOS checkout, continuing an unfinished payment, and deducting only the items that were ordered.
- **Real-time chat** between buyers, farmers and shippers.
- **Google sign-in** on the web and in the app.
- **AI chatbot** with Gemini.
- **Mobile app:** the buyer and shipper screens and their services.

**The hardest part** was maps, shipping fees and PayOS. I came back to fix these more than anything else, from shipper positioning to deducting stock after payment.

## Project Scale

Counted in the backend source:

- **37** controller classes
- **50** JPA entity classes
- **229** API mappings
