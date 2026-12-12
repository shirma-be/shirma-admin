# AppStraps Admin

Portail d'administration d'AppStraps : entités juridiques, comptes bancaires, immeubles et unités.

- **Front-end :** une page statique (`index.html`), sans étape de build.
- **Données et connexion :** Supabase (projet « Projet Automatisation Shirma »). L'accès est protégé par la connexion Supabase et des règles row-level security : seuls les utilisateurs connectés peuvent lire et modifier les données.
- **Hébergement :** Netlify (https://shirma-admin.netlify.app), publié automatiquement à chaque push sur `main`.
- **Dépôt public :** le code ne contient aucun secret. La clé Supabase présente dans `index.html` est la clé *publishable*, prévue pour être publique ; les données restent protégées par la connexion et les règles row-level security.

## Gérer les utilisateurs

Dans Supabase : **Authentication → Users → Invite user**. La personne reçoit un email, clique sur le lien et choisit son mot de passe sur le site.

Les inscriptions publiques doivent rester désactivées (**Authentication → Sign In / Providers → Allow new users to sign up : off**).

Dans **Authentication → URL Configuration**, mettre l'adresse Netlify du site comme *Site URL* pour que les liens d'invitation et de mot de passe oublié y renvoient.

## Fichiers

- `index.html` : l'application.
- `vendor/supabase.js` : bibliothèque supabase-js 2.119.2 (bundle UMD).
- `vendor/be-postcodes.json` : codes postaux belges et localités (liste bpost), pour remplir la localité automatiquement.
- `netlify.toml` : configuration Netlify.

Each deploy stamps its commit into `<meta name="app-version">` (see `package.json`); an open tab shows a "Recharger" banner when a newer version is online.
