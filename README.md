# CozyWear — Ecommerce Platform

Oversized daily wear clothing brand. Built with React, Strapi CMS, Node.js, Firebase, Stripe, and deployed via Azure DevOps.

## Project Structure

```
├── frontend/       React + Vite + Tailwind + Framer Motion
├── backend/        Node.js + Express + Stripe + Firebase Admin
├── strapi-cms/     Strapi CMS (Products, Categories, Banners)
└── .azure/         Azure DevOps CI/CD pipelines
```

## Quick Start

### 1. Strapi CMS
```bash
cd strapi-cms
npm run develop
# Admin: http://localhost:1337/admin
```
Create content types: Product, Category, Banner (schemas in src/api/)
Generate an API token in Settings → API Tokens

### 2. Backend
```bash
cd backend
cp .env.example .env   # fill in your values
npm run dev
# Runs on http://localhost:5000
```

### 3. Frontend
```bash
cd frontend
cp .env.example .env   # fill in your values
npm run dev
# Runs on http://localhost:5173
```

## Environment Variables

See `.env.example` in each service folder.

### Firebase Setup
1. Create a Firebase project at console.firebase.google.com
2. Enable Authentication (Email/Password + Google)
3. Enable Firestore Database
4. Copy config to `frontend/.env`
5. Generate a service account key for `backend/.env`

### Stripe Setup
1. Create account at stripe.com
2. Copy secret key to `backend/.env`
3. Set up webhook endpoint → `/api/webhook` → event: `checkout.session.completed`

### Strapi Setup
1. Run Strapi, create content types via admin UI or use provided schemas
2. Set permissions: Public → find, findOne for products/categories
3. Generate API token → copy to `frontend/.env`

## CI/CD (Azure DevOps)

- `frontend-pipeline.yml` → builds React app → deploys to Azure Static Web Apps
- `backend-pipeline.yml` → packages Node.js → deploys to Azure App Service

Set pipeline variables in Azure DevOps Library (variable groups).

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | React, Vite, Tailwind CSS, Framer Motion |
| State | Zustand, React Query |
| Auth | Firebase Authentication |
| Database | Firebase Firestore |
| CMS | Strapi |
| Payments | Stripe |
| Backend | Node.js, Express |
| CI/CD | Azure DevOps |
| Hosting | Azure Static Web Apps + App Service |
# cozywear-fulstack-project
