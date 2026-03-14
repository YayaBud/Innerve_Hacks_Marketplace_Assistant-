# KalaAI - AI-Powered Marketplace Assistant for Local Artisans

> Empowering Indian artisans to market their craft, tell their stories, and reach global digital audiences using Google Cloud Generative AI.

## Table of Contents

1. [Overview](#overview)
2. [Problem Statement](#problem-statement)
3. [Challenge](#challenge)
4. [Objective](#objective)
5. [Our Solution](#our-solution)
6. [Key Features](#key-features)
7. [How the Platform Works](#how-the-platform-works)
8. [System Architecture](#system-architecture)
9. [Technology Stack](#technology-stack)
10. [Detailed AI Capabilities](#detailed-ai-capabilities)
11. [User Personas](#user-personas)
12. [Core User Journeys](#core-user-journeys)
13. [Data Model (Conceptual)](#data-model-conceptual)
14. [APIs and Service Modules (Planned)](#apis-and-service-modules-planned)
15. [Security, Privacy, and Responsible AI](#security-privacy-and-responsible-ai)
16. [Scalability and Reliability](#scalability-and-reliability)
17. [Business and Social Impact](#business-and-social-impact)
18. [Demo Flow for Judges/Stakeholders](#demo-flow-for-judgesstakeholders)
19. [Project Structure (Proposed)](#project-structure-proposed)
20. [Getting Started](#getting-started)
21. [Environment Variables](#environment-variables)
22. [Deployment Plan](#deployment-plan)
23. [Roadmap](#roadmap)
24. [Contributing](#contributing)
25. [License](#license)
26. [Acknowledgements](#acknowledgements)

---

## Overview

KalaAI is a voice-first, AI-assisted marketplace enablement platform designed for Indian artisans and craftspeople. It helps artisans with limited digital literacy create high-quality product listings, generate culturally rich storytelling content, improve product images, and access better pricing insights.

The platform bridges the gap between traditional craftsmanship and modern buyer behavior by converting artisan intent (voice + photos) into marketplace-ready digital assets in minutes.

---

## Problem Statement

### 2. AI-Powered Marketplace Assistant for Local Artisans

Create an AI-driven platform or tool that helps local artisans market their craft, tell their stories, and expand their reach to new digital audiences.

---

## Challenge

Indian artisans and craftsmen, rich in traditional skills and cultural heritage, often face significant challenges in the modern digital marketplace. A lack of digital marketing skills, limited resources, and the difficulty of bridging traditional craftsmanship with contemporary consumer trends severely restrict their market reach and profitability. This creates a disconnect between valuable, traditional art forms and a wider, digitally native audience, threatening the sustainability of these crafts.

---

## Objective

Develop a creative solution leveraging Google Cloud Generative AI to empower local artisans. The solution should:

- Enhance digital presence for artisans
- Improve marketing and sales strategies
- Help artisans tell the story of their craft effectively
- Harmonize traditional craftsmanship with modern consumer preferences
- Expand market access and support long-term sustainability of unique art forms

---

## Our Solution

KalaAI provides an end-to-end digital commerce assistant tailored to artisan workflows:

- Voice-first onboarding in Hindi and regional languages
- AI-generated product listings and craft stories
- Product photo enhancement for better online conversion
- Smart pricing recommendations using market signals
- One-click social media and messaging content generation
- Digital storefront readiness for marketplace and direct channels
- Payment and logistics integration for practical selling operations

This enables artisans to focus on craft quality while KalaAI handles the digital complexity.

---

## Key Features

### 1) Voice-First Artisan Experience

- Supports local language input via Speech-to-Text
- Minimal text typing required
- Simplified UI flow for low digital literacy users

### 2) AI Story and Listing Generation

- Converts spoken craft descriptions into polished listing copy
- Generates product narratives with cultural context
- Creates marketplace descriptions, tags, and FAQs

### 3) Product Image Enhancement

- Enhances lighting and framing from basic phone photos
- Removes noisy backgrounds where needed
- Produces marketplace-ready media assets

### 4) Smart Pricing Assistant

- Suggests price bands based on craft complexity and market comparisons
- Helps avoid chronic underpricing
- Supports premium positioning for niche buyers

### 5) Social and Messaging Content

- Auto-generates Instagram captions and hashtags
- Creates WhatsApp catalog-ready product messages
- Produces multilingual promotional copy

### 6) Buyer Discovery Enablement

- Improves discoverability through semantic metadata
- Supports multilingual search alignment
- Improves relevance across categories and craft styles

### 7) Commerce Workflow Integrations

- Direct payments (UPI/Razorpay flow)
- Shipment support (logistics partner APIs)
- Future-ready for order tracking and support automation

---

## How the Platform Works

1. Artisan records product details in their preferred language.
2. Speech service transcribes and normalizes inputs.
3. AI generation service creates:
   - Product title and description
   - Brand/craft story
   - Social content
4. Image service enhances uploaded product photos.
5. Pricing service returns suggested pricing range.
6. Final listing package is published to storefront channels.
7. Buyer interactions and performance metrics feed back into model prompts and recommendations.

---

## System Architecture

```text
Artisan (Voice + Photo Input)
        |
        v
  Mobile/Web Frontend (React Native / Next.js)
        |
        v
      API Gateway / Backend (FastAPI + Node.js workers)
        |
   +----+--------------------------+
   |                               |
   v                               v
Gemini 1.5 Pro               Imagen 3
(Content + storytelling)     (Image enhancement)
   |                               |
   +---------------+---------------+
                   |
                   v
                Vertex AI
      (Pricing inference + model orchestration)
                   |
                   v
       Firestore + Cloud Storage + Redis
                   |
                   v
       Buyer Marketplace + Social Channels
```

---

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React Native (mobile), Next.js (web), Tailwind CSS, i18n |
| Backend | FastAPI (Python), Node.js workers, Cloud Run, Pub/Sub |
| GenAI | Gemini 1.5 Pro, Imagen 3, Vertex AI, Speech-to-Text |
| Data | Firestore, Cloud Storage, Redis (Memorystore), Vector Search |
| Commerce | UPI, Razorpay, Shiprocket, WhatsApp Business APIs |
| DevOps | Docker, GitHub Actions, Terraform, Cloud Monitoring, WAF |

---

## Detailed AI Capabilities

### Story Generation Engine

Inputs:

- Voice transcript
- Craft category
- Region and cultural origin
- Material and process notes

Outputs:

- Marketplace product copy
- Artisan profile summary
- Social media variants
- Buyer Q and A snippets

### Image Intelligence Pipeline

Inputs:

- Raw smartphone product photo

Outputs:

- Cleaned hero image
- Standardized product thumbnails
- Optional lifestyle rendering for social use

### Pricing Recommendation Engine

Signals considered:

- Material cost range
- Craft complexity and labor effort
- Comparable market listings
- Region-specific buyer demand trends

Outputs:

- Suggested base price
- Recommended retail range
- Premium channel recommendation

### Multilingual Discovery Layer

- Embedding-based search metadata generation
- Better matching for multilingual buyer queries
- Higher long-tail discoverability for niche crafts

---

## User Personas

1. Artisan (Primary)
- Low digital literacy
- Strong craft skills
- Needs simple workflow and better market reach

2. Buyer (Primary)
- Wants authentic handcrafted products
- Needs trust, story, and product clarity

3. Cluster Coordinator/NGO Partner (Secondary)
- Supports artisan onboarding
- Tracks impact and adoption

4. Marketplace Admin (Secondary)
- Monitors quality, fraud checks, and compliance

---

## Core User Journeys

### Journey A: First-Time Artisan Onboarding

1. Select language
2. Voice introduction and craft details
3. Create artisan profile with AI assistance
4. Publish first listing

### Journey B: Product Listing Creation

1. Upload photo
2. Speak product details
3. Get AI-generated listing + story + pricing
4. Approve and publish

### Journey C: Social Promotion

1. Select product
2. Generate social content pack
3. Share to WhatsApp/Instagram

### Journey D: Order Fulfillment (Planned)

1. Receive order notification
2. Confirm item and pickup
3. Track shipping and settlement

---

## Data Model (Conceptual)

- Artisan
  - id, name, cluster, language, location, skills, verification status
- Product
  - id, artisan_id, title, description, craft_type, material, price, media
- StoryAsset
  - product_id, long_story, short_story, social_captions, hashtags
- PricingInsight
  - product_id, suggested_min, suggested_max, confidence, rationale
- MediaAsset
  - product_id, raw_uri, enhanced_uri, thumbnail_uri
- Order (future)
  - id, buyer_id, product_id, status, payment_status, shipment_status

---

## APIs and Service Modules (Planned)

### Example Backend Endpoints

- `POST /api/v1/artisans/onboard`
- `POST /api/v1/products/create`
- `POST /api/v1/ai/generate-listing`
- `POST /api/v1/ai/enhance-image`
- `POST /api/v1/ai/recommend-price`
- `POST /api/v1/content/social-pack`
- `GET /api/v1/products/{id}`

### Service Modules

- `speech_service` for voice transcription and normalization
- `gemini_service` for text generation and storytelling
- `imagen_service` for image enhancement
- `pricing_service` for price band recommendation
- `commerce_service` for payments and shipping integration

---

## Security, Privacy, and Responsible AI

- Role-based access controls for admin and partner roles
- Encryption at rest and in transit
- Secrets managed through cloud secret manager
- PII minimization in logs and analytics
- Prompt safety guardrails for generated content
- Human review fallback for sensitive outputs
- Transparent user consent for voice and image usage

---

## Scalability and Reliability

- Stateless backend services on managed containers
- Async task execution via Pub/Sub
- Caching and session acceleration using Redis
- Horizontal scaling for inference-heavy workloads
- Observability through centralized logs and metrics
- Feature-flagged rollouts for safe experimentation

---

## Business and Social Impact

### Direct Outcomes

- Better average realization price for artisans
- Reduced dependence on middlemen
- Improved listing quality and conversion rates
- Faster time from product creation to online publishing

### Social Outcomes

- Preservation of local craft narratives
- Increased youth interest in traditional crafts
- Expanded domestic and global demand visibility

### Suggested Metrics

- Active artisans onboarded
- Listings published per artisan per month
- Conversion rate uplift after AI enhancement
- Average income growth per artisan cohort
- Number of craft forms digitally documented

---

## Demo Flow for Judges/Stakeholders

1. Artisan selects language and records voice input.
2. Product photo uploaded from mobile camera.
3. Platform generates listing, story, and pricing in under 60 seconds.
4. Enhanced product image preview shown side by side.
5. Social content pack generated in one click.
6. Listing published to marketplace preview.
7. Impact dashboard highlights expected income and reach improvement.

---

## Project Structure (Proposed)

```text
Innerve_Hacks_Marketplace_Assistant-/
|-- backend/
|   |-- main.py
|   |-- routers/
|   |-- services/
|   |-- models/
|   |-- requirements.txt
|
|-- frontend/
|   |-- app/
|   |-- components/
|   |-- mobile/
|   |-- package.json
|
|-- infra/
|   |-- terraform/
|   |-- cloud-run/
|
|-- .github/
|   |-- workflows/
|
|-- docs/
|   |-- architecture.md
|   |-- prompts.md
|
|-- README.md
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- Python 3.11+
- Docker Desktop
- Google Cloud project with Vertex AI APIs enabled

### Local Setup (Planned)

```bash
# 1) Clone
git clone https://github.com/<your-username>/Innerve_Hacks_Marketplace_Assistant-.git
cd Innerve_Hacks_Marketplace_Assistant-

# 2) Backend
cd backend
python -m venv .venv
# Windows
.venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload

# 3) Frontend (new terminal)
cd ../frontend
npm install
npm run dev
```

---

## Environment Variables

```env
# Core
GCP_PROJECT_ID=
VERTEX_AI_REGION=asia-south1
GEMINI_MODEL=gemini-1.5-pro
IMAGEN_MODEL=imagen-3

# Auth and Security
GOOGLE_APPLICATION_CREDENTIALS=
JWT_SECRET=

# Storage and Data
FIRESTORE_COLLECTION=artisans
CLOUD_STORAGE_BUCKET=
REDIS_URL=

# Commerce
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
SHIPROCKET_EMAIL=
SHIPROCKET_PASSWORD=
WHATSAPP_API_TOKEN=
```

---

## Deployment Plan

- Containerize backend and frontend services with Docker
- Provision infrastructure with Terraform
- Deploy runtime services to Cloud Run
- Configure CI/CD using GitHub Actions
- Use managed observability and alerts for production health

---

## Roadmap

### Phase 1 (MVP)

- Voice onboarding
- Product listing generation
- Photo enhancement
- Basic storefront publishing

### Phase 2

- WhatsApp assistant for non-smartphone users
- Better multilingual support for low-resource dialects
- Buyer recommendation and retargeting workflows

### Phase 3

- Cluster-level analytics dashboards
- B2B bulk ordering workflow
- International shipping and compliance workflows
- Craft authenticity and GI-tag verification support

---

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a pull request with clear context and screenshots/logs where applicable

---

## License

MIT License (recommended). Add a `LICENSE` file in the repository root.

---

## Acknowledgements

- Indian artisan communities preserving living heritage through craft
- Google Cloud Generative AI ecosystem for enabling intelligent product workflows
- Hackathon mentors, organizers, and peers supporting socially impactful innovation
