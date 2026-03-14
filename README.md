# KalaAI: Marketplace for Artists

Presented by Internal Pointer Variable

KalaAI is an AI-powered marketplace assistant built to help local artisans create listings, tell authentic craft stories, price products fairly, and reach digital buyers in multiple languages.

## Problem Statement

### Challenges Faced by Local Artisans

1. Digital marketing skills gap
Many local artisans lack digital marketing knowledge, which limits online visibility and buyer reach.

2. Resource constraints
Artisans often run on tight budgets and cannot invest in tools, training, and marketplace enablement.

3. Consumer disconnection
A growing disconnect exists between traditional artisans and modern digital consumers.

### Additional Ground Challenges

1. No digital presence
No website, social media strategy, or online storefront.

2. Language barriers
Most online platforms work primarily in English, reducing discoverability.

3. Poor product photos
Low-quality images reduce trust and conversion.

4. Underpricing crafts
Lack of market data causes underpricing of skilled work.

5. Craft stories remain untold
Cultural and process context is not communicated to buyers.

6. Limited market access
Dependence on local haats and intermediaries restricts reach.

7. Low digital literacy
Many artisans are intimidated by apps, tools, and workflows.

8. Payment friction
Limited access to digital payments and integrated shipping.

9. Middlemen dependency
Margins are squeezed by brokers and aggregators.

## Proposed Solution

KalaAI combines voice-first onboarding, generative AI, image enhancement, pricing intelligence, and multilingual discovery.

### 1. Story Generation
Artisans speak in their own language.
Gemini transcribes, understands context, and generates:
- A 3-paragraph product description for marketplace listings
- A short artisan bio with cultural context
- 3 Instagram captions with relevant hashtags
- A WhatsApp-ready catalogue message

### 2. Photo Enhancement (Imagen 3)
Smartphone photos are processed to:
- Remove cluttered or distracting backgrounds
- Normalize lighting and color balance
- Generate lifestyle context visuals for social channels

### 3. Smart Pricing (Vertex AI)
A fine-tuned pricing model recommends:
- Base price from material costs and craft complexity
- Competitive price range from similar listings
- Premium tier suggestions for higher-value buyer segments

### 4. Multilingual Discovery (Vector Search)
Buyers can search in any language and still match the right artisan products through semantic vector embeddings (without exact keyword matching).

### 5. Commerce and Reach
- Auto social content generation for Instagram and WhatsApp
- Direct payments through Razorpay + UPI
- Integrated shipping support (Shiprocket)

## Solution Flow

```text
Voice Input + Product Photos
        |
        v
Front-end Artisan App (React Native / Next.js)
        |
        v
AI Core (Gemini 1.5 + Imagen 3 + Vertex AI + Speech-to-Text)
        |
        v
Backend Services (FastAPI + Node.js + Cloud Run + Pub/Sub)
        |
        v
Data Layer (Firestore/PostgreSQL + Cloud Storage + Vector Search + Redis)
        |
        v
Commerce Layer (Razorpay/UPI + Shiprocket + WhatsApp/Meta APIs)
```

## Technology Stack

| Layer | Stack |
|---|---|
| Frontend | React Native, Next.js, Tailwind CSS, i18n (Hindi/regional) |
| AI Core | Gemini 1.5 Pro, Vertex AI, Imagen 3, Speech-to-Text |
| Backend | FastAPI (Python), Node.js, Cloud Run, Pub/Sub |
| Data and Storage | Firestore or PostgreSQL, Cloud Storage, Vertex AI Vector Search, Redis |
| Commerce Integrations | Razorpay/UPI, Shiprocket, WhatsApp Business, Meta APIs |
| DevOps and Security | GitHub Actions, Docker, Terraform, Cloud Armor (WAF), Cloud Monitoring and Logs |

## Combined Impact

- 7M+ artisans can access structured digital selling workflows.
- Heritage-rich crafts gain discoverability and long-term preservation.
- Artisans can move from near-zero digital revenue toward direct buyer channels.

## Why KalaAI

- Built for low digital literacy and regional language needs
- Converts voice and photos into complete marketplace-ready assets
- Uses AI to improve confidence, quality, pricing, and reach
- Reduces dependency on middlemen and improves artisan margins

## Team

Internal Pointer Variable

## Thank You

KalaAI envisions a future where every artisan can participate in the digital economy without losing cultural identity.
