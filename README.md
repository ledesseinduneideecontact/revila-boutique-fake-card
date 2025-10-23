# Revila - Application de Cadeaux Innovants

Cette application Next.js permet de créer des cadeaux personnalisés avec des vidéos et des photos.

## Fonctionnalités

- Interface de commande intuitive
- Upload de photos et vidéos
- Personnalisation des cadeaux
- Intégration Stripe pour les paiements
- Gestion des commandes

## Installation

```bash
npm install
npm run dev
```

## Configuration

Créez un fichier `.env.local` avec les variables d'environnement nécessaires :

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
STRIPE_SECRET_KEY=your_stripe_secret_key
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
```

## Structure du projet

- `app/` - Pages et API routes Next.js
- `components/` - Composants React réutilisables
- `lib/` - Utilitaires et configurations
- `types/` - Définitions TypeScript
- `sql/` - Scripts SQL pour la base de données
- `docs/` - Documentation

## Déploiement

L'application peut être déployée sur Vercel, Netlify ou Railway.