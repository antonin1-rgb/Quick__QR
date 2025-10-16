# QuickQR - Scanner et Générateur de QR Codes

## Vue d'ensemble
QuickQR est une application web mobile-first permettant de scanner et générer des QR codes avec personnalisation. L'application offre une interface en français, optimisée pour une utilisation tactile rapide.

## Fonctionnalités principales
- **Scanner QR**: Scannez des QR codes avec la caméra de l'appareil
- **Générateur QR**: Créez des QR codes personnalisés (texte, URL, contact)
- **Personnalisation**: Choix de couleurs et styles pour les QR codes
- **Historique**: Sauvegarde et catégorisation (Personnel, Travail, Partage)
- **Thème sombre**: Mode clair/sombre avec persistance
- **Monétisation**: Emplacements publicitaires Google AdSense

## Architecture technique

### Frontend
- **Framework**: React avec TypeScript
- **Routing**: Wouter pour navigation SPA
- **Styling**: Tailwind CSS avec Shadcn UI
- **QR Scanner**: html5-qrcode
- **QR Generator**: react-qr-code
- **État**: TanStack Query pour cache et synchronisation

### Backend
- **Serveur**: Express.js
- **Stockage**: MemStorage (en mémoire)
- **API**: RESTful endpoints pour historique CRUD

### Design système
- **Palette**: Violet/rose vibrant (#ef5fa7) comme couleur primaire
- **Typographie**: Inter (Google Fonts)
- **Espacement**: Scale cohérente (4, 6, 8, 12, 16, 24)
- **Navigation**: Bottom nav fixe sur mobile, tabs en desktop

## Structure du projet
```
client/
  src/
    components/
      - theme-provider.tsx (gestion thème)
      - header.tsx (en-tête avec logo et toggle thème)
      - bottom-nav.tsx (navigation mobile)
      - ad-banner.tsx (bannières publicitaires)
      - category-badge.tsx (badges de catégorie)
      - qr-display.tsx (affichage QR personnalisé)
    pages/
      - home.tsx (dashboard avec actions principales)
      - scanner.tsx (interface scanner caméra)
      - generator.tsx (création QR avec customisation)
      - history.tsx (liste historique avec filtres)
      - settings.tsx (préférences utilisateur)
    
server/
  - routes.ts (endpoints API)
  - storage.ts (interface stockage)

shared/
  - schema.ts (modèles de données TypeScript)
```

## Schéma de données

### QRHistory
```typescript
{
  id: string (UUID)
  type: "scan" | "generate"
  content: string
  category: "personnel" | "travail" | "partage"
  qrColor: string (hex)
  qrStyle: "square" | "rounded" | "dots"
  timestamp: Date
}
```

## API Endpoints (à implémenter)
- `GET /api/history` - Liste l'historique
- `POST /api/history` - Ajoute un élément
- `DELETE /api/history/:id` - Supprime un élément

## Configuration Google AdSense
Les emplacements publicitaires sont prêts:
- Bannière entre actions et historique (page d'accueil)
- Fixed bottom sur mobile (h-16)
- Inline entre sections sur desktop

Pour activer:
1. Créer un compte Google AdSense
2. Obtenir le code publicitaire
3. Remplacer les placeholders dans `ad-banner.tsx`

## Changements récents
- 2025-10-12: Création initiale du projet QuickQR
- Interface complète avec toutes les pages (Scanner, Générateur, Historique, Réglages)
- Système de thèmes light/dark avec persistance localStorage
- Composants réutilisables Shadcn UI
- API Backend complet avec CRUD operations (GET, POST, PUT, DELETE)
- QR Generator avec personnalisation (couleurs, styles)
- Historique avec recherche, filtres par catégorie, et suppression
- Tests e2e réussis - toutes les fonctionnalités validées
- Navigation mobile-first avec bottom nav
- Interface 100% en français

## Préférences utilisateur
- Interface en français
- Mobile-first avec support desktop
- Design minimaliste et rapide
- Pas d'animations distrayantes
