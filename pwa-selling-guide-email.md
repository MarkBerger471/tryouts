Subject: How to Sell a PWA App Through Your Website

Hi,

Here's a summary of how to make a PWA app available for sale to website users.

---

## Approach: Gated Access (Most Common)

The PWA itself is free to install (PWAs always are), but you gate functionality behind authentication + payment:

1. User visits your site and pays (one-time or subscription)
2. They get an account/license
3. They install the PWA (free install)
4. The PWA requires login to function
5. Unpaid users see a paywall or limited feature set

## Payment Providers

- Stripe
- Paddle
- LemonSqueezy (handles tax/VAT for you)
- Gumroad

## Key Technical Pieces

- **Payment integration** — Stripe Checkout or similar for handling purchases
- **Auth system** — JWT tokens, session cookies, or a service like Firebase Auth / Supabase Auth
- **Service worker logic** — Cache the app shell for offline use, but validate the license/session when online
- **Manifest file** — Standard manifest.json so users can "install" to home screen

## Pricing Models

- **Subscription** — Stripe recurring billing, check subscription status on each session
- **One-time** — Issue a license key or permanent account flag after payment
- **Freemium** — Free tier with limited features, paid tier unlocks everything

## Alternative: List on App Stores

You can wrap your PWA in a native shell using:
- **PWABuilder** (Microsoft) — packages PWAs for Microsoft Store, Google Play, and iOS
- **TWA (Trusted Web Activity)** — list on Google Play Store with Play Billing

Stores take a 15–30% cut.

## Recommended Stack to Get Started

1. **LemonSqueezy** or **Stripe** for payments
2. **Supabase** for auth + database (free tier is generous)
3. Standard PWA with manifest.json + service worker
4. A simple license check on app load to verify the user's session/subscription status via your API

---

Best regards
