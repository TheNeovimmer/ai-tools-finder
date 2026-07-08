<div align="center">
  <h1>AI Tool Finder</h1>
  <p><strong>Discover, compare, and review the best AI tools</strong></p>
  <p>
    <a href="https://github.com/TheNeovimmer/ai-tools-finder">GitHub</a>
    ·
    <a href="#features">Features</a>
    ·
    <a href="#tech-stack">Tech Stack</a>
    ·
    <a href="#getting-started">Getting Started</a>
  </p>
</div>

## Overview

AI Tool Finder is a full-featured directory platform for discovering, comparing, and reviewing AI tools. Built as a monorepo with Next.js, it supports multi-theme rendering, an affiliate system, automated tool scraping, Stripe subscriptions, and a comprehensive admin panel.

## Features

- **AI Tools Directory** — Browse, search, and filter AI tools by category
- **Multi-Theme Support** — Two fully dynamic themes with admin-configurable branding
- **User Authentication** — Clerk-powered auth with email verification and SSO
- **Admin Panel** — Manage tools, categories, users, reviews, submissions, blog, news, FAQ, ads, sponsorships, affiliates, and site settings
- **Affiliate System** — Referral tracking with 20% commission on payments
- **Auto-Scraper Engine** — Automated tool discovery with Vercel Cron integration
- **Stripe Subscriptions** — Monthly/yearly billing with Basic, Premium, and Enterprise tiers
- **Reviews & Ratings** — User-submitted reviews with rich text editing (Tiptap)
- **Blog & News** — SEO-optimized content with categories and tags
- **Discussions & Guides** — Community discussion boards and curated guides
- **AdSense Integration** — Built-in ad placement management
- **SEO Optimized** — Dynamic sitemaps, slug-based routing, meta tags
- **Responsive** — Mobile-optimized with native scrolling on iOS/Android

## Tech Stack

| Category | Technology |
|----------|-----------|
| **Framework** | Next.js 15, React 18, TypeScript |
| **Styling** | Tailwind CSS, Radix UI, Framer Motion |
| **Auth** | Clerk |
| **Database** | MongoDB with Mongoose |
| **Payments** | Stripe |
| **Media** | Cloudinary |
| **CMS** | Tiptap (rich text) |
| **AI** | OpenAI API |
| **SEO** | react-helmet-async |
| **Charts** | Recharts |
| **Forms** | React Hook Form + Zod |

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB instance
- Clerk account
- Stripe account
- Cloudinary account

### Installation

```bash
git clone https://github.com/TheNeovimmer/ai-tools-finder.git
cd ai-tools-finder
npm install
```

### Environment Variables

Copy `.env.example` to `.env.local` and fill in the required values:

```bash
cp .env.example .env.local
```

Key variables:

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |
| `CLERK_SECRET_KEY` | Clerk secret key |
| `MONGODB_URI` | MongoDB connection string |
| `STRIPE_SECRET_KEY` | Stripe secret key |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Build

```bash
npm run build
npm start
```

## License

MIT
