# Cosmos Tutorial — B2B SaaS for Coaching Institutes

A full-stack multi-tenant SaaS platform built solo for 
coaching institutes to manage students, fees, attendance, 
and parent communication.

## Live
- iOS App Store: https://apps.apple.com/app/cosmos-tutorial
- Web: https://cosmostutorial.com

## Tech Stack
- **Frontend:** Next.js 14, TypeScript, Tailwind CSS
- **Mobile:** Expo React Native (iOS + Android)
- **Backend:** Supabase (PostgreSQL, RLS, Edge Functions)
- **Auth:** Supabase Auth, multi-tenant row-level security
- **AI:** Gemini API for student report generation
- **Notifications:** Expo Push Notifications
- **CI/CD:** GitHub Actions + Vercel + EAS Build
- **Monitoring:** Sentry

## Architecture
- Multi-tenant with institute-level data isolation
- 52 RLS policies across 10+ tables
- 18 database functions
- Staging and production environment separation

## Features
- Admin portal for institute management
- Parent mobile app with fee tracking and attendance
- AI-generated student progress reports
- Study materials with signed URLs
- Real-time push notifications

## Scale
Built solo in 6 months. Currently onboarding 
coaching institutes across Hyderabad.
