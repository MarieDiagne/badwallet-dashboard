# BadWallet – Dashboard web

Interface web du portefeuille électronique BadWallet, avec deux espaces : un pour l'agent de guichet, un pour le client.

**Stack :** Angular 22 · TypeScript · RxJS · Signals · Angular SSR

> Projet académique (Licence 3, 2026), réalisé par Marie Diagne.

## L'écosystème BadWallet

| Repo | Rôle | Technologie |
|---|---|---|
| [badwallet-backend](https://github.com/MarieDiagne/badwallet-backend) | API et logique métier | Spring Boot |
| **badwallet-dashboard** (ce repo) | Interface web agent et client | Angular |
| [badwallet-mobile](https://github.com/MarieDiagne/badwallet-mobile) | Application mobile client | Flutter |

## Fonctionnalités

| Espace agent | Espace client |
|---|---|
| Liste paginée des portefeuilles | Tableau de bord avec solde |
| Création d'un portefeuille | Transfert d'argent |
| Recherche d'un client par téléphone | Consultation et paiement de factures |
| Dépôt et retrait | Historique des transactions |

## Points techniques

- Composants chargés à la demande (`loadComponent`)
- Guards de navigation selon le rôle
- Intercepteur HTTP qui centralise l'affichage des erreurs
- Pipe personnalisé pour les montants en francs CFA (XOF)

```
src/app/
├── core/       # services, modèles, guards, intercepteur
├── shared/     # header, loader, toast, pipe XOF
└── features/
    ├── login/
    ├── agent/
    └── client/
```

## Lancer le projet

**Prérequis :** Node.js 22.22+ (ou 24.15+), et le [backend](https://github.com/MarieDiagne/badwallet-backend) démarré avec ses données de test

```bash
npm install
npm start
```

L'application s'ouvre sur http://localhost:4200.

**Se connecter :**
- **Agent :** saisir n'importe quel numéro et choisir le rôle Agent.
- **Client :** saisir un numéro existant, par exemple `+221770000001`, et choisir le rôle Client.

## Pistes d'amélioration

- Authentification réelle : la connexion actuelle est une simulation, sans mot de passe
- Tests des composants et des services
